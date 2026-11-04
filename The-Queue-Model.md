# The Queue Model

Six stages run off one queue. A stage supplies its columns and its work. It
supplies no queue mechanics, argument parser or loop.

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

## A stage selects on its own status column and nothing else

Two stages can own different columns of the same `documents` row. Chunking
alone declares `ready`: its `start` and `rerun` queue only documents parsing
has finished. `ready` gates queueing, never claiming.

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

Its route is `POST /{stage}/{scope}/{value}/reclaim`. The unnarrowed form
needs `?confirm=true`.

```bash
make questions-reclaim TOPIC=473   # one topic, while a worker may be up
make questions-reclaim             # every one the stage holds. Only when it is stopped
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

A scope a stage does not accept is a 404 `unknown_scope`. A value its column
cannot hold is a 400 `invalid_value`. On the command line `--only` is also
refused on a bare drain, and on `--rerun` while rows outside it are queued.

## Topic modelling is the exception

It has no `new` rows, no `start` and no `rerun`: every topic is estimated
jointly, so no single topic can be refit. Asking creates the work: `POST /topics/discover`, Fit all on the Topics page,
or `make topics-discover` writes a row with a NULL `topic_index`. A fit that
succeeds replaces the rows of every language it fits. A fit that fails leaves
the working topics in place with the reason beside them.

## The worker loop

```
drain the queue  →  sleep WORKER_POLL_SECONDS  →  drain again
```

`SIGTERM` and `SIGINT` make a worker finish the item it holds and stop. A
second signal, or the stage's grace after the first, returns the held row to
the queue and exits 75. A watching worker rebuilds its service between drains
when the settings change.

### What a drain exits with

| Exit | Means |
|---|---|
| 0 | Every row was worked |
| 3 | A row failed, or the start was refused before anything was claimed |
| 75 | The drain stopped itself and left what it held in the queue |

A drain stops itself after five rows in a row fail because the model could not
be reached, when extraction's model answers nothing for half of the last 50
readable passages, and when `SPEND_CAP` is reached. See the
[stages README](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md#what-a-drain-exits-with).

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

## A stage's failure is never a 500

A failure is recorded against the row and read back through
`/{stage}/status`. A document that failed to parse is a 200 with a reason.

## Common surprises

- A 202 has done nothing yet. `/status` shows whether a worker acted.
- A queue that fills while nothing drains it usually means the stage has no
  container. `make up` creates it.
- Scaling `topic-worker` past one achieves nothing.

## Next

- [CLI Reference](CLI-Reference)
- [API Reference](API-Reference)
- [Scaling](Scaling)

---

*Authoritative source:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)*
