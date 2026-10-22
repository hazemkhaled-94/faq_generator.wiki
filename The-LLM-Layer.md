# The LLM Layer

The served model, shared by the four stages that call one:
[extraction](Stage-Extraction) reads passages with it,
[topic modelling](Stage-Topic-Modelling) names topics with it,
[question generation](Stage-Question-Generation) writes and verifies with it,
and the assessment phase judges with it.

**One set of values for all four**, because two settings for one served model
is how the two come to disagree.

> Importing the client loads litellm. **Nothing outside a worker should name
> it** — the API process loads none of it, and a static test pins that.

## An answer in a shape, not prose to parse

Every call asks for a **typed object**. `instructor` wraps `litellm` and
validates the answer against a Pydantic model, so a stage receives a structure
or an exception — **never a string it has to pick apart**.

The Pydantic field descriptions are **part of the prompt**.

`LLM_STRUCTURED_MODE` is how that shape is asked for. `JSON_SCHEMA` is what
a local runtime supports; a hosted provider may want `TOOLS`. Getting it
wrong is an error at the first call, not a slow degradation.

## Retries

**Retried here and nowhere else**, up to `LLM_MAX_ATTEMPTS` attempts:

- a connection error
- a timeout
- an internal server error
- a service-unavailable
- a rate limit
- an answer that would not validate

litellm, the provider's SDK and instructor are asked for no retries of their
own, so an attempt is one billed call and `LLM_MAX_ATTEMPTS` is every call an
answer may cost. An authentication failure, an unknown model or a malformed
schema is none of those and is **raised at once**.

### A filtered answer is a refusal

A prompt the provider's content policy refuses, and an answer it withholds
with `finish_reason` `content_filter`, are asked **once** and raised as a
refusal: the same prompt is filtered again. The question writer skips that
one slot rather than failing the topic.

### A rate limit waits as long as its `Retry-After` asks

A hosted provider answers **429 with a `Retry-After` of twenty to sixty
seconds**, and an exponential backoff would spend every attempt inside three.
So a 429 naming its seconds waits that long, two minutes at most, read off
the 429 wherever it sits behind instructor's own exception; every other
failure, and a 429 that names no seconds, backs off exponentially.

> A rate limit spends an attempt, like any other failure.

## What a stage may override, and what it may not

A stage may name a **different model** and nothing else:

```ini
EXTRACTION_MODEL=...
TOPIC_MODEL=...
QUESTIONS_MODEL=...
```

Each means `LLM_MODEL` when it is absent. `TOPIC_MODEL` ships naming a
smaller one, because naming a topic is a short prompt over a term list and a
handful of excerpts.

**Three more name a model for one judgement rather than for a stage** —
`EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` and
`QUESTIONS_VERIFIER_MODEL`. What each of them costs is not what a run costs,
which is why there is a target for it:

```bash
make spend-by-shape LOG=run.log
```

It splits the same numbers by the model that answered and the **shape** it
was asked for — the Pydantic class the call had to return. That is the
number to read after moving one judgement to another model.

**The address follows the provider.** litellm reads a model id's prefix to
pick the provider, so a stage naming `ollama_chat/…` while `LLM_BASE_URL`
points at Azure would send an Ollama request to Azure and be answered with a
404. So a cross-provider override moves the address, in both directions: an
`ollama*` model is sent to `OLLAMA_BASE_URL`, and a hosted one named while
`LLM_BASE_URL` is that Ollama address goes to the provider's own. A model of
the provider already configured keeps the shared address.

The mode and the patience stay `LLM_*`, one value for every stage.

`ASSESSMENT_JUDGE_MODEL` names the judge and never means `LLM_MODEL`: unset,
nothing is judged.

`QUESTIONS_VERIFIER_MODEL` is a different thing: a **second** model that
checks the first one's work. See
[What Is A Question](What-Is-A-Question#the-round-trip).

## The host and the containers run different models

`LLM_MODEL` is what a **host** command calls. The containers get
`LLM_CONTAINER_MODEL`, an Ollama model they reach at `OLLAMA_CONTAINER_URL`,
and compose **refuses to start without either**.

The two are separate because **some credentials exist only where a person
is** — an interactive cloud login, a key in a login keychain — and a
container holds none of them. A container given a hosted model it has no
credential for does not restart: its worker waits in place, claims nothing,
and logs that it cannot reach its model, again every ten minutes, until the
model answers.

So the containers call an Ollama model and the host calls whichever it can
authenticate to. The two **never drain one stage's queue at once**: a host
drain refuses while that stage's container worker runs. The container workers
build the dataset; a host drain is for developing a stage. Nothing keeps a
host run out of the dataset: a host parse, chunk or extract drain writes the
same tables in the same database as the workers, and the refusal checks only
that the stage's worker is stopped. Do not build the dataset with one.
Comparing two models means running them over the *same* rows under two
`RUN_ID`s — see
[Evaluation Harness](Evaluation-Harness#comparing-two-pipeline-runs).

`QUESTIONS_VERIFIER_CONTAINER_MODEL` is the verifier as the containers see
it, an Ollama model too; unset, the containers' writer checks its own
questions. `make doctor` refuses either container model when it is not an
`ollama*` one. The judge is set apart: `ASSESSMENT_JUDGE_CONTAINER_MODEL` may
name a hosted model, which `provider.env` authenticates, and unset the
worker judges nothing.

## A worker proves the model before it claims anything

An unknown model id, an unreachable address, a missing credential and a
structured mode the provider will not accept **all fail the same way**: at
the first call. On a real run that is hours in, with a queue of failed rows
behind it.

So a worker makes that call itself, once, before it claims. A process that
cannot call its model **does not take work** — the alternative is a stage
draining its queue into `failed` one expensive timeout at a time while the
container reports itself up.

A watching worker **waits** rather than dying: it backs off from 5 seconds
towards 60 and starts when the model answers, so a stack that came up
before its model did recovers on its own.

`make doctor` is the same check, run by hand. Topic modelling runs it only
when a naming model is configured — an absent one is a choice there, and
the fit falls back to the topics' own terms.

## Changing provider

The model id's **prefix picks the provider** — LiteLLM's convention.
Everything else is credentials, and those go in `configs/env/provider.env`,
which is **not in git**:

```ini
LLM_MODEL=ollama_chat/gemma4:31b        # a local Ollama
LLM_MODEL=azure/gpt-4o                  # Entra ID tokens, via azure-identity
LLM_MODEL=bedrock/anthropic.claude-...  # AWS_ACCESS_KEY_ID and friends
```

The architecture supports local serving through Ollama; the measured run
used hosted models, which [Measurements](Measurements) names.

`provider.env` is written by `make setup` from `provider.env.example`.
Compose hands it to the four workers that call a model and to nothing else,
and the Makefile sources it for a host command. **It is optional and absent
for a plain Ollama** — its absence is not an error.

### What does not move

The local encoders — `EMBEDDING_MODEL`, `NLI_MODEL`, `QA_MODEL` — and the
spaCy pipelines `NLP_MODELS` names run **locally, in the worker**, whatever
`LLM_MODEL` names. A hosted provider serves the writer and the verifier and
has nothing to do with them. See
[Stage: Question Generation](Stage-Question-Generation#the-embedding-model).

## Cost and latency

Every call is logged with its duration, its token counts and, where litellm
has a price for the model, what it cost. **Every attempt is counted**, a
failed one's too: an answer that came on the third attempt is logged with the
tokens of all three, and one that never came is logged with what its attempts
cost on the line saying it did not answer. A model missing from its price list
is logged with no cost, and the answer is kept.

```bash
make spend LOG=run.log                    # totals from a captured log
make spend LOG=run.log SINCE=2026-09-19   # one day of it
make spend-by-shape LOG=run.log           # split by model and judgement
```

**The model is the bottleneck, not the pipeline.** [Measurements](Measurements)
carries the last run's per-stage latency and spend.

The panel worth watching during a long run is the **model latency p99** on the
**2 · What each stage is doing** dashboard. A call that runs past
`LLM_TIMEOUT_SECONDS` is tried again, up to `LLM_MAX_ATTEMPTS` times, and then
fails its row, so a p99 climbing towards the timeout is a stage about to fail
rows.

### Saving calls before they happen

The cheapest model call is one that is never made. A passage whose sentences
carry **no finite verb** — a heading, a caption, a navigation line — is
skipped before the call rather than sent and rejected afterwards. See
[Stage: Extraction](Stage-Extraction#step-2--skip-what-asserts-nothing).

## What each stage asks for

| Stage | Calls | Per |
|---|---|---|
| Extraction | the claims reader | passage (unless skipped) |
| Extraction | the digest reader | passage carrying ≥ 2 claims and at least `EXTRACTION_DIGEST_MIN_CHARS` long — **one call gives both summary and outline** |
| Extraction | the bridge reader | group, on a separate pass |
| Topic modelling | the labeller | unnamed topic. **Optional** |
| Question generation | the writer | candidate |
| Question generation | the phrasing judge | candidate whose wording a rule has not settled, when it is not the writer |
| Question generation | the verifier | candidate reaching the round trip |
| Assessment | the judge | metric, of each artefact enrolled. **Optional**: unset, nothing is judged |

A **table** is read by a deterministic cell reader with **no model involved**.

## Configuration

The values are in the file named beside each:
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env),
or `.env`, one deployment's copy of
[`.env.example`](https://github.com/hazemkhaled-94/qa_generator/blob/main/.env.example),
which is not in git.

| Setting | Where | What it does |
|---|---|---|
| `LLM_MODEL` | `.env` | LiteLLM model id; the prefix picks the provider |
| `LLM_BASE_URL` | `.env` | Where that model is served |
| `LLM_STRUCTURED_MODE` | `backend.env` | How a typed answer is asked for |
| `LLM_TEMPERATURE` | `backend.env` | How far a re-run's answers may move from the last one's |
| `LLM_TIMEOUT_SECONDS` | `backend.env` | How long one call may take. Size it against the slowest call in [Measurements](Measurements). **Raise it for a larger model** |
| `LLM_MAX_ATTEMPTS` | `backend.env` | Attempts per call |
| `LLM_NUM_CTX` | `backend.env` | Context window to ask for |
| `LLM_REASONING_EFFORT` | `backend.env` | For a model that has the knob. Unset sends nothing, so the model keeps its own default, nor to a hosted model litellm knows does not reason (gpt-4.1, gpt-4o), which refuses it, so `none` for a reasoning writer serves a split whose other roles do not reason (v0.5.1) |
| `OLLAMA_BASE_URL` | `.env` | Where a self-hosted model is served, for a stage overriding onto one |
| `LLM_CONTAINER_MODEL` | `.env` | `LLM_MODEL` as the containers see it: an Ollama model |
| `OLLAMA_CONTAINER_URL` | `.env` | Where the containers reach Ollama |
| `QUESTIONS_VERIFIER_CONTAINER_MODEL` | `.env` | The verifier as the containers see it |
| `EXTRACTION_MODEL`, `QUESTIONS_MODEL` | `backend.env` | Per-stage model |
| `TOPIC_MODEL` | `backend.env` | The same, for topic naming |
| `EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` | `backend.env` | One judgement on a smaller model |
| `QUESTIONS_VERIFIER_MODEL` | `.env` | The second model |
| `ASSESSMENT_JUDGE_MODEL` | `.env` | The judge. Unset, nothing is judged |
| `ASSESSMENT_JUDGE_CONTAINER_MODEL` | `.env` | The judge as the containers see it. May be hosted |

The eight model settings — `LLM_MODEL`, `EXTRACTION_MODEL`,
`EXTRACTION_DIGEST_MODEL`, `TOPIC_MODEL`, `QUESTIONS_MODEL`,
`QUESTIONS_VERIFIER_MODEL`, `QUESTIONS_PHRASING_MODEL` and
`ASSESSMENT_JUDGE_MODEL` — and the addresses `LLM_BASE_URL` and
`OLLAMA_BASE_URL` are **fixed**: served read-only from the deployment and
never stored, so a settings write cannot change one and a change needs a
restart.

## Tools

| Tool | Why this one |
|---|---|
| **litellm** | One model id names the provider, so changing provider is one line and no code |
| **instructor** | Validates into a Pydantic model, so a stage gets a structure or an exception |
| **tenacity** | The backoff, over exactly the failures worth another attempt |
| **azure-identity** | Entra ID tokens on an `azure/*` model. Named in `pyproject.toml` because litellm imports it on that path |
| **OpenTelemetry** | One span per call, the instrumentor's, tagged with the shape asked for and the prompt version. The duration, `llm.duration_ms`, is on the log line the latency panel reads |

## Known edges

- **A rate limit spends an attempt.** It waits as long as its `Retry-After`
  asks, two minutes at most, and counts against `LLM_MAX_ATTEMPTS` like any
  other failure.
- **Raising `LLM_TIMEOUT_SECONDS` lengthens no lease.** The lease counts
  missed heartbeats; a call that runs past the timeout on every attempt fails
  its row.
- **`LLM_TEMPERATURE=0` is not a guarantee of determinism.** A model's answers
  still move between versions and quantisations — which is why
  [`tests/eval/`](Testing) never gates.
- **`QUESTIONS_VERIFIER_MODEL` unset, with `QUESTIONS_MODEL` unset too,
  makes the writer check its own questions rather than failing.** The worker
  warns on every start.
- **An unknown model id fails at the first call, not at start-up.** The only
  way to validate one is to call it, which is why a worker makes that call
  before it claims anything and `make doctor` makes it by hand.

## Next

- [The NLP Layer](The-NLP-Layer) — the judging, which needs no model
- [Evaluation Harness](Evaluation-Harness) — scoring a model against golden cases
- [Observability](Observability)

---

*Authoritative source:
[`backend/llm/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/llm/README.md)*
