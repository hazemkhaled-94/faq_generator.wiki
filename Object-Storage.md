# Object Storage

Five buckets, one module per bucket, over any S3 implementation. The
deployment runs **SeaweedFS locally with no cloud account**, so every stored
object stays on the host.

## The five buckets

| Bucket | Key | Holds | Expires |
|---|---|---|---|
| `documents` | `{sha[0:2]}/{sha[2:4]}/{sha}.pdf` | The uploaded bytes, exactly as they arrived | **never** |
| `parsed` | `{sha[0:2]}/{sha[2:4]}/{sha}.json` | The converter's complete output | **never** |
| `models` | `topics/{database}/{language}.npz` | The fitted factorisation each language's topics were read off | replaced by the next fit |
| `export` | `topics/{database}/{language}.html` | Each language's pyLDAvis figure, and nothing else | replaced by the next fit |
| `archive` | `{origin}/{the key it had}@{UTC time}` | What a deletion took out of the other four, and the model and figure a fit replaced | `make archive-purge` |

`{database}` is the path of `DATABASE_URL` (v0.4.4), so a second database on
the same store, a test copy or a staging fit, neither overwrites nor archives
another's figure and model. The key `topics/{language}.*` of earlier releases
is not read: a database upgraded from one runs `make topics-discover` again.

### `models` and `export` are one fit's two halves

`models` holds the **factorisation**; `export` holds a picture drawn from
it. The picture is derivable from the model and the model is derivable from
nothing short of another fit, so they have **opposite durability
contracts** despite being written in the same pass.

Until `models` existed only the picture was kept, which made a disposable
view the one durable trace of an hour's work.

`.npz` rather than gensim's own serialisation, which is pickle underneath:
a pickle is a promise about the class that wrote it, so a gensim upgrade
can make last year's fit unloadable — the one thing keeping it was for.

It is the same split as `parsed`, one level up: the database holds what a
stage reads or a person queries, and the matrix those were read off stays
in the object store.

`archive` is the only one written by a **deletion** — see
[The Archive](The-Archive). A key keeps the bucket it came out of as a
prefix and the time it was taken as a suffix, so a second deletion of the
same key keeps a second copy.

## A key is derived, never stored

A document's identity is the **SHA-256 of its bytes**, so the key is a pure
function of the digest and the media type.

**A row holding a stale path is not a state this can reach.**

A media type with no known file extension **raises rather than storing** — a
key nothing could find again is worse than a refusal.

### Why the hex fanout

The two-by-two prefix is not cosmetic. The SeaweedFS filer keys its metadata
on **(directory hash, name)**, so one flat directory becomes a write hotspot.

Two levels of 256 spread a corpus over 65,536 directories.

## What is in `documents`

The uploaded bytes, unmodified. Plus four pieces of S3 user metadata:

| | |
|---|---|
| the digest | |
| the original filename | |
| the time | |
| the pipeline version, read from `pyproject.toml` | |

Enough for the bucket alone to rebuild the row. **Nothing mutable is
included**, because S3 metadata cannot change without rewriting the object.

## Why `parsed` keeps everything

Parsing writes the converter's **complete** output here, so nothing it
produced is ever lost.

The database holds only what a later stage reads or a person queries.
Everything else stays here and is reachable through `passages.doc_item_refs`:

- figures
- formulas as LaTeX
- code blocks
- per-line geometry
- the full heading tree

Formulas, code and list items **do** reach the database as `block_type`,
because that is what routes them to an extractor.

**That split is what makes re-chunking cheap.** `make chunk-rerun SHA=…`
rebuilds a document's passages without paying to convert it again — a
conversion that cost minutes of CPU is paid for once.

### Two deliberate gaps

- **Figures become no passage of their own**, which would need a vision model
  to be worth anything.
- **Key-value form regions are not modelled**, because no document in the
  corpus has any.

## Why `export` is different

It is the one bucket that can be **redrawn**: `make topics-render` draws a
language's figure again from its `models` object.

A fit replaces both `models` and `export`, moving each language's old model
and figure to `archive` before writing its own. The old figure is taken away
before the new one is drawn, so a language whose figure fails to render has
**none rather than a stale one**; the route answers 404 and the page says
so, until the next fit or `make topics-render`.

## Ordering, and what is not atomic

Nothing is atomic across an object store and a database, so every flow fixes
an order and accepts the one failure that order leaves.

### Writing: object first, row last

An object with no row holds exactly the bytes its key means and is
**harmless** — the key is content-addressed, so a retry writes the same
object.

A row pointing at a **missing** object fails every later stage.

If the row cannot be written, the object is left, harmless as above.

### Deleting: objects first, row last

The reverse leaves an object nothing names.

The topics go the other way both times: a fit and `make topics-delete` write
or delete the rows first and the model and figure after.

### The one place this leaves litter

[Parsing](Stage-Parsing) stores the converted document **before** the
confidence and duplicate-text checks run, because a bug in the reading should
not mean paying for the conversion twice.

So a new document failing either check leaves a converted form in `parsed`
with no row pointing at it. **It is collected when the document is deleted.**
A re-parse is written only after both checks, so a refused one leaves the
earlier converted form in place.

## Configuration

Addresses and credentials only, none configurable at runtime. The two keys
are in `.env`, the rest in
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env),
which holds the values.

| Setting | What it is |
|---|---|
| `S3_ENDPOINT` | Where the gateway answers. Derived: a host command's from `S3_PORT`, the gateway's port, published on 127.0.0.1 only; a container's from `S3_CONTAINER_ENDPOINT` |
| `S3_ACCESS_KEY`, `S3_SECRET_KEY` | The credential the gateway was created with |
| `S3_REGION` | `local` for a self-hosted gateway, the real region for AWS |
| `S3_ADDRESSING_STYLE` | `path` for a self-hosted gateway, `auto` for AWS |
| `S3_BUCKETS` | The five buckets [`configs/seaweedfs/bucket-init.sh`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/seaweedfs/bucket-init.sh) creates at first boot |

**Empty is a value and absent is a mistake.** Empty means the SDK's own
default; a name that is not set at all raises, so a deployment missing its
env file fails rather than addressing somebody's real account.

`GET /status` reports whether each required bucket exists — **as classes
rather than names**, so the check runs against the objects the services
actually write to.

## The services behind it

SeaweedFS is five containers, with a Caddy proxy beside them:

| Service | Does |
|---|---|
| `seaweedfs-master` | Assigns volumes |
| `seaweedfs-volume`, `seaweedfs-volume2` | Store the bytes |
| `seaweedfs-filer` | The directory tree. Keys metadata in PostgreSQL |
| `seaweedfs-s3` | The S3 gateway. The only one that publishes a port, on 127.0.0.1, and how the host reaches every blob |
| `seaweedfs-ui` | Caddy, serving the master's and the filer's own UIs inside the network. Publishes no port |

The master, filer and volume servers publish no port.

The filer's metadata store is configured in
`configs/env/seaweedfs-filer.env`.

## How the code is arranged

Shared behaviour in one `Bucket` base and **one subclass per bucket**, so a
bucket's name and key rule sit together and a caller names the bucket it means
rather than a string.

This is the one package that builds an S3 client. A service asks for a
bucket; it never builds a client or learns a credential.

## Known edges

- **A media type with no known file extension raises rather than storing.**
- **Rewriting an object in `documents` or `parsed` is harmless.** The key is
  content-addressed.
- **A fit replaces both `models` and `export`.** The old model and figure go
  to `archive` first.
- **A failed parse can leave an orphan in `parsed`.** Collected on delete.
- **An upload that fails on the object store writes no `ingest_events` row.**
  A stored upload's event is written with its document row, after the
  object; an unreachable bucket is a 500.

## Next

- [Database Schema](Database-Schema) — what *is* in the database
- [Services And Ports](Services-And-Ports)

---

*Authoritative source:
[`backend/blob_store/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/blob_store/README.md)*
