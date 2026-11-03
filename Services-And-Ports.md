# Services and ports

The containers `make up` starts, what each does and where it answers.

## Web addresses

Each web service answers at `http://localhost:<port>` (the API documentation
is at `/docs`). The frontend, the API and Dagster need no credentials. The
others:

- Grafana: `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD`.
- Phoenix: `admin@localhost` and `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD`.
- Argilla: `ARGILLA_USERNAME` and `ARGILLA_PASSWORD`.
- Adminer: the application database credentials.

## Services

| Service | Port | Does |
|---|---|---|
| `api` | 8000 | Serves the HTTP surface. Loads no model or converter |
| `streamlit` | 8501 | The UI |
| `parse-worker` | none | Converts PDFs with Docling, on an internal network |
| `chunk-worker` | none | Cuts passages |
| `extract-worker` | none | Reads facts. Loads the embedding weights |
| `topic-worker` | none | Fits topics |
| `question-worker` | none | Writes questions. Loads the embedding and `NLI_MODEL` weights (about 2.2 GB each, 6 GB limit) |
| `assess-worker` | none | Judges what the others produced. Loads no encoder, so it is the cheapest to scale |
| `postgres` | 5432 | Five databases: `qa_generator`, `seaweedfs`, `phoenix`, `dagster`, `argilla` |
| `seaweedfs-master`, `seaweedfs-volume`, `seaweedfs-volume2`, `seaweedfs-filer` | none | Volume assignment, bytes, and the directory tree |
| `seaweedfs-s3` | 8333 | The S3 gateway, the host's only way to the objects |
| `redis` | none | Argilla's queue |
| `phoenix` | 6006, 4317 | Traces and golden-set experiments |
| `elasticsearch` | none | One node for both Argilla and the logs |
| `filebeat` | none | Writes the `logs` volume and `./logs` into the `qa-logs` data stream |
| `grafana` | 3001 | Four dashboards over three datasources |
| `adminer` | 9001 | Database browser |
| `dagster-webserver` | 3000 | The asset graph and run history |
| `dagster-daemon` | none | Ticks the schedule and the sensor |
| `argilla` | 6900 | Where a person overrules a model |

One backend image serves the API and all six workers. The Dagster containers
run a smaller orchestration image and get no `DATABASE_URL` and no object
store credentials.

Every image runs from its own files and the environment: `compose.yaml` mounts
no checkout path. `make up` adds `compose.dev.yaml`, which mounts the source
over the images, on the development profile only, so on the production profile
code reaches the containers only through `make upgrade`. A bare `podman
compose` command on a development stack needs
`COMPOSE_FILE=compose.yaml:compose.dev.yaml` beside `COMPOSE_ENV_FILES`, or it
recreates the containers without their source mounts. Leave `COMPOSE_FILE` out
with `HOST_RUNNER=1`.

Every service has a health check; a worker's tests that its first process is
Python. The System health page probes the services `SERVICE_PROBES` lists, as
`name=host:port` (`name=` for a process with no port), and `deployment.env`
ships the compose stack's list.

## Profiles

With no profile named, compose starts eleven services (database, object store,
API, parse and chunk workers, page, Phoenix).

| Profile | Services |
|---|---|
| `local-models` | The extract, topic, question and assess workers |
| `orchestrated` | Dagster's webserver and daemon |
| `review` | Argilla, Redis and Elasticsearch |
| `logs` | Filebeat and Grafana (they need `review`) |
| `tools` | Adminer |

`make up` enables every profile unless `HOST_RUNNER` is set
([Operations](Operations#profiles)).

## Volumes

- `logs` holds the files that Filebeat reads.
- `models` holds the Hugging Face cache with `EMBEDDING_MODEL` (2.2 GB).
- Each stateful service (PostgreSQL, SeaweedFS, Phoenix, Dagster, Argilla,
  Elasticsearch, Redis, Grafana, Filebeat) has a data volume.

`make down` keeps all volumes. `make down-volumes CONFIRM=all-volumes` deletes
all of them.

## Ports

| Setting | Port | Service |
|---|---|---|
| `DAGSTER_WEBSERVER_PORT` | 3000 | Dagster webserver |
| `GRAFANA_PORT` | 3001 | Grafana |
| `PHOENIX_GRPC_PORT` | 4317 | Phoenix OTLP gRPC |
| `POSTGRES_PORT` | 5432 | PostgreSQL |
| `PHOENIX_PORT` | 6006 | Phoenix UI |
| `ARGILLA_PORT` | 6900 | Argilla |
| `BACKEND_PORT` | 8000 | API |
| `S3_PORT` | 8333 | SeaweedFS S3 gateway |
| `STREAMLIT_PORT` | 8501 | Streamlit |
| `ADMINER_PORT` | 9001 | Adminer |

Each port is a variable in
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env).
Change it there, not in `compose.yaml`. Every port binds to `127.0.0.1`. No
other service publishes a port.

## Who can reach what

- `parse-worker` reads untrusted uploads, so it sits on `parsing`, an internal
  network holding PostgreSQL, the S3 gateway and Phoenix only. It reads
  Docling's weights from the `models` volume with the Hugging Face hub
  offline.
- The API answers only the host names in `API_ALLOWED_HOSTS`. A browser write
  from another site gets 403, and the API sends no CORS header.
- The API and the frontend hold no Phoenix secret. The API, the workers, the
  frontend and Dagster drop every capability and run with `no-new-privileges`.
- Each container gets only the certificate files it reads, so `ca.key` reaches
  none. `make certs` generates `certs/` (not in git), and `make dev` runs it.
- Grafana encrypts stored secrets with `GRAFANA_SECRET_KEY` from `.env`
  ([rotation steps](Operations#rotating-grafana_secret_key)).

`ES_JAVA_OPTS` in `configs/env/elasticsearch.env` sizes Elasticsearch's heap.
Only this project's processes are shipped to Elasticsearch. Read the other
containers' logs with `make logs`.

## Next

- [Operations](Operations)
- [Observability](Observability)
- [Object Storage](Object-Storage)

---

*Authoritative source:
[`compose.yaml`](https://github.com/hazemkhaled-94/qa_generator/blob/main/compose.yaml),
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env)
and
[`configs/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/README.md)*
