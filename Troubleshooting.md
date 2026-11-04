# Troubleshooting

Symptoms and their usual causes.

## Quick table

| Symptom | Usually |
|---|---|
| Topics sit `pending`, nothing in the logs | `question-worker` is downloading 2.2 GB of embedding weights |
| A queue fills and nothing drains it | That stage has no container. Run `make up` |
| Grafana panels are empty | The shipper. Run `make logs-shipper` |
| A panel grouping by `stage` finds nothing | A field missing from `append_fields` in `filebeat.yml` |
| An edit to `filebeat.yml` changed nothing | `setup.template.overwrite` is false, or the container still runs the old file: `podman compose restart filebeat` |
| Grafana cannot read the database | `init.sh` has not run on this volume |
| The run dashboard's Phoenix panels cannot read their tables | Run `make grafana-grants` |
| `make assess` prints one line and stops | `ASSESSMENT_ENABLED` is not true, in `.env` or in the override the Assessment page stores |
| Streamlit refuses a file the API would accept | `server.maxUploadSize` is below `MAX_FILE_SIZE_MB` |
| The frontend will not start, naming a variable | The variable is in its env file but not in the `streamlit` service's `environment` |
| Argilla refuses the key | Use `ARGILLA_API_KEY`, not `ARGILLA_PASSWORD` |
| Argilla restarts, saying Elasticsearch is not available | `certs/` was made by macOS's LibreSSL before v0.2.1. Delete it, then run `make down && make dev` |
| p99 climbing towards `LLM_TIMEOUT_SECONDS` | Calls about to time out and fail their rows. Raise the timeout |
| A scanned PDF is refused | OCR is not enabled |
| A worker will not start, naming a variable | A setting is missing from its file |
| Every conversion fails instantly | `DOCLING_ARTIFACTS_PATH` is set to an empty value |
| `make questions-reverify` rejects many questions as `source_changed` after `make extract-dedup` | Run `make questions-rescore` first |
| `make questions-balance` warns that `QUESTIONS_RELEASE_LANGUAGES` gives a language no weight | The setting leaves out a language the pool holds |
| The release is almost all one language | Run `make questions-balance` again, or the accepted pool is mostly one language (unset, the setting follows the pool's own split) |
| A claim another document repeats stays refused as `duplicate` after a deletion through the API or UI | Run `make extract-dedup` |
| `make extract-dedup`, `extract-revalidate` or `extract-recap` refuses to run | `extract-worker` is running. Stop it with the command printed |
| `make questions-rejudge` stops on a model error | The verifier did not answer five questions in a row: unreachable, a refused key or an unknown model. Check `QUESTIONS_VERIFIER_MODEL` |
| No question is rejected as `off_topic` | By design: `QUESTIONS_OFF_TOPIC_OVERLAP=0` turns the gate off |
| Struck-through words are still in the passages | The document was parsed before v0.2.2. Re-parse, then re-chunk |

## Nothing is happening

### The topics sit `pending` and the logs are silent

`question-worker` is downloading `EMBEDDING_MODEL` (2.2 GB) before it claims
anything. `make logs` says so. On a cold volume, do not scale this worker:
every container downloads at once.

### A queue has depth and nothing drains it

The stage probably has no container: a stage added after the stack came up has
none until `make up` creates one.

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
podman compose ps                 # is it there?
make up                           # create what is missing
podman compose logs extract-worker
```

If the container is there, check for a missing setting (the worker stops at
start-up and names it) or a model that does not answer (the log says so).

### Nothing started after the previous stage finished

By design, a stage never sets another stage going. A finished stage leaves a
row `new`, which no worker looks at.

```bash
make extract-start    # move them to pending
```

`make pipeline` and **Run the pipeline** start each stage in turn. See [The
Queue Model](The-Queue-Model).

## A document will not go through

- Refused as scanned: OCR is not implemented. A document whose characters per
  page fall below `PARSING_OCR_CHAR_THRESHOLD` is refused at parsing.
- Duplicate-content error: another document already holds the same text. The
  failed copy stays at `parse_status = failed` until it is deleted.
- Failed on confidence: the lower-bound confidence was under
  `PARSING_MIN_CONFIDENCE`. The error carries the measurement
  ([Measurements](Measurements#parsing)).
- Every conversion fails instantly: `DOCLING_ARTIFACTS_PATH` must be a real
  path or absent. An empty value resolves to the working directory.
- Parsed, but no passages: re-parsing does not re-chunk, and a first parse
  arrives at `chunk_status = 'new'`.

  ```bash
  make chunk-start && make chunk
  ```

## The output looks wrong

- `oversized` above 0: the chunker's split did not happen, and those passages
  are truncated when embedded. Check that `EMBEDDING_MAX_TOKENS` matches the
  model's context window.
- Struck-through words remain: a document parsed before v0.2.2 keeps them
  until converted again (`make parse-rerun SHA=<sha256>`, then `make
  chunk-rerun SHA=<sha256>`, which takes the facts with it).
- Facts refused as `unsupported_addition` for obvious words: a name or number
  comes from outside what the check reads (the cited sentences, the section
  path and the title; for a bridge, only the cited sentences).
- Nearly every statement fails `not_atomic`: install the medium spaCy models.
  `de_core_news_sm` does not tag a German modal as a finite verb.
- Topics are table headers and figure captions: front matter is real repeated
  text. Use `include_in_coverage`, which survives a refit.
- A German topic full of English function words: title-cased English headings
  defeat the capitalisation rule (a known limit).
- Every question is easy, or nearly all are unanswerable: run `make
  questions-balance`.
- The release is almost all one language: a release drawn before v0.2.2 filled
  in creation order. Run `make questions-balance`. Unless
  `QUESTIONS_RELEASE_LANGUAGES` is set, the language share follows the
  accepted pool's own split.
- `make questions-balance` warns that `QUESTIONS_RELEASE_LANGUAGES` gives a
  language no weight: that language is not drawn. Give it a weight, or unset
  the setting, and draw again.
- The verifier rejects good questions: check `QUESTIONS_VERIFIER_MODEL`
  (`QUESTIONS_VERIFIER_CONTAINER_MODEL` in the containers). With it unset, the
  writer marks its own work.
- `make questions-reverify` rejects many questions as `source_changed` after
  `make extract-dedup`: a `duplicate` refusal written before v0.2.2 put its
  passage onto the fact it repeated, so stored scopes count extra passages.
  Run:

  ```bash
  make extract-dedup
  make questions-rescore     # no model call, and no verdict moves
  make questions-reverify
  ```

  A question already rejected stays rejected. A few are rejected even after
  the rescore: `make extract-dedup` warns about folded citations it left on
  facts whose own citation is gone, and `make extract-rerun` over those
  passages replaces the facts.
- No question is rejected as `off_topic`: `QUESTIONS_OFF_TOPIC_OVERLAP` ships
  at 0, which turns the gate off. See [Configuration
  Reference](Configuration-Reference#changed-in-v022).

## Observability is quiet

- Empty Grafana panels: run `make logs-shipper`. Retention is not the cause,
  because nothing is deleted until `make logs-retention` runs.
- A panel grouping by `stage` finds nothing: the field is missing from
  `setup.template.append_fields` in `filebeat.yml`, so it arrives as `text`,
  which has no doc values. After an edit, `setup.template.overwrite: true` and
  `podman compose restart filebeat` make it take effect.
- Grafana cannot read the application database: `configs/postgres/init.sh`
  creates `grafana_reader` on the first boot of an empty volume only. On an
  existing volume, run it, then `make grafana-grants`:

  ```bash
  export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
  export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
  podman compose exec postgres bash /docker-entrypoint-initdb.d/init.sh
  ```

## Configuration will not take

- A worker stops at start-up naming a variable: no defaults exist in code, and
  an override row does not stand in for a missing variable. Add it back to
  `configs/env/backend.env` (pipeline behaviour), `configs/env/deployment.env`
  (ports and addresses) or `.env` (secrets and models).
- The frontend will not start, naming `BACKEND_URL` or `PAGE_SIZE`: the
  variable must also be listed in the `streamlit` service's `environment` in
  `compose.yaml`.
- `make <target> VAR=value` ran with the file's value: the Makefile re-applies
  command-line overrides after sourcing the files. Check that the target uses
  the shared load.
- Streamlit refuses a file the API would accept: keep `server.maxUploadSize`
  in `frontend/.streamlit/config.toml` in step with `MAX_FILE_SIZE_MB`.
  Streamlit enforces its own limit first.
- A setting change rebuilt nothing: by design, nothing is requeued. The
  surface used for the change names the stage to rerun. See
  [Operations](Operations#applying-a-configuration-change).

## Model problems

- Rate limits fail rows: a drain waits out a rate limit as long as
  `Retry-After` asks (ten minutes at most per call) without using up an
  attempt. Rows fail only when that patience runs out, usually from too many
  drains on one quota ([Scaling](Scaling#the-served-model), [The LLM
  Layer](The-LLM-Layer#a-rate-limit-waits-as-long-as-its-retry-after-asks)).
- p99 climbing towards the timeout: a stage is about to fail rows. A call that
  runs past `LLM_TIMEOUT_SECONDS` is tried again up to `LLM_MAX_ATTEMPTS`
  times. Raise the timeout. The lease is not involved ([The Queue
  Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable)).
- Unknown model id: the stage stops before it claims anything. A host drain
  refuses to start and says why, and a watching worker waits until the model
  answers. `make doctor` makes the same call ([The LLM
  Layer](The-LLM-Layer#a-worker-proves-the-model-before-it-claims-anything)).

## Argilla and Phoenix

- Argilla refuses the key: `ARGILLA_API_KEY` is under "My settings" in the
  Argilla UI. It is not `ARGILLA_PASSWORD`.
- Argilla restarts, saying Elasticsearch is not available: the certificates in
  `certs/` carry no key identifiers, and Argilla (Python 3.13) refuses the
  chain with `Missing Authority Key Identifier`. macOS's LibreSSL adds none,
  and `make certs` names them from v0.2.1. Make an older `certs/` again:

  ```bash
  rm -r certs
  make down && make dev
  ```

- A pull brought nothing back: only submitted answers are pulled, not drafts.
- Phoenix rejects the admin password: `PHOENIX_ADMIN_SECRET` needs at least 32
  characters, including a digit and a lower-case letter.
  `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` applies only when Phoenix first
  creates its admin user. Changing it later means dropping the `phoenix`
  database.

## Tests

- The integration layer skipped entirely: no container engine answered.
- `test_embedding.py` and `regression/test_fact_refusals.py` skip unless
  `EMBEDDING_MODEL` is already in the Hugging Face cache.
- The contract test fails after adding a route: `tests/contract/openapi.json`
  is a committed fixture. Update it.

## Next

- [Operations](Operations)
- [Observability](Observability)
- [FAQ](FAQ)

---

*Assembled from the symptom table in
[`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#things-that-go-wrong)
and the "Limits" sections of the service READMEs.*
