# The Queue Model

Six stages run off one queue. A stage owns a status column, an error column
and the timestamp of its claim, and supplies only those columns and its work.
Claiming, failing, sweeping, requeueing, draining and the command line are
written once, in `backend/stages/`.

## Nothing starts by itself

A row arrives `new`, which no worker looks at. `start` moves it to `pending`,
the only status a worker claims, and `stop` moves it back.

```
new  ──start──▶  pending  ──claimed──▶  in_progress  ──▶  done
 ▲                   ▲                   │  ▲│
 └──────stop─────────┤                   │  └┘ heartbeat, every 30s
                     │                   ├──▶  failed  ──retry──▶  pending
                     │                   └──beat missed for 5 min──▶ failed
                     └────────reclaim────┘
```

A stage never starts another stage. One of these starts it:

- the Start button on the stage's page
- `POST /{stage}/start`
- a `make` target, such as `make parse-start`
- the [orchestrator](Orchestration), when it is switched on

The orchestrator (`POST /pipeline/run`) and `make corpus` run the stages in
order.

## A stage selects on its own status column and nothing else

Two stages can own different columns of the same `documents` row. Chunking
alone declares `ready`: its `start` and `rerun` queue only documents parsing
has finished, so that `start` skips documents still waiting to be parsed
(`ready = Document.parse_status == Status.PARSED`). `start` and `reset` use
`ready`. It gates queueing, never claiming: a row already `pending` is worked
whatever `ready` says.

| Stage | Queue lives on | Column |
|---|---|---|
| Parsing | `documents` | `parse_status` |
| Chunking | `documents` | `chunk_status` |
| Extraction | `passages` | `extract_status` |
| Topic modelling | `topics` | `status`, on rows with a NULL `topic_index` |
| Question generation | `topics` | `question_status`, on rows with an index |
| Assessment | `assessments` | `assess_status` |

### `topics` carries two queues

A row with a NULL `topic_index` is a request to refit and belongs to topic
modelling. A row that is a topic belongs to question generation, and every
operation on it carries `topic_index IS NOT NULL`.

## The five verbs

Every stage answers the same five, plus `status`, by route, by `make` or by
the CLI. Topic modelling is [the exception](#topic-modelling-is-the-exception).

| Verb | Moves |
|---|---|
| `status` | nothing: reports the queue depth |
| `start` | `new` to `pending`, the rows never asked for |
| `stop` | `pending` to `new`, taking back what has not begun |
| `retry` | a failed row back to `pending`, clearing the reason |
| `rerun` | every row to `pending`, finished ones included, skipping what a worker holds right now |
| `reclaim` | an `in_progress` row back to `pending`, without waiting out its lease |

Over HTTP all five answer 202 and return at once. The worker picks the change
up on its next poll. `--rerun` first checks that the stage's model answers.

### `reclaim`, and why it asks to be narrowed

`retry`, `rerun` and `stop` do not reach a row held by a killed worker. The
lease sweep frees it in five minutes. `reclaim` is for when five minutes is too
long.

`abandon` is the automatic sweep, on a lease. `reclaim` frees a row held by a
killed worker without waiting out the lease.

Its route is `POST /{stage}/{scope}/{value}/reclaim`. The unnarrowed form
needs `?confirm=true`. The route enforces the narrowing, and every write needs
the API token:

```bash
make questions-reclaim TOPIC=473   # one topic, while a worker may be up
make questions-reclaim             # every one the stage holds. Only when it is stopped
```

```bash
curl -X POST -H "X-API-Token: $API_TOKEN" localhost:8000/questions/topic/473/reclaim   # one topic
curl -X POST -H "X-API-Token: $API_TOKEN" localhost:8000/questions/reclaim             # 400, confirm it
curl -X POST -H "X-API-Token: $API_TOKEN" 'localhost:8000/questions/reclaim?confirm=true'
```

Narrow it. Nothing can tell a dead claim from a live one, and two workers on
one row is what the lease prevents. Every stage's command line has `--reclaim`
except topic modelling, whose fit is one request row.

## Claiming

Claiming uses `SELECT … FOR UPDATE SKIP LOCKED`, one row at a time, so two
workers never take the same row. Extraction runs at most two drains, the
number its duplicate lock was measured with:

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
podman compose up -d --scale extract-worker=2
```

The claim is a timestamp, not a row lock. Extraction claims one passage at a
time. A queue claims nothing while the database is behind the code's migration
head.

## Leases, and why every failure is recoverable

A worker refreshes `claimed_at` every `HEARTBEAT_SECONDS` while it holds a
row. The lease is the number of beats that may be missed before a sweep:
five minutes, for every stage. It is not configured.

The next drain of the stage fails a row whose worker died, recording `the
worker did not finish; the run was interrupted`. `retry` returns it to the
queue. A worker whose row was swept and claimed again cannot finish, fail or
refresh it. Raising `LLM_TIMEOUT_SECONDS` cannot make a healthy worker look
abandoned, because it keeps beating.

## Narrowing

Every queue operation takes an optional `within`. A stage declares the
narrowings it accepts, and the route and the command line build theirs through
the same call.

| Stage | Accepts |
|---|---|
| Parsing | `document` |
| Chunking | `document` |
| Extraction | `document`, `passage` |
| Question generation | `topic` |
| Assessment | `kind` |
| Topic modelling | none |

```bash
make parse-start SHA=<sha256>     # one document
make extract-retry PASSAGE=42     # one passage
make questions-start TOPIC=7      # one topic
```

Routes take the same scope: `POST /extraction/passage/42/retry`.

A scope a stage does not accept, or a value its column cannot hold, raises
`Unnarrowable`, with a `code` for the API and a message for the command line:
a 404 `unknown_scope` or a 400 `invalid_value`. On the command line `--only` is also
refused on a bare drain, and on `--rerun` while rows outside it are queued.

## Topic modelling is the exception

It has no `new` rows, no `start` and no `rerun`: every topic is estimated
jointly, so no single topic can be refit. Asking creates the work: `POST /topics/discover`, Fit all on the Topics page,
or `make topics-discover` writes a row with a NULL `topic_index`. A fit that
succeeds replaces the rows of every language it fits. A fit that fails leaves
the working topics in place with the reason beside them.

## Before the first claim

`queue_main` takes two optional callables, both run before anything is
drained.

`preflight` proves the stage can work: for a stage that calls a model, that the
model answers. It raises, and the process stops with nothing taken. `--rerun`
runs it before queueing, so a failing model leaves every stored row as it was.
A watching worker retries instead, backing off from 5 seconds towards 60. The
first refusal is logged in full, repeats are counted every ten minutes, and
recovery gets a line.

`prompts` records what the stage sends, so the version stamped on each row
resolves to its text. It runs after the preflight and never fails a start. A
text rewritten under an unchanged version is warned about and stored. What it
wrote is also published to Phoenix. `make prompts-publish` republishes
everything, for a Phoenix wiped while the rows stayed.

## The worker loop

```
drain the queue  →  sleep WORKER_POLL_SECONDS  →  drain again
```

`SIGTERM` and `SIGINT` make a worker stop claiming and finish the item it holds.
A repeat within 2 s of the first is the same stop and changes nothing. A later
second signal, or the stage's grace after the first (`GRACE_SECONDS`: 90 s for
parsing and chunking, 270 s for stages that call a model), returns the held row
to the queue as pending and exits 75. A watching worker does not exit after a
stop: it waits the poll interval and tries again. It rebuilds its service
between drains when the settings change, running its `preflight` and recording
its prompts again. A failed build claims nothing and is retried after five
seconds, doubling to an hour.

### What a drain exits with

| Exit | Means |
|---|---|
| 0 | Every row was worked |
| 3 | A row failed and the drain went on past it (`--retry` returns it). Or the start was refused before anything was claimed: a split the production profile cannot run, a stored row the catalogue refuses, or a model that does not answer |
| 75 | The drain stopped itself, left what it held in the queue, and wants starting again |

A drain stops itself after five rows in a row fail because the model could not
be reached, when extraction's model answers nothing for half of the last 50
readable passages, and when `SPEND_CAP` is reached. The cases are in
[CLI Reference](CLI-Reference#exit-codes).

## Running a drain on the host

A `make` target runs one drain in the foreground against the containers'
database:

```bash
make extract          # drain once, then stop
make extract-status   # how much is left
```

The drain refuses while that stage's container worker is
running, and prints the command that stops it. With no container engine
answering, it drains.

Container workers build the dataset. Nothing keeps a host run out of the
dataset: a host parse, chunk or extract drain writes the same tables in the
same database, and only `RUN_ID`, when set, tells its rows apart. Do not build
the dataset with a host drain.

## Recalibrating stored confidences

`make confidence-recalibrate` runs [`backend/stages/recalibrate.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/recalibrate.py). After a change to
`QUESTIONS_DUPLICATE_FLOOR` or `EXTRACTION_DUPLICATE_FLOOR`, it re-reads every
stored margin, with the stored overrides applied, and rewrites `gate_scores`
and `confidence` on the questions and the facts.

It calls no model and moves no verdict: `status` and `rejected_reason` stay as
they are (`make questions-reverify` changes verdicts). A second run writes
nothing. It works in batches of 300 without a lock, and a row changed
meanwhile is left for the next run.

A row written before `gate_scores` recorded a direction takes it from
`_REFUSES_HIGH`: `near_duplicate` and `duplicate` refuse a high reading. An
entry marked `opinion`, such as `settles`, has no margin and never enters a
recalculated confidence.

## Configuration

| Setting | What it does |
|---|---|
| `WORKER_POLL_SECONDS` | How long a watching worker sleeps between drains. Fixed: served read-only, never stored |
| `SPEND_CAP` | The most, in USD, one drain spends on model calls. Unset: no cap. Fixed. See [What a drain exits with](#what-a-drain-exits-with) |

## Tests

```sh
poetry run pytest tests/unit/stages tests/integration/database/test_queue.py
```

Unit tests cover the command line and narrowing (`test_cli.py`,
`test_queue_narrowing.py`), the worker loop (`test_worker.py`), recalibration
(`test_recalibrate.py`) and prompt recording and publishing
(`test_prompt_recording.py`, `test_prompt_publishing.py`). Integration tests run
claiming, the lease sweep and the verbs on PostgreSQL (`test_queue.py`,
`test_question_queue.py`), prompt storage (`test_prompt_store.py`), settings
reloading (`test_reloading.py`) and the five verbs over HTTP (`test_stages.py`).

## A stage's failure is never a 500

A failure is recorded against the row and read back through
`/{stage}/status`. A document that failed to parse is a 200 with a reason.

## Common surprises

- A 202 has done nothing yet. `/status` shows whether a worker acted.
- A queue that fills while nothing drains it usually means the stage has no
  container. `make up` creates it.
- Scaling `topic-worker` past one achieves nothing.
- `rerun` skips what a worker holds right now. `reclaim` is the one verb that
  can hand a live worker's row to a second one.
- A `make` drain refuses only while compose reports the stage's worker running.
  With no engine answering, it drains.

## Next

- [CLI Reference](CLI-Reference)
- [API Reference](API-Reference)
- [Scaling](Scaling)

---

*Authoritative source:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)*
