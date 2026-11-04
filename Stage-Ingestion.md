# Stage 1: Ingestion

Takes an uploaded file, decides whether the corpus accepts it, and if so
stores the bytes and writes one row. It runs synchronously in the API
process, with no queue or worker, and does only what takes about a second.

A document's identity is the SHA-256 of its bytes: the primary key of
`documents`, the object key in both buckets and the basis of duplicate
detection. `ingest_events` records every attempt, refused ones included.

The next stages are [Parsing](Stage-Parsing) and [Chunking](Stage-Chunking).

## What it does

The route calls `IngestService.ingest`. The document arrives with every stage
at `new`. The Dagster `arrivals` sensor, once switched on, asks for a run when
documents sit `new`, and starts nothing while `INGESTION_OPEN` is off; see
[Orchestration](Orchestration).

### Step 1: Refuse before reading the file

The route checks the declared `Content-Length` before it parses the
multipart form. A length above `MAX_FILE_SIZE_MB` plus the multipart framing
(`_FRAMING` in the upload route) is refused without reading the body, and
`refuse_oversized` writes the event with the filename `unnamed`. A request
declaring no length is refused `length_required` and writes no event. Any
other request is read to at most one byte past the limit and measured by the
checks below.

### Step 2: Run the checks

The checks run cheapest first, and nothing is written until all pass.

| Order | Check | Refusal |
|---|---|---|
| 1 | `size_bytes > MAX_FILE_SIZE_MB` | `too_large`, with both figures |
| 2 | No signature of `ALLOWED_MIME_TYPES` is in the first kilobyte (a PDF header after a byte order mark or a newline counts) | `unsupported_type`, naming what was detected |
| 3 | The digest is already in `documents` | `duplicate_bytes` |
| 4 | The PDF does not open, is password protected, has more than `PARSING_MAX_PAGES` pages or is not read within `PARSING_TIMEOUT_SECONDS` | `unsupported_type`, with the reader's reason, or the count and the setting |

### Step 3: Write the object, then the row

The object is written first, so a failed row write leaves a harmless object.
The object carries S3 user metadata: the digest, the original filename, the
time and the pipeline version. The row is written with the page and character
counts, the media type and every stage status at `new`.

### Step 4: Delete

Three operations exist:

- `delete` removes the objects in `documents` and `parsed` and the row. The
  cascade removes the passages, facts, memberships and questions. Only the
  `ingest_events` rows survive. The objects are moved while the row deletion
  is open, and it commits only after every move succeeded.
- `delete_derived` drops the passages and what cascades from them, returns
  `chunk_status` to `new` and keeps both objects.
- `delete_every`, behind `make wipe`, runs `delete` on every document, then
  drops the `ingest_events` rows.

No deletion destroys data. An `AFTER DELETE` trigger copies the rows into
`archived_rows`, and the objects are **moved** to the `archive` bucket. See
[The Archive](The-Archive).

## Inputs and outputs

The input is one born-digital PDF, up to `MAX_FILE_SIZE_MB`, posted to
`POST /documents` or picked on the Upload page. SeaweedFS keeps the bytes
unchanged, without expiry, at
`documents/{database}/{sha[0:2]}/{sha[2:4]}/{sha}.pdf`, where `{database}` is
the database `DATABASE_URL` names.

| Table | Holds |
|---|---|
| `ingest_events` | Filename, size, outcome, reason and the document it became |
| `documents` | Digest, media type, page and character counts, and every stage's status |

| Route | Answers |
|---|---|
| `POST /documents` | Uploads one file and reports what became of it |
| `GET /documents` | Lists the corpus with stage statuses and passage counts |
| `GET /documents/names` | Lists digests and filenames |
| `GET /documents/{sha256}/file` | Returns the stored bytes |
| `DELETE /documents/{sha256}` | Removes the document and everything derived from it. `twinless` in the answer counts facts that were refused as duplicates of this document's and now lack a source. The extraction worker re-decides them when its queue is empty, or `make extract-dedup` does where no worker runs |
| `DELETE /documents/{sha256}/derived` | Removes the passages and what cascades, and keeps both objects. It gives the same count; `make delete-derived` runs the replay |

```bash
make documents                                       # list every document with its parse state
make ingest DIR=<directory>                          # send every PDF in a host directory through this service
make delete SHA=<sha256> CONFIRM=<database>          # the document and everything from it
make delete-derived SHA=<sha256> CONFIRM=<database>  # its passages and what rests on them: facts, questions, follow-ups, assessments
make wipe CONFIRM=<database>                         # empty the corpus: documents, then topics
```

`make ingest` refuses a file whose name no text column can hold (a NUL byte,
or the lone surrogate a name that is not valid UTF-8 reads back with, such as a
Latin-1 `Gebühren.pdf`) as `invalid_value` and records it nowhere. The rest of
the folder goes on, and the command exits 1. The api answers the same refusal
as 400.

`make restore-documents SINCE=<time>` restores deletions until
`make archive-purge` runs. `wipe` waits five seconds first, and what it also
takes from Phoenix, Argilla, the logs and Dagster is final. See
[Operations](Operations#deleting-things).

## Configuration

Settings are read from the environment on every upload and overlaid with any
stored override. Values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).

| Setting | What it does |
|---|---|
| `MAX_FILE_SIZE_MB` | Largest accepted upload, at most 150. Keep it equal to `server.maxUploadSize` in `frontend/.streamlit/config.toml`, or Streamlit refuses the file before the API sees it |
| `PARSING_MAX_PAGES`, `PARSING_TIMEOUT_SECONDS` | The parse stage's settings, read here too (0 pages: no cap; timeout 1800 s as shipped). The Upload page gives up after 60 s and reports a timeout, while the api keeps reading and stores the PDF if it finishes |
| `ALLOWED_MIME_TYPES` | Comma-separated. May name only types this build detects from the first kilobyte (`application/pdf`). Any other value stops the service at start-up |

The `pipeline-version` in object metadata is the `version` in
`pyproject.toml`.

## Limits

- Different bytes with the same text pass ingestion. [Parsing](Stage-Parsing)
  refuses them on `content_sha256`.
- An upload refused on `Content-Length` is recorded as `unnamed`. One
  declaring none writes no `ingest_events` row.
- An upload that fails on the object store returns a 500 and writes no
  `ingest_events` row.

---

*Authoritative source:
[`backend/ingestion/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/ingestion/README.md)*
