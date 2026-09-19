# Getting Started

From a clone to a corpus of questions.

## Prerequisites

| | |
|---|---|
| Python | 3.12 or 3.13 |
| [Poetry](https://python-poetry.org/docs/#installation) | 2.0 or later |
| [Podman](https://podman.io/docs/installation) or Docker | with Compose |
| A served LLM | Ollama locally, or any provider LiteLLM supports |

Python is capped below 3.14 because gensim builds against CPython internals
removed there and has no wheel for it. Both container images are
`python:3.13-slim`.

The Makefile invokes `podman compose`. For Docker:

```bash
make COMPOSE="docker compose" up
```

Or set `COMPOSE=docker compose` in your environment, or edit the variable at
the top of the Makefile.

### Hardware

The model is the bottleneck. A median passage measured at **473 seconds** on
a 31B model. Parsing is the other expensive stage: on two CPU cores a 56-page
document has taken over 990 seconds.

`question-worker` is given 6 GB because it loads a 2.2 GB embedding model.
Budget disk for the `models` volume and for the backend image, which is
3.02 GB.

## Install

```bash
git clone https://github.com/hazemkhaled-94/qa_generator.git
cd qa_generator
cp .env.example .env
```

That copies the credentials, ports and addresses. **How the pipeline behaves**
is in `configs/env/`, which comes with the clone and needs no copying — see
[Configuration Reference](Configuration-Reference) for the split.

### Fill in `.env`

Replace every `change_me_*` value. Two have constraints:

| Variable | Constraint |
|---|---|
| `PHOENIX_ADMIN_SECRET` | At least 32 characters, including a digit and a lower-case letter |
| `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` | Applied **only** when Phoenix first creates its admin user. Changing it afterwards means dropping the `phoenix` database |

Point it at your model:

```ini
LLM_MODEL=ollama_chat/gemma4:31b
LLM_BASE_URL=http://localhost:11434
```

The prefix picks the provider — see [The LLM Layer](The-LLM-Layer).

**Strongly recommended:** name a second model as the verifier.

```ini
QUESTIONS_VERIFIER_MODEL=ollama_chat/qwen3:14b
```

Without it the writer marks its own work, and three of the gates are turned
off rather than trusted. The worker warns on every start. See
[What Is A Question](What-Is-A-Question#the-round-trip).

### Install the dependencies

```bash
make install
```

This installs the Python dependencies and downloads the spaCy pipelines named
in `NLP_MODELS`, retrying three times. They are also baked into the backend
image, because the runtime has no network.

`EMBEDDING_MODEL` is **not** baked in. One image serves the API and all five
workers, and its weights are 2.2 GB that four of those processes never load —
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

Full list in [Services And Ports](Services-And-Ports).

## Your first corpus

### Through the UI

Upload a PDF on the **Upload** page, then go to **Documents** and press
**Start all**.

**Nothing runs until it is asked to.** Each page runs exactly one stage, and
the corpus moves one page at a time in this order:

```
Upload  →  Documents  →  Passages  →  Facts  →  Topics  →  Questions
           (parses)     (chunks)    (extracts) (fits)    (writes)
```

Pick a row in any table to see everything held about it and to run that stage
over that row alone — so one document can be re-run or deleted while the rest
of a corpus is mid-flight.

See [Frontend Guide](Frontend-Guide).

### From a terminal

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
use. That is what you want while developing. See
[Make Reference](Make-Reference).

### Watch it

```bash
make logs           # everything
make extract-status # passages by state, and facts held
make spend          # what the model calls have cost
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
