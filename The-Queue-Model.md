# The Queue Model

Six stages run off a queue, and all six run off the **same** queue. A stage
supplies the columns and the work; it supplies no queue mechanics, no argument
parser and no loop.

## Nothing starts by itself

A row arrives `new`, **which no worker looks at**. `start` moves it to
`pending`, which is the only status a worker claims, and `stop` moves it back.

```
new  ──start──▶  pending  ──claimed──▶  in_progress  ──▶  done
 ▲                   ▲                      │
 └──────stop─────────┤                      ├──▶  failed  ──retry──▶  pending
                     │                      └──beat missed──▶    failed
                     └────────reclaim───────┘
```

**A stage never sets another stage going.** The previous stage finishing
leaves a row `new`, and somebody decides it should run:

- the Start button on that stage's page
- the route — `POST /{stage}/start`
- a `make` target — `make parse-start`
- the [orchestrator](Orchestration), if you switch it on

A stack that starts running the pipeline the moment it comes up is one nobody
chose.

## A stage selects on its own status column and nothing else

Chunking never claims on `parse_status`. That is the whole contract between
two stages that own different columns of the same `documents` row.

The one thing read beside it is `ready`, and chunking is the only stage
that declares one: its `start` and `rerun` queue only documents parsing has
finished. It says which rows may enter the queue, never which a worker may
take.

| Stage | Queue lives on | Column |
|---|---|---|
| Parsing | `documents` | `parse_status` |
| Chunking | `documents` | `chunk_status` |
| Extraction | `passages` | `extract_status` |
| Topic modelling | `topics` | `status`, on rows with a NULL `topic_index` |
| Question generation | `topics` | `question_status`, on rows with an index |
| Assessment | `assessments` | `assess_status` |

### `topics` carries two queues

A row with a **NULL `topic_index`** is a request to refit, and belongs to
topic modelling. A row that **is** a topic belongs to question generation.
The table is both the queue and the result.

Every operation on the second carries `topic_index IS NOT NULL` — without it
`start` would queue the asking as though it were a subject, and the two
workers would fight over one row.

## The five verbs

Every stage answers the same five, and `status` beside them, and each is the
same operation whether you reach it by route, by `make`, or by the CLI.
Topic modelling is [the exception](#topic-modelling-is-the-exception).

| Verb | Moves |
|---|---|
| `status` | nothing — reports the queue depth |
| `start` | `new` → `pending`, the rows never asked for |
| `stop` | `pending` → `new`, taking back what has not begun |
| `retry` | a failed row back to `pending`, clearing the reason |
| `rerun` | every row to `pending`, finished ones included, **skipping what a worker holds right now** |
| `reclaim` | an `in_progress` row back to `pending`, without waiting out its lease |

All five answer **202** and return at once over HTTP. **None of them does
the work.** The worker picks them up on its next poll.

From the command line, `--rerun` first checks that the stage's model
answers, so a model that will not answer leaves every stored row as it was.

### `reclaim`, and why it asks to be narrowed

It fills the gap between the other recovery verbs. `retry` takes the failed,
`rerun` explicitly skips what a worker holds, and `stop` takes back only what
has not begun — so **a worker killed mid-row is the one case none of them
reaches**. Before the heartbeat below, that row stayed unreachable for as
long as the whole worst case the work might have taken.

The automatic version is the lease sweep, and it stays the normal one: a
row a *live* worker holds must not be given to a second. `reclaim` is the
deliberate one, and it is worth having separately because **a person knows
the worker is gone and the lease cannot**. A killed worker loses its rows
to the sweep in five minutes, so this verb is for when five minutes is too
long to wait.

It has a route as well — `POST /{stage}/{scope}/{value}/reclaim`, with
`?confirm=true` needed for the unnarrowed form:

```bash
make questions-reclaim TOPIC=473   # one topic, while a worker may be up
make questions-reclaim             # every one the stage holds. Only when it is stopped
```

**Narrow it.** Nothing can tell a dead claim from a live one, and two
workers on one row is what the lease exists to prevent. Every stage's command
line has `--reclaim` except topic modelling, whose fit is one request row.

## Claiming

`SELECT … FOR UPDATE SKIP LOCKED`, one row at a time. Two workers never take
the same row, which is the whole of the horizontal-scaling story; extraction
runs at most two, the number its duplicate lock was measured with:

```bash
podman compose up -d --scale extract-worker=2
```

The claim is **timestamped rather than held as a row lock**, because the work
that follows runs for minutes and a held transaction that long is a problem of
its own.

A queue **claims nothing while the database is not at the code's migration
head**, and says so once.

Extraction claims **one passage at a time, not one document**, so the work
divides evenly between workers and a passage nobody can read fails only
itself.

## Leases, and why every failure is recoverable

Every claim is timestamped, and the worker **refreshes that timestamp every
`HEARTBEAT_SECONDS` for as long as it holds the row** — so the work may take
as long as it takes, and the lease answers the only question a sweep needs
answered: is anyone still on it? A row a worker died holding is **failed by
the next drain of that stage**, with

> the worker did not finish; the run was interrupted

recorded against it, rather than being left claimed and invisible. `retry`
then returns it to the queue.

A worker whose row was swept and claimed again **cannot finish, fail or
refresh it**: each checks the claim time it wrote.

**There is no state a row can reach that nothing can move it out of.**

### One lease for every stage, because it no longer measures the work

The lease counts **missed heartbeats**, not elapsed work — five minutes, or
ten beats. It is neither configured nor derived, and it is the same for a
stage whose unit is one passage and a stage whose unit is a whole topic.

`claimed_at` used to record only when work started, so a sweep could ask
nothing better than "could this still be running?" — and the honest answer is
the worst case the stage might cost. Each stage derived its own from its
settings, and question generation's came to days. That bound the wrong thing:
it was also how long a killed worker's topic stayed unreachable.

Beating asks "is anyone still on it?" instead, which one small constant
answers for every stage. Raising `LLM_TIMEOUT_SECONDS` cannot make a healthy
worker look abandoned, because a healthy worker is still beating.

## Narrowing

Every queue operation takes an optional `within`, which narrows it to part of
the queue instead of all of it. A stage declares which narrowings it accepts;
the route and the command line both build theirs through the same call, so
neither learns a column name.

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

```
POST /extraction/passage/42/retry
POST /parsing/document/{sha256}/start
```

Narrowing is a `WHERE` on the stage's own table and nothing more, so a
narrowed verb and a whole-queue one cannot disagree about what they do.

A scope a stage does not accept is a 404 `unknown_scope`; a value its column
cannot hold is a 400 `invalid_value`. Both are one exception internally,
carrying a code for the API and a message for the terminal.

On the command line `--only` is also refused with nothing to narrow — on a
bare drain, which takes the whole queue — and on a `--rerun` while rows
outside it are queued, because the drain after the rerun would take them
too.

## Topic modelling is the exception

It has **no `new` rows and so no `start`**, and no `rerun`.

Every topic is estimated jointly over one vocabulary, so no topic can be
rediscovered on its own, and a new document does not make one topic stale —
**it makes all of them stale**. There is no single topic to start, stop or
refit, and no scope to narrow to.

**Asking is what creates the work**: `POST /topics/discover`, **Fit all** on
the Topics page, or `make topics-discover` writes a row with a NULL
`topic_index`. A fit that succeeds replaces the rows of every language it
fits; a fit that fails leaves
the working topics in place with the reason beside them.

## The worker loop

```
drain the queue  →  sleep WORKER_POLL_SECONDS  →  drain again
```

A poll rather than `LISTEN`/`NOTIFY`: at this interval an idle worker costs
one cheap query every few seconds, and `NOTIFY` on the status column is the
upgrade if that ever matters. It is marked `ponytail:` in the code with that
upgrade path named.

`SIGTERM` and `SIGINT` are caught: the worker **finishes the item it holds and
then stops**, rather than abandoning a claim a sweep would have to clean up.
The wait between polls is an `Event`, so a worker asleep between polls wakes
at once instead of serving out its interval.

A watching worker **rebuilds its service when the settings change**. The check
sits between drains, where nothing is claimed, so a change is picked up on the
row claimed next and never halfway through one.

## Running a drain on your host

A `make` target runs **one drain in the foreground, against the same
database** the containerised workers use:

```bash
make extract          # drain once, then stop
make extract-status   # how much is left
```

That is what you want while developing a stage: the traceback is in your
terminal, not in a container's log, and Ctrl-C stops it. It is the same code
the worker runs — there is no second path.

It **refuses while that stage's container worker is running**, and prints
the command that stops it; with no container engine answering it cannot
tell, and drains. The container workers build the dataset. Nothing keeps a
host parse, chunk or extract run out of it: each writes the same tables in the
same database, so do not build the dataset with one.

## A stage's failure is never a 500

It is recorded against the row and read back through `/{stage}/status`. A
document that failed to parse is a **200 with a reason in it**.

## Common surprises

- **A 202 has done nothing yet.** It moved rows. `/status` is the only thing
  that says whether a worker has acted on them.
- **`rerun` skips what a worker holds right now.** It is not a way to
  interrupt a running conversion.
- **A queue that fills with nothing draining it** usually means that stage has
  no container — a stage added since the stack came up has none until
  `make up` creates one. It reads exactly like a broken worker.
- **Scaling `topic-worker` past one achieves nothing.** A fit is one request
  row and only one worker can claim it.

## Next

- [CLI Reference](CLI-Reference) — the flags behind every verb
- [API Reference](API-Reference) — the routes
- [Scaling](Scaling)

---

*Authoritative source:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)*
