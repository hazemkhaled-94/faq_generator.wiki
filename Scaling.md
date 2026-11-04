# Scaling

Which workers scale, what limits them and how to spend less per run.

## What scales

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
podman compose up -d --scale extract-worker=2
```

A bare `podman compose` reads only `.env` and fails on the first missing port,
so export `COMPOSE_ENV_FILES` first. `make` passes both files itself.

| Worker | Scales | Reason |
|---|---|---|
| `parse-worker`, `chunk-worker` | yes | One document per claim, `SKIP LOCKED` |
| `extract-worker` | yes, to two replicas | One passage per claim. The store judges a passage's facts again under a lock per language and kind, so two drains keep no claim twice (0.57 and 0.54 of one drain's time). More are not measured |
| `topic-worker` | no gain | A fit is one row |
| `assess-worker` | yes, cheapest | It loads no encoder |
| `question-worker` | yes, little to divide | One row per topic, and the topic count follows the corpus through `TOPIC_PASSAGES_PER_TOPIC`. [Measurements](Measurements) has the last run's figures |

Each worker claims one row at a time with `FOR UPDATE SKIP LOCKED`, so two
workers never take the same row. Scale extraction first: it has the most rows.

## Limits

### The served model

Two extract workers against one Ollama instance queue two requests at the
model: scale the model serving too. On a hosted provider the quota is the
limit. On the Azure quota the reviewed build ran on, two model drains a
database ran without a failed row and six lost 3 of 10 topics to rate limits.
Run at most two and measure before raising the number.

Watch the model latency p99 on the **2 · What each stage is doing** dashboard:
a call past `LLM_TIMEOUT_SECONDS` is retried up to `LLM_MAX_ATTEMPTS` times,
then fails its row.

### Database connections

Each process opens at most `DATABASE_POOL_SIZE + DATABASE_POOL_OVERFLOW`
connections (set in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env),
`fixed`, so a change needs a restart). The total across the API and every
worker, scaled containers included, must stay under PostgreSQL's
`max_connections`.

### Memory of `question-worker`

The 6 GB limit covers two encoders of about 2.2 GB each: the embedding
weights, and the `NLI_MODEL` weights once the entailment pass first runs. The
weights are per container, not per lane, so three containers hold three
copies.

On its first start the worker downloads `EMBEDDING_MODEL` (2.2 GB) into the
`models` volume before it claims anything, and the topics stay `pending`. On a
cold volume, start one container first, because every container downloads at
once.

### A stage without a container

A stage added after a stack came up has no container until `make up` creates
one, so its queue fills and nothing drains it.

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
podman compose ps        # is it there?
make up                  # create what is missing
```

## Leases

A worker refreshes its claim every 30 seconds. The next run of the stage
sweeps a claim left unrefreshed for the lease, a flat five minutes for every
stage. The lease bounds how long a dead worker's row stays claimed, not how
long work may take.

## Host drains

`make extract`, every `-rerun` and `topics-discover` refuse while that stage's
container worker runs, and print the command that stops it. A host drain is
for developing a stage and writes the same tables in the same database as the
workers, so nothing keeps its rows out of the dataset.

## Rough sizing

For a few hundred documents on local hardware: `parse-worker` 1 to 2 (CPU),
`chunk-worker` 1, `extract-worker` 1 to 2, `topic-worker` 1, `question-worker`
1 to 2 (memory).

## Reducing what a run costs

| Setting | Effect |
|---|---|
| `EXTRACTION_KINDS=atomic` | Drops one model call per passage, roughly halving extraction |
| `QUESTIONS_PER_TOPIC` | Topic count × this × 2 calls is the most question generation can cost |
| `QUESTIONS_FOLLOWUP_SHARE=0` | Removes a pair of calls per thread |
| `QUESTIONS_RETRIES=0` | One attempt per candidate |
| `TOPIC_PASSAGES_PER_TOPIC` | Raising it gives fewer topics and so fewer question rows. `TOPIC_NUM_TOPICS` is only the ceiling |
| `QA_MODEL`, `NLI_MODEL` | Move work off the served model into the worker's process (seconds, not model calls) |

```bash
make spend LOG=run.log            # what a finished run cost
make spend-by-shape LOG=run.log   # the same, split by model and judgement
```

`LOG` is required and names a captured text log. For a run in progress, see
[Observability](Observability#cost).

## Next

- [Operations](Operations)
- [Observability](Observability)
- [The Queue Model](The-Queue-Model)

---

*Authoritative source:
[`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md)*
