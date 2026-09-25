# Services And Ports

Everything `make up` starts, what it is for, and where to reach it.

## What you sign in to

| Service | Port | URL | Credentials |
|---|---|---|---|
| **Frontend** | 8501 | <http://localhost:8501> | none |
| **API** | 8000 | <http://localhost:8000/docs> | none |
| Dagster | 3000 | <http://localhost:3000> | none |
| Grafana | 3001 | <http://localhost:3001> | `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` |
| Phoenix | 6006 | <http://localhost:6006> | `admin@localhost` / `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` |
| Argilla | 6900 | <http://localhost:6900> | `ARGILLA_USERNAME` / `ARGILLA_PASSWORD` |
| Adminer | 9001 | <http://localhost:9001> | the app database credentials |
| SeaweedFS UI | 8888 | <http://localhost:8888> | none |

## Everything running

### The application

| Service | Image | Does |
|---|---|---|
| `api` | backend | Serves the HTTP surface. **Loads no model, no converter, no inference library** |
| `streamlit` | frontend | The UI. Holds one address |
| `parse-worker` | backend | Converts PDFs. Docling and its layout models |
| `chunk-worker` | backend | Cuts passages. docling-core, the embedding **tokenizer**, spaCy |
| `extract-worker` | backend | Reads facts. litellm, spaCy |
| `topic-worker` | backend | Fits topics. gensim, pyLDAvis |
| `question-worker` | backend | Writes questions. litellm, spaCy, the embedding **weights** (2.2 GB, 6 GB limit) |
| `assess-worker` | backend | Judges what the others produced. litellm and **no encoder at all** — no spaCy, no embedder, no NLI model — so it is the cheapest to scale |

One image serves the API and all six workers — which is why the embedding
weights are a volume rather than a layer.

### Storage

| Service | Port | Does |
|---|---|---|
| `postgres` | 5432 | Five databases: `qa_generator`, `seaweedfs`, `phoenix`, `dagster`, `argilla` |
| `seaweedfs-master` | 9333 | Assigns volumes |
| `seaweedfs-volume` | 8080 | Stores bytes |
| `seaweedfs-volume2` | 8081 | Stores bytes |
| `seaweedfs-filer` | 8888 | The directory tree; keys metadata in PostgreSQL |
| `seaweedfs-s3` | 8333 | The S3 gateway, fronted by Caddy |
| `seaweedfs-ui` | | A browser for it |
| `redis` | | Argilla's queue |

### Observability

| Service | Port | Does |
|---|---|---|
| `phoenix` | 6006, 4317 | Traces, and the golden-set experiments |
| `elasticsearch` | | **One node serves both Argilla and the logs** |
| `filebeat` | | Reads the logs volume, writes the `qa-logs` data stream |
| `grafana` | 3001 | Four provisioned dashboards over three datasources |
| `adminer` | 9001 | Database browser |

### Orchestration

| Service | Port | Does |
|---|---|---|
| `dagster-webserver` | 3000 | The asset graph and run history |
| `dagster-daemon` | | Ticks the schedule and the sensor |

Both run the **orchestration image** — 372 MB against the backend's 3.02 GB —
and are given **no `DATABASE_URL` and no object store credentials**. A smoke
test pins that.

### Review

| Service | Port | Does |
|---|---|---|
| `argilla` | 6900 | Where a person overrules a model |

The review **client** is not a container. It runs on the host as a `make`
target, which is why `ARGILLA_API_URL` is the host's address.

## Two volumes

| Volume | Holds |
|---|---|
| `logs` | Written by the API, the six workers and the frontend; read by Filebeat. **A volume rather than the engine's own log store**, because that store is in a different place under Docker and Podman and, on macOS, inside a virtual machine |
| `models` | The Hugging Face cache holding `EMBEDDING_MODEL`. **A volume rather than a layer**, because one image serves six processes and 2.2 GB would ship into the four that never load it — and into every CI build |

Plus the PostgreSQL, SeaweedFS and Elasticsearch data volumes.

`make down` keeps all of them. `make down-volumes` **deletes all of them.**

## Ports, all together

| Port | Service |
|---|---|
| 3000 | Dagster webserver |
| 3001 | Grafana |
| 4317 | Phoenix OTLP gRPC |
| 5432 | PostgreSQL |
| 6006 | Phoenix UI |
| 6900 | Argilla |
| 8000 | API |
| 8080 | SeaweedFS volume |
| 8081 | SeaweedFS volume 2 |
| 8333 | SeaweedFS S3 gateway |
| 8501 | Streamlit |
| 8888 | SeaweedFS filer |
| 9001 | Adminer |
| 9333 | SeaweedFS master |

Every one is a variable in `.env` — change it there, not in `compose.yaml`.

## Two deliberate reuses

**Elasticsearch serves both Argilla and the logs.** A shared heap, not a
second node. `ES_JAVA_OPTS` in `configs/env/elasticsearch.env` is where to
raise it if a long run makes either slow.

**PostgreSQL serves five databases.** Created by `configs/postgres/init.sh` on
the first boot of an empty volume.

## Logging drivers

Only this project's processes are shipped to Elasticsearch. Postgres,
SeaweedFS, Redis and Elasticsearch itself keep the `json-file` driver and are
read with `make logs`.

Collecting those too would mean reading the engine's own log store, which on
macOS is inside a virtual machine a bind mount cannot see.

## No profiles

Every service in `compose.yaml` starts with `make up`. A smoke test asserts
that **no service sits behind a profile**, because a service that only starts
with an extra flag is one somebody will forget.

## Scaling

```bash
podman compose up -d --scale extract-worker=4
```

See [Scaling](Scaling).

## Certificates

`certs/` is **not in git** and is generated by `make certs`, run for you by
`make dev`. Elasticsearch needs them; nothing else does.

## Next

- [Operations](Operations)
- [Observability](Observability)
- [Object Storage](Object-Storage)

---

*Authoritative source:
[`compose.yaml`](https://github.com/hazemkhaled-94/qa_generator/blob/main/compose.yaml)
and
[`configs/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/README.md)*
