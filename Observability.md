# Observability

Logs, traces and dashboards. Every process (the API, the six workers, the
frontend, the orchestrator and the host commands) calls one configuration
before it does anything else.

```
api, 6 workers, streamlit, dagster  ──▶  logs volume  ─┐
                                                       ├─▶  filebeat  ──▶  elasticsearch  ──▶  grafana
a make target, by hand  ──▶  ./logs  ──────────────────┘

a stage's run, in a worker or on the host  ──▶  spans  ─────────────────────────────▶  phoenix
```

## Logs

Each record is rendered twice: as text on stdout (`make logs`), and as one JSON
object per line in a file on the `logs` volume, which Filebeat ships to
Elasticsearch and Grafana reads. With `LOG_FORMAT=json`, stdout carries the
same JSON object, for a platform that collects container output. Every level
from `LOG_LEVEL` upwards is shipped. An exception is written whole:
`error.type`, `error.message` and the entire traceback in `error.stack_trace`.
A row's error column is only one line for the Documents page, so read the
traceback in the logs.

`log.level`, `service.name`, `log.logger` and `error.type` are ECS names that
Elasticsearch's template maps as keywords. `trace.id` ties a line to its span
in Phoenix.

Each stage binds its unit of work where it claims it, and every line beneath
carries it, library lines included:

```python
with working(span, "extract", {"stage": self.name, "passage.id": passage.id}):
    log.info(
        "passage %d: %d fact(s)", passage.id, stored, extra={"facts.stored": stored}
    )
```

One call sets both the span and the log fields, so a trace and its logs share
names. `stage`, `document.sha256`, `passage.id`, `topic.id`,
`llm.duration_ms`, `facts.stored` and the rest are fields, not prose in
`message`, which makes "how many passages failed extraction today" answerable.
They are not ECS, so they are declared in `setup.template.append_fields` in
`configs/filebeat/filebeat.yml`. Under dynamic mapping a string arrives as
`text`, and panels grouping by `stage` find nothing.

Each process writes `{service}-{host}-{pid}.log` on a shared volume, because
two processes rotating one file take each other's lines. Files rotate at 50
MB, three kept. `LOG_DIR` turns the file on: `./logs` on the host, with
compose setting `/var/log/qa` over it per container. Filebeat reads both, so
`make extract` on the host lands in Grafana beside `extract-worker`, on the
same trace. `host.name` tells them apart. Unset means stdout only. A
directory that cannot be written is reported as a record on stdout.

## Traces

OpenTelemetry, to Phoenix at <http://localhost:6006>. A span per unit of work,
annotated with the log field names.

- Only a run exports. A stage and the ingestion host commands pass their run
  id to `telemetry.configure`. The API, the frontend, the orchestrator and
  every other host command pass none, so they build no exporter and hold no
  Phoenix secret.
- Only the logic is instrumented: litellm and the spans the stages open. No
  HTTP, no S3 call, and SQL only behind `TRACE_DATABASE`.
- Each stage annotates its span with `stage.name` and `stage.outcome`, so one
  query finds every failure.

### One project per stage, and one per named run

The project is the numbered stage, `<position>-<stage>`. A run gets its own
project only when named with `RUN_ID`:

```bash
make questions                      # 6-question_generation
make questions RUN_ID=a-gpt-4.1     # 6-question_generation-a-gpt-4.1
```

`run.id` is on every span, so two runs sharing a project stay separable.

```bash
make phoenix-projects                  # what Phoenix holds
make phoenix-prune                     # take back the ones in which no work happened
make phoenix-purge CONFIRM=<database>  # every project, and every dataset
```

Neither `phoenix-prune` nor `phoenix-purge` takes `default`.

### Finding a question's trace

`questions.trace_id` and `questions.span_id` are written where the gates run:

| Column | Opens |
|---|---|
| `span_id` | `<phoenix>/redirects/spans/<id>`: the gate decision, and the span the verdict annotations hang off |
| `trace_id` | `<phoenix>/redirects/traces/<id>`: the whole topic, with the writer call and its prompt, the verifier's call and the phrasing judgements |

The Questions page offers both as links. Gate verdicts go to Phoenix's
Evaluations view as one annotation per gate that read the question.

### Replaying a call in the playground

Open any `completion` span in Phoenix and replay it against a model chosen
there. The playground works against Ollama only, because every other provider
wants an API key, and a hosted model's interactive login leaves a token a
container cannot read (the reason
[`LLM_CONTAINER_MODEL`](The-LLM-Layer#the-host-and-the-containers-run-different-models)
exists). The `phoenix` service sets `OLLAMA_BASE_URL` to
`OLLAMA_CONTAINER_URL` and adds an `extra_hosts` entry so
`host.docker.internal` resolves. With `OLLAMA_CONTAINER_URL` unset, Phoenix
falls back to `localhost:11434`, which inside that container is Phoenix. `make
prompts-publish` makes prompts selectable there (see [Prompts And
Versions](Prompts-And-Versions)).

## Dashboards

Four dashboards, provisioned into Grafana from `configs/grafana/` over three
datasources. A dashboard edited in the UI keeps the edit until its JSON
changes, which overwrites it: write a kept edit back to the JSON.

| Dashboard | Reads | Shows |
|---|---|---|
| 1 · Where the corpus is now | `Pipeline` | Queue depth per stage, failures with reasons, fact acceptance by rejection code, question acceptance by gate, topics and their coverage |
| 2 · What each stage is doing | `Logs` | Units finished per interval, model latency at p50/p95/p99, facts and questions accepted against refused, queue verbs asked over HTTP |
| 3 · One run, end to end | all three | One run on one page: what it produced, cost, where the questions went, what the calls were for, its Phoenix projects and gate verdicts (for a run named with `RUN_ID`), and every line it wrote |
| 4 · Every line every process wrote | `Logs` | Lines per level, what failed and where, every line |

| Datasource | Points at |
|---|---|
| `Pipeline` | The application database |
| `Logs` | Elasticsearch, the `qa-logs` data stream |
| `Phoenix` | Phoenix's database: the same PostgreSQL server, the same read-only role |

Logs say what happened once. The tables say what is true now: a row a worker
died holding logged nothing and is still counted in dashboard 1. Dashboard 3
crosses that split, which is why `Phoenix` is a datasource. A run is
`questions.run_id` on the application side and, for a run named with `RUN_ID`,
a project `<position>-<stage>-<RUN_ID>` on the other. An unnamed run's spans
sit in its stage's shared project, so the Phoenix panels show nothing for it.

`grafana_reader` is granted on both databases. On Phoenix's it reads only
`projects`, `traces`, `spans`, `span_costs` and `span_annotations`, granted by
`make up` and `make dev` once Phoenix has made them (`make grafana-grants`
grants them alone). `tests/static/test_dashboards.py` checks each panel
against its datasource and fields.

Watch model latency p99: a call past `LLM_TIMEOUT_SECONDS` is tried again up
to `LLM_MAX_ATTEMPTS` times and then fails its row, so a p99 climbing towards
the timeout means a stage is about to fail rows.

## Cost

Every model call is logged with its duration, token counts and, where the
provider prices it, its cost.

```bash
make spend LOG=run.log                    # calls, tokens and cost
make spend LOG=run.log SINCE=2026-09-19   # one day of it
make spend-by-shape LOG=run.log           # split by model and judgement
```

`LOG` is required and has no default. It names the text log a terminal saw
(`make questions | tee run.log`), not the shipped JSON. For a run in progress,
use Grafana's 2 · What each stage is doing dashboard (it sums `llm.cost_usd`)
or Phoenix. `spend-by-shape` splits by the answering model and the Pydantic
class the call returned: `_Facts` and `_Digest` read a passage, `_Answered`
writes a question, `_Recovered` gets its answer back out, `_NamesItsSource`
and `_SelfContained` judge the wording. Read it after moving one judgement to
another model.

## Retention

```bash
make logs-retention                # 30 days in Elasticsearch
make logs-retention LOGS_RETENTION_DAYS=90
make logs-prune                    # 30 days of files on the volume
make logs-prune LOGS_KEEP_DAYS=7
make logs-wipe CONFIRM=<database>  # this database's lines; ALL_DATABASES=1 every stream and file
```

`logs-retention` ages what Elasticsearch holds and deletes no file.
`logs-prune` ages the files in both directories. Each process writes its own
file, so a recreated container and a host command each leave one behind until
a prune or `make logs-wipe ALL_DATABASES=1` (every `qa-logs` stream and file).
Every line carries a `db` field, and `make logs-wipe`, which `make wipe` runs,
deletes only this database's lines.

Run `logs-retention` once, against a running stack, after the shipper has
written something. Until then nothing is deleted.

The retention belongs to the data stream, not to an ILM policy. The index is
`qa-logs`, not `qa-logs-<date>`, because a date in the name creates a second
data stream every midnight. Naming an ILM policy in `filebeat.yml` does not
work: Filebeat strips `index.lifecycle` from the template when
`setup.ilm.enabled` is false. `setup.template.overwrite: true` makes an edit
to `filebeat.yml` take effect at all. Without it, a changed pattern silently
stops matching the index, which drops to dynamic mapping, where `stage`
arrives as `text`.

## What is shipped, and what is not

Only this project's processes, wherever they ran. Every other container
(Postgres, SeaweedFS, Redis, Elasticsearch, Phoenix, Argilla, Grafana,
Adminer, Filebeat) keeps the `json-file` driver and is read with `make logs`.
`make logs-shipper` shows why nothing is arriving. Argilla and the logs share
one Elasticsearch node and its heap: raise `ES_JAVA_OPTS` in
`configs/env/elasticsearch.env` if a long run makes either slow.

## Configuration

| Setting | Where | What it does |
|---|---|---|
| `LOG_LEVEL` | `configs/env/deployment.env` | Every service, the frontend included |
| `LOG_FORMAT` | `configs/env/deployment.env` | How stdout is written: `text` (a person), or `json` (a collector), one object a record with the file's fields |
| `LOG_DIR` | `configs/env/deployment.env` | Where the JSON file goes. Compose sets `/var/log/qa` over it per container. Unset means stdout only. A directory that cannot be written is reported as a record on stdout |
| `TRACE_STORE` | `configs/env/deployment.env` | `phoenix`, or `none` where traces are kept elsewhere and the spans reach them over OTLP alone: annotations, prompt publishing, project and dataset clean-up and retention are then skipped |
| `OTEL_CONTAINER_ENDPOINT` | `configs/env/deployment.env` | Trace collector, as the containers reach it |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | the environment | How spans are sent: unset reads `grpc`; `http/protobuf` for a collector behind an HTTPS ingress, with its address and headers from the standard OpenTelemetry variables |
| `GRAFANA_DB_HOST`, `GRAFANA_DB_SSLMODE`, `GRAFANA_ELASTICSEARCH_URL` | `configs/env/deployment.env` | Where Grafana's datasources point; the compose stack's own as shipped |
| `LOGS_RETENTION_DAYS` | `make` | How long the log index is kept (`make logs-retention`) |
| `LOGS_KEEP_DAYS` | `make` | How long a log file is kept (`make logs-prune`) |

Values are in
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env)
and the `Makefile`.

## Limits

- Nothing is deleted until `make logs-retention` has run once. It never
  deletes a file: `make logs-prune` does.
- The API, the frontend and the orchestrator produce no span. What they did is
  in the logs.
- `make spend` takes no live reading: `LOG=` names a captured text log.
- A new bound field needs adding to `append_fields`, or it arrives as `text`.

## Next

- [Troubleshooting](Troubleshooting)
- [Operations](Operations)
- [Services And Ports](Services-And-Ports)

---

*Authoritative source:
[`telemetry/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/telemetry/README.md)*
