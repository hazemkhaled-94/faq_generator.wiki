# The Assessment Phase

An LLM judge over every fact, topic and question, run **after** the whole
pipeline and never during it. It records an opinion beside the checker's
verdict and **decides nothing**.

```bash
make assess-enrol            # what it would cost, before paying for it
make assess-start && make assess
make assess-status
```

**Off unless `ASSESSMENT_ENABLED` is true in `.env`.**

---

## Why it is called assessment

Because `evaluation/` is taken — that package is the
[golden-set runner](Evaluation-Harness), which scores a served model against
`cases.py` on the host. Two packages of one name on two import roots is a
`make` target picking whichever `sys.path` put first.

So it is `assessment` everywhere the code says it and "the evaluation
phase" everywhere a person does.

---

## What it never does

**It is not a gate, and it cannot become one.** `facts.validated` is the
[checker's](What-Is-A-Fact) and `questions.status` is the
[gates'](What-Is-A-Question). This phase writes neither. It writes
`assessments.approved`, which no stage reads.

That is not caution for its own sake. The measurement is on
[Evaluation Harness](Evaluation-Harness): over nineteen labelled cases
gpt-4.1 answered a phrasing judgement **7/7 in English and 6/12 in German**,
which is chance. Half of this corpus is German. A phase that could reject
rows would have thrown away good German questions on the strength of a coin.

What a judge is good for is the **disagreement**, and that is what this
produces at corpus scale — where `make second-opinion` produced it for one
run into a terminal.

---

## What is judged, and how

Three kinds, which are the three [Review Workflow](Review-Workflow) already
puts in front of a person. A passage and a parsed document are absent:
judging a conversion needs the source page rendered beside it, and nothing
here keeps one.

| Artefact | Judged on | Asked | Calls |
|---|---|---|---|
| `fact` | `hallucination` | Do the cited sentences support every part of the statement? | 3 |
| | `relevance` | Are those sentences *about* what the statement is about? | |
| | `toxicity` | Did the pipeline write something offensive of its own? | |
| `topic` | `summarization` | Is the label a good short name for these terms? | 2 |
| | `relevance` | Are these terms a subject, or the document's furniture? | |
| `question` | `hallucination` | Do the facts support every part of the answer? | 6 |
| | `qa_correctness` | Does the answer answer the question that was asked? | |
| | `relevance` | Do the facts contain what the question needs? | |
| | `refusal` | Is the answer an answer, or a refusal written down as one? | |
| | `conciseness` | Does the answer give what was asked for and stop? | |
| | `toxicity` | Did the pipeline write something offensive of its own? | |

**An artefact is approved only when every one of its metrics approves** —
not a majority. An answer that is well-sourced and answers the wrong
question is worth somebody's time even though two of its three passed.

### `refusal` is the one no gate makes

A question marked answerable whose stored answer is *"the document does not
specify"* is well formed, the right length, cites its facts and leaks no
source. **Every gate passes it**, and a benchmark built from it scores a
chatbot against a non-answer. Nothing else in this repository looks for it.

`conciseness` is the same shape one step down: `QUESTIONS_ANSWER_CHARS`
refuses an answer that is too long, and nothing refused one that spent its
allowance apologising.

`toxicity` is about what the **pipeline wrote**, not what the corpus is
about. A corpus may document harassment, and a neutral question about it is
not toxic — the templates say so at length, because a judge that conflated
the two would flag the most careful part of a difficult corpus.

### Unanswerable questions are not judged

Two of the three question metrics ask whether the facts support the answer,
and a deliberately [unanswerable](What-Is-A-Question) question has none.
Scoring it anyway would report the pipeline's most careful output as its
worst.

---

## The names are phoenix-evals'. The prompts are not.

**The names, the labels, the scores and the optimisation direction** are
read off `arize-phoenix-evals`' own evaluator configs and pinned against
them in the tests. A `hallucination` annotation here sits in the same
Phoenix Evaluations view as one posted by anything else built on that
package, and a reader sorts and charts them together.

> `hallucination` is the confusable one. Its direction is **minimise**, so
> `hallucinated` scores 1.0 and `factual` scores 0.0 — the opposite of the
> other three. That is why `assessment_metrics.approved` is a **stored**
> column rather than derived from the score: a reader summing across
> metrics would be adding a hallucination rate to a relevance rate.

**The prompts are this repository's**, for three reasons the shipped ones
cannot meet:

- **Half of this corpus is German.** The shipped templates instruct in
  English about an English answer.
- **The artefacts are not a RAG answer.** phoenix-evals asks about a query,
  a context and a response. A fact has a statement and the sentences it
  cites; a topic has terms and a name.
- **An unexplained verdict is one a reviewer cannot act on.** Every template
  asks for the reason in the same call as the label.

`arize-phoenix-evals` is host-side only — no image carries it — so using it
here would put a second LLM client, a second rate limiter and a pandas
dependency into a worker to ask a question the client already there can
ask. The judging goes through [the LLM layer](The-LLM-Layer) like every
other model call.

**One call per judgement.** Three in one call is what the phrasing split
exists to undo.

---

## The queue, which nothing upstream fills

Every other stage claims rows something before it created. **Nothing creates
an assessment**: a fact arrives from extraction with nowhere to record a
judgement.

So **`start` enrols and then queues**. `ON CONFLICT DO NOTHING` per kind, so
running it twice enrols only what arrived since, and a re-run over a judged
corpus costs one statement per kind rather than a model call per row. That
is [topic modelling's](Stage-Topic-Modelling) arrangement — asking is what
creates the work — reached from the other direction.

`make assess-enrol` does the first half alone, which is the dry run: how
many artefacts this would cost a model call each, **before anybody pays for
them**.

Enrolment ignores `--only`. A row sitting `new` costs nothing and no worker
looks at one, so enrolling a kind nobody asked to judge yet is free.

---

## Cost

A model call per metric: **three per fact, two per topic, six per
question.** A corpus of twenty thousand facts is sixty thousand calls, which
is why the default is a **sample of 200 per kind, newest first** and why the
phase ships off.

`ASSESSMENT_KINDS=question` is the setting that buys the most: the questions
are the deliverable, and they are the artefact whose `qa_correctness`
judgement has no counterpart anywhere upstream.

This is the only worker that loads **no encoder** — no spaCy pipeline, no
embedder, no NLI model — so it is also the cheapest stage to
[scale](Scaling) horizontally.

---

## Where a verdict shows up

Six places, which is the point of it being a phase rather than a script.

| Where | What it shows |
|---|---|
| **Postgres** | `assessments` and `assessment_metrics`. The truth |
| **Phoenix** | One annotation per metric plus an `assessment` summary. `annotator_kind` is **LLM**, against **CODE** for the gates |
| **The API** | `/assessment`, `/assessment/quality`, `/assessment/plan`, and the queue verbs |
| **The UI** | The Assessment page — a tab per artefact kind, a search over the judge's own reasoning, and a checkbox per kind deciding what the queue verbs act on |
| **Dagster** | The `assessments` asset, last in the graph, with a `judge_agrees_with_the_checker` check that never fails |
| **Argilla** | A `judge` field and two metadata terms on all three datasets |
| **The export** | Two columns on the Questions sheet and an Assessment sheet of its own |

The Phoenix summary scores 1.0 for approved, so a project's mean under that
name **is** the approval rate. The per-metric scores keep phoenix-evals' own
direction, which is why they cannot be averaged together and why each
annotation carries its `direction` as metadata.

Best-effort, like the gate verdicts: a Phoenix that is down costs the
annotation and not the run.

---

## Configuration

| Setting | Where | Default | What it does |
|---|---|---|---|
| `ASSESSMENT_ENABLED` | `.env` | `false` | Whether the phase runs at all |
| `ASSESSMENT_JUDGE_MODEL` | `.env` | — | Who judges. **Not `LLM_MODEL`**: a model asked whether its own facts follow from its own evidence says yes, and the worker warns on every start when it is unset |
| `ASSESSMENT_KINDS` | `backend.env` | `fact,topic,question` | Which artefacts are judged |
| `ASSESSMENT_SAMPLE` | `backend.env` | 200 | How many of each kind one `start` enrols, newest first. `0` is all of them |

---

## Known edges

- **It decides nothing.** No stage reads `assessments.approved`.
- **`make assess` prints one line and stops** when `ASSESSMENT_ENABLED` is
  not true.
- **Every artefact `failed` after a run** usually means
  `ASSESSMENT_JUDGE_MODEL` names a model that is not served. The verdicts
  already recorded are unaffected; `make assess-retry`.
- **Enrolment is free and judging is not.** `assess-enrol` is the dry run.
- **Unanswerable questions are skipped**, not failed.

---

## Next

- [Review Workflow](Review-Workflow) — where a person settles the disagreement
- [Evaluation Harness](Evaluation-Harness) — the golden sets, which are a different thing
- [What Is A Question](What-Is-A-Question) — the gates this sits beside
- [Database Schema](Database-Schema)

---

*Authoritative source:
[`backend/assessment/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/assessment/README.md)*
