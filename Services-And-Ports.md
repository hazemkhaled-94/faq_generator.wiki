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

## Everything running

### The application

| Service | Image | Does |
|---|---|---|
| `api` | backend | Serves the HTTP surface. **Loads no model, no converter, no inference library** |
| `streamlit` | frontend | The UI. Holds one address |
| `parse-worker` | backend | Converts PDFs. Docling and its layout models, on an internal network of its own |
| `chunk-worker` | backend | Cuts passages. docling-core, the embedding **tokenizer**, spaCy |
| `extract-worker` | backend | Reads facts. litellm, spaCy, the embedding **weights** for its duplicate gate |
| `topic-worker` | backend | Fits topics. gensim, pyLDAvis |
| `question-worker` | backend | Writes questions. litellm, spaCy, the embedding **weights** and `NLI_MODEL`'s (about 2.2 GB each, 6 GB limit) |
| `assess-worker` | backend | Judges what the others produced. litellm and **no encoder at all** — no spaCy, no embedder, no NLI model — so it is the cheapest to scale |

One image serves the API and all six workers — which is why the embedding
weights are a volume rather than a layer.

### Storage

| Service | Port | Does |
|---|---|---|
| `postgres` | 5432 | Five databases: `qa_generator`, `seaweedfs`, `phoenix`, `dagster`, `argilla` |
| `seaweedfs-master` | | Assigns volumes |
| `seaweedfs-volume` | | Stores bytes |
| `seaweedfs-volume2` | | Stores bytes |
| `seaweedfs-filer` | | The directory tree; keys metadata in PostgreSQL |
| `seaweedfs-s3` | 8333 | The S3 gateway, and the host's one way to the blobs |
| `seaweedfs-ui` | | Caddy, proxying the master and filer UIs inside the network |
| `redis` | | Argilla's queue |

A blank port publishes nothing. The SeaweedFS master, filer and volume
servers publish no port: the host reaches the blobs through the S3 gateway.

### Observability

| Service | Port | Does |
|---|---|---|
| `phoenix` | 6006, 4317 | Traces, and the golden-set experiments |
| `elasticsearch` | | **One node serves both Argilla and the logs** |
| `filebeat` | | Reads the logs volume and `./logs`, writes the `qa-logs` data stream. Listens on no port |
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
| `models` | The Hugging Face cache holding `EMBEDDING_MODEL`. **A volume rather than a layer**, because one image serves seven processes and 2.2 GB would ship into the five that never load it — and into every CI build |

Plus a data volume each for PostgreSQL, the SeaweedFS master and both volume
servers, Phoenix, Dagster, Argilla, Elasticsearch, Redis, Grafana and Filebeat.

`make down` keeps all of them. `make down-volumes` **deletes all of them.**

## Ports, all together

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

Every one is a variable in
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env)
— change it there, not in `compose.yaml`. Every one binds to `127.0.0.1`, so
it answers on this machine only. Nothing else publishes a port: not the
SeaweedFS master, filer or volume servers, not the UI proxy, and not the log
shipper.

## Who can reach what

- **`parse-worker` sits on `parsing`, an internal network** holding
  PostgreSQL, the S3 gateway and Phoenix and nothing else. It reads untrusted
  uploads, so it has no way out, and it reads Docling's weights from the
  `models` volume with the Hugging Face hub offline.
- **The API answers only the host names in `API_ALLOWED_HOSTS`.** A write a
  browser sends from another site gets 403, and the API sends no CORS
  header, so a page on another site cannot read an answer either.
- **The API and the frontend hold no Phoenix secret** and export no spans.
  The workers hold it to export theirs, and the Dagster containers receive
  the same header.
- **The API, the six workers, the frontend and Dagster drop every
  capability** and run with `no-new-privileges`.
- **Each container is given only the certificate files it reads**, so
  `ca.key` reaches none. See [Certificates](#certificates).
- **Grafana encrypts the secrets it stores with `GRAFANA_SECRET_KEY`**, from
  `.env`; compose refuses to start Grafana without it. Changing it is a
  rotation, and
  [`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#rotating-grafana_secret_key)
  has the steps.

## Two deliberate reuses

**Elasticsearch serves both Argilla and the logs.** A shared heap, not a
second node. `ES_JAVA_OPTS` in `configs/env/elasticsearch.env` is where to
raise it if a long run makes either slow.

**PostgreSQL serves five databases.** The image creates the application's;
`configs/postgres/init.sh` creates the other four on the first boot of an
empty volume.

## Logging drivers

Only this project's processes are shipped to Elasticsearch. Every other
container — Postgres, SeaweedFS, Redis, Elasticsearch itself, Phoenix,
Argilla, Grafana, Adminer and Filebeat — keeps the `json-file` driver and is
read with `make logs`.

Collecting those too would mean reading the engine's own log store, which on
macOS is inside a virtual machine a bind mount cannot see.

## No profiles

Every service in `compose.yaml` starts with `make up`. A smoke test asserts
that **no service sits behind a profile**, because a service that only starts
with an extra flag is one somebody will forget.

## Scaling

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
podman compose up -d --scale extract-worker=4
```

A bare `podman compose` reads only `.env` and fails on the first missing
port, which is why the export comes first. See [Scaling](Scaling).

## Certificates

`certs/` is **not in git** and is generated by `make certs`, run for you by
`make dev`. Elasticsearch reads its certificate, its key and `ca.crt`;
Argilla, Filebeat and Grafana read `ca.crt` alone. Each container is given
only the files it reads, so `ca.key` reaches none.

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
