# Getting Started

From a clone to a corpus of questions.

## Prerequisites

| | |
|---|---|
| Python | 3.12 or 3.13 |
| [Poetry](https://python-poetry.org/docs/#installation) | 2.0 or later |
| [Podman](https://podman.io/docs/installation) or Docker | with Compose |
| [Ollama](https://ollama.com/download) | **Required** for the container workers: the containers' model is an Ollama one. A host command may call any provider LiteLLM supports, and a deployment whose only model is hosted runs the model stages on the host: [A hosted model only](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md#a-hosted-model-only) |

Python is capped below 3.14 because gensim builds against CPython internals
removed there and has no wheel for it. Every image built here is
`python:3.13-slim`.

The Makefile invokes `podman compose`. For Docker:

```bash
make COMPOSE="docker compose" up
```

Or set `COMPOSE=docker compose` in your environment, or edit the variable at
the top of the Makefile.

### Hardware

The model is the bottleneck. What one real run cost, stage by stage, is in
[Measurements](Measurements).

`question-worker` is given 6 GB because it loads two encoders,
`EMBEDDING_MODEL` and `NLI_MODEL`, each about 2.2 GB of weights. Budget
about 15 GB of disk for the images, the model weights and the volumes, and
16 GB of RAM. On macOS and Windows the containers run in Podman's machine,
which has a memory size of its own; the operations guide says how to size it
and which smaller stack runs one stage worker at a time
([Memory](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#memory)).
A second checkout runs a stack of its own once its `.env` sets
`COMPOSE_PROJECT_NAME` and the ten published ports
([A second stack beside the first](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#a-second-stack-beside-the-first)).

## Install

```bash
git clone https://github.com/hazemkhaled-94/qa_generator.git
cd qa_generator
make setup
```

`setup` writes the two files a clone does not come with — `.env` for the
credentials and which model this deployment calls, and
`configs/env/provider.env` for whatever credentials your model provider
wants — and **generates a password for every `change_me_*` placeholder**,
including the two with constraints.

It is safe to run twice: it replaces placeholders and nothing else, so a
file already edited by hand keeps what it says. It gives one secret per
distinct placeholder and substitutes it everywhere that placeholder appears.
`DATABASE_URL` is derived from `APP_DB_PASSWORD` rather than written, so
there is no second copy to keep in step.

**How the pipeline behaves** is in `configs/env/backend.env`, and the ports
and addresses are in `configs/env/deployment.env`; both come with the clone —
see [Configuration Reference](Configuration-Reference) for the split.

### Two generated values worth knowing where to find

| Variable | Why |
|---|---|
| `PHOENIX_ADMIN_SECRET` | What the services authenticate their traces with. At least 32 characters, including a digit and a lower-case letter |
| `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` | What you log into Phoenix with. Applied **only** when Phoenix first creates its admin user — changing it afterwards means dropping the `phoenix` database |

Both are in `.env`.

### Name the model

Point it at your model:

```ini
LLM_MODEL=ollama_chat/gemma4:31b
LLM_BASE_URL=http://localhost:11434
```

The prefix picks the provider — see [The LLM Layer](The-LLM-Layer).

**Name the containers' model too.** `LLM_MODEL` is what a *host* command
calls; the containers get their own, and **compose refuses to start
without it**:

```ini
LLM_CONTAINER_MODEL=ollama_chat/gemma4:12b
```

They are separate because some credentials exist only where a person is —
an interactive cloud login, a key in a login keychain — and a container
holds none of them. `LLM_CONTAINER_MODEL` has to name a model Ollama
serves: `make doctor` refuses any other, and a container never inherits
`LLM_MODEL`. Set both to the same value if one model serves both, and pull
it before the first run:

```bash
ollama pull gemma4:12b
```

**Strongly recommended:** name a second model as the verifier.

```ini
QUESTIONS_VERIFIER_MODEL=<provider>/<model>
QUESTIONS_VERIFIER_CONTAINER_MODEL=ollama_chat/<model>
```

The shipped ones are commented out in
[`.env.example`](https://github.com/hazemkhaled-94/qa_generator/blob/main/.env.example);
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env)
says why they belong in `.env`. The containers read the second, which does not inherit the first. Without
one the writer marks its own work and the entailment pass is off.
`unanchored` and the judged half of `leaks_source` follow
`QUESTIONS_PHRASING_MODEL`, or the verifier where it is unset, and are not
asked when that model is the writer. The worker warns on every start. See
[What Is A Question](What-Is-A-Question#the-round-trip).

### Install the dependencies

```bash
make install
```

This installs the Python dependencies and downloads the spaCy pipelines named
in `NLP_MODELS`, trying each up to three times. They are also baked into the
backend image, because the runtime has no network.

### Then check it before a run finds out

```bash
make doctor
```

`doctor` checks the tools and the configuration and then **asks every model
a stage calls one question**, `LLM_MODEL` and each stage's own, the judge
only while the assessment is on, which is the only way to find out that a
model id is wrong,
an address is unreachable or a credential is stale. Without it, the first
thing to discover any of those is the first passage of a real run, hours in.

```text
  ok       podman
  ok       poetry
  ok       configs/env/provider.env
  ok       .env
  ok       configs/env/deployment.env
  -        compose reads both: make passes them, a bare podman compose needs
             export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
  ok       no placeholder passwords
  ok       PHOENIX_ADMIN_SECRET
  ok       containers call <LLM_CONTAINER_MODEL> at <OLLAMA_CONTAINER_URL>

Asking <LLM_MODEL> one question, as the host calls it...
```

Every check runs and the failures are counted rather than stopping at the
first, because somebody setting this up wants the whole list.

`EMBEDDING_MODEL` is **not** baked in. One image serves the API and all six
workers, and its weights are 2.2 GB that most of those processes never load —
and that every CI build would carry. It is fetched on first use instead, into
the `models` volume.

## Run

```bash
make dev
```

This generates TLS certificates, starts every service, waits for PostgreSQL,
and creates the database schema. **First run pulls several images and takes a
few minutes.**

Once it reports ready:

| Service | URL | Sign in with |
|---|---|---|
| **Frontend** | <http://localhost:8501> | — |
| **API docs** | <http://localhost:8000/docs> | — |
| Phoenix | <http://localhost:6006> | `admin@localhost` / `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` |
| Grafana | <http://localhost:3001> | `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` |
| Argilla | <http://localhost:6900> | `ARGILLA_USERNAME` / `ARGILLA_PASSWORD` |
| Adminer | <http://localhost:9001> | the app database credentials |
| Dagster | <http://localhost:3000> | — |

```bash
make services    # which containers are up, and where to open each
make open        # the same, and open the application
```

Those ask the API, which probes its catalogue of containers live, so they
and the System health page cannot disagree about what is running. Every
published port binds to 127.0.0.1, so each URL above answers on this machine
only, and the API answers only the host names in `API_ALLOWED_HOSTS`. Full
description in [Services And Ports](Services-And-Ports).

## Your first corpus

### Through the UI

Upload a PDF on the **Upload** page, then go to **Documents** and press
**Run the pipeline**. It runs every stage but the topic fit, in the container
workers. Once that run ends, press **Fit all** on the **Topics** page, then
**Run the pipeline** again for the questions.

**Nothing runs until it is asked to.** Each page also runs its own stage
alone, and the corpus moves through the pages in this order:

```
Upload  →  Documents  →  Passages  →  Facts  →  Topics  →  Questions
           (parses)     (chunks)    (extracts) (fits)    (writes)
```

Pick a row in any table to see everything held about it and to run that stage
over that row alone — so one document can be re-run or deleted while the rest
of a corpus is mid-flight.

See [Frontend Guide](Frontend-Guide).

### From a terminal

A file gets in with `curl -H "X-API-Token: $API_TOKEN" -F file=@guide.pdf http://localhost:8000/documents`
(the port is `BACKEND_PORT`), which answers with the outcome, `stored` the
first time, and the file's `sha256`. Then:

```bash
make all                                 # every stage but the topic fit, in the workers
# once that run ends: Fit all on the Topics page, or POST /topics/discover
make pipeline                            # now with questions about those topics
make questions-balance                   # once that run ends: draw the balanced release
make questions-export OUT=exam.xlsx FILTER="--released"
```

`all` brings the stack up and launches Dagster's corpus job, which starts
each stage and waits for it to drain before the next; the container workers
do the draining, and it is they that build the dataset. It never fits the
topics: a fit replaces the topics of every language it fits, so it is asked
for on its own.
`make pipeline` is the same job on a stack already up, and
`POST /pipeline/run` the same over HTTP.

Stage by stage, on the host, for developing a stage:

```bash
make parse-start     && make parse     # queue every new document, then drain
make chunk-start     && make chunk
make extract-start   && make extract
make topics-discover                   # a fit is asked for, not started
make questions-start && make questions
make questions-balance                 # draw the balanced release
```

Each `-start` moves rows onto the queue; each bare target drains that queue
**in the foreground on your host**, against the same database the containers
use. A drain refuses while that stage's container worker is running, and
prints the command that stops it. A host parse, chunk or extract run writes
the same tables as the workers, so it is for developing a stage: the container
workers build the dataset. `make corpus` runs every stage but the topic fit
this way, in order. See [Make Reference](Make-Reference).

### Watch it

```bash
make pipeline-status # every stage in one call
make logs           # everything
make extract-status # passages by state, and facts held
make spend LOG=run.log   # what a captured run's model calls cost
```

## What you end up with

| Table | Holds |
|---|---|
| `documents` | One row per kept file |
| `passages` | Numbered chunks with sentences, lemmas and table grids |
| `facts` | One claim each — **accepted and rejected alike** |
| `topics` | Per language, with labels and coverage flags |
| `questions` | Questions with answers, cited facts and a derived difficulty |

Read them on the pages, through [the API](API-Reference), or in Adminer.
`make questions-export` writes the questions as a workbook of four sheets —
Questions, Citations, Assessment and Summary — with a Released column.

The rejected rows are kept on purpose: the share that failed is the only
honest measure of how well the models did.

## Expectations, honestly

- **The first `question-worker` start looks like nothing happening.** It
  downloads 2.2 GB of embedding weights before it claims anything. The topics
  sit `pending`; `make logs` says so.
- **A full run is hours, not minutes**, on a local model.
- **Some documents will be refused.** Scanned PDFs have no OCR behind them and
  are refused rather than parsed into an empty document.
- **A first fit needs review.** Some topics will be table headers and figure
  captions rather than subjects. That is what `include_in_coverage` is for —
  see [What Is A Topic](What-Is-A-Topic).

## Next

- [Architecture](Architecture) — how the pieces fit
- [The Queue Model](The-Queue-Model) — why nothing starts itself
- [Configuration Reference](Configuration-Reference) — what to tune
- [Troubleshooting](Troubleshooting) — when it does not work

---

*Authoritative source:
[`README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md)*
