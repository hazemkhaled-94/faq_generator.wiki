# Architecture

## The shape of it

```
                    ┌─────────────┐
                    │  Streamlit  │   one address: BACKEND_URL
                    │  frontend   │   knows nothing else
                    └──────┬──────┘
                           │ HTTP
                    ┌──────▼──────┐        ┌───────────────┐
                    │     API     │◀───────│    Dagster    │
                    │  (FastAPI)  │  HTTP  │ orchestration │
                    └──────┬──────┘        └───────────────┘
                           │ reads + writes queues        no DB access
            ┌──────────────▼───────────────┐
            │         PostgreSQL           │
            └──────────────▲───────────────┘
                           │ claim / write
   ┌───────────────────────┴───────────────────────┐
   │   parse ·  chunk ·  extract ·  topic ·  question   (5 workers)
   └───────┬───────────────────────────────┬───────┘
           │ objects                       │ HTTP
   ┌───────▼────────┐              ┌───────▼────────┐
   │   SeaweedFS    │              │  served model  │
   │  (3 buckets)   │              │  (LiteLLM)     │
   └────────────────┘              └────────────────┘
```

Around the edges, all optional: **Phoenix** collects traces and hosts the
golden-set experiments; **Elasticsearch + Filebeat + Grafana** collect the
logs and draw the dashboards; **Argilla** is where a person overrules a model;
**Adminer** browses the database.

## The one rule that shapes everything

**The API never does the work.**

It reads back what the stages produced, and it moves rows on and off a
stage's queue. That is all. There is no `run` route, and that is not an
omission — a conversion running inside the process that serves JSON held a
request for **sixteen minutes**.

The work happens in a worker container, off the queue the API writes to. See
[The Queue Model](The-Queue-Model).

## Module boundaries

**No backend service imports another.** Each owns a repository over the
shared SQLAlchemy models and passes plain dataclasses across its own
boundaries.

Exactly three packages build a connection or load a model:

| Package | Owns |
|---|---|
| [`database/`](Database-Schema) | The engine, the models, the migrations |
| [`blob_store/`](Object-Storage) | The S3 client and the three buckets |
| [`nlp/`](The-NLP-Layer) | The spaCy pipelines and the language detector |

So a service can neither configure the infrastructure nor reach around
another service to it. Stages hand work to each other **through their own
status column**, and share only what is in `backend/stages/`.

### A service package re-exports nothing

A caller names the submodule it wants:

```python
from extraction.repository import PassageQueue
```

…so it pays for that submodule and no more. That is what keeps litellm,
Docling, gensim and spaCy **out of the API process**, which loads none of
them. `tests/static/test_api_stays_light.py` pins it.

### Queue and catalogue are split

Each stage splits its database access in two:

| | |
|---|---|
| a **queue** | claims rows and records outcomes |
| a **catalogue** | reads back what the stage produced |

The API imports only the catalogue for a read route, and only the queue for a
queue route.

### They are modules, not microservices

They share one PostgreSQL schema, one `Status` enum and one container image,
and two stages own different columns of the same `documents` row.

That is the right shape at this size. Splitting them further would mean a
schema and a migration history each, and a contract between them that is not
a table.

## How a document moves

A document moves by its **status columns**, one request at a time:

```
ingestion writes      parse_status = 'new'
  start        →      parse_status = 'pending'     ← the only status a worker claims
  parsing      →      parse_status = 'parsed'
  chunking selects on chunk_status — never on parse_status
```

**A stage knows of no other stage.** Chunking never reads `parse_status`.
That is what lets two stages own different columns of one row without either
knowing the other exists, and it is why the previous stage finishing leaves a
row `new` rather than `pending`.

Topic modelling stands outside that chain: it reads every passage whatever
stage its document has reached, and runs when a request row asks it to.
Question generation is back inside it, over a row of its own in the same
table.

### Reaching a topic

A fact or a question reaches its topics by **joining through its passages** —
`fact_passages` → `passage_topics` — rather than holding a topic of its own,
so no two rows can disagree about which topic a passage is in.

## What is kept where

Parsing writes the converter's **complete** output to the `parsed` bucket, so
nothing it produced is ever lost. The database holds only what a later stage
reads or a person queries:

| In PostgreSQL | Why it is not left in the bucket |
|---|---|
| `passages.text` | The unit facts are drawn from and scored against |
| `passages.sentences` | What a fact cites, and what resolves the citation to a span |
| `passages.lemmas` | The vocabulary the topic model is fitted over |
| `passages.language` | Which spaCy pipeline reads it, and which topic model covers it |
| `passages.table_cells` | A serialised table loses its header flags, positions and spans |
| `passages.bbox` | Highlighting a citation must not mean fetching a multi-megabyte document |
| `passages.doc_item_refs` | The only non-fuzzy way back to the converted document |
| `section_path`, `block_type`, `page_from`, `page_to` | Read on every query that places a passage |
| `documents.oversized` | Passages above the token budget, which the embedder would truncate |

Everything else — figures, formulas as LaTeX, code blocks, per-line geometry,
the heading tree — stays in the bucket, reachable through `doc_item_refs`.

`language`, `sentences` and `lemmas` are written by **chunking** rather than
by the stages that read them, so one segmentation serves both and a topic fit
reads a column instead of re-tokenising the corpus.

## Where each process runs

| Process | Image | Loads |
|---|---|---|
| `api` | backend (3.02 GB) | No model, no converter, no inference library |
| `parse-worker` | backend | Docling and its layout models |
| `chunk-worker` | backend | docling-core, the embedding **tokenizer**, spaCy |
| `extract-worker` | backend | litellm, spaCy |
| `topic-worker` | backend | gensim, pyLDAvis, litellm |
| `question-worker` | backend | litellm, spaCy, the embedding **weights** (2.2 GB) |
| `streamlit` | frontend | httpx and Streamlit |
| `dagster-*` | orchestration (372 MB) | requests. **No database credential** |

One image serves the API and all five workers, which is why the embedding
weights are a volume rather than a layer.

The orchestrator's image is separate and deliberately starved: a process that
cannot reach the application tables cannot grow a second way of moving a row
that disagrees with the other three. A smoke test pins it.

## Configuration flows one way

```
configs/env/*.env  (in git — decisions)
.env               (not in git — credentials, ports, addresses)
        │
        ├──▶ compose hands each file to the services that need it
        └──▶ the Makefile sources them for host commands

            service_settings table  ──▶ overrides, applied without a restart
```

A worker picks a change up **on the row it claims next**, between drains,
where nothing is claimed. See [Configuration Reference](Configuration-Reference).

## Observability

Every process calls one telemetry configuration before it does anything else.
Each record is rendered twice — a text line on stdout and a JSON object in a
file — and each stage binds its unit of work so every line beneath carries
`document.sha256` or `passage.id`.

```
api, 5 workers, streamlit ─▶ logs volume ─▶ filebeat ─▶ elasticsearch ─▶ grafana
                          └─▶ spans ──────────────────────────────────▶ phoenix
```

See [Observability](Observability).

## Design decisions worth knowing up front

| Decision | Why |
|---|---|
| Citations are **indices, not quotes** | A citation cannot be approximately right; no similarity threshold exists |
| Rejected rows are **stored** | The failure rate is the measurement |
| Checks are **structural**, read off a spaCy parse | A re-judgement costs no model call |
| **NMF**, not LDA, for topics | LDA's likelihood is defined over counts and contradicts a tf-idf input |
| One topic model **per language** | A joint model spends its topics telling languages apart |
| Difficulty is **derived**, not judged | A weighting is an opinion; nobody has to hold one |
| The verifier is a **different** model | A model marking its own work passes everything |

Each is recorded with its measurement in [Design Decisions](Design-Decisions).

## Next

- [The Queue Model](The-Queue-Model)
- [Database Schema](Database-Schema)
- [Services And Ports](Services-And-Ports)

---

*Authoritative source:
[`README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md)*
