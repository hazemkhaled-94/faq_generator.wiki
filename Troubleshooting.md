# Troubleshooting

Symptoms, and what they usually are.

## Quick table

| Symptom | Usually |
|---|---|
| Topics sit `pending`, nothing in the logs | `question-worker` is downloading 2.2 GB of embedding weights |
| A queue fills and nothing drains it | That stage has **no container**. `make up` |
| Grafana panels are empty | The shipper. `make logs-shipper` |
| A panel grouping by `stage` finds nothing | A field missing from `append_fields` in `filebeat.yml` |
| An edit to `filebeat.yml` changed nothing | `setup.template.overwrite` is false |
| Grafana cannot read the database | `init.sh` has not run on this volume |
| Streamlit refuses a file the API would accept | `server.maxUploadSize` below `MAX_FILE_SIZE_MB` |
| The frontend will not start, naming a variable | It is in `.env` but not in `compose.yaml` |
| Argilla refuses the key | `ARGILLA_API_KEY`, not `ARGILLA_PASSWORD` |
| p99 climbing towards `LLM_TIMEOUT_SECONDS` | Healthy workers about to look abandoned |
| A scanned PDF is refused | OCR is not enabled |
| A worker will not start, naming a variable | A setting missing from both files |
| Every conversion fails instantly | `DOCLING_ARTIFACTS_PATH` set to an empty value |

---

## Nothing is happening

### The topics sit `pending` and the logs are silent

**`question-worker` is downloading `EMBEDDING_MODEL` — 2.2 GB — before it
claims anything.**

```bash
make logs    # it says so
```

Later starts read the `models` volume and claim immediately. On a cold volume,
do not scale this worker: every container downloads at once.

### A queue has depth and nothing drains it

**That stage probably has no container.** A stage added since the stack came
up has none until `make up` creates one — the queue fills, `/status` reports
it, and it reads exactly like a broken worker.

```bash
podman compose ps                 # is it there?
make up                           # create what is missing
podman compose logs extract-worker
```

If the container **is** there, check it is not stuck at start-up on a missing
setting — a worker with a variable missing from both files **stops at start-up
naming itself.**

### Nothing started after the previous stage finished

**That is by design.** A stage never sets another stage going. The previous
stage finishing leaves a row `new`, and `new` is a status no worker looks at.

```bash
make extract-start    # move them to pending
```

See [The Queue Model](The-Queue-Model).

---

## A document will not go through

### It is refused as scanned

**OCR is not implemented.** A document whose characters-per-page falls below
`PARSING_OCR_CHAR_THRESHOLD` is refused *there*, where the reason is still
known, rather than as "no extractable body text" three steps later.

There is a placeholder in
`backend/preprocessing/parsing/pipelines/pdf.py`.

### It failed with a duplicate-content error

Another document already holds the same **text**. Ingestion catches a file
uploaded twice by its **bytes**; the same report released as a second PDF has
different bytes and the same text, and is only knowable after parsing.

The copy that parsed keeps the text. The copy that failed stays at
`parse_status = failed`, with objects in both buckets, until you delete it.

### It failed on confidence

Its **lower-bound** confidence was under `PARSING_MIN_CONFIDENCE`. Measured
lower bounds on one real corpus run 0.72–0.94, so 0.5 refuses a genuinely
broken conversion and nothing merely untidy.

The error carries the measurement.

### Every conversion fails instantly

Check `DOCLING_ARTIFACTS_PATH`. It is read by Docling itself, so it must be a
**real path or absent** — **an empty value resolves to the working directory
and every conversion fails.**

### It parsed, but there are no passages

Re-parsing does **not** re-chunk. `parse_status` returning to `parsed` leaves
the old passages in place, and a document parsed for the first time arrives at
`chunk_status = 'new'`.

```bash
make chunk-start && make chunk
```

---

## The output looks wrong

### `oversized` is above 0

The chunker's split did not happen, and **those passages will be truncated
when embedded**. It should always read 0.

Check that `EMBEDDING_MAX_TOKENS` matches the model's real context window.

### Facts are being refused as `unsupported_addition` for obvious words

Likely a **spelled-out number**. spaCy's `like_num` is true of *one*, *two*,
*both* and *dozen*, so a statement saying `two parties` drawn from a source
writing `2 parties` is refused.

A known limit, recorded rather than fixed.

### Nearly every statement fails `not_atomic`

Check you are on the **medium** spaCy models. `de_core_news_sm` does not tag a
German modal as a finite verb, so `Ein Risikobericht muss erstellt werden`
reads as no claim at all.

### The topics are table headers and figure captions

**Anticipated rather than surprising.** On one real corpus, three of twelve
German topics were document apparatus holding about 19%.

That is what `include_in_coverage` is for. The Topics page puts the table
share and facts-per-passage beside the checkbox to spot them by, and the
exclusion is carried across a refit with the label.

### A German topic is full of English function words

Title-cased English headings defeat the capitalisation rule — every word is
capitalised, so nothing is dropped. **9.3% of one German corpus went to an
English topic.**

A known limit with a strict `xfail` reproducing it. Fixing it needs a signal
other than case.

### Every question is easy, or nearly all are unanswerable

**That is what the balanced release is for.** Every gate can do its job and
still leave a set that is 45% unanswerable and 96.5% easy, because what
survives a filter is whatever the material happened to offer.

```bash
make questions-balance
```

### The verifier rejects good questions

Check whether `QUESTIONS_VERIFIER_MODEL` is set. **With it unset the writer
marks its own work** — one measured run had three of four rejections in a
topic be false positives.

The factory turns those gates off when no second model is named, **and the
worker warns on every start.**

---

## Observability is quiet

### Grafana panels are empty

```bash
make logs-shipper
```

Then check retention has been set at least once — until `make logs-retention`
runs, nothing is deleted, but that is not why a panel is empty.

### A panel grouping by `stage` finds nothing

A field missing from `setup.template.append_fields` in `filebeat.yml`. Left to
dynamic mapping it arrives as `text`, which is analysed and has no doc values.

### An edit to `filebeat.yml` did nothing

`setup.template.overwrite: true` is what makes an edit take effect **at all**.
Without it Filebeat sees a template of that name and leaves it alone.

### Grafana cannot read the application database

`configs/postgres/init.sh` creates `grafana_reader`, and it **only runs on the
first boot of an empty volume.**

```bash
podman compose exec postgres bash /docker-entrypoint-initdb.d/init.sh
```

---

## Configuration will not take

### A worker stops at start-up naming a variable

There are **no defaults in code**. A variable missing from both the file and
the override stops the service naming itself.

Add it to `configs/env/backend.env` or `.env`.

### The frontend will not start, naming `BACKEND_URL` or `PAGE_SIZE`

Being in `.env` **alone is not enough** — the variable also has to be listed
in the `streamlit` service's `environment` in `compose.yaml`. The error says
so, because it has caught people.

### `make <target> VAR=value` ran with the file's value

That was a real bug and is fixed: the Makefile re-applies command-line
overrides **after** sourcing the files. If you see it again, check the target
uses the shared load.

### Streamlit refuses a file the API would accept

`server.maxUploadSize` in `frontend/.streamlit/config.toml` must be kept in
step with `MAX_FILE_SIZE_MB`. **Streamlit enforces its own first.**

### A setting change did not rebuild anything

**By design.** Nothing is requeued. The surface you used says what went stale
and names the stage; that stage's own `-rerun` — or better, its cheap replay —
is what rebuilds it. See [Operations](Operations#applying-a-configuration-change).

---

## Model problems

### Rate limits fail rows

Raising `LLM_MAX_ATTEMPTS` **does not help a 429**. The backoff here cannot
see `Retry-After`, so rate limits are handled a layer down by the provider's
own SDK.

### p99 is climbing towards the timeout

Healthy workers are about to start looking abandoned. The extraction lease is
derived from `LLM_TIMEOUT_SECONDS` × `LLM_MAX_ATTEMPTS` — raising the timeout
**raises the lease with it**, which is the intent.

### An unknown model id

Fails at the **first call**, not at start-up. Nothing validates the id against
the provider before work is claimed.

---

## Argilla and Phoenix

### Argilla refuses the key

**`ARGILLA_API_KEY` is under "My settings" in the Argilla UI. It is not
`ARGILLA_PASSWORD`.** This catches everybody once.

### A pull brought nothing back

Argilla saves a **draft** the moment a record is touched. **Only submitted
answers are pulled** — writing a draft back would record an opinion nobody has
finished having.

### Phoenix rejects the admin password

`PHOENIX_ADMIN_SECRET` needs at least 32 characters including a digit and a
lower-case letter.

`PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` is applied **only when Phoenix first
creates its admin user** — changing it afterwards means dropping the `phoenix`
database.

---

## Tests

### The integration layer skipped entirely

No container engine answered. **A skipped layer is not a passing one** — read
the reason it printed.

### `test_embedding.py` skipped

It skips unless `EMBEDDING_MODEL` is already in the Hugging Face cache, rather
than triggering a 2.2 GB download.

### The contract test fails after adding a route

`tests/contract/openapi.json` is a **committed fixture**. Update it — that is
the point.

---

## Next

- [Operations](Operations)
- [Observability](Observability)
- [FAQ](FAQ)

---

*Assembled from the "Known edges" sections of the service READMEs.*
