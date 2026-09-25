# API Reference

The HTTP surface the frontend and the orchestrator call, and the only address
either of them holds.

**Interactive docs:** <http://localhost:8000/docs>

## What it does, and the one thing it does not

It **reads back** what the stages produced, and it **moves rows on and off a
stage's queue**. It never runs a stage.

> There is no `run` route, and that is not an omission — a conversion running
> inside the process that serves JSON held it for **sixteen minutes** at a
> stretch.

The work happens in the stage's worker container, off the queue this API
writes to. See [The Queue Model](The-Queue-Model).

The process **loads no model, no converter and no inference library**.
`tests/static/test_api_stays_light.py` pins that.

## The complete surface

### Documents

| Method | Path | Answers |
|---|---|---|
| `POST` | `/documents` | Upload one file, and what became of it |
| `GET` | `/documents` | The corpus, with each document's stage statuses |
| `GET` | `/documents/names` | Digests and filenames, for a picker |
| `GET` | `/documents/{sha256}/file` | The stored bytes back |
| `DELETE` | `/documents/{sha256}` | The document and everything derived from it |
| `DELETE` | `/documents/{sha256}/derived` | Only its passages and facts; chunking returns to `new` |

### Passages

| Method | Path | Answers |
|---|---|---|
| `GET` | `/passages` | Passages, with their heading trail, pages and tables |
| `GET` | `/passages/types` | The block types the corpus actually holds |
| `GET` | `/passages/{id}` | One passage in full, its numbered sentences and cell grids |

### Facts

| Method | Path | Answers |
|---|---|---|
| `GET` | `/facts` | Facts, accepted and rejected alike, with what they cite |
| `GET` | `/facts/quality` | How many hold up, how far passages were decomposed, why the rest were rejected |
| `GET` | `/facts/{fact_id}/passages` | The passages one fact rests on, and the span it cited in each |

### Topics

| Method | Path | Answers |
|---|---|---|
| `GET` | `/topics` | Every topic, its terms, and how much of the corpus it holds |
| `PATCH` | `/topics/{id}` | Name a topic, or take it out of coverage reporting |
| `GET` | `/topics/fit` | When the topics were fitted, over what, and whether they still describe the corpus |
| `GET` | `/topics/visualisation/{language}` | One language's model as a self-contained pyLDAvis page |
| `DELETE` | `/topics` | Every topic and membership |
| `GET` | `/topics/status` | Queue depth by status |
| `POST` | `/topics/discover` | Queue a fit. 202 |
| `POST` | `/topics/stop` | Withdraw a queued fit |
| `POST` | `/topics/retry` | Return a failed fit to the queue |

### Questions

| Method | Path | Answers |
|---|---|---|
| `GET` | `/questions` | Questions, accepted and rejected alike, with what each cites |
| `GET` | `/questions/{id}` | One question with the facts it was written from |
| `GET` | `/questions/plan` | What a topic is planned to be asked, before anything is written |
| `GET` | `/questions/quality` | How many hold up, which gate stopped the rest, coverage, level spread |
| `GET` | `/questions/export` | The questions a filter selects, as an `.xlsx`. **No default scope** — a filter is required |
| `PATCH` | `/questions/{id}` | Accept or reject one question |

### Assessment

Served by [the evaluation phase](The-Assessment-Phase), which judges what
the stages produced and **decides nothing**.

| Method | Path | Answers |
|---|---|---|
| `GET` | `/assessment` | What an LLM judge made of each fact, topic and question |
| `GET` | `/assessment/plan` | Whether the phase is on, who judges, and what each kind is asked |
| `GET` | `/assessment/quality` | How much was judged, how each metric did, and where the judge and the pipeline disagree |
| `POST` | `/assessment/enrol` | Create the rows without queuing any — the dry run, before a model call is paid for |

Plus the queue surface every stage shares, under `/assessment`. It has one
route no other stage needs: nothing upstream creates an assessment, so
enrolling without queuing is how "judge the corpus" becomes a number first.

### Lineage

| Method | Path | Answers |
|---|---|---|
| `GET` | `/lineage/{kind}/{id}` | Everything one document, passage, fact, topic or question was produced from, in pipeline order |

### Prompts

| Method | Path | Answers |
|---|---|---|
| `GET` | `/prompts` | Every recorded prompt, narrowed by `service`, `version` and `name`, each with the text as it was composed |

`facts.prompt_version` and `questions.prompt_version` name a version, and
this is what resolves one. **Read-only** — a prompt is changed in the
source and recorded by the stage that sends it. See
[Prompts And Versions](Prompts-And-Versions).

### Settings

| Method | Path | Answers |
|---|---|---|
| `GET` | `/settings/{service}` | Each setting's value, what the files say it would be, its type, its bounds, and whether somebody changed it |
| `PATCH` | `/settings/{service}` | Change it. A `null` value returns one setting to what the files say |

Services: `ingestion`, `parsing`, `chunking`, `extraction`, `topics`,
`questions`, `platform`.

### The platform

| Method | Path | Answers |
|---|---|---|
| `GET` | `/health` | That the process is up, for the container healthcheck |
| `GET` | `/status` | Every component behind the API, and what each service holds |
| `GET` | `/services` | Every container the deployment runs, whether it is listening, and where to open it |

`/status` and `/services` sit beside each other rather than one inside the
other, and the split is deliberate: **`/status` reports what the pipeline
holds**, counted out of the database, and **`/services` reports what is
up**. A page wanting both asks twice and says which is which.

What `/services` proves is that something accepted a **TCP connection** on
the port — one code path for a web UI, a database and a broker, with no
auth and no TLS. A service can listen and be broken; the pipeline pages are
where that shows. The alternative was nine health protocols, nine sets of
credentials, and a page reporting Argilla as failed because it answered
401. A worker serves no port and is reported as neither up nor down.

The links come from `SERVICE_URLS`, built by compose out of the **published**
ports. A service nobody published simply gets no link. It is what
[`make services`](Make-Reference#the-short-list) and the **System health**
page both call — see [Services And Ports](Services-And-Ports).

`GET /docs` is FastAPI's own OpenAPI page. Nothing else is served.

## The corpus as one thing

Two controls no stage route can have, because neither is about one stage.

```
GET  /pipeline              every stage's queue, the run in flight, what is automated
POST /pipeline/run          take the whole corpus through, in order
POST /pipeline/start        queue everything ready to be worked, in every stage
POST /pipeline/stop         take back everything queued, and stop the run behind it
POST /pipeline/retry        return every stage's failures to the queue
GET  /pipeline/runs         the recent runs
GET  /pipeline/automation   whether anything starts a run by itself
PUT  /pipeline/automation   switch that on or off
```

**Why `run` needs somebody else.** Stages have to be sequenced — chunking
needs a parsed document — and sequencing means waiting for one to drain
before starting the next. A request cannot hold that wait: extraction over
a real corpus is hours. So `run` asks the [orchestrator](Orchestration),
whose whole job is deciding when a stage should run, and returns the run's
id at once. **It is the only route on this surface that talks to anything
outside the backend.**

**`start` is the same idea without the waiting.** It queues one wave — as
far as the corpus can go right now — and is what a deployment with no
orchestrator uses. It leaves topic modelling and the assessment phase
alone: a fit replaces every topic and the judge costs model calls a
deployment opts into, so both are asked for rather than swept into a
fan-out.

**Everything degrades except `run`.** `DAGSTER_URL` unset, or a webserver
that is down, answers `available: false` on the reads and **503
`no_orchestrator`** on `run`, while `start`, `stop` and `retry` go on
working — those are queue verbs and the queue is the backend's own. A
second run is refused **409 `already_running`** rather than racing the
first through the same queues.

## The queue surface every stage shares

```
GET  /{stage}/status                      how much work is waiting
POST /{stage}/{action}                    start | stop | retry | rerun
                                          (reclaim is CLI only)
GET  /{stage}/{scope}/{value}/status      the same, for one item
POST /{stage}/{scope}/{value}/{action}    the same verb, against fewer rows
```

Stages: `parsing`, `chunking`, `extraction`, `questions`, `assessment`.
(`topics` has its own routes — a fit is asked for, not started.)

| Verb | Moves | Answers |
|---|---|---|
| `start` | `new` → `pending` | 202 |
| `stop` | `pending` → `new` | 202 |
| `retry` | a failed row → `pending` | 202 |
| `rerun` | every row → `pending`, skipping what a worker holds | 202 |

**All four return at once. None of them does the work.**

There is a **fifth verb on the command line and deliberately not here**.
`reclaim` moves an `in_progress` row back to `pending` without waiting out
its lease, which is safe only when a person knows the worker holding it is
gone. The API cannot know that, so it does not offer it — see
[The Queue Model](The-Queue-Model#reclaim-the-sixth-and-why-it-has-no-route).

| Stage | Narrows to | Example |
|---|---|---|
| `parsing` | `document` | `POST /parsing/document/{sha256}/start` |
| `chunking` | `document` | `POST /chunking/document/{sha256}/rerun` |
| `extraction` | `document`, `passage` | `POST /extraction/passage/{id}/retry` |
| `questions` | `topic` | `POST /questions/topic/{id}/rerun` |

Narrowing is a `WHERE` on the stage's own table and nothing more, so a
narrowed verb and a whole-queue one **cannot disagree** about what they do.

## Filtering and paging

`/documents`, `/passages`, `/facts` and `/questions` all take:

| Parameter | Does |
|---|---|
| `q` | Case-insensitive substring |
| `limit` | 1–500, default 50 |
| `offset` | From 0 |

The last three also take `document` to narrow to one digest, and `/questions`
takes `topic` as well.

Each takes the filters its page offers:

| Path | Filters |
|---|---|
| `/documents` | `parse_status` |
| `/passages` | `block_type` |
| `/facts` | `kind`, `method` |
| `/questions` | `status`, `answerable`, `passage_scope`, `document_scope`, `topic_scope`, `difficulty`, `planned_difficulty`, `question_type`, `cognitive_level`, `answer_form`, `follows`, `field` |

`/topics` takes none and returns every topic at once, because one fit produces
a list a person can read.

### Vocabularies are pinned

Each filter is spelled as a `Literal`, so the OpenAPI document lists its
values and the frontend's pickers cannot drift from what the backend will
accept.

That is two copies of one vocabulary, and
`tests/static/test_api_vocabularies.py` keeps them equal — a column that can
hold a value no filter offers is a column nothing can be read by. Which is
what happened: `implication` and `application` were written, stored and
constrained for a day before the route's list knew about them.

## Refusals

Every deliberate refusal answers with a stable `code` beside its message, so a
caller branches on the code rather than on English:

```json
{ "code": "unknown_document", "detail": "No document with that digest." }
```

| Code | Status | Raised when |
|---|---|---|
| `invalid_digest` | 400 | The path segment is not a SHA-256 |
| `invalid_language` | 400 | No such language was fitted |
| `invalid_value` | 400 | A narrowed verb was given a value its column cannot hold |
| `unknown_document` | 404 | No document with that digest |
| `unknown_passage` | 404 | No passage with that id |
| `unknown_question` | 404 | No question with that id |
| `unknown_topic` | 404 | No topic with that id |
| `unknown_scope` | 404 | A stage was narrowed to a scope it does not accept |
| `unknown_setting` | 404 | A service has no setting by that name |
| `no_visualisation` | 404 | That language was fitted before the figure was drawn |

Two things keep their own shape:

- **FastAPI's 422** for a malformed query is left alone.
- **A stage's own failures are not answered here at all** — they are recorded
  against the row and read back through `/{stage}/status`. A document that
  failed to parse is a **200 with a reason in it**, not a 500.

Each refusal is logged once, in the handler rather than at each `raise`, at
**warning** — a 404 for an unknown id is the API working. That is what makes
the refusal a caller branched on also a refusal a dashboard can count.

## Worked examples

**Upload and start parsing:**

```bash
curl -F 'file=@report.pdf' localhost:8000/documents
curl -X POST localhost:8000/parsing/start
curl -s localhost:8000/parsing/status
```

**Re-run one document's chunking:**

```bash
curl -X POST localhost:8000/chunking/document/<sha256>/rerun
```

**Read the question quality report:**

```bash
curl -s localhost:8000/questions/quality | jq
```

**Change a setting:**

```bash
curl -s localhost:8000/settings/topics
curl -s -X PATCH localhost:8000/settings/topics \
  -H 'content-type: application/json' \
  -d '{"values": {"TOPIC_PASSES": "20"}}'
```

A `null` value returns one setting to the file's value. **The whole request is
refused if any one value is**, so a PATCH never lands half applied.

**Accept a question:**

```bash
curl -X PATCH localhost:8000/questions/123 \
  -H 'content-type: application/json' \
  -d '{"status": "accepted"}'
```

## Contract

`tests/contract/openapi.json` is a **committed fixture**. A route added
without updating it fails the contract test — which is the point: the frontend
and the orchestrator both build paths against this surface.

## Known edges

- **A queue verb answering 202 has done nothing yet.** `/status` is the only
  thing that says whether a worker has acted.
- **An unknown action is FastAPI's 422**, not an `ApiError` with a code.
- **`rerun` skips what a worker holds right now.** It is not a way to
  interrupt a running conversion.
- **`GET /topics/visualisation/{language}` 404s** for a language fitted before
  the figure was drawn.
- **The API can be reached while no worker exists.** The queue fills and
  nothing drains it, which reads exactly like a broken worker.

## Next

- [CLI Reference](CLI-Reference) — the same verbs from a terminal
- [The Queue Model](The-Queue-Model)
- [Configuration Reference](Configuration-Reference)

---

*Authoritative source:
[`backend/api/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/api/README.md)*
