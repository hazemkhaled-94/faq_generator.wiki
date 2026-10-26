# Getting Started

This page takes a clone to a corpus of questions, in the same steps as the
repository
[README](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md).

## Requirements

| Tool | Version | Notes |
|---|---|---|
| Python | 3.12 or 3.13 | 3.14 is not supported: gensim does not build there |
| [Poetry](https://python-poetry.org/docs/#installation) | 2.0 or later | |
| [Podman](https://podman.io/docs/installation) or Docker | with Compose | Runs 23 containers |
| [Ollama](https://ollama.com/download) | any recent | Development profile only |
| Disk | 15 GB | Images, model weights and volumes |
| RAM | 16 GB | 6 GB for `question-worker`. The Podman machine needs its own size: see [Memory](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#memory) |

A second checkout needs its own `COMPOSE_PROJECT_NAME` and ports. See [A
second stack beside the
first](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#a-second-stack-beside-the-first).

## Installation

Clone outside any cloud-synced folder.

```bash
git clone https://github.com/hazemkhaled-94/qa_generator.git
cd qa_generator
make setup      # copies .env.example to .env and fills every placeholder secret
make install    # Python dependencies, spaCy pipelines and Docling's weights
```

`make setup` also creates `configs/env/provider.env` for provider credentials.
It is safe to run again: it replaces only `change_me_*` placeholders. `make
install` needs the container engine running.

`PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` in `.env` applies only when
Phoenix first creates its admin user: changing it later means dropping the
`phoenix` database.

### Production profile

`.env` ships the production profile: `HOST_RUNNER=1`,
`LLM_MODEL=azure/gpt-5.4` and seven role models on Azure ([the production
split](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/configuration.md#the-production-split)).
The model stages run on the host. Put the provider credentials in
`configs/env/provider.env`.

The prefix of `LLM_MODEL`, a LiteLLM model id, selects the provider
([The LLM Layer](The-LLM-Layer)):

```ini
LLM_MODEL=azure/<deployment>           # an API key, or Entra ID
LLM_MODEL=openai/gpt-4o                # OPENAI_API_KEY in provider.env
LLM_MODEL=anthropic/claude-sonnet-4-5  # ANTHROPIC_API_KEY
LLM_MODEL=ollama_chat/gemma4:31b       # local, no credentials
```

### Development profile

The development profile runs every stage in its container worker against a
local Ollama model. In `.env`, switch `LLM_MODEL` and `LLM_BASE_URL` to the
commented Ollama lines, empty the role models that name Azure, and remove
`HOST_RUNNER=1`. Then pull the model:

```bash
ollama pull gemma4:31b
```

Pick a tag whose quantisation the runner can load: an `-mlx` build with nvfp4
weights does not load under Ollama's MLX runner.

On both profiles `LLM_CONTAINER_MODEL` must name an Ollama model, and compose
refuses to start without it. A container never reads `LLM_MODEL`.

Name a second model as the verifier. Without one the entailment pass is off
([What Is A Question](What-Is-A-Question#the-round-trip)):

```ini
QUESTIONS_VERIFIER_MODEL=<provider>/<model>
QUESTIONS_VERIFIER_CONTAINER_MODEL=ollama_chat/<model>
```

### Check the configuration

```bash
make doctor
```

`doctor` checks the tools and the configuration, sends one request to every
model a stage calls, and reports every failure.

## Production run

```bash
make docling-weights HOST=1             # Docling's weights into the host cache
make up                                 # database, object store, API, parse and chunk workers, frontend, Phoenix
make schema                             # creates the tables
make doctor                             # checks the config and sends one request to every model
make ingest DIR=<folder of PDFs>        # loads the corpus
make corpus-hosted SPEND_CAP=50         # runs every stage on the host, detached, up to USD 50
make questions-export OUT=release.xlsx FILTER="--released"
```

`make corpus-hosted` returns at once and logs to `logs/corpus-hosted.log`.
`make corpus-hosted-stop` stops the run, and the next `make corpus-hosted`
resumes it. On this profile `make all`, `make pipeline` and `make auto` refuse
to run. See [the
runbook](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#the-runbook).

## Development run

```bash
make dev        # certificates, every service, the schema
make doctor
```

| Service | URL | Sign in with |
|---|---|---|
| Frontend | <http://localhost:8501> | none |
| API docs | <http://localhost:8000/docs> | none |
| Phoenix | <http://localhost:6006> | `admin@localhost` / `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` |
| Grafana | <http://localhost:3001> | `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` |
| Argilla | <http://localhost:6900> | `ARGILLA_USERNAME` / `ARGILLA_PASSWORD` |
| Adminer | <http://localhost:9001> | the app database credentials |
| Dagster | <http://localhost:3000> | none |

`make services` lists the running containers and their URLs. Every port binds
to 127.0.0.1, and the API answers only the host names in `API_ALLOWED_HOSTS`.
See [Services And Ports](Services-And-Ports).

For Docker, run `make CONTAINER=docker COMPOSE="docker compose" dev`.

### Upload and run

In the UI, upload a PDF on the Upload page, press **Run the pipeline** on
Documents, then **Fit all** on Topics, then **Run the pipeline** again. See
[Frontend Guide](Frontend-Guide).

From a terminal, every write to the API needs `API_TOKEN` from `.env`:

```bash
curl -H "X-API-Token: $API_TOKEN" -F file=@guide.pdf http://localhost:8000/documents
```

The response gives the outcome (`stored` on the first upload) and the file's
`sha256`. Then:

```bash
make all                                 # every stage except the topic fit
# when the run ends: Fit all on the Topics page, or POST /topics/discover
make pipeline                            # the stages again, now with questions for those topics
make questions-balance                   # draws the release
make questions-export OUT=exam.xlsx FILTER="--released"
```

`make all` starts Dagster's corpus job, which never fits topics, because a fit
replaces the topics of every language. `POST /pipeline/run` and `make auto`
(every upload) start the same job. Follow a run with `make pipeline-status`.

### Running stages on the host

`make corpus` runs every stage but the topic fit on the host, in order, for
developing a stage. A drain refuses while that stage's container worker runs.
Host drains write to the same tables as the workers. See [Running stages on
the
host](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md#running-stages-on-the-host)
and [Make Reference](Make-Reference).

## What to expect

- The first `question-worker` start downloads 2.2 GB of embedding weights, and
  topics stay `pending` meanwhile.
- A full run takes hours locally.
- Scanned PDFs are refused: OCR is off.

## Next

- [Architecture](Architecture)
- [Configuration Reference](Configuration-Reference)
- [Troubleshooting](Troubleshooting)
