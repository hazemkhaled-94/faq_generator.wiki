# Architecture

Four graphs: what a document becomes, what a worker does with a row, what a
module may import, and what runs in a container.

## 1. What a document becomes

Six packages process a document in order, each reading the previous one's
tables. Ingestion has no queue. A seventh, `assessment`, runs last and feeds
no stage.

```mermaid
flowchart TD
    upload([Upload]) --> ing[ingestion]
    ing --> par[parsing]
    par --> chu[chunking]
    chu --> ext[extraction]
    ext --> top[topic_modelling]
    top --> qgn[question_generation]
    qgn --> out([questions])
    qgn -->|a sample| ass[assessment]

        ext -.-> llm{{served model}}
    qgn -.-> llm
    qgn -.verifies with.-> vfy{{verifier model}}
    ass -.judges with.-> jdg{{judge model}}
```

| Stage | Claims | Writes |
|---|---|---|
| `parsing` | `documents.parse_status` | parsed document, `parsed` bucket |
| `chunking` | `documents.chunk_status` | `passages` |
| `extraction` | `passages.extract_status` | `facts`, `fact_passages` |
| `topic_modelling` | `topics.status` | `topics`, `passage_topics` |
| `question_generation` | `topics.question_status` | `questions`, `question_facts` |
| `assessment` | `assessments.assess_status` | `assessments`, `assessment_metrics` |

A stage claims on its own status column only. Chunking reads `parse_status` in
`start` and `rerun` alone.

`start` on assessment enrols the newest `ASSESSMENT_SAMPLE` rows of each kind
in `ASSESSMENT_KINDS` and queues them. Unanswerable questions are never
enrolled. `ASSESSMENT_ENABLED` switches the stage off.

## 2. What a worker does with one row

All six stages share one queue, written once in
[The Queue Model](The-Queue-Model).

```mermaid
stateDiagram-v2
    [*] --> new: the previous stage finished
    new --> pending: start
    pending --> new: stop
    pending --> in_progress: claimed
    in_progress --> done: finished
    in_progress --> failed: raised or lease expired
    failed --> pending: retry
    in_progress --> pending: reclaim
    done --> pending: rerun
```

Only `pending` rows are claimed. The Start button, a route, a `make ...-start`
or the [orchestrator](Orchestration) queues a row.

A claim is `SELECT ... FOR UPDATE SKIP LOCKED`, one row at a time. Extraction
runs at most two drains ([Scaling](Scaling)):

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
podman compose up -d --scale extract-worker=2
```

The worker holding a claim refreshes it every `HEARTBEAT_SECONDS`. The next
run of the stage fails a row whose worker died, and `retry` returns it.
`reclaim` returns it at once.

## 3. What a module may import

[`.importlinter`](https://github.com/hazemkhaled-94/qa_generator/blob/main/.importlinter)
enforces the layers: run `make lint-imports`.

```mermaid
flowchart TD
    api --> stages
    subgraph services [the seven services, none importing another]
        direction LR
        assessment
        extraction
        ingestion
        preprocessing
        question_generation
        topic_modelling
        archive
    end
    api --> services
    services --> stages
    stages --> shared
    subgraph shared [llm / nlp / blob_store]
        direction LR
        llm
        nlp
        blob_store
    end
    shared --> settings
    settings --> database
    database --> telemetry
```

| Contract | Says |
|---|---|
| `layers` | A stage sits above what it shares and below nothing but the api |
| `stages-are-independent` | No backend service imports another |
| `sdk-adapters` | Each vendor SDK is imported by its one adapter module |

Two edges are allowed on purpose. `settings.changes` imports `llm.config` and
every stage's `config` submodule, to call that service's own `Settings.load`.
`question_generation.export` imports `assessment.repository` inside one
function body.

A service package re-exports nothing, so a caller loads only the submodule it
names. The contracts cannot check this;
[`tests/static/test_api_stays_light.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/tests/static/test_api_stays_light.py)
does.

## 4. What runs in a container

```mermaid
flowchart LR
    browser([browser]) --> streamlit --> api
    orchestration --> api
    api --> pg[(postgres)]
    api --> s3[(seaweedfs)]
    workers[six workers, one image with the api] --> pg
    workers --> s3
    workers -.-> model{{served model}}
    workers --> logs[/logs volume/]
    api --> logs
    logs --> filebeat --> elasticsearch --> grafana
    workers -.spans.-> phoenix
    elasticsearch --> argilla
```

The frontend talks only to the api.

### The same stage, run on the host

`make extract`, `make topics` and `make questions` run the same code in a host
process against the same database. Each refuses to start while that stage's
container worker runs.

Containers call `LLM_CONTAINER_MODEL`, the host `LLM_MODEL`.

The container workers build the dataset. A host drain writes the same tables,
and only `RUN_ID`, when set, tells its rows apart. Do not build the dataset
with one. To compare two models, run both over the same rows under two
`RUN_ID`s.

## 5. Where the signals go

| Signal | Path | Read with |
|---|---|---|
| Logs | JSON in the `logs` volume or `./logs`, Filebeat, Elasticsearch | Grafana, `make logs` |
| Traces | OTLP to Phoenix, a project per `<position>-<stage>` and per `RUN_ID` | Phoenix |
| Cost and tokens | the span and the log line | Phoenix, `make spend LOG=` |

| Gate verdicts | the Postgres row (`questions.gates_ran`), a span attribute, one annotation per gate | the Questions page, `GET /lineage/question/<id>`, Phoenix |
| Lineage | `fact_passages`, `question_facts`, `passage_topics` | `GET /lineage/<kind>/<id>`, the **How this was produced** fold |

| Human review | a copy in Argilla | Argilla, `make review-*` |

A log record is a line on stdout and a JSON object in a file under `LOG_DIR`.
`LOG_FORMAT=json` writes stdout as the same JSON objects, for a platform that
collects container output; `LOG_DIR` may then be left empty, and no file is
written.

Every artefact table holds `trace_id` and `span_id`. See
[Observability](Observability).

[`telemetry/pipeline.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/telemetry/pipeline.py)
lists the seven stages. The number before a name is the stage's place in that
list, so `4-extraction` in Phoenix, `4-facts` in Argilla and
`stage_4_extraction` in Dagster are one stage.

Only `make logs-retention` and `make logs-prune` delete logs.

## 6. Where to change things

| To change | Go to |
|---|---|
| Any behaviour setting | [`backend/settings/catalog.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/settings/catalog.py) |
| Which model, or which provider | `LLM_MODEL` in `.env` (host), `LLM_CONTAINER_MODEL` (containers), `QUESTIONS_VERIFIER_MODEL`, `ASSESSMENT_JUDGE_MODEL`. A role's own model (`EXTRACTION_MODEL`, `EXTRACTION_DIGEST_MODEL`, `TOPIC_MODEL`, `QUESTIONS_MODEL`, `QUESTIONS_PHRASING_MODEL`) is set in `.env` for the host, as `.env.example`'s split does. `configs/env/backend.env` documents each and sets none, so a role left unset follows `LLM_MODEL` on the host and `LLM_CONTAINER_MODEL` in a container (the digest reader follows the passage reader, and the phrasing judge the verifier). Credentials: `configs/env/provider.env` |
| Secrets | `.env` |
| Ports, addresses, role names | `configs/env/deployment.env` |
| Default pipeline behaviour | `configs/env/backend.env` |

See [Configuration Reference](Configuration-Reference).

### Swapping a component

Every infrastructure component the backend depends on is reached through one
port, in the module that owns the concern. One setting picks the adapter, and
its default is today's, so nothing changes until a deployment sets another. A
different provider is one adapter module and that setting, with no change to a
caller. The import contract `sdk-adapters` keeps each vendor SDK inside its one
adapter module, and `tests/contract/` runs one suite per port against today's
adapter and an in-memory fake, so a new adapter passes the same suite. No Azure
adapter is built yet: each row names the one it leaves room for.

| Component | Port | Setting (default) | An Azure adapter would be |
|---|---|---|---|
| Object store | `ObjectStore` in `backend/blob_store/store.py` | `OBJECT_STORE` (`s3`), buckets from `S3_BUCKETS` | Blob Storage, one container per bucket |
| Database connection | `Credential` in `backend/database/qa_generator/engine.py`; TLS in the `DATABASE_URL` query | `DATABASE_AUTH` (`url`) | an Entra ID token as the password, asked on each connection |
| Stage order | `Orchestrator` in `backend/api/orchestrator.py`; the queue stays in Postgres | `ORCHESTRATOR` (`dagster`, or `none`) | Container Apps jobs, scaled on queue depth |
| API authentication | `Authenticator` in `backend/api/main.py` | `API_AUTH` (`token`) | Entra ID, through the platform's authentication or JWT validation |
| Models | `Model` in `backend/llm/client.py` | `LLM_CLIENT` (`litellm`); `LLM_BASE_URLS` for an address per role | Azure OpenAI or Foundry deployments, already reachable through an `azure/` model id |
| Logs | the standard `logging.Handler` | `LOG_FORMAT` (`text`, or `json`) and `LOG_DIR` | JSON on stdout, collected by Azure Monitor |
| Traces | OTLP | `OTEL_EXPORTER_OTLP_ENDPOINT` and `OTEL_EXPORTER_OTLP_PROTOCOL` (`grpc`) | Azure Monitor Application Insights over OTLP |
| Annotations, prompts, projects, datasets | `TraceStore` in `telemetry/evaluations.py` | `TRACE_STORE` (`phoenix`, or `none`) | `none`: the verdicts and prompts stay in Postgres |
| Review tool | `ReviewTool` in `review/service.py` | `REVIEW_TOOL` (`argilla`) | none native: Argilla itself on Container Apps with Azure Cache for Redis |
| System health | `SERVICE_PROBES`, data read by `api/services.py` | `SERVICE_PROBES` (the compose stack's list) | Container Apps health state, and each managed service's own endpoint |
| Dashboards | Grafana's provisioned datasources | `GRAFANA_DB_HOST`, `GRAFANA_DB_SSLMODE`, `GRAFANA_ELASTICSEARCH_URL` | Azure Managed Grafana, with the log dashboards rewritten in KQL |
| Container images | none: each image runs from its own files and the environment; `compose.dev.yaml` adds the source mounts on the development profile only | none | Azure Container Registry and Container Apps |

What stays as it is: the stage queue is Postgres, because Postgres stays the
database; a spend cap is per host, because `SPEND_LEDGER` is a host file; and
the pages and the API's reads stay on loopback until an adapter that guards
reads exists. [Swapping a
component](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/architecture.md#swapping-a-component)
has the full table, with today's adapter for each row.

See also [Database Schema](Database-Schema) and
[Services And Ports](Services-And-Ports).
