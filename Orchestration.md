# Orchestration

The Dagster code location: one asset per stage, a job, a schedule and two
sensors. It calls the API and nothing else. The UI is at
<http://localhost:3000>.

Dagster decides when a stage runs and never runs one. It posts to the stage
routes and polls `/status` until nothing claimable is left, as the Start
button and the `make` targets do. See [the queue model](The-Queue-Model).
Without `orchestration/` the pipeline runs as before, with nobody deciding.

## The call that comes the other way

`POST /pipeline/run` (the Run button on Documents, or the same call over
HTTP) asks the API to launch the `corpus` job here, so the API holds this
package's address, `DAGSTER_URL`. See
[API Reference](API-Reference#the-corpus-as-one-thing). Without this
directory, `GET /pipeline` answers `available: false` and the Run button is
disabled with a line saying why. Every queue verb keeps working, including
the corpus-wide `start`, `stop` and `retry`.

## The asset graph

```
parsed_documents → passages → facts → topics → questions → assessments
```

Materialising an asset starts that stage and waits for the workers to drain
it. The asset groups are `stage_2_parsing` through `stage_7_assessment`.

Failed rows are an asset check named `nothing_failed`, not an exception: the
reason is recorded against the row, and `retry` moves it. The check on
`assessments`, `judge_agrees_with_the_checker`, never fails: it reports
disagreement. See [The Assessment Phase](The-Assessment-Phase).

## Triggers

| | |
|---|---|
| The `corpus` job | Every stage but the topic fit, in order. Run it from the Dagster UI, `make pipeline`, `make all`, the Run button or `POST /pipeline/run` |
| The `nightly_corpus` schedule | The `corpus` job at 02:00 UTC. Ships stopped |
| The `arrivals` sensor | Polls parsing every minute and requests a run when documents other than the last ones it asked about are `new` and `INGESTION_OPEN` is on. It requests none during a corpus run, while parsing has rows queued or in progress, or after a stopped run. A failed run is requested once more, then it waits for `make pipeline` or the Run button. Ships stopped |
| The `progress` sensor | Polls every stage's `/status` every 30 seconds. It files an `AssetMaterialization` when a stage's worked count rose or its worked rows changed at the same count, and an `AssetCheckEvaluation` when its failed count moved. During a corpus run it files nothing and only moves its cursor. Ships running |

Switch the schedule and the `arrivals` sensor on from Dagster's UI or with
`PUT /pipeline/automation`. `make auto` and `make manual` switch the
`arrivals` sensor alone and fail unless Dagster reports it switched.

`progress` only watches, so it ships running. Without it, work started
outside a Dagster run (`make extract`, `POST /extraction/start`, the Start
button) leaves the asset graph saying "never materialised". The check files
on a move in either direction, so a `retry` turns the asset green again. The
sensor alone requests digests (`/status?digests=true`), because the hash reads
every row.

## One corpus run at a time

`configs/dagster/dagster.yaml` sets `max_concurrent_runs: 1` on a
`QueuedRunCoordinator`, so a second corpus run queues. `POST /pipeline/run`
refuses it with 409, but `make pipeline`, `dagster job launch` and the
Materialize button bypass that route.

## Run ids on rows

Each asset passes its run's id to the stage route it starts (`?run=`), and
the rows that verb queues carry it. When a caller names none, the API mints
an id. `RUN_ID` overrides both.

## No database access

The orchestrator runs in its own image (372 MB, against 3.02 GB for the
backend). It has no `DATABASE_URL` and no object store credentials, and
`tests/smoke/test_compose.py` pins that. Its only database credential is for
its own run storage, the `dagster` database.

## Running it

```bash
make logs-orchestration   # follow the webserver and the daemon
make dagster-dev          # the code location on the host, against the
                          #   containerised PostgreSQL and API
```

## Configuration

From
[`configs/env/orchestration.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/orchestration.env):

| Setting | What it does |
|---|---|
| `ORCHESTRATION_DRAIN_TIMEOUT_SECONDS` | How long an asset waits for a stage to drain. Giving up does not fail the rows |
| `ORCHESTRATION_POLL_SECONDS` | How often an asset polls the API |

Both are finite numbers of seconds, at least 1.

Also used: `BACKEND_URL`, the only address the assets and sensors call, and
`INGESTION_OPEN` from `configs/env/backend.env`, which lets `arrivals` start
a run. The instance is configured in `configs/dagster/`.

## Tests

```sh
poetry run pytest tests/unit/orchestration
```

None of the tests reaches a network.

## Limits

- A timeout is not a failure. An asset that gives up leaves every row where
  it was, and the workers keep draining.
- The `corpus` job ends at `assessments` and draws no release. `make
  questions-balance` draws one, and `make corpus` runs it after `questions`.
- Work that `progress` records is not in the run list. The run id on the rows
  joins it to its logs.
- A run whose process died holds the single slot until run monitoring clears
  it. A run left `STARTED` is failed after 48 hours. Terminating it in
  Dagster's UI is quicker.

## Next

- [The Queue Model](The-Queue-Model)
- [API Reference](API-Reference)
- [Operations](Operations)

---

*Authoritative source:
[`orchestration/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/orchestration/README.md)*
