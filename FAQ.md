# FAQ

## What is this for?

It builds questions with known answers from a set of documents, so a
chatbot can be measured against a fixed benchmark. A share of the questions
have no answer, to test whether the chatbot says it does not know. See
[What Is A Question](What-Is-A-Question).

## Does document text leave the machine?

Only to the configured model provider. With a locally served model, nothing
leaves. `EMBEDDING_MODEL` always runs locally. See
[The LLM Layer](The-LLM-Layer).

## Is it tied to a domain?

No. The parser, chunker and topic model work from the corpus's own
vocabulary, and question kinds are forms, never subjects. See
[Design Decisions](Design-Decisions).

## Which languages are supported?

German and English, named in `NLP_MODELS`. Adding one is a short list of
edits: see
[`backend/nlp/`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md#adding-a-language)
and [The NLP Layer](The-NLP-Layer).

## Why does nothing start after an upload?

A row arrives `new`, and no worker looks at it. Press **Run the pipeline**
on the Documents page, run `make all`, or run `make parse-start` to queue
documents. `make auto` switches on the orchestrator's arrivals sensor. See
[The Queue Model](The-Queue-Model).

## Why is a fact one claim?

A question needs a determinate answer, and a statement with several claims
has several. One claim is exactly one finite verb. See
[What Is A Fact](What-Is-A-Fact).

## Why are rejected facts and questions kept?

Their failure rate measures how well the models did. For a release, read the
yield, not the share of rows accepted. See
[Design Decisions](Design-Decisions).

## Why does no citation check read a similarity?

A citation is a sentence index, so it is exact or names a sentence that does
not exist. The only similarity thresholds are `EXTRACTION_DUPLICATE_COSINE`
and `QUESTIONS_DUPLICATE_COSINE`, both for duplicates. See
[Stage: Extraction](Stage-Extraction).

## Is a second model needed for the verifier?

Yes, for the entailment pass. When the verifier is the writer, the pass is
off and the worker warns on every start. The containers read
`QUESTIONS_VERIFIER_CONTAINER_MODEL`, which does not inherit
`QUESTIONS_VERIFIER_MODEL`. See
[What Is A Question](What-Is-A-Question#the-round-trip).

## Can it run without a GPU?

Yes. A local model is one to two orders of magnitude slower per call than a
hosted one. See [Measurements](Measurements).

## How long does a run take?

Hours on local hardware. Model calls dominate. `make spend LOG=run.log`
shows what a captured run cost. Lower `QUESTIONS_PER_TOPIC` while tuning
prompts. See [Operations](Operations).

## Why is the first `question-worker` start slow?

It downloads 2.2 GB of `EMBEDDING_MODEL` weights into the `models` volume
before it claims anything. Topics stay `pending`. See
[Troubleshooting](Troubleshooting).

## Why is the embedding model a volume?

One image serves the API and all six workers, and most of them never load
the weights. See [The LLM Layer](The-LLM-Layer).

## Can the embedding model change?

Only by a migration. The embedding columns are `vector(1024)`, and a worker
refuses a model of another width at start. See
[The NLP Layer](The-NLP-Layer).

## Why one topic model per language, and why NMF?

A joint model spends its topics telling languages apart, and LDA contradicts
a tf-idf input. See [Design Decisions](Design-Decisions) and
[Stage: Topic Modelling](Stage-Topic-Modelling).

## Why are some topics table headers?

Front matter is real repeated text. Exclude such topics with
`include_in_coverage`: the exclusion survives a refit. See
[What Is A Topic](What-Is-A-Topic).

## Why is the whole question set easy?

A filter keeps whatever the material offered. Run `make questions-balance`
to draw a release with a chosen composition. See
[Measurements](Measurements).

## What is the difference between difficulty and cognitive level?

Difficulty is how far an answer is spread, so how hard it is to find.
Cognitive level is what must be done with it. Both are derived. See
[What Is A Question](What-Is-A-Question).

## A setting changed and nothing rebuilt

Nothing is requeued. The surface that changed the setting names the stale
stage. Prefer the cheap replay:

| Changed | Run |
|---|---|
| a fact check | `make extract-revalidate` (no model call) |
| the atomic cap | `make extract-recap` (no model call) |
| vocabulary or language | `make chunk-revocabulary` (no re-chunk) |
| a question gate | `make questions-reverify` (no model call) |

## Why does re-parsing not re-chunk?

Chunking deletes every passage of the document, and the facts, topic
memberships and questions on them. See [Stage: Chunking](Stage-Chunking).

## Can the workers be scaled?

Yes: a claim is `FOR UPDATE SKIP LOCKED`. Extraction runs at most two,
and `topic-worker` gains nothing past one. Scale extraction first. See
[Scaling](Scaling).

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
podman compose up -d --scale extract-worker=2
```

## Is Dagster required?

No. Without `orchestration/`, start each stage with its `-start` target or
Start button. See [Orchestration](Orchestration).

## Can Docker replace Podman?

Yes: `make COMPOSE="docker compose" up`. See
[Getting Started](Getting-Started).

## Where is a port changed?

In `configs/env/deployment.env`, never `compose.yaml`. Every port is
published on 127.0.0.1 only. See [Services And Ports](Services-And-Ports).

## Why does the frontend not start?

Usually a variable is in an env file but missing from the `streamlit`
service's `environment` in `compose.yaml`. See
[Troubleshooting](Troubleshooting).

## Argilla rejects the key

`ARGILLA_API_KEY` is under "My settings" in the Argilla UI. It is not
`ARGILLA_PASSWORD`. See [Review Workflow](Review-Workflow).

## Why are the Grafana panels empty?

Run `make logs-shipper`. A panel that groups by `stage` finds nothing when
the field is missing from `setup.template.append_fields` in `filebeat.yml`.
See [Observability](Observability).

## How long are logs kept?

Until `make logs-retention` (Elasticsearch, for `LOGS_RETENTION_DAYS`) and
`make logs-prune` (files) run. See [Observability](Observability).

## What should be backed up?

PostgreSQL and the `documents` bucket. Everything else is regenerable at the
cost of every conversion and model call. See [Operations](Operations).

## Where is the authoritative documentation?

In the repository, beside the code. Where this wiki and a repository file
disagree, the file is correct. `make help` lists every target; see
[Make Reference](Make-Reference).
