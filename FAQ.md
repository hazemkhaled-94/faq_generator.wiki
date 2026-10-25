# FAQ

## What is this for?

Measuring a retrieval-augmented chatbot **against a fixed benchmark rather
than by impression**.

You point it at your own documents, and it produces questions with known
answers, each citing the facts it rests on — plus a share of questions that
**deliberately have no answer**, to test whether the chatbot says it does not
know instead of inventing something.

## Does my data leave the machine?

**No, if you serve the model locally.** Everything but a hosted model runs on
infrastructure you control — PostgreSQL, SeaweedFS, Elasticsearch, all in
containers. The architecture supports local serving through Ollama; the run
on [Measurements](Measurements) used hosted models.

The one thing that reaches outside is the **served model**, if you point a
model setting at a hosted provider. With a locally served model, nothing
leaves.

`EMBEDDING_MODEL` always runs locally, in the worker, whatever `LLM_MODEL`
names.

## Is it tied to a domain or an industry?

**No.** The parser, the chunker and the topic model work over whatever the
documents say. The vocabulary is the corpus's own — no word list, no ontology,
no domain model.

The extraction prompt's worked example is deliberately about nothing in
particular, **because an example drawn from the corpus at hand teaches the
model to expect it.**

Every question kind is a **form**, never a subject, so the same thirteen apply
to a manual, a contract, a policy or a report.

## Which languages?

German and English, named in `NLP_MODELS`. Adding one is a short list of
edits, its spaCy pipeline and a handful of word lists — see
[`backend/nlp/`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md#adding-a-language).
**The detector may only answer with a language that list names.**

## Why does nothing start after I upload?

**By design.** A row arrives `new`, which no worker looks at. A stage **never
sets another stage going.**

```bash
make parse-start    # move them to pending
```

Or press **Run the pipeline** on the Documents page, run `make all`, or switch
on the [orchestrator](Orchestration)'s arrivals sensor with `make auto`. A
stack that starts running the pipeline the moment it comes up is one nobody
chose.

## Why is a fact "one claim"?

Because a question needs a determinate answer. A statement carrying several
claims has several answers, and a benchmark question with several answers
cannot be scored.

**One claim is measured as exactly one finite verb** — that is what the phrase
actually means. It replaced a similarity threshold, which rejected genuine
narrowings and let paraphrases through.

## Why are rejected facts and questions kept?

**The rate at which they fail is the only honest measure of how well the
models did.** It belongs in the data, not in a log.

It is also why the number to read for a release is the **yield** — how much of
the accepted pool made it in — rather than the share of rows accepted.

## Why does no citation check read a similarity?

Because **a citation is an index, not a quote**. A fact says "sentence 4" and
the span is resolved from stored offsets, so a citation is either exact or
names a sentence that does not exist.

Every fact check is structural, read off a spaCy parse. The one similarity
threshold in extraction is the `duplicate` refusal,
`EXTRACTION_DUPLICATE_COSINE`; question generation has its own for
duplicates, `QUESTIONS_DUPLICATE_COSINE`.

## Do I really need a second model for the verifier?

**Yes, if you want the entailment pass**, and the opinion gates too while
`QUESTIONS_PHRASING_MODEL` is unset.

A model marking its own work recovers what it just wrote, and the gate then
passes everything.

So the factory **turns the entailment pass off**, and the opinion gates —
`unanchored` and the judged half of `leaks_source` — whenever their model,
`QUESTIONS_PHRASING_MODEL` or the verifier where it is unset, is the writer.
It warns on every start.
Recoverability stays on regardless, because it is checkable against the
passage rather than a matter of taste. The containers read
`QUESTIONS_VERIFIER_CONTAINER_MODEL`, which does not inherit
`QUESTIONS_VERIFIER_MODEL`.

## Can I run it without a GPU?

Yes, and that is the assumption. `pyproject.toml` explicitly pins PyTorch's
**CPU** index for Linux — without it, PyPI's Linux wheel brings the whole CUDA
runtime for nothing.

It will be **slow**: a locally served model is one to two orders slower per
call than a hosted one. See [Measurements](Measurements).

## How long does a run take?

**Hours, not minutes**, on local hardware.

The cost is dominated by model calls. Question generation is **two calls**
per candidate (writer + verifier), plus a pair for every thread, plus
retries — over up to `QUESTIONS_PER_TOPIC` candidates a topic, fewer once
its facts run out at `QUESTIONS_FACT_SAMPLE` a sample.

```bash
make spend LOG=run.log    # what a captured run actually cost
```

Start with a smaller `QUESTIONS_PER_TOPIC` while tuning prompts.

## Why is the first `question-worker` start so slow?

It downloads `EMBEDDING_MODEL` — **2.2 GB** — into the `models` volume
**before it claims anything**. The topics sit `pending` and it looks like
nothing is happening. `make logs` says so.

Later starts read the volume.

## Why is the embedding model a volume and not in the image?

One image serves the API and all six workers. **2.2 GB of weights would ship
into the five processes that never load them** — and into every CI build of
that image.

## Can I change the embedding model?

**It is a migration, not a setting.** The embedding columns on `passages`,
`facts`, `questions` and `topics` are `vector(1024)`, and the worker refuses
a model of another width at start-up rather than letting the database refuse
it one row at a time.

Changing it means altering those columns, re-embedding every stored passage,
fact and question, and re-chunking if its window differs.

## Why one topic model per language?

A joint model spends its topics **telling the languages apart** rather than
telling subjects apart — "delivery" and "Lieferung" are the same subject and
share no characters.

## Why NMF and not LDA?

LDA is defined over **counts**. A tf-idf weighted input contradicts its own
likelihood. Factorisation carries no such assumption, and weighting is what
stops one dominant vocabulary spreading across every topic — unweighted, the
topics overlap heavily in their terms.

## Why did I get topics about table headers?

**Anticipated.** A corpus's front matter — table headers, figure captions,
contents pages — is real repeated text, so some topics are made of it.

That is what `include_in_coverage` is for. The Topics page puts the table
share and facts-per-passage beside the checkbox to spot them by, and the
exclusion is **carried across a refit** with the label.

**A refit needs a few minutes of review.**

## Why is my whole question set easy?

That is the normal outcome, not a fault. Every gate can do its job and still
leave a set skewed to one band, because what survives a filter is whatever the
material happened to offer. [Measurements](Measurements) shows the last run's
pool beside its balanced release.

```bash
make questions-balance
```

The run **overgenerates** and the composition is chosen afterwards.

## What is the difference between difficulty and cognitive level?

**Difficulty** says how far an answer is **spread** — how hard it is to
*find*. **Cognitive level** says what has to be **done** once it is found.

A question spanning two documents can still be a bare lookup with both in
hand. A set that is all `recall` is a lookup benchmark **however many of its
questions reach two documents**.

Both are **derived**, never judged per row.

## I changed a setting and nothing rebuilt

**By design.** Nothing is requeued. The surface you used says what went stale
and names the stage.

Then reach for the **cheap** replay rather than the destructive one:

| Changed | Run |
|---|---|
| a fact check | `make extract-revalidate` — no model call |
| the atomic cap | `make extract-recap` — no model call |
| vocabulary or language | `make chunk-revocabulary` — no re-chunk |
| a question gate | `make questions-reverify` — no model call |

## Why does re-parsing not re-chunk?

Because chunking is **destructive**: it deletes every passage of the document,
and the facts, topic memberships and questions resting on them go with it.

Parsing deliberately writes neither `page_count` (ingestion's) nor
`chunk_status` (chunking's), so a re-parse leaves the old passages standing
until somebody asks.

## Can I scale the workers?

Yes — each claims one row with `FOR UPDATE SKIP LOCKED`, so two workers never
take the same row. Extraction runs at most two, the number its duplicate lock
was measured with (v0.5.2).

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
podman compose up -d --scale extract-worker=2
```

**Scale extraction first**, and remember the limit is usually the **served
model**, not the workers. See [Scaling](Scaling).

`topic-worker` past one achieves nothing: a fit is one row.

## Do I have to use Dagster?

**No.** `orchestration/` is additive — delete it and the pipeline runs exactly
as before. Both its triggers ship **stopped**.

What goes with it is the waiting between stages: Run the pipeline,
`POST /pipeline/run`, `make pipeline` and `make all` ask Dagster's corpus job
to hold it. Without it, each stage is started on its own — its `-start` or
its Start button — and its container worker drains it.

## Can I use Docker instead of Podman?

```bash
make COMPOSE="docker compose" up
```

Or set `COMPOSE=docker compose` in your environment.

## Where do I change a port?

`configs/env/deployment.env`. Every port is a variable there — never edit
`compose.yaml`. Each is published on 127.0.0.1 only.

## Why will the frontend not start?

Most often: a variable is in its env file but **not listed in the
`streamlit` service's `environment` in `compose.yaml`.** Being in the file
alone is not enough, and for `PAGE_SIZE` the error says so by name.

## Argilla rejects my key

**`ARGILLA_API_KEY` is under "My settings" in the Argilla UI. It is not
`ARGILLA_PASSWORD`.** This catches everybody once.

## Why are my Grafana panels empty?

```bash
make logs-shipper
```

If a panel that groups by `stage` finds nothing, the field is missing from
`setup.template.append_fields` in `filebeat.yml` and arrived as analysed text.

And if an edit to `filebeat.yml` changed nothing, `setup.template.overwrite`
is false.

## How long are logs kept?

**Forever, until you say otherwise.**

```bash
make logs-retention    # for LOGS_RETENTION_DAYS
```

Run once, against a running stack. That ages what Elasticsearch holds; the
log files are aged by `make logs-prune`.

## What should I back up?

**PostgreSQL and the `documents` bucket.** Everything else is regenerable —
but only by paying for every conversion and every model call again.

## Is there a `make help`?

Yes. `make help`, or a bare `make`, lists every target by group, read off the
Makefile itself. [Make Reference](Make-Reference) is the long form.

## Where is the authoritative documentation?

**In the repository, beside the code.** Each service has its own README, and
five of them are pinned by tests.

This wiki is written to stand on its own, but **where it and a repository file
disagree, the file wins** — it is next to the code and is the one a test can
check.

## Next

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Design Decisions](Design-Decisions)
- [Limitations](Limitations-And-Roadmap)
