# Scaling

## What scales, and what does not

```bash
podman compose up -d --scale extract-worker=4
```

| Worker | Scales | Because |
|---|---|---|
| `parse-worker` | **yes** | One document per claim, `SKIP LOCKED` |
| `chunk-worker` | **yes** | One document per claim |
| `extract-worker` | **yes, and this is the one worth scaling** | One **passage** per claim, so the work divides evenly |
| `topic-worker` | technically, pointlessly | A fit is **one row**; only one worker can claim it |
| `assess-worker` | yes, and it is the cheapest | It loads **no encoder at all** — no spaCy, no embedder, no NLI model — so a second container costs a model client and nothing else |
| `question-worker` | yes, with little to divide | One row **per topic**, and how many topics there are follows the corpus: at `TOPIC_PASSAGES_PER_TOPIC=40`, a 1400-passage language is 35 rows and a 51-passage one is 2 |

Each claims one row at a time with `FOR UPDATE SKIP LOCKED`, so **two workers
never take the same row.** That is the whole of the story.

## Scale extraction first

It is the stage with the most rows and the most expensive unit of work: one
model call per passage, and a corpus has thousands of passages. See
[Measurements](Measurements).

Parsing is expensive per document but there are far fewer documents.

## The limits you will actually hit

### The served model, not the pipeline

Four extract workers against one Ollama instance means four requests queued at
the model, not four times the throughput. **Scale the model serving too, or
scaling the workers achieves nothing.**

Watch the **model latency p99** on the **2 · What each stage is doing**
dashboard. A p99
climbing towards `LLM_TIMEOUT_SECONDS` is healthy workers about to start
looking abandoned.

### Database connections

Each process opens its **own** pool:

```
DATABASE_POOL_SIZE=5 + DATABASE_POOL_OVERFLOW=5   = up to 10 per process
```

The total across the API and **every** worker has to stay under PostgreSQL's
`max_connections`. Four extract workers plus four others plus the API is
already ninety connections at full stretch.

Both settings are `fixed` — read before a service could ask a database for
anything, so **changing one needs a restart**.

### Memory, for `question-worker`

It is given **6 GB** because it loads 2.2 GB of embedding weights.

> **The weights are per container, not per lane.** That is the number to
> remember when deciding between more worker containers and more concurrency
> inside one.

Three `question-worker` containers is 6.6 GB of weights resident.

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

Every claim is timestamped, and a lease says how long one may go unfinished
before another run sweeps it.

A lease is **derived from what the stage actually costs**, never guessed:

| Stage | Lease |
|---|---|
| Parsing | 4 × `PARSING_TIMEOUT_SECONDS` |
| Chunking | 30 minutes |
| Extraction | from `LLM_TIMEOUT_SECONDS` × `LLM_MAX_ATTEMPTS` |
| Question generation | from `QUESTIONS_PER_TOPIC` × 2 calls |

So raising `LLM_TIMEOUT_SECONDS` **never** makes a healthy worker look
abandoned — the lease follows it.

This is also why a stage may override the **model** but not the timeout: a
stage that could set its own timeout would be a stage whose lease nobody could
derive.

## Sharing a queue with a host drain

`SKIP LOCKED` makes it **safe** for `make extract` on your host and a worker
container to drain the same queue at once, rather than forbidden. They quietly
share the work.

## A rough sizing

For a corpus of a few hundred documents on local hardware:

| | |
|---|---|
| `parse-worker` | 1–2, bounded by CPU |
| `chunk-worker` | 1 — it is fast |
| `extract-worker` | **as many as the model can serve** |
| `topic-worker` | 1 |
| `question-worker` | 1–2, bounded by memory |

Then check `max_connections` covers the total.

## Reducing what a run costs

Before adding workers, consider spending less:

| | |
|---|---|
| `EXTRACTION_KINDS=atomic` | Drops one model call per passage — roughly halves extraction |
| `QUESTIONS_PER_TOPIC` | **× topic count × 2 calls** is what question generation costs. It ships at 120 |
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
