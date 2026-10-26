# API Reference

The HTTP surface the frontend and the orchestrator call. It reads back what
the stages produced and moves rows on and off a stage's queue. Interactive
docs: <http://localhost:8000/docs>.

The API never runs a stage: workers do (see
[The Queue Model](The-Queue-Model)). `POST /pipeline/run` asks the
[orchestrator](Orchestration) for a run and answers with its id.

## Routes

### Documents

| Route | Answers |
|---|---|
| `POST /documents` | Uploads one file |
| `GET /documents` | The corpus, with stage statuses |
| `GET /documents/names` | Digests and filenames |
| `GET /documents/{sha256}/file` | The stored file |
| `DELETE /documents/{sha256}` | The document and everything derived from it |
| `DELETE /documents/{sha256}/derived` | Only its passages and facts; chunking returns to `new` |

Neither `DELETE` runs the dedup replay: run `make extract-dedup` afterwards.

### Passages and facts

| Route | Answers |
|---|---|
| `GET /passages` | Passages, with heading trail and pages |
| `GET /passages/types` | The block types present |
| `GET /passages/{id}` | One passage, with numbered sentences |
| `GET /facts` | Facts, accepted and rejected |
| `GET /facts/quality` | How many hold up, and why the rest failed |
| `GET /facts/{fact_id}/passages` | The passage ids a fact rests on, in model order |

### Topics

| Route | Answers |
|---|---|
| `GET /topics` | Every topic, its terms and share |
| `PATCH /topics/{id}` | Names a topic or excludes it from coverage. A field left out is unchanged; `label: null` clears the name |
| `GET /topics/fit` | When topics were fitted, and whether they still fit |
| `GET /topics/visualisation/{language}` | One language's pyLDAvis page. 404 until a fit or `make topics-render` draws it |
| `DELETE /topics` | Every topic. Needs `?confirm=true` |
| `GET /topics/status` | Queue depth by status |
| `POST /topics/discover` | Queues a fit. 202 |
| `POST /topics/stop` | Withdraws a queued fit |
| `POST /topics/retry` | Requeues a failed fit |

### Questions

| Route | Answers |
|---|---|
| `GET /questions` | Questions, accepted and rejected |
| `GET /questions/{id}` | One question with its source facts |
| `GET /questions/plan` | What generation will write per topic |
| `GET /questions/quality` | How many hold up, which gate stopped the rest, coverage, level spread |
| `GET /questions/export` | The filtered questions as an `.xlsx`. With no filter it exports every question, rejected ones included |
| `PATCH /questions/{id}` | Accepts or rejects one question |

### Assessment

Served by [the evaluation phase](The-Assessment-Phase), which also has the
shared queue surface and no `PATCH`.

| Route | Answers |
|---|---|
| `GET /assessment` | The LLM judge's verdict on each fact, topic and question |
| `GET /assessment/plan` | Whether the phase is on, who judges, what each kind is asked |
| `GET /assessment/quality` | How much was judged, each metric, judge and pipeline disagreements |
| `POST /assessment/enrol` | Creates the rows as `new` without queuing them, so `/assessment/status` shows the cost of `start` |

### Lineage and prompts

| Route | Answers |
|---|---|
| `GET /lineage/{kind}/{id}` | What one artefact was produced from, in pipeline order |
| `GET /prompts` | Recorded prompts with text, newest first, filtered by `service`, `version`, `name`. Read-only |

`/lineage` walks upwards only (question, facts, passages, document), twenty
artefacts per step. See [Prompts And Versions](Prompts-And-Versions).

### Settings

| Route | Answers |
|---|---|
| `GET /settings/{service}` | Each setting's value, file value, type, bounds, and whether changed |
| `PATCH /settings/{service}` | Changes a setting. A `null` value returns it to the file. A `fixed` setting is refused |

Services: `ingestion`, `parsing`, `chunking`, `extraction`, `topics`,
`questions`, `assessment`, `platform`. Fixed settings are read-only and never
stored: the eight model names, `LLM_BASE_URL`, `OLLAMA_BASE_URL`, the three
NLP settings, `WORKER_POLL_SECONDS`, the two pool sizes, `SERVICE_URLS` and
`API_ALLOWED_HOSTS`.

### Platform

| Route | Answers |
|---|---|
| `GET /health` | That the process is up |
| `GET /status` | Every component behind the API, and what each holds. The database is healthy only at the migration head |
| `GET /services` | Every container, whether it listens, its link |

`/status` reports what the pipeline holds. `/services` reports what is up:
something accepted a TCP connection. A worker serves no port. Links come from `SERVICE_URLS`. See [Services And Ports](Services-And-Ports) and
[`make services`](Make-Reference#the-short-list).

`GET /openapi.json` serves the schema and
[`main.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/api/main.py)
serves `GET /docs`. There is no `/redoc`. **Authorize** takes `API_TOKEN`.

## The corpus as one thing

```
GET  /pipeline              every stage's queue, the run in flight, what is automated
POST /pipeline/run          take the corpus through every stage but the topic fit, in order
POST /pipeline/start        queue everything ready: parsing, chunking, extraction, questions
POST /pipeline/stop         take back everything queued, and stop every run behind it
POST /pipeline/retry        return every stage's failures to the queue
GET  /pipeline/runs         the recent runs
GET  /pipeline/automation   whether anything starts a run by itself
PUT  /pipeline/automation   switch that on or off
```

`run` asks the orchestrator to launch its `corpus` job and returns the run's
id. `GET /pipeline`, `stop`, `runs` and both `automation` routes also call it.
`start` and `retry` never do.

`start` queues one wave, as far as the corpus can go now. Without an
orchestrator, call it again after each drain. It leaves topic modelling and
assessment alone: a fit replaces every topic and the judge costs model calls.

With `DAGSTER_URL` unset or the webserver down, `GET /pipeline` and
`GET /pipeline/automation` say `available: false`, and `run`,
`GET /pipeline/runs` and `PUT /pipeline/automation` answer 503
`no_orchestrator`. `start`, `stop` and `retry` keep working.

A second run is refused with 409 `already_running`, though `make pipeline`
and Dagster's Materialize button bypass that check. `max_concurrent_runs: 1`
caps runs, in
[`configs/dagster/dagster.yaml`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/dagster/dagster.yaml).

`/pipeline/start` and `/pipeline/retry` take no `?run=`: each mints one id
for every stage and answers it as `queued_as`. `stop` stops every unfinished
run of the corpus job, newest first; `detail` names each run stopped or
refused, with the reason.

## The queue surface every stage shares

```
GET  /{stage}/status                      how much work is waiting; ?digests=true adds a hash of the rows per status, which reads the whole queue
POST /{stage}/{action}                    start | stop | retry | rerun | reclaim
GET  /{stage}/{scope}/{value}/status      the same, for one item
POST /{stage}/{scope}/{value}/{action}    the same verb, against fewer rows
```

| Verb | Moves |
|---|---|
| `start` | `new` to `pending`, the only status a worker claims |
| `stop` | `pending` to `new` |
| `retry` | A failed row to `pending`, clearing the reason |
| `rerun` | Every row to `pending`, except rows a worker holds |
| `reclaim` | An `in_progress` row to `pending`, without waiting for its lease |

All five answer 202 at once and do no work: `/{stage}/status` shows whether a
worker took the rows. An unknown action is FastAPI's 422. `topics` has its
own routes.

`reclaim` cannot tell a dead claim from a live one, so a whole stage needs
`?confirm=true`. See
[The Queue Model](The-Queue-Model#reclaim-and-why-it-asks-to-be-narrowed).

`rerun` on `chunking` and `extraction` answers 409 `questions_rest_on_it`
while released, accepted or reviewed questions rest on the replaced rows.
`?force=true` goes on and rejects them as `source_changed`; none is deleted.

Every verb that queues rows answers with a `run` and writes it onto those
rows. Pass `?run=` to supply one; otherwise one is minted. `stop` names none.

| Stage | Narrows to | Example |
|---|---|---|
| `parsing` | `document` | `POST /parsing/document/{sha256}/start` |
| `chunking` | `document` | `POST /chunking/document/{sha256}/rerun` |
| `extraction` | `document`, `passage` | `POST /extraction/passage/{id}/retry` |
| `questions` | `topic` | `POST /questions/topic/{id}/rerun` |
| `assessment` | `kind` | `POST /assessment/kind/question/start` |

## Filtering and paging

`/documents`, `/passages`, `/facts` and `/questions` take `q` (a
case-insensitive substring), `limit` (1 to 500, default 50) and `offset`
(from 0). The last three also take `document` (one digest), and `/questions`
takes `topic`. `/topics` takes no filter. Each path has its own filters:

| Path | Filters |
|---|---|
| `/documents` | `parse_status` |
| `/passages` | `block_type`, `field` |
| `/facts` | `kind`, `method`, `field` |
| `/questions` | `status`, `answerable`, `passage_scope`, `document_scope`, `topic_scope`, `difficulty`, `planned_difficulty`, `question_type`, `cognitive_level`, `answer_form`, `follows`, `released`, `field` |

`released` narrows `/questions` to the last balanced draw (`false`: all
others). `/questions/quality` and `/questions/export` take the listing's
filter. `block_type` is free text; the OpenAPI document lists the rest.

## Refusals

Every deliberate refusal answers with a stable `code` beside its message:

```json
{ "code": "unknown_document", "detail": "no document with that digest" }
```

| Code | Status | Raised when |
|---|---|---|
| `invalid_digest` | 400 | The path segment is not a SHA-256 |
| `invalid_language` | 400 | The language is not an ISO 639-1 code |
| `invalid_value` | 400 | A narrowed verb's value does not fit its column, or an upload filename holds a NUL byte or lone surrogate |
| `confirm_required` | 400 | `rerun` or `reclaim` over a whole stage, or `DELETE /topics`, without `?confirm=true` |
| `wrong_service` | 400 | A setting belongs to another service |
| `fixed_setting` | 400 | A setting is fixed: read-only, never stored |
| `not_a_choice` | 400 | A value is not one the setting takes |
| `out_of_range` | 400 | A value is outside the bounds, or holds a NUL byte or lone surrogate |
| `would_not_load` | 400 | A stage that loads now would fail with that value |
| `unauthorized` | 401 | A write or any `/settings` request without `API_TOKEN` as `X-API-Token` |
| `cross_site_write` | 403 | A request has `Sec-Fetch-Site: cross-site` or `same-site`, or a write has a foreign `Origin`. `/docs` is exempt |
| `unknown_document`, `unknown_passage`, `unknown_question`, `unknown_topic` | 404 | No such document (digest), passage, question or topic (id) |
| `unknown_fact` | 404 | No fact with that id, on `/lineage` |
| `unknown_scope` | 404 | A stage was narrowed to an unsupported scope |
| `unknown_setting` | 404 | The service has no such setting |
| `no_visualisation` | 404 | No figure drawn for that language |
| `questions_rest_on_it` | 409 | `rerun` on `chunking` or `extraction` over dependent questions, without `?force=true` |
| `already_running` | 409 | `POST /pipeline/run` while a run is going |
| `assessment_cannot_run` | 409 | `POST /assessment/rerun` while `ASSESSMENT_ENABLED` is off or `ASSESSMENT_JUDGE_MODEL` names no model |
| `questions_running` | 409 | `/topics/discover` or `DELETE /topics` while questions are being written |
| `version_moved` | 409 | A settings change targets a version that is no longer current |
| `length_required` | 411 | An upload has no `Content-Length` |
| `too_large` | 413 | An upload is over the size limit |
| `unsupported_type` | 415 | An upload is not a readable document of an accepted type |
| `internal_error` | 500 | Anything unhandled. The body names a trace id; the log holds the error |
| `no_orchestrator` | 503 | `run`, `GET /pipeline/runs` or `PUT /pipeline/automation` with no orchestrator |
| `orchestrator_refused` | 503 | The orchestrator returned an error to those routes |

Some answers have no `code`: a `Host` not in `API_ALLOWED_HOSTS` gets a
plain-text 400, and a malformed query gets FastAPI's own 422. A stage's own
failures are recorded on the row and read through `/{stage}/status`.

Middleware answers `unauthorized` and `cross_site_write` before any route.
`make setup` generates `API_TOKEN` into `.env`. It is shared, not a login, so the API stays on 127.0.0.1. With none set, every write is refused.
Callers that send neither `Sec-Fetch-Site` nor `Origin` (`curl`) pass.

## Worked examples

Upload a file and start parsing:

```bash
curl -H "X-API-Token: $API_TOKEN" -F 'file=@report.pdf' localhost:8000/documents
curl -X POST -H "X-API-Token: $API_TOKEN" localhost:8000/parsing/start
curl -s localhost:8000/parsing/status
```

Change a setting (one bad value refuses the whole `PATCH`):

```bash
curl -s -H "X-API-Token: $API_TOKEN" localhost:8000/settings/topics
curl -s -X PATCH localhost:8000/settings/topics \
  -H "X-API-Token: $API_TOKEN" \
  -H 'content-type: application/json' \
  -d '{"values": {"TOPIC_PASSES": "20"}}'
```

## Limits

The API answers while no worker exists, so the queue fills undrained.
A route added without updating `tests/contract/openapi.json` fails the
contract test. [CLI Reference](CLI-Reference) has the same verbs.

---

*Source:
[`backend/api/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/api/README.md)*
