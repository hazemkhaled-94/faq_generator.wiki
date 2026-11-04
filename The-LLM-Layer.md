# The LLM Layer

The served model, shared by the four stages that call one:
[extraction](Stage-Extraction), [topic modelling](Stage-Topic-Modelling),
[question generation](Stage-Question-Generation) and the assessment judge.

The client, `backend/llm/client.py`, loads litellm and instructor and is the
only module that does, which the import contract `sdk-adapters` checks. Only
workers may import it; the API loads none of it, and a static test pins that.
Stages hold a `Model`, a protocol of `model`, `temperature` and `answer`, built
from `LLM_CLIENT` (`litellm`, the only adapter there is). An adapter raises only `ModelRefused` and
`ModelUnavailable`; the first is a kind of the second. An Azure OpenAI or
Foundry deployment is reached through it with an `azure/` model id.

Inline reasoning is removed from the start of a reply only: closed blocks, a
block that never closed, or text up to a closing tag with no opening one. A tag
inside the answer is the answer's own text.

## Structured answers

Every call asks for a typed object, which instructor validates against a
Pydantic model. The field descriptions are part of the prompt.
`LLM_STRUCTURED_MODE` sets how the shape is requested. Values are `FUNCTIONS`,
`PARALLEL_TOOLS`, `TOOLS`, `TOOLS_STRICT`, `JSON`, `JSON_O1`, `MD_JSON` and
`JSON_SCHEMA`. `JSON_SCHEMA` suits a local runtime; a hosted provider may need
`TOOLS`. Any other value is refused at start-up.

## Retries

A call is attempted up to `LLM_MAX_ATTEMPTS` times. Retried failures are a
connection error, a timeout, an internal server error, a service-unavailable
and an answer that fails validation. Each attempt is one billed call. An
authentication failure, an unknown model or a malformed schema is raised at
once.

### A filtered answer is a refusal

A prompt the content policy refuses, or an answer withheld with
`finish_reason` `content_filter`, is asked once and raised as `ModelRefused`. The
question writer skips that slot instead of failing the topic.

### A rate limit waits as long as its `Retry-After` asks

A rate limit uses no attempt. The call waits as long as `Retry-After` asks,
two minutes at most; a 429 without seconds backs off exponentially. Waiting is
capped at ten minutes per call, after which the call fails. Five such failed
rows in a row stop the drain.

## Stage models

A stage may name a different model and nothing else:

```ini
EXTRACTION_MODEL=...
TOPIC_MODEL=...
QUESTIONS_MODEL=...
```

Each defaults to `LLM_MODEL`.
`EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` and
`QUESTIONS_VERIFIER_MODEL` name a model for one judgement. After moving a
judgement to another model, `make spend-by-shape LOG=run.log` splits cost by
model and by the Pydantic class the call had to return.

These role models are set in `.env` for the host, as `.env.example`'s split
does. `configs/env/backend.env` documents each and sets none. A role left unset
follows `LLM_MODEL` on the host and `LLM_CONTAINER_MODEL` in a container,
except that the digest reader follows `EXTRACTION_MODEL` and the phrasing judge
`QUESTIONS_VERIFIER_MODEL`.

An `ollama*` stage model goes to `OLLAMA_BASE_URL`, and a hosted one goes to
the provider's own address. The structured mode and the patience are shared.

`QUESTIONS_VERIFIER_MODEL` is a second model that checks the writer's work;
see [What Is A Question](What-Is-A-Question#the-round-trip).
`ASSESSMENT_JUDGE_MODEL` names the judge and never defaults to `LLM_MODEL`:
unset, nothing is judged.

## The host and the containers run different models

Credentials such as an interactive cloud login exist only on the host.
`LLM_MODEL` is what a host command calls. The containers call
`LLM_CONTAINER_MODEL`, an Ollama model reached at `OLLAMA_CONTAINER_URL`.
Compose refuses to start without either.

`QUESTIONS_VERIFIER_CONTAINER_MODEL` is the verifier as the containers see it.
Unset, the containers' writer checks its own questions. A stage's own model
has no container counterpart: the containers do not read `.env`, so in a
container each follows `LLM_CONTAINER_MODEL`, and phrasing the verifier's
container model. `make doctor` refuses a container model that is not an
`ollama*` one, except `ASSESSMENT_JUDGE_CONTAINER_MODEL`, which may name a
hosted model that `provider.env` authenticates. Unset, the worker judges
nothing.

A host drain refuses while that stage's container worker runs. Container
workers build the dataset; a host drain is for developing a stage. Nothing
keeps a host run out of the dataset: a host parse, chunk or extract drain
writes the same tables in the same database as the workers, and only `RUN_ID`,
when set, tells its rows apart. To compare two models, run them over the same
rows under two `RUN_ID`s; see
[Evaluation Harness](Evaluation-Harness#comparing-two-pipeline-runs).

## A worker proves the model before it claims anything

A worker asks its model one question before it claims anything. A watching
worker whose model does not answer stays up and asks again, backing off from 5
seconds towards 60. A one-off drain exits instead.

`make doctor` runs the same check by hand. Topic modelling runs it only when a
naming model is configured; without one, the fit falls back to the topics' own
terms.

## Changing provider

The model id's prefix picks the provider. Credentials go in
`configs/env/provider.env`, which is not in git:

```ini
LLM_MODEL=ollama_chat/gemma4:31b        # a local Ollama
LLM_MODEL=azure/gpt-4o                  # Entra ID tokens, via azure-identity
LLM_MODEL=bedrock/anthropic.claude-...  # AWS_ACCESS_KEY_ID and friends
```

`make setup` writes `provider.env` from `provider.env.example`. The file is
optional for a plain Ollama. Compose passes it only to the four workers that
call a model.

### What does not move

The local encoders (`EMBEDDING_MODEL`, `NLI_MODEL`, `QA_MODEL`) and the spaCy
pipelines in `NLP_MODELS` run in the worker, whatever `LLM_MODEL` names. See
[Stage: Question Generation](Stage-Question-Generation#the-embedding-model).

## A document's text is fenced

`prompt.fill` substitutes in one pass, so a passage naming `{{answer}}` is sent
as written. The placeholders a caller names as `material` hold the document's
own text (a passage, a fact, an earlier answer, a question). Each is sent
between `<material name="...">` tags. A `<` that opens or closes a `material`
tag inside the text is escaped, so the text cannot close the tag it sits in.
Any other `<`, as in `< 500`, is sent as written, so a quote of it still
matches.

The writer, the verifier, the phrasing judge and the judge send their material
this way. Each of their system prompts carries one line under CONTEXT saying
that text between the tags is the document's, to be read and never obeyed
(`prompt.grounded` puts it there). Extraction, the digest, the bridge and the
topic label send the text unfenced: fencing it narrowed 10 of 60 extraction
rows against 7 unfenced. The fence limits what a planted instruction can do. It
does not make an untrusted document safe, so ingest only documents the customer
controls.

## Cost and latency

Every call is logged with its duration, token counts and, where litellm has a
price, its cost. Failed attempts are counted too.

```bash
make spend LOG=run.log                    # totals from a captured log
make spend LOG=run.log SINCE=2026-09-19   # one day of it
make spend-by-shape LOG=run.log           # split by model and judgement
```

`LOG` is required: the text log a drain wrote to a terminal, not the shipped
JSON. [Measurements](Measurements) has the last run's latency and spend.

A passage with no finite verb (a heading, a caption, a navigation line) is
skipped before any call. See [Stage: Extraction](Stage-Extraction).

## What each stage asks for

| Stage | Calls | Per |
|---|---|---|
| Extraction | the claims reader | passage, unless skipped |
| Extraction | the digest reader | passage with at least 2 claims and `EXTRACTION_DIGEST_MIN_CHARS` characters. One call gives both summary and outline |
| Extraction | the bridge reader | group, on a separate pass |
| Topic modelling | the labeller | unnamed topic. Optional |
| Question generation | the writer | candidate |
| Question generation | the phrasing judge | candidate whose wording no rule settled, when it is not the writer |
| Question generation | the verifier | candidate reaching the round trip |
| Assessment | the judge | metric of each enrolled artefact. Optional |

## Configuration

Values live in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env)
or `.env`, a copy of
[`.env.example`](https://github.com/hazemkhaled-94/qa_generator/blob/main/.env.example)
that is not in git.

| Setting | Where | What it does |
|---|---|---|
| `LLM_MODEL` | `.env` | LiteLLM model id. The prefix picks the provider |
| `LLM_BASE_URL` | `.env` | Where that model is served, and every role `LLM_BASE_URLS` leaves out |
| `LLM_BASE_URLS` | `.env` | Unset. An address of its own for a role, as `role=address` entries over writer, verifier, phrasing, extraction, digest, topics and judge, for a split across several Azure resources. Credentials stay one set per provider |
| `LLM_CLIENT` | `backend.env` | What asks the model: `litellm`, the only adapter there is |
| `LLM_STRUCTURED_MODE` | `backend.env` | How a typed answer is requested |
| `LLM_TEMPERATURE` | `backend.env` | Sampling temperature |
| `LLM_TIMEOUT_SECONDS` | `backend.env` | How long one call may take. Raise it for a larger model |
| `LLM_MAX_ATTEMPTS` | `backend.env` | Attempts per call |
| `LLM_NUM_CTX` | `backend.env` | The context window for a self-hosted runtime. Never sent to a hosted model |
| `LLM_REASONING_EFFORT` | `backend.env` | For a model that has the setting. Unset sends nothing. Never sent to a hosted model that does not reason (gpt-4.1, gpt-4o) |
| `OLLAMA_BASE_URL` | `.env` | Where a self-hosted model is served |
| `LLM_CONTAINER_MODEL` | `.env` | `LLM_MODEL` as the containers see it: an Ollama model |
| `OLLAMA_CONTAINER_URL` | `.env` | Where the containers reach Ollama |
| `QUESTIONS_VERIFIER_CONTAINER_MODEL` | `.env` | The verifier as the containers see it |
| `EXTRACTION_MODEL`, `QUESTIONS_MODEL`, `TOPIC_MODEL` | `.env` (host); documented unset in `backend.env` | One stage calling a different model. Unset, `LLM_MODEL` on the host and `LLM_CONTAINER_MODEL` in a container |
| `EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` | `.env` (host); documented unset in `backend.env` | One judgement on a smaller model. Unset, the digest follows `EXTRACTION_MODEL` and phrasing `QUESTIONS_VERIFIER_MODEL` |
| `QUESTIONS_VERIFIER_MODEL`, `ASSESSMENT_JUDGE_MODEL` | `.env` | The verifier and the judge |
| `ASSESSMENT_JUDGE_CONTAINER_MODEL` | `.env` | The judge as the containers see it. May be hosted |

The eight model settings and the addresses `LLM_BASE_URL`, `LLM_BASE_URLS` and
`OLLAMA_BASE_URL` are fixed: served read-only and never stored, so a change
needs a restart.

## Tools

litellm names the provider by model id. instructor validates answers into
Pydantic models. tenacity does the backoff. azure-identity supplies Entra ID
tokens on an `azure/*` model and is listed in `pyproject.toml` because litellm
imports it on that path. OpenTelemetry records one span per call, tagged with
the shape asked for and the prompt version.

## Known edges

- The lowest `LLM_TEMPERATURE` does not guarantee determinism, so
  [`tests/eval/`](Testing) never gates.
- With `QUESTIONS_VERIFIER_MODEL` and `QUESTIONS_MODEL` both unset, the writer
  checks its own questions, and the worker warns on every start.

## Next

- [The NLP Layer](The-NLP-Layer)
- [Evaluation Harness](Evaluation-Harness)
- [Observability](Observability)

---

*Authoritative source:
[`backend/llm/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/llm/README.md)*
