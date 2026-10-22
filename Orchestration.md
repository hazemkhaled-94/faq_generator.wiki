# Orchestration

Dagster: one asset per stage, a job, a schedule and two sensors.

**The API calls in now too.** `POST /pipeline/run` and the Run button on
the Documents page ask this package for a run, because running the corpus
means waiting for one stage to drain before starting the next and no
request can hold that wait. `DAGSTER_URL` is the address the api uses; with
it unset the whole surface degrades rather than fails. See
[API Reference](API-Reference#the-corpus-as-one-thing).

Dagster is the "somebody" [the queue model](The-Queue-Model) reserves a slot
for. It **decides when a stage should run and never runs one**: it posts to
the stage routes and polls `/status` until nothing claimable is left — the
same surface the Start button and the `make` targets use.

> `orchestration/` is **additive**. Delete it and the pipeline runs exactly as
> before, with nobody deciding for it.

UI at <http://localhost:3000>.

## The asset graph

One asset per stage, chained in the order a document moves:

```
parsed_documents → passages → facts → topics → questions → assessments
```

`assessments` is last, and is the one asset whose check
(`judge_agrees_with_the_checker`) **never fails**: it reports the
disagreement rather than acting on it. See
[The Assessment Phase](The-Assessment-Phase).

Materialising one **starts that stage and waits for the workers to drain it**.

Each asset reads its run's id from the run and passes it to the stage route
it starts, so the rows a Dagster run produced carry **that run's** id, and
`GET /lineage` leads from a fact back to it.

### Failed rows are an asset check, not an exception

A failed row is **not a failed run** — the rest of the corpus went through,
the reason is recorded against the row, and `retry` is what moves it.

Raising would stop every later stage **because one document of four hundred
was a scanned image.**

One builder makes every stage's failed-rows check, `nothing_failed`, the
topics asset's included.

`topics` is written out separately rather than built by the factory, because a
fit is **asked for** rather than begun: there are no `new` rows to start.

`questions` is the slowest asset by a distance, and the one most likely to
reach `ORCHESTRATION_DRAIN_TIMEOUT_SECONDS`.

## Three ways to set it going — all off until asked

| | |
|---|---|
| The **`corpus` job** | Every stage **but the topic fit**, in order. Run it by hand from the UI, from `make pipeline` or `make all`, from the Run button, or from `POST /pipeline/run` |
| The **`nightly_corpus` schedule** | The `corpus` job at **02:00 UTC**, so it fits no topics |
| The **`arrivals` sensor** | Polls parsing every minute and requests a run when documents other than the ones it last asked about are sitting `new` and `INGESTION_OPEN` is on. It requests none while a corpus run is going, while parsing has rows queued or in progress, or after a stopped run. A run that failed is asked for once more; after a second failure on the same documents it waits for `make pipeline` or the Run button, until new documents arrive or the queue empties (since v0.4.5). **This is what makes the pipeline unattended** |

**The schedule and the sensor both ship stopped**, and are switched on in the
UI or through `PUT /pipeline/automation`. `make auto` and `make manual`
switch the sensor alone, and fail unless Dagster reports it switched.

> A stack that starts running the pipeline the moment it comes up is one
> nobody chose.

`make up` starts the webserver and the daemon with everything else. Starting
them costs nothing on its own: both triggers ship stopped, so the webserver
serves an asset graph and the daemon ticks only the watching sensor below
until one is switched on.

## A fourth that only watches, and ships running

| | |
|---|---|
| The **`progress` sensor** | Polls every stage's `/status` every 30 seconds and files an `AssetMaterialization` when a stage's worked count has risen or its worked rows are other rows at the same count, and an `AssetCheckEvaluation` when its failed count has moved. **While a corpus run is going it files nothing** and only moves its cursor: the run's own assets record that work |

Without it Dagster saw only its **own** runs. Every other way of setting a
stage going — `make extract`, `POST /extraction/start`, the Start button, a
worker draining a queue somebody else filled — moved rows and left the asset
graph saying "never materialised", which is the one reading of that graph
nobody should have to qualify.

So an asset is no longer only a trigger. **What Dagster shows is the
pipeline, not the subset of it Dagster ran.**

This one ships **running**, unlike the other three, and the difference is
the point: those three *decide that work should happen*, and a deployment
should opt into that. This one only watches, and **a watcher nobody
switched on is a graph that is quietly wrong**.

Its cursor holds the last worked and failed counts per stage and the
`/status` digests of the worked rows, so a tick that finds none of them
moved reports nothing. The first tick after an empty cursor records
every stage that has produced or failed anything — which is how a graph
that has been running for weeks without this catches up in one poll.

## Why the stages did not move into Dagster

Deliberate.

The watch loop, the lease sweep and `FOR UPDATE SKIP LOCKED` are the execution
model **and they work**. Moving the stages into Dagster ops would have thrown
all three away in exchange for putting a **long model call inside an op**.

## It cannot reach the database

It runs in an image of its own — **372 MB** against the backend image's
3.02 GB — because it makes HTTP calls and needs neither torch nor spaCy nor a
model.

It is given **no `DATABASE_URL` and no object store credentials**, and
`tests/smoke/test_compose.py` pins that. The database credential it does
hold is for its own run storage, the `dagster` database.

> A process that cannot reach the application tables **cannot grow a second
> way of moving a row** that disagrees with the other three.

The corollary: **the orchestrator cannot fix a row.** `retry` is a route call
like everything else it does.

## Running it

```bash
make logs-orchestration   # follow the webserver and the daemon
make dagster-dev          # the same code location on the host,
                          #   against the containerised PostgreSQL and API
```

## Configuration

From `configs/env/orchestration.env`, which is in git:

| Setting | What it does |
|---|---|
| `ORCHESTRATION_DRAIN_TIMEOUT_SECONDS` | How long an asset waits for a stage to drain. **Giving up is not failing the rows** |
| `ORCHESTRATION_POLL_SECONDS` | How often it asks, so a real pause between two polls |

Both are finite numbers of seconds, at least 1: the code location refuses to
load with `nan`, an infinity, a negative or anything under a second, which
would never time a drain out, fail an asset mid-run, or poll the API without
pause (since v0.4.5).

The values are in
[`configs/env/orchestration.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/orchestration.env).

Plus `BACKEND_URL`, the only address its assets and sensors call, and
`INGESTION_OPEN` from `configs/env/backend.env`: whether `arrivals` may start
a run at all. Off, it starts none, so it undoes no Stop. The containers also
hold their run-storage database's address and the trace collector's.

The instance and its one code location are configured in `configs/dagster/` —
`dagster.yaml` for run storage (in the `dagster` database) and
`workspace.yaml` naming the code location.

## Tools

| Tool | Why this one |
|---|---|
| **Dagster** | Assets, checks, a schedule and sensors, with a UI and a run history, in one dependency |
| **requests** | The stage routes. **The only thing this package talks to** |
| **telemetry** | The same logging and tracing every other process installs, so its lines land in the same index under the same field names and its spans join the trace the API continues |

## Tests

```sh
poetry run pytest tests/unit/orchestration
```

| File | Covers |
|---|---|
| `test_definitions.py` | The code location as Dagster loads it: the assets, the job and the fit it leaves out, **that both triggers ship stopped**, and that the instance caps the corpus at one run |
| `test_assets.py` | What the asset and check bodies report, against a stand-in backend |
| `test_orchestration_client.py` | The stage routes as the orchestrator reads them, and the run it carries into them |
| `test_sensor.py` | When it decides the pipeline should start, and what it records for the work it did not |
| `tests/smoke/test_compose.py` | That it holds **no credential for the application database or the object store** |

None of these reaches a network.

## Known edges

- **A timeout is not a failure.** An asset that gives up waiting leaves every
  row exactly where it was; the workers carry on draining.
- **A failed row does not fail the run.** It is an asset check.
- **The two triggers ship stopped and stay stopped across a restart** until
  somebody switches them on in the UI. `progress` is the exception and
  ships running: it starts nothing.
- **A materialisation no longer means Dagster ran it.** Outside a corpus
  run, `progress` files one for work any surface set going, which is the
  point — the graph is a record of the pipeline rather than of this
  orchestrator.
- **A second corpus run waits rather than racing.** `max_concurrent_runs: 1`
  queues it. `POST /pipeline/run` refuses it with a 409, holding an
  advisory lock from that check through the launch.
- **A run draws no release.** The `corpus` job ends at `assessments`;
  `make questions-balance` draws one.
- **Deleting this directory changes nothing about the pipeline.**
- **The orchestrator cannot fix a row.** No access to the application
  database, by design.

## Next

- [The Queue Model](The-Queue-Model) — the surface it calls
- [API Reference](API-Reference)
- [Operations](Operations)

---

*Authoritative source:
[`orchestration/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/orchestration/README.md)*
