# Scaling

## What scales, and what does not

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
podman compose up -d --scale extract-worker=2
```

A bare `podman compose` reads only `.env` and fails on the first missing
port, so export `COMPOSE_ENV_FILES` first. `make` passes both files itself.

| Worker | Scales | Because |
|---|---|---|
| `parse-worker` | **yes** | One document per claim, `SKIP LOCKED` |
| `chunk-worker` | **yes** | One document per claim |
| `extract-worker` | **yes, to two replicas, and this is the one worth scaling** | One **passage** per claim, so the work divides evenly. The store judges a passage's facts again under a lock per language and kind, so two drains side by side keep no claim twice: measured with two (0.57 and 0.54 of one drain's time, v0.5.2), and more are not measured, so a deployment runs no more |
| `topic-worker` | technically, pointlessly | A fit is **one row**; only one worker can claim it |
| `assess-worker` | yes, and it is the cheapest | It loads **no encoder at all** — no spaCy, no embedder, no NLI model — so a second container costs a model client and nothing else |
| `question-worker` | yes, with little to divide | One row **per topic**, and how many topics there are follows the corpus through `TOPIC_PASSAGES_PER_TOPIC`, so a small language has few rows to share. The figures for the last run are in [Measurements](Measurements) |

Each claims one row at a time with `FOR UPDATE SKIP LOCKED`, so **two workers
never take the same row.** That is the whole of the story.

## Scale extraction first

It is the stage with the most rows, and a passage costs up to two model
calls, the second only when `EXTRACTION_KINDS` names a digest. Question
generation costs more per row but has one row per topic, so there is less to
divide.
See [Measurements](Measurements).

Parsing is expensive per document but there are far fewer documents.

## The limits you will actually hit

### The served model, not the pipeline

Two extract workers against one Ollama instance means two requests queued at
the model, not twice the throughput. **Scale the model serving too, or
scaling the workers achieves nothing.** On a hosted provider the quota is the
limit: on the Azure quota the reviewed build ran on, two model drains a
database ran without a failed row and six lost 3 of 10 topics to rate limits,
so run at most two and measure before raising it. Since v0.5.2 a drain waits
out a rate limit without spending an attempt.

Watch the **model latency p99** on the **2 · What each stage is doing**
dashboard. A call that runs past `LLM_TIMEOUT_SECONDS` is tried again, up to
`LLM_MAX_ATTEMPTS` times, and then fails its row, so a p99 climbing towards
the timeout is a stage about to fail rows.

### Database connections

Each process opens its **own** pool:

```
DATABASE_POOL_SIZE + DATABASE_POOL_OVERFLOW   = the most one process opens
```

The total across the API and **every** worker has to stay under PostgreSQL's
`max_connections`, and each scaled container is one more process. The values
are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).

Both settings are `fixed` — read before a service could ask a database for
anything, so **changing one needs a restart**.

### Memory, for `question-worker`

It is given **6 GB** because it loads two encoders of about 2.2 GB each: the
embedding weights, and `NLI_MODEL`'s once the entailment pass first runs.

> **The weights are per container, not per lane.** That is the number to
> remember when deciding between more worker containers and more concurrency
> inside one.

Three `question-worker` containers hold three copies of both.

## The first start of `question-worker`

It downloads `EMBEDDING_MODEL` — 2.2 GB — into the `models` volume **before it
claims anything**.

The topics sit `pending` and it looks exactly like nothing is happening.
`make logs` is where it says so. Later starts read the volume and claim
immediately.

**Scaling it on a cold volume means every container downloads at once.** Let
one start first.

## The one that reads like a broken worker

**A stage added since a stack came up has no container until `make up` creates
one.**

The queue fills, `/{stage}/status` reports it, and nothing drains it — which
reads exactly like a broken worker rather than an absent one.

```bash
podman compose ps        # is it even there?
make up                  # create what is missing
```

## Leases, and why scaling does not cause false sweeps

Every claim is timestamped, and the worker holding it **refreshes the
timestamp every 30 seconds** while it works. A claim left unrefreshed for the
lease is swept by the next run of that stage.

| | |
|---|---|
| Heartbeat | every 30 seconds, for the row a worker holds |
| Lease | a flat **five minutes**, the same for every stage: ten missed beats |

No stage sets a lease of its own; the question and assessment queues take
the same five minutes as the rest.

So the lease bounds how long a **dead** worker's row stays claimed, not how
long the work may take. Raising `LLM_TIMEOUT_SECONDS` **never** makes a
healthy worker look abandoned, and each added container beats for its own
row.

## Sharing a queue with a host drain

They do not share one. `make extract` on your host, every `-rerun` and
`topics-discover` **refuse while that stage's container worker is running**,
and print the command that stops it.

The container workers build the dataset; a host drain is for developing a
stage. Nothing keeps a host run out of the dataset: a host parse, chunk or
extract drain writes the same tables in the same database as the workers, and
the refusal checks only that the stage's worker is stopped. Do not build the
dataset with one.

## A rough sizing

For a corpus of a few hundred documents on local hardware:

| | |
|---|---|
| `parse-worker` | 1–2, bounded by CPU |
| `chunk-worker` | 1 — it is fast |
| `extract-worker` | **1–2**: two is what the duplicate lock was measured with |
| `topic-worker` | 1 |
| `question-worker` | 1–2, bounded by memory |

Then check `max_connections` covers the total.

## Reducing what a run costs

Before adding workers, consider spending less:

| | |
|---|---|
| `EXTRACTION_KINDS=atomic` | Drops one model call per passage — roughly halves extraction |
| `QUESTIONS_PER_TOPIC` | **× topic count × 2 calls** is the most question generation can cost. A ceiling: a topic stops early when it runs out of facts |
| `QUESTIONS_FOLLOWUP_SHARE=0` | Removes a pair of calls per thread |
| `QUESTIONS_RETRIES=0` | One attempt per candidate |
| `TOPIC_PASSAGES_PER_TOPIC` | **Raising it is fewer topics**, and so fewer question-generation rows. This, not `TOPIC_NUM_TOPICS`, is the lever: the count is derived from the corpus size and `TOPIC_NUM_TOPICS` is only the ceiling |
| `QA_MODEL`, `NLI_MODEL` | Setting these moves work **off** the served model and into the worker's own process. They cost seconds, not model calls |

```bash
make spend LOG=run.log            # what a finished run cost
make spend-by-shape LOG=run.log   # the same, split by model and judgement
```

`LOG` is required and names a captured text log. For a run happening now,
Grafana's **2 · What each stage is doing** dashboard and Phoenix are where the cost
is. See [Observability](Observability#cost).

## Next

- [Operations](Operations)
- [Observability](Observability)
- [The Queue Model](The-Queue-Model)

---

*Authoritative source:
[`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md)*
