# Stage 1: Ingestion

Takes a file somebody uploaded, decides whether the corpus will hold it, and
if so puts the bytes in an object store and writes one row.

**This is the only stage a person waits on.** Somebody presses Submit and
wants an answer while they are still looking at the screen, so it does only
what can be done in about a second. Everything expensive happens later, in a
worker, off a queue.

## Two ideas it is built on

### A document's identity is the SHA-256 of its bytes

It is the primary key of `documents`, the object key in both buckets, and
what a duplicate is detected by.

**No filename, no declared content type and no extension is evidence of
anything** — all three are things the uploader chose.

### Every attempt is recorded, including the refused ones

A refusal writes no document at all and would otherwise leave no trace that
anybody tried. The one exception is an upload that declares no
`Content-Length`: it is refused `length_required` and writes no row.

| Table | Is the record of |
|---|---|
| `ingest_events` | what was **offered** |
| `documents` | what was **kept** |

## The shape of a run

**Synchronous, inside the API process.** There is no queue and no worker: the
route calls `IngestService.ingest` and returns its answer.

Nothing it writes starts anything — the document arrives with every stage at
`new`, and a worker only claims `pending`. Dagster's `arrivals` sensor, once
switched on, is what asks for a run when documents sit `new`, and it starts
nothing while `INGESTION_OPEN` is off; see [Orchestration](Orchestration).

## Step 1 — Refuse before reading the file

**In:** the request's `Content-Length`. **Out:** an `ingest_events` row and a
refusal, or nothing at all.

The route checks the declared length before it parses the multipart form. If
it exceeds `MAX_FILE_SIZE_MB` by more than the multipart framing (`_FRAMING`
in the upload route), the route never reads the body. With no bytes there is
no digest and no document to point at, and the filename, which is in the
body, is recorded as `unnamed`. A request declaring no length is refused
`length_required` and writes no `ingest_events` row.

`Content-Length` covers the whole multipart body rather than the file alone,
so it is an **upper bound**. Any other request has its file read to at most
one byte past the limit and measured by the check below.

## Step 2 — Run the checks, cheapest first

**Out:** an `IngestResult` — `stored`, `duplicate_bytes`, `too_large` or
`unsupported_type` — and one `ingest_events` row either way.

Nothing is written until every check passes:

| Order | Check | Refusal |
|---|---|---|
| 1 | `size_bytes > MAX_FILE_SIZE_MB` | `too_large`, carrying both figures |
| 2 | leading bytes are in `ALLOWED_MIME_TYPES` | `unsupported_type`, naming what was detected |
| 3 | the digest is not already in `documents` | `duplicate_bytes` |
| 4 | the PDF opens and is not password protected | `unsupported_type`, carrying the reader's reason |

**The order of the last two matters.** Hashing bytes already in memory is
cheaper than walking every page, so a re-upload of something the corpus
already holds never reads the document.

The type check is on the **leading bytes**, not the filename or the declared
type. PyMuPDF is not the type check either: handed bytes no magic number
claims, it returns a one-page empty document rather than an error — which is
why the magic-byte check runs first.

## Step 3 — Write the object, then the row

A **fixed order**, because the key is content-addressed:

- An object with no row holds exactly the bytes that key means, and is
  harmless.
- A row pointing at a missing object fails every later stage.

If the row cannot be written, the object is left, harmless as above.

The stored object carries four pieces of S3 user metadata — the digest, the
original filename, the time, and the pipeline version — which is enough for the
bucket alone to rebuild the row. **Nothing mutable is included**, because S3
metadata cannot change without rewriting the object.

The row is written with `page_count`, `char_count` and the media type, and
with every stage status at `new`. The upload's `ingest_events` row goes in
the same transaction, after the object.

## Step 4 — Delete

Two operations, because they are two different decisions.

| | Removes | Keeps |
|---|---|---|
| `delete` | the object in `documents`, the object in `parsed`, and the row — which cascades to passages, facts, topic memberships and questions | the `ingest_events` rows, digest and all: `ingest_events.sha256` is a plain column, not a foreign key |
| `delete_derived` | only the passages and what cascades from them; returns `chunk_status` to `new` | both objects, so the next run rebuilds passages without paying to parse again |

Nothing is atomic across two stores, so the order is fixed: **objects first,
row last**.

Neither destroys anything: the rows are copied into `archived_rows` by an
`AFTER DELETE` trigger and the objects are **moved** to the `archive` bucket.
See [The Archive](The-Archive).

**Since v0.2.2 `make delete` and `make delete-derived` then run
`make extract-dedup`.** A claim two documents hold is a fact on one and a
`duplicate` refusal on the other, so deleting the first takes the claim with
it and leaves the refusal standing; the replay gives it back. A deletion
through the API or the UI does not run it, so run `make extract-dedup` after
one. See [Operations](Operations#deleting-things).

## Inputs and outputs

**In:** one PDF, up to `MAX_FILE_SIZE_MB`, born-digital. Posted to
`POST /documents` or picked on the Upload page.

**Written, in PostgreSQL:**

| Table | Holds |
|---|---|
| `ingest_events` | every upload attempt that declares its length, refused ones included: the filename, the size, the outcome, the reason, and the document it became |
| `documents` | the digest, the media type, the page and character counts, and every stage's status at `new`. No filename: the listings read it off the earliest `ingest_events` row |

**Written, in SeaweedFS:**

| Bucket | Key | Holds |
|---|---|---|
| `documents` | `{sha[0:2]}/{sha[2:4]}/{sha}.pdf` | the uploaded bytes, exactly as they arrived, never expiring |

The key is derived in code and never stored. The two-by-two hex fanout is not
cosmetic: the filer keys its metadata on (directory hash, name), so one flat
directory becomes a write hotspot.

## Routes

| Route | What it answers |
|---|---|
| `POST /documents` | Upload one file, and what became of it |
| `GET /documents` | The corpus, with each document's stage statuses and passage counts |
| `GET /documents/names` | Just the digests and filenames, for the pickers |
| `GET /documents/{sha256}/file` | The stored bytes back |
| `DELETE /documents/{sha256}` | Remove the document and everything derived from it. Run `make extract-dedup` after it, which `make delete` runs itself |
| `DELETE /documents/{sha256}/derived` | Remove the passages and what cascades; keep both objects. Run `make extract-dedup` after it, which `make delete-derived` runs itself |

## Commands

```bash
make documents                                       # list every document with its parse state
make delete SHA=<sha256> CONFIRM=<database>          # the document and everything from it, then extract-dedup
make delete-derived SHA=<sha256> CONFIRM=<database>  # only its passages and facts, then extract-dedup
make wipe CONFIRM=<database>                         # empty the corpus: documents, then topics
```

Every deletion here is archived, and `make restore-documents SINCE=<time>`
puts it back until `make archive-purge` runs; see [The Archive](The-Archive).
`wipe` waits five seconds first, and what it also takes from Phoenix,
Argilla, the logs and Dagster is final.

## Configuration

Read from the environment with no defaults in code, overlaid with any stored
override, on every upload. The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).

| Setting | What it does |
|---|---|
| `MAX_FILE_SIZE_MB` | Largest upload accepted, by the measured size and, with the framing added, by the `Content-Length` check. **Keep in step with `server.maxUploadSize`** in `frontend/.streamlit/config.toml`, or Streamlit refuses the file before the API sees it |
| `ALLOWED_MIME_TYPES` | Comma-separated. May only name types this build can detect from leading bytes — currently `application/pdf`. Anything else stops the service at start-up rather than reading as support that does not exist |

Connection settings are not here: `database` and `blob_store` each own their
own.

### The pipeline version is not a setting

The version stamped on every stored object is read from `version` in
`pyproject.toml` — **the one exception to how every other setting is loaded**,
and the reason is what a version *is*.

> It describes the **build**, not the deployment. Two deployments of one image
> produce the same thing and should say so, and a deployment given the ability
> to name its own version can only use it to lie.

It was an environment variable, and an environment variable is **a second copy
of a number that already exists in `pyproject.toml`**.

The reader walks up from its own file rather than taking a fixed path — the
repository has `backend/ingestion/config.py` under the root, and the image has
`ingestion/config.py` under `/app` with `pyproject.toml` beside it. The
Dockerfile copies it in for exactly that reason; an image built without it
raises at start-up saying so.

## Tools

| Tool | Why this one |
|---|---|
| **PyMuPDF** | Counts pages and extractable characters in about a second, which is what lets the upload answer while somebody is watching. Also detects encryption. Summed page by page, so a long document's text is never all held at once |
| **boto3** | The S3 API of the SeaweedFS gateway |
| **SQLAlchemy** | The insert, the duplicate lookup and the listings |
| **OpenTelemetry** | One span per upload with the outcome on it, so one trace query finds every refusal and why |

## Known edges

- **A re-upload's filename is recorded and never shown.** The same bytes under
  a new name are refused as `duplicate_bytes`, so there is no second document
  — but the name is written to `ingest_events`, and the only reader of that
  column takes the earliest row. Somebody told "already held" who later
  searches for the name they used will find nothing.
- **A duplicate by *content* gets through here.** Different bytes carrying the
  same text pass every check on this side, because nothing knows the text yet.
  [Parsing](Stage-Parsing) refuses them, on `content_sha256`.
- **`Content-Length` is an upper bound, and required.** It covers the whole
  multipart body, so the early refusal allows for the framing and the
  measured size holds the file to the limit exactly. An upload refused on it
  is recorded as `unnamed`; one declaring none is refused `length_required`
  with no `ingest_events` row.
- **An upload that fails on the object store writes no `ingest_events` row.**
  A stored upload's event is written with its document row, after the
  object; an unreachable bucket is a 500.

## Next

- [Stage: Parsing](Stage-Parsing)
- [Object Storage](Object-Storage)

---

*Authoritative source:
[`backend/ingestion/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/ingestion/README.md)*
