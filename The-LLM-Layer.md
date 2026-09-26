# The LLM Layer

The served model, shared by the three stages that call one:
[extraction](Stage-Extraction) reads passages with it,
[topic modelling](Stage-Topic-Modelling) names topics with it, and
[question generation](Stage-Question-Generation) writes and verifies with it.

**One set of values for all three**, because two settings for one served model
is how the two come to disagree.

> Importing the client loads litellm. **Nothing outside a worker should name
> it** — the API process loads none of it, and a static test pins that.

## An answer in a shape, not prose to parse

Every call asks for a **typed object**. `instructor` wraps `litellm` and
validates the answer against a Pydantic model, so a stage receives a structure
or an exception — **never a string it has to pick apart**.

The Pydantic field descriptions are **part of the prompt**.

`LLM_STRUCTURED_MODE` is how that shape is asked for. `JSON_SCHEMA` is the
default and is what a local runtime supports; a hosted provider may want
`TOOLS`. Getting it wrong is an error at the first call, not a slow
degradation.

## Retries, and the one deliberately absent

**Retried here**, with exponential backoff, up to `LLM_MAX_ATTEMPTS`:

- a connection error
- a timeout
- an internal server error
- a service-unavailable
- an answer that would not validate

An authentication failure, an unknown model or a malformed schema is none of
those and is **raised at once**.

### A rate limit is deliberately not in that list

A hosted provider answers **429 with a `Retry-After` of twenty to sixty
seconds**. Tenacity cannot see that header, so the backoff here would retry
twice inside three seconds and **fail the row for a condition that clears
itself**.

It is handled a layer down instead: `num_retries` on the call becomes
litellm's `max_retries`, which becomes `max_retries` on the provider's own SDK
client — **and that one does read the header.**

> Raising `LLM_MAX_ATTEMPTS` does not help a 429.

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
points at Azure sends an Ollama request to Azure and is answered with a 404.
For that case, and only for a self-hosted prefix, `OLLAMA_BASE_URL` says
where. Everything else keeps the shared address.

The mode and the patience stay `LLM_*` — because **a stage that
could set its own timeout would be a stage whose lease nobody could derive.**
Extraction's lease comes from `LLM_TIMEOUT_SECONDS` and `LLM_MAX_ATTEMPTS`; if
a stage could change either, a healthy worker could be swept as abandoned.

`QUESTIONS_VERIFIER_MODEL` is a different thing: a **second** model that
checks the first one's work. See
[What Is A Question](What-Is-A-Question#the-round-trip).

## The host and the containers run different models

`LLM_MODEL` is what a **host** command calls. The containers get
`LLM_CONTAINER_MODEL`, and compose **refuses to start without it**.

The two are separate because **some credentials exist only where a person
is** — an interactive cloud login, a key in a login keychain — and a
container holds none of them. A container that inherits a hosted model
restarts on every authentication failure, indefinitely.

So the containers call a model they can authenticate to, the host calls the
one it can, and both drain the same queues at once: claiming is
`FOR UPDATE SKIP LOCKED`, so that is **two halves of one corpus, not an
A/B**. Comparing two models means running them over the *same* rows under
two `RUN_ID`s — see
[Evaluation Harness](Evaluation-Harness#comparing-two-pipeline-runs).

`QUESTIONS_VERIFIER_CONTAINER_MODEL` follows it, because a verifier the
containers cannot reach is a run of ungated questions. Set both to the
host's values if one model serves everything.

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

`provider.env` is read by the three services that call a model and by nothing
else. **It is optional and absent for a plain Ollama** — its absence is not an
error.

### The one thing that does not move

`EMBEDDING_MODEL` runs **locally, in the worker**, whatever `LLM_MODEL` names.
A hosted provider serves the writer and the verifier and has nothing to do
with it. See
[Stage: Question Generation](Stage-Question-Generation#the-embedding-model).

## Cost and latency

Every call is logged with its duration, its token counts and, where the
provider prices it, what it cost.

```bash
make spend LOG=run.log                    # totals from a captured log
make spend LOG=run.log SINCE=2026-09-19   # one day of it
make spend-by-shape LOG=run.log           # split by model and judgement
```

**The model is the bottleneck, not the pipeline.** [Measurements](Measurements)
carries the last run's per-stage latency and spend.

The panel worth watching during a long run is the **model latency p99** on the
**2 · What each stage is doing** dashboard. A p99 climbing towards
`LLM_TIMEOUT_SECONDS` is
healthy workers about to start looking abandoned.

### Saving calls before they happen

The cheapest model call is one that is never made. A passage whose sentences
carry **no finite verb** — a heading, a caption, a navigation line — is
skipped before the call rather than sent and rejected afterwards. See
[Stage: Extraction](Stage-Extraction#step-2--skip-what-asserts-nothing).

## What each stage asks for

| Stage | Calls | Per |
|---|---|---|
| Extraction | the claims reader | passage (unless skipped) |
| Extraction | the digest reader | passage carrying ≥ 2 claims — **one call gives both summary and outline** |
| Extraction | the bridge reader | group, on a separate pass |
| Topic modelling | the labeller | unnamed topic. **Optional** |
| Question generation | the writer | candidate |
| Question generation | the verifier | candidate reaching the round trip |

A **table** is read by a deterministic cell reader with **no model involved**.

## Configuration

| Setting | Where | Default | What it does |
|---|---|---|---|
| `LLM_MODEL` | `.env` | `ollama_chat/gemma4:31b` | LiteLLM model id |
| `LLM_BASE_URL` | `.env` | `http://localhost:11434` | Where that model is served |
| `LLM_STRUCTURED_MODE` | `backend.env` | `JSON_SCHEMA` | How a typed answer is asked for |
| `LLM_TEMPERATURE` | `backend.env` | 0 | Zero, so a re-run is comparable |
| `LLM_TIMEOUT_SECONDS` | `backend.env` | 300 | How long one call may take. Size it against the slowest call in [Measurements](Measurements). **Raise it for a larger model** |
| `LLM_MAX_ATTEMPTS` | `backend.env` | 3 | Attempts per call |
| `LLM_NUM_CTX` | `backend.env` | unset | Context window to ask for |
| `LLM_REASONING_EFFORT` | `backend.env` | unset | For a model that has the knob |
| `OLLAMA_BASE_URL` | `.env` | `http://localhost:11434` | Where a self-hosted model is served, for a stage overriding onto one |
| `EXTRACTION_MODEL`, `QUESTIONS_MODEL` | `backend.env` | unset | Per-stage model |
| `TOPIC_MODEL` | `backend.env` | `ollama_chat/muse-glimmer:30b-mlx` | The same, for topic naming |
| `EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` | `backend.env` | `ollama_chat/muse-glimmer:30b-mlx` | One judgement on a smaller model |
| `QUESTIONS_VERIFIER_MODEL` | `.env` | unset | The second model |

## Tools

| Tool | Why this one |
|---|---|
| **litellm** | One model id names the provider, so changing provider is one line and no code |
| **instructor** | Validates into a Pydantic model, so a stage gets a structure or an exception |
| **tenacity** | The backoff, over exactly the failures worth another attempt |
| **azure-identity** | Entra ID tokens on an `azure/*` model. Named in `pyproject.toml` because litellm imports it on that path |
| **OpenTelemetry** | One span per call carrying `llm.duration_ms`, so the latency panel and the log line are the same fact |

## Known edges

- **A rate limit is not retried by this package.** The provider's SDK handles
  it, because it reads `Retry-After`.
- **Raising `LLM_TIMEOUT_SECONDS` lengthens the extraction lease.** That is
  the intent, and it means a genuinely stuck worker is swept later too.
- **`LLM_TEMPERATURE=0` is not a guarantee of determinism.** A model's answers
  still move between versions and quantisations — which is why
  [`tests/eval/`](Testing) never gates.
- **`QUESTIONS_VERIFIER_MODEL` unset turns gates off rather than failing.**
  The worker warns on every start, and the verdicts are logged instead of
  applied.
- **An unknown model id fails at the first call, not at start-up.** Nothing
  validates the id against the provider before work is claimed.

## Next

- [The NLP Layer](The-NLP-Layer) — the judging, which needs no model
- [Evaluation Harness](Evaluation-Harness) — scoring a model against golden cases
- [Observability](Observability)

---

*Authoritative source:
[`backend/llm/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/llm/README.md)*
