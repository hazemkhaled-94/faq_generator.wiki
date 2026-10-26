# API Reference

The HTTP surface the frontend and the orchestrator call, and the only address
either of them holds.

**Interactive docs:** <http://localhost:8000/docs>

## What it does, and the one thing it does not

It **reads back** what the stages produced, and it **moves rows on and off a
stage's queue**. It never runs a stage.

> No route does a stage's work, and that is not an omission — a conversion
> running inside the process that serves JSON holds that request until it
> finishes. `POST /pipeline/run` runs nothing either: it asks the
> orchestrator for a run and answers at once.

The work happens in the stage's worker container, off the queue this API
writes to. See [The Queue Model](The-Queue-Model).

The process **loads no model, no converter and no inference library**.
`tests/static/test_api_stays_light.py` pins that. It exports no span and
holds no Phoenix secret.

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

Neither `DELETE` runs the dedup replay, so run `make extract-dedup` after
either: a fact another document repeats was refused as a duplicate of this
one's, and only that replay gives it back. `make delete` and
`make delete-derived` run it themselves.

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
| `GET` | `/facts/{fact_id}/passages` | The ids of the passages one fact rests on, in the order the model saw them |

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
| `GET` | `/questions/plan` | What generation is configured to write per topic, deployment-wide: the type and band mix, the shares and the answer bounds |
| `GET` | `/questions/quality` | How many hold up, which gate stopped the rest, coverage, level spread, and since v0.4.3 how many were written as each kind and each `categorization=category` |
| `GET` | `/questions/export` | The questions a filter selects, as an `.xlsx`. **No default scope** — a request naming no filter gets every question, the rejected ones included. Since v0.4.3 its rows, citations and counts are read in one database snapshot, and a control character is dropped from any cell rather than failing the workbook with a 500 |
| `PATCH` | `/questions/{id}` | Accept or reject one question |

### Assessment

Served by [the evaluation phase](The-Assessment-Phase), which judges what
the stages produced and **decides nothing**.

| Method | Path | Answers |
|---|---|---|
| `GET` | `/assessment` | What an LLM judge made of each fact, topic and question |
| `GET` | `/assessment/plan` | Whether the phase is on, who judges, and what each kind is asked |
| `GET` | `/assessment/quality` | How much was judged, how each metric did, and where the judge and the pipeline disagree |
| `POST` | `/assessment/enrol` | Create the rows `new`, queuing none, so `/assessment/status` says what `start` would cost before a model call is paid for. **Not a dry run**: the rows are written |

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
| `PATCH` | `/settings/{service}` | Change it. A `null` value returns one setting to what the files say. A `fixed` setting is refused |

Services: `ingestion`, `parsing`, `chunking`, `extraction`, `topics`,
`questions`, `assessment`, `platform`.

A `fixed` setting is the deployment's: served read-only, never stored, and
refused `fixed_setting` by a write. The eight model names, `LLM_BASE_URL`,
`OLLAMA_BASE_URL`, the three NLP settings, `WORKER_POLL_SECONDS`, the two pool
sizes, `SERVICE_URLS` and `API_ALLOWED_HOSTS` are fixed.

### The platform

| Method | Path | Answers |
|---|---|---|
| `GET` | `/health` | That the process is up, for the container healthcheck |
| `GET` | `/status` | Every component behind the API, and what each service holds. The database reads healthy only at the code's migration head |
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

FastAPI serves its schema beside these at `GET /openapi.json`, and
[`main.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/api/main.py)
serves `GET /docs` on it. That page loads Swagger UI from the CDN by exact
version, where FastAPI's own names only the major version and so runs
whatever was last published under it. There is no `/redoc` and no
`/docs/oauth2-redirect`.

## The corpus as one thing

Two controls no stage route can have, because neither is about one stage.

```
GET  /pipeline              every stage's queue, the run in flight, what is automated
POST /pipeline/run          take the corpus through every stage but the topic fit, in order
POST /pipeline/start        queue everything ready to be worked: parsing, chunking, extraction, questions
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
whose whole job is deciding when a stage should run, to launch its `corpus`
job, and returns the run's id at once. `GET /pipeline`, `stop`, `runs` and
both `automation` routes talk to the orchestrator too; **`start` and `retry`
never do.**

**`start` is the same idea without the waiting.** It queues one wave — as
far as the corpus can go right now — and is what a deployment with no
orchestrator uses. It leaves topic modelling and the assessment phase
alone: a fit replaces the topics of every language it fits and the judge
costs model calls a deployment opts into, so both are asked for rather than
swept into a fan-out.

**Everything degrades except `run`, the run list and the automation
switch.** `DAGSTER_URL` unset, or a webserver that is down, answers
`available: false` on `GET /pipeline` and `GET /pipeline/automation`, and
**503 `no_orchestrator`** on `run`, `GET /pipeline/runs` and
`PUT /pipeline/automation`, while `start`, `stop` and `retry` go on
working — those are queue verbs and the queue is the backend's own. A
second run is refused **409 `already_running`** rather than racing the
first through the same queues. The check and the launch hold one advisory
lock, so two requests cannot both pass it.

## The queue surface every stage shares

```
GET  /{stage}/status                      how much work is waiting
POST /{stage}/{action}                    start | stop | retry | rerun | reclaim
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
| `reclaim` | an `in_progress` row → `pending`, without waiting out its lease | 202 |

**All five return at once. None of them does the work.**

`reclaim` is safe only when a person knows the worker holding the row is
gone, and nothing here can tell a dead claim from a live one. Narrowed to one
item it is the ordinary way out of a killed worker; over a whole stage it
asks for `?confirm=true` and is otherwise refused **400 `confirm_required`** —
see [The Queue Model](The-Queue-Model#reclaim-and-why-it-asks-to-be-narrowed).

Every verb that queues rows names a run: pass `?run=` or one is minted, and
the answer carries it.

| Stage | Narrows to | Example |
|---|---|---|
| `parsing` | `document` | `POST /parsing/document/{sha256}/start` |
| `chunking` | `document` | `POST /chunking/document/{sha256}/rerun` |
| `extraction` | `document`, `passage` | `POST /extraction/passage/{id}/retry` |
| `questions` | `topic` | `POST /questions/topic/{id}/rerun` |
| `assessment` | `kind` | `POST /assessment/kind/question/start` |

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
| `/passages` | `block_type`, `field` |
| `/facts` | `kind`, `method`, `field` |
| `/questions` | `status`, `answerable`, `passage_scope`, `document_scope`, `topic_scope`, `difficulty`, `planned_difficulty`, `question_type`, `cognitive_level`, `answer_form`, `follows`, `released`, `field` |

`released` narrows `/questions` to the release the last balanced draw chose
(or, `false`, to everything outside it). `/questions/quality` and
`/questions/export` take the listing's whole filter, `released` included.

`/topics` takes none and returns every topic at once, because one fit produces
a list a person can read.

### Vocabularies are pinned

Each filter but `block_type` is spelled as a `Literal`, so the OpenAPI
document lists its values and the frontend's pickers cannot drift from what the backend will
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
| `invalid_language` | 400 | The language is not an ISO 639-1 code |
| `invalid_value` | 400 | A narrowed verb was given a value its column cannot hold, or an upload's filename holds a NUL byte or a lone surrogate |
| `confirm_required` | 400 | `reclaim` over a whole stage without `?confirm=true` |
| `wrong_service` | 400 | A setting belongs to another service |
| `fixed_setting` | 400 | A setting is the deployment's: served read-only, never stored |
| `not_a_choice` | 400 | A value is not one the setting takes |
| `out_of_range` | 400 | A value is outside the setting's bounds, or holds a NUL byte or a lone surrogate |
| `would_not_load` | 400 | A stage that loads now would not with that value |
| `unknown_document` | 404 | No document with that digest |
| `unknown_passage` | 404 | No passage with that id |
| `unknown_fact` | 404 | No fact with that id, on `/lineage` |
| `unknown_question` | 404 | No question with that id |
| `unknown_topic` | 404 | No topic with that id |
| `unknown_scope` | 404 | A stage was narrowed to a scope it does not accept |
| `unknown_setting` | 404 | A service has no setting by that name |
| `no_visualisation` | 404 | No fit or render has drawn that language's figure |
| `cross_site_write` | 403 | A request other than GET, HEAD or OPTIONS carries `Sec-Fetch-Site: cross-site` or `same-site`, or an `Origin` that is not the API's own |
| `already_running` | 409 | `POST /pipeline/run` while a run is going |
| `assessment_cannot_run` | 409 | `POST /assessment/rerun` (or the kind-narrowed one) while `ASSESSMENT_ENABLED` is off or `ASSESSMENT_JUDGE_MODEL` names no model; no verdict is cleared |
| `version_moved` | 409 | A settings change was sent against a version that is no longer current |
| `length_required` | 411 | An upload declares no `Content-Length` |
| `too_large` | 413 | An upload is over the size limit |
| `unsupported_type` | 415 | An upload is not a readable document of an accepted type |
| `no_orchestrator` | 503 | `run`, `GET /pipeline/runs` or `PUT /pipeline/automation` with no orchestrator answering |
| `orchestrator_refused` | 503 | The orchestrator answered `run`, `GET /pipeline/runs` or `PUT /pipeline/automation` with an error |

A topic label holding a NUL byte or a lone surrogate is FastAPI's own 422,
refused before the catalogue is asked. Every 422 body is written
ASCII-escaped, so it can echo such input back; a JSON reader gets the same
text (since v0.4.5).

### Before any route

Two guards answer before a route reads the request:

- A request whose `Host` is not in `API_ALLOWED_HOSTS` is answered **400** by
  Starlette's `TrustedHostMiddleware`, as plain text rather than a body with
  a code.
- A write, or any request under `/settings`, without the deployment's
  `API_TOKEN` as `X-API-Token` is answered **401 `unauthorized`** (since
  v0.5.2). `make setup` generates the token into `.env`; the frontend, the
  orchestrator and the make targets send it. It is shared, not a login, so the
  api stays bound to 127.0.0.1.
- A browser write from another site is answered **403 `cross_site_write`**.
  The frontend's server, the orchestrator, `curl` and the tests send neither
  header and pass; so does the `/docs` page, whose calls are same-origin.

A read from another site is answered with **no CORS header**, so a page
elsewhere cannot read what it fetched.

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
curl -H "X-API-Token: $API_TOKEN" -F 'file=@report.pdf' localhost:8000/documents
curl -X POST -H "X-API-Token: $API_TOKEN" localhost:8000/parsing/start
curl -s localhost:8000/parsing/status
```

**Re-run one document's chunking:**

```bash
curl -X POST -H "X-API-Token: $API_TOKEN" localhost:8000/chunking/document/<sha256>/rerun
```

**Read the question quality report:**

```bash
curl -s localhost:8000/questions/quality | jq
```

**Change a setting:**

```bash
curl -s -H "X-API-Token: $API_TOKEN" localhost:8000/settings/topics
curl -s -X PATCH localhost:8000/settings/topics \
  -H "X-API-Token: $API_TOKEN" \
  -H 'content-type: application/json' \
  -d '{"values": {"TOPIC_PASSES": "20"}}'
```

A `null` value returns one setting to the file's value. **The whole request is
refused if any one value is**, so a PATCH never lands half applied.

**Accept a question:**

```bash
curl -X PATCH localhost:8000/questions/123 \
  -H "X-API-Token: $API_TOKEN" \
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
- **`GET /topics/visualisation/{language}` 404s** for a language no fit or
  render has drawn. A fit draws the figure and `make topics-render` redraws
  it; the route never draws.
- **The API can be reached while no worker exists.** The queue fills and
  nothing drains it, which reads exactly like a broken worker.

## Next

- [CLI Reference](CLI-Reference) — the same verbs from a terminal
- [The Queue Model](The-Queue-Model)
- [Configuration Reference](Configuration-Reference)

---

*Authoritative source:
[`backend/api/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/api/README.md)*
