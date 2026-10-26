# Object Storage

Object storage over any S3 implementation, one module per bucket. The
deployment runs SeaweedFS locally, so every object stays on the host.

## The five buckets

| Bucket | Key | Holds | Expires |
|---|---|---|---|
| `documents` | `{sha[0:2]}/{sha[2:4]}/{sha}.pdf` | The uploaded bytes, exactly as they arrived | never |
| `parsed` | `{sha[0:2]}/{sha[2:4]}/{sha}.json` | The converter's complete output | never |
| `models` | `topics/{database}/{language}.npz` | The factorisation each language's topics came from | replaced by the next fit |
| `export` | `topics/{database}/{language}.html` | Each language's pyLDAvis figure | replaced by the next fit |
| `archive` | `{origin}/{the key it had}@{UTC time}` | What a deletion took from the other four, and the model and figure a fit replaced | `make archive-purge` |

`{database}` is the path of `DATABASE_URL`, so two databases on one store do
not overwrite each other's figure and model. The older key
`topics/{language}.*` is not read: run `make topics-discover` again.

`models` is durable and `export` is disposable: a figure is drawn from a
model, and a model comes only from a fit. The model is stored as `.npz`, not
as gensim's pickle format, which a gensim upgrade can make unloadable.
`parsed` keeps everything the converter produced, reached through
`passages.doc_item_refs`, so `make chunk-rerun SHA=...` re-chunks without
converting again.

`archive` is the only bucket a deletion writes. See
[The Archive](The-Archive).

A key is derived in code from the digest and media type and never stored.
The two-level hex prefix spreads a corpus over 65,536 directories, which
avoids a write hotspot in the SeaweedFS filer.

Each `documents` object carries four pieces of S3 user metadata: the digest,
the original filename, the time and the pipeline version from
`pyproject.toml`. Nothing mutable is stored there.

## Ordering

Nothing is atomic across the object store and the database, so each flow
fixes an order.

- Writing: object first, row last. An object with no row is harmless. A row
  with no object fails every later stage.
- Deleting: the row inside a transaction, the objects moved while it is open,
  the commit last. A failed move rolls the row back.
- Topics go the other way: a fit and `make topics-delete` change the rows
  first and the model and figure after.

[Parsing](Stage-Parsing) stores the converted document before the confidence
and duplicate-text checks run. A new document failing either check leaves a
converted form in `parsed` with no row. Deleting the document collects it.

## Configuration

Addresses and credentials only, none changeable at runtime. The two keys are
in `.env`, the rest in
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env).

| Setting | What it is |
|---|---|
| `S3_ENDPOINT` | Where the store answers. Empty for AWS. Derived: a host command's from `S3_PORT` (published on 127.0.0.1 only), a container's from `S3_CONTAINER_ENDPOINT` |
| `S3_ACCESS_KEY`, `S3_SECRET_KEY` | The credential. Empty lets boto3 find one (an instance role, a profile) |
| `S3_REGION` | `local` for a self-hosted gateway, the real region for AWS, `auto` for R2 |
| `S3_ADDRESSING_STYLE` | `path` for a self-hosted gateway, `auto` for AWS |
| `S3_BUCKETS` | The buckets [`configs/seaweedfs/bucket-init.sh`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/seaweedfs/bucket-init.sh) creates at first boot |

An empty value means the SDK's default. A setting not set at all raises, so
a missing env file fails instead of addressing another account. `GET /status`
reports which required buckets are missing.

## Services

| Service | Does |
|---|---|
| `seaweedfs-master` | Assigns volumes |
| `seaweedfs-volume`, `seaweedfs-volume2` | Store the bytes |
| `seaweedfs-filer` | The directory tree, with metadata in PostgreSQL (`configs/env/seaweedfs-filer.env`) |
| `seaweedfs-s3` | The S3 gateway, the only one that publishes a port (127.0.0.1) |

## Limits

- A media type with no known file extension raises.
- Every key is stored under the database's name (`<database>/<key>`). A
  delete, a re-parse and `archive-purge` touch only that prefix. `get` and
  `find` fall back to the bare key stored before the prefix existed (read
  only; `take` copies it).
- `make s3-prefix` copies the objects this database's rows name under its
  prefix, once per database, never over an existing object.
- A fit moves each language's old model and figure to `archive`. A language
  with no figure returns 404 until the next fit or `make topics-render`,
  which redraws it from `models` (its only reader). Losing both buckets
  costs a re-fit.
- No bucket expires on its own. The `s3.bucket.quota` lines in
  `bucket-init.sh` are not run automatically.
- An upload that fails on the object store returns a 500 and writes no
  `ingest_events` row.

See also [Database Schema](Database-Schema) and
[Services And Ports](Services-And-Ports).

---

*Source:
[`backend/blob_store/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/blob_store/README.md)*
