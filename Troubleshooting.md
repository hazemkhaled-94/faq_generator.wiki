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
| The run dashboard's Phoenix panels cannot read their tables | The grants `make up` and `make dev` make have not run. `make grafana-grants` |
| `make assess` prints one line and stops | `ASSESSMENT_ENABLED` is not true in `.env` |
| Streamlit refuses a file the API would accept | `server.maxUploadSize` below `MAX_FILE_SIZE_MB` |
| The frontend will not start, naming a variable | It is in its env file but not in the `streamlit` service's `environment` |
| Argilla refuses the key | `ARGILLA_API_KEY`, not `ARGILLA_PASSWORD` |
| Argilla restarts, saying Elasticsearch is not available | `certs/` made by macOS's LibreSSL before v0.2.1. Delete it, then `make down && make dev` |
| p99 climbing towards `LLM_TIMEOUT_SECONDS` | Calls about to time out, be tried again and fail their rows. Raise the timeout |
| A scanned PDF is refused | OCR is not enabled |
| A worker will not start, naming a variable | A setting missing from its file |
| Every conversion fails instantly | `DOCLING_ARTIFACTS_PATH` set to an empty value |
| `make questions-reverify` rejects many questions as `source_changed` after `make extract-dedup` | Their stored scope still counts the citations dedup took out. `make questions-rescore` first |
| `make questions-balance` warns that `QUESTIONS_RELEASE_LANGUAGES` gives a language no weight | The setting leaves out a language the pool holds, so none of it is released |
| The release is almost all one language | Drawn before v0.2.2, in creation order: `make questions-balance` again. Or the accepted pool is: unset, `QUESTIONS_RELEASE_LANGUAGES` follows the pool's own split |
| After a document is deleted through the API or the UI, a claim another document repeats stays refused as `duplicate` | Only `make delete` and `make delete-derived` run the dedup replay. `make extract-dedup` |
| `make extract-dedup`, `extract-revalidate` or `extract-recap` refuses to run | `extract-worker` is running. Stop it with the command printed, then run it again |
| `make questions-rejudge` stops on a model error | The verifier would not answer five questions in a row. One at a time is a content filter, and the run goes past it; five in a row is usually the model itself: unreachable, a refused key or an unknown model. Check `QUESTIONS_VERIFIER_MODEL` |
| No question is rejected as `off_topic` | By design since v0.2.2: `QUESTIONS_OFF_TOPIC_OVERLAP=0` turns the gate off |
| Struck-through words are still in the passages | Parsed before v0.2.2. Re-parse, then re-chunk |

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
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
podman compose ps                 # is it there?
make up                           # create what is missing
podman compose logs extract-worker
```

If the container **is** there, check it is not stuck at start-up on a missing
setting — a worker with a variable missing from its file **stops at start-up
naming itself** — or waiting for a model that does not answer, which it says
in its log.

### Nothing started after the previous stage finished

**That is by design.** A stage never sets another stage going. The previous
stage finishing leaves a row `new`, and `new` is a status no worker looks at.

```bash
make extract-start    # move them to pending
```

`make pipeline` and **Run the pipeline** start each stage in turn and wait
for it. See [The Queue Model](The-Queue-Model).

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

Its **lower-bound** confidence was under `PARSING_MIN_CONFIDENCE` — the lower
bound rather than the mean, because it says how bad the worst of the document
is. What one run's documents measured is in
[Measurements](Measurements#parsing).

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

### Struck-through words are still in the passages

Since v0.2.2, conversion removes a word with a horizontal line drawn through
it, from the text, the headings and the table cells. A document parsed before
the upgrade keeps the word until it is converted again, and its passages
until they are cut again:

```bash
make parse-rerun SHA=<sha256>
make chunk-rerun SHA=<sha256>     # takes the facts with it
```

**Only a drawn strike is read.** A deletion marked by a strikeout
annotation, by a font, or on a line of text that is not horizontal is kept
as text.

### Facts are being refused as `unsupported_addition` for obvious words

Likely a name or a number the statement takes from outside what its check
reads: the cited sentences, the section path and the title, and for a bridge
only the cited sentences of each passage. A spelled-out number is a cause only
in a bridge, or past the number-word table: since v0.3.0 a fact drawn from one
passage reads `two` as `2`, in German and English up to twelve.

### Nearly every statement fails `not_atomic`

Check you are on the **medium** spaCy models. `de_core_news_sm` does not tag a
German modal as a finite verb, so `Ein Risikobericht muss erstellt werden`
reads as no claim at all.

### The topics are table headers and figure captions

**Anticipated rather than surprising.** A corpus's front matter is real
repeated text, so some topics are made of it.

That is what `include_in_coverage` is for. The Topics page puts the table
share and facts-per-passage beside the checkbox to spot them by, and the
exclusion is carried across a refit with the label.

### A German topic is full of English function words

Title-cased English headings defeat the capitalisation rule — every word is
capitalised, so nothing is dropped, and English function words reach the
German vocabulary.

A known limit with a strict `xfail` reproducing it. Fixing it needs a signal
other than case.

### Every question is easy, or nearly all are unanswerable

**That is what the balanced release is for.** Every gate can do its job and
still leave a set skewed to one band, because what survives a filter is
whatever the material happened to offer.

```bash
make questions-balance
```

### The release is almost all one language

**A release drawn before v0.2.2.** The draw read no language and took each
bucket in id order, which is creation order, and a run writes one language's
topics before the next — so the language written first filled the release.
Since v0.2.2 the release holds a share of each language beside its other
shares, and draws each bucket in the order of a hash of the question's id.
Unless `QUESTIONS_RELEASE_LANGUAGES` is set, that share follows the accepted
pool's own language split, so a pool mostly in one language still releases
mostly in it, by design; set the setting for any other split. A stored
release keeps its rows until it is drawn again:

```bash
make questions-balance
```

### `make questions-balance` warns that a language has no weight

```text
the pool holds questions in <language>, which QUESTIONS_RELEASE_LANGUAGES gives no weight, so the release holds none of it.
```

`QUESTIONS_RELEASE_LANGUAGES` is set, and it leaves out, or weighs 0, a
language the accepted pool holds. That language is not drawn at all. It is
what the setting asks for, and the draw says so. Give the language a weight,
or unset the setting to follow the pool's own language split, and draw
again.

The other way round — a language the setting weighs and the pool holds none
of — is dropped from the quota with the warning a band or a kind with no
questions gets: `no accepted question is of language …`.

### The verifier rejects good questions

Check whether `QUESTIONS_VERIFIER_MODEL` is set — in the containers,
`QUESTIONS_VERIFIER_CONTAINER_MODEL`. **With it unset the writer marks its
own work.**

The factory turns the phrasing gates off only when the phrasing model resolves
to the writer, and the entailment rescue off when the verifier does. With
`QUESTIONS_PHRASING_MODEL` set to another model, as `backend.env` ships it,
the phrasing gates stay on while the writer checks its own recall, **and the
worker warns on every start.**

### `make questions-reverify` rejects many questions as `source_changed` after `make extract-dedup`

**The scopes were not rescored first.** Before v0.2.2 a `duplicate` refusal
wrote its passage onto the fact it repeated, and every question asked of that
fact counted the extra passage in its passage, document and topic scope.
`make extract-dedup` takes those citations out, and re-verify rejects a
question whose stored scope no longer matches its citations. Rewrite the
scopes from what each question cites now, before re-verifying:

```bash
make extract-dedup
make questions-rescore     # no model call, and no verdict moves
make questions-reverify
```

A question re-verify has already rejected stays rejected: it never gives one
back.

A few are rejected even after the rescore. `make extract-dedup` warns that it
left the folded citations on facts whose own citation is gone, because their
passage was read again: taking the rest out would delete those facts and the
questions resting on them. The rescore leaves a question citing such a fact
as it is, and re-verify rejects it. `make extract-rerun` over those passages
replaces the facts.

### No question is rejected as `off_topic` any more

**By design.** Since v0.2.2 `QUESTIONS_OFF_TOPIC_OVERLAP` ships at 0, which
turns the gate off. It compared an unanswerable question with the vocabulary
of its cited passages alone, and a perturbation always carries words its
passage lacks, so it refused questions about the material. See
[Configuration Reference](Configuration-Reference#changed-in-v022).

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
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
podman compose exec postgres bash /docker-entrypoint-initdb.d/init.sh
```

Its `SELECT` on the five Phoenix tables the run dashboard queries is granted
by `make up` and `make dev`, once Phoenix has made them; `make grafana-grants`
grants them on its own, for a stack started some other way.

---

## Configuration will not take

### A worker stops at start-up naming a variable

There are **no defaults in code**. A variable missing from the file that
declares it stops the service naming itself; an override row does not stand
in for it.

Add it back to its file: `configs/env/backend.env` for how the pipeline
behaves, `configs/env/deployment.env` for a port or an address, `.env` for a
secret or a model.

### The frontend will not start, naming `BACKEND_URL` or `PAGE_SIZE`

Being in its env file **alone is not enough** — the variable also has to be
listed in the `streamlit` service's `environment` in `compose.yaml`. For
`PAGE_SIZE` the error says so, because it has caught people.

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

**A rate limit spends an attempt.** The client waits as long as its
`Retry-After` asks and counts it against `LLM_MAX_ATTEMPTS` like any other
failure, so a row fails once the attempts run out. Raising
`LLM_MAX_ATTEMPTS` gives a 429 more tries. See
[The LLM Layer](The-LLM-Layer#a-rate-limit-waits-as-long-as-its-retry-after-asks).

### p99 is climbing towards the timeout

A stage is about to fail rows. A call that runs past `LLM_TIMEOUT_SECONDS`
is tried again, up to `LLM_MAX_ATTEMPTS` times, and then fails its row.
Raise the timeout. The lease is not involved: it is one for every stage, and
a live worker refreshes its claim every `HEARTBEAT_SECONDS`, however long a
call takes — see
[The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable).

### An unknown model id

Stops the stage **before it claims anything**. A worker asks each model it
calls one question first: a host drain refuses to start and says why, and a
watching worker backs off and waits until the model answers. `make doctor`
makes the same call. See
[The LLM Layer](The-LLM-Layer#a-worker-proves-the-model-before-it-claims-anything).

---

## Argilla and Phoenix

### Argilla refuses the key

**`ARGILLA_API_KEY` is under "My settings" in the Argilla UI. It is not
`ARGILLA_PASSWORD`.** This catches everybody once.

### Argilla restarts, saying Elasticsearch is not available

**The certificates in `certs/` carry no key identifiers.** Elasticsearch is
healthy, but Argilla runs Python 3.13, which verifies strictly and refuses the
chain with `Missing Authority Key Identifier`. The frontend then reports
Argilla as not responding.

`make certs` before v0.2.1 left the identifiers to the tool. OpenSSL 3 adds
them unasked; macOS's `/usr/bin/openssl` is LibreSSL and does not. From
v0.2.1 they are named explicitly. A `certs/` made earlier has to be made
again:

```bash
rm -r certs
make down && make dev
```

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
than triggering a 2.2 GB download. So does
`regression/test_fact_refusals.py`, new in v0.2.2.

### The contract test fails after adding a route

`tests/contract/openapi.json` is a **committed fixture**. Update it — that is
the point.

---

## Next

- [Operations](Operations)
- [Observability](Observability)
- [FAQ](FAQ)

---

*Assembled from the symptom table in
[`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#things-that-go-wrong)
and the "Limits" sections of the service READMEs.*
