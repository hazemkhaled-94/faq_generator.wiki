# The Assessment Phase

An LLM judge over the facts, topics and answerable questions — a sample of
each kind, or all of them — run **after** the whole pipeline and never
during it. It records an opinion beside the checker's
verdict and **decides nothing**.

```bash
make assess-enrol            # what it would cost, before paying for it
make assess-start && make assess
make assess-status
```

**Off unless `ASSESSMENT_ENABLED` is true in `.env`.** Off, `assess-worker`
waits in place rather than exiting, and starts claiming within
`WORKER_POLL_SECONDS` of the flag being switched on from the Assessment page.
A change to `.env` reaches it with `make up`.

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

That is not caution for its own sake. A judge asked a phrasing judgement
over labelled cases was **reliable in English and near chance in German**,
and `make eval-phrasing` on [Evaluation Harness](Evaluation-Harness) scores
one against the floor an uninformed judge reaches. Half of this corpus is
German. A phase that could reject rows would have thrown away good German
questions on the strength of a coin.

What a judge is good for is the **disagreement** — an artefact the pipeline
kept and the judge refused — and that is what this produces at corpus
scale. A question a person accepted over a gate counts as kept: it reads
`accepted` beside the judge's verdict, and is a disagreement when the judge
refused it. The Assessment page marks the disagreements, and
`make review-push-questions IDS=` takes them to a
[reviewer](Review-Workflow). Where they fell in the measured run is on
[Measurements](Measurements#where-the-judge-and-the-checker-disagree).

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
| | `refusal` | Is the answer an answer, or a refusal written down as one? | |
| | `conciseness` | Does the answer give what was asked for and stop? | |
| | `toxicity` | Did the pipeline write something offensive of its own? | |
| | `rubric_fluency` … `rubric_answerability` | Six scores of the question itself, 1 to 3, from one call; root questions only. See [below](#the-papers-judge) | |

**An artefact is approved only when every one of its metrics approves** —
not a majority. An answer that is well-sourced and answers the wrong
question is worth somebody's time even though every other metric passed. The
six `rubric_` scores count too, and only a 3 approves.

A metric the judge abstains on leaves a **thin** verdict, which is not
known: its stored `approved` is false, and every reader counts it as thin
— neither approved nor refused.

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

`hallucination` asks whether the facts support the answer, and a
deliberately [unanswerable](What-Is-A-Question) question has none.
Scoring it anyway would report the pipeline's most careful output as its
worst.

---

## The paper's judge

The DataMorgana paper (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track, Appendix D) measures a benchmark's questions with
one judge prompt that scores each question 1 to 3 on six dimensions:
fluency, clarity and conciseness of the question itself, and its relevance,
consistency and answerability against the passage it came from. Since
v0.4.2 (assessment template version 3) that prompt is one more question
template, so the scores here can be read beside the paper's Table 3.

| Stored as | The paper asks whether the question… |
|---|---|
| `rubric_fluency` | is well formed, grammatical and fluent enough to be understood |
| `rubric_clarity` | is expressed clearly and unambiguously |
| `rubric_conciseness` | is concise, without redundant modifiers |
| `rubric_relevance` | asks for key information from the passage |
| `rubric_consistency` | agrees with the passage, without contradiction or hallucination |
| `rubric_answerability` | can be answered definitively from the passage |

It differs from the other templates in four ways, each for the comparison's
sake:

- **The words are the paper's.** Its definitions, its scoring guidelines and
  its six Wikipedia examples are kept, laid out under the same six headings
  every prompt here carries, with the sentence saying the material may be in
  any language. The one edit is Example 1's reply, which the paper prints as
  malformed JSON.
- **One call returns all six.** That is how the paper asked them, and scores
  asked another way would not compare. Each score is still stored as its own
  metric row.
- **It reads passages, not facts.** The judge is shown the passages the
  question's facts cite, each once, in document and reading order, at most
  four.
- **No explanation.** The paper asks for none, so these rows carry an empty
  one.

A score of 1, 2 or 3 is stored as its label, and as the score
(s − 1) / 2: 0, 0.5 or 1. The paper normalises a benchmark's mean the same
way, so the mean of a `rubric_` metric's stored scores over a set is the
paper's normalised figure for that set. Only a 3 approves. The prefix keeps
these apart from phoenix-evals' `relevance` and `conciseness`, which judge
other things.

Only a question that opens its thread is asked. A follow-up leans on the
turn before it, which the rubric is not shown, so it would be scored down
for context it was never given. A root question is due eleven metrics from
six calls, and a follow-up five from five.

Since v0.4.2 (assessment template version 4) the question template
`relevance` (do the facts contain what the question needs?) is no longer
asked. Against the labelled v0.3.0 review, the paper's answerability agreed
with the reviewers at least as well as question `relevance` did, in both
languages, and the paper's mean score rose with their verdicts, so a
question has one judge of whether its material answers it, not two. Fact
and topic `relevance` stay. The figures are on
[Measurements](Measurements#the-papers-judge-against-the-review).

---

## The names are phoenix-evals'. The prompts are not.

**The names, the labels, the scores and the optimisation direction** are
taken from `arize-phoenix-evals`' evaluator configs and written out in the
templates. A `hallucination` annotation here sits in the same
Phoenix Evaluations view as one posted by anything else built on that
package, and a reader sorts and charts them together.

> Three metrics score their good label **0.0**: `hallucination`
> (`factual`), `toxicity` (`non-toxic`) and `refusal` (`answered`). The
> first two are **minimised**; phoenix-evals calls `refusal` neutral. That
> is why `assessment_metrics.approved` is a **stored** column rather than
> derived from the score: a reader summing across metrics would be adding a
> hallucination rate to a relevance rate.

**The prompts are this repository's**, for three reasons the shipped ones
cannot meet:

- **Half of this corpus is German.** The shipped templates instruct in
  English about an English answer.
- **The artefacts are not a RAG answer.** phoenix-evals asks about a query,
  a context and a response. A fact has a statement and the sentences it
  cites; a topic has terms and a name.
- **An unexplained verdict is one a reviewer cannot act on.** Every template
  asks for the reason in the same call as the label.

`arize-phoenix-evals` is not a dependency of this repository, and using it
here would put a second LLM client, a second rate limiter and a pandas
dependency into a worker to ask a question the client already there can
ask. The judging goes through [the LLM layer](The-LLM-Layer) like every
other model call.

**One call per judgement.** Three in one call is what the phrasing split
exists to undo. The paper's judge is the one exception, for the reason
above.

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

`make assess-enrol` does the first half alone: it writes the `new` rows and
says how many artefacts this would judge, **before anybody pays for them**.

Enrolment ignores `--only`. A row sitting `new` costs nothing and no worker
looks at one, so enrolling a kind nobody asked to judge yet is free.

The queue takes no lease of its own: an assessment is claimed, held and
swept on the
[same heartbeat lease](The-Queue-Model#leases-and-why-every-failure-is-recoverable)
as every other stage's row.

---

## Cost

A model call per metric: **three per fact, two per topic, five per
question**, and one more for the paper's six scores of a root question. A
corpus of twenty thousand facts is sixty thousand calls, which is why the
default is a **sample per kind (`ASSESSMENT_SAMPLE`), newest first** and why
the phase ships off.

`ASSESSMENT_KINDS=question` is the setting that buys the most: the questions
are the deliverable, and they are the artefact whose `qa_correctness`
judgement has no counterpart anywhere upstream.

This is the only worker that loads **no encoder** — no spaCy pipeline, no
embedder, no NLI model — so it is also the cheapest stage to
[scale](Scaling) horizontally.

---

## Where a verdict shows up

Seven places, which is the point of it being a phase rather than a script.

| Where | What it shows |
|---|---|
| **Postgres** | `assessments` and `assessment_metrics`. The truth |
| **Phoenix** | One annotation per metric plus an `assessment` summary. `annotator_kind` is **LLM**, against **CODE** for the gates |
| **The API** | `/assessment`, `/assessment/quality`, `/assessment/plan`, `POST /assessment/enrol`, and the five queue verbs |
| **The UI** | The Assessment page — a tab per artefact kind, a search over the judge's own reasoning, and a checkbox per kind deciding what the queue verbs act on |
| **Dagster** | The `assessments` asset, last in the graph, with a `judge_agrees_with_the_checker` check that never fails |
| **Argilla** | A `judge` field and two metadata terms on all three datasets |
| **The export** | Three columns on the Questions sheet (`Judge`, `Judge refused by`, `Why the judge said so`) and an Assessment sheet of its own |

The Phoenix summary scores 1.0 for approved, so a project's mean under that
name **is** the approval rate. The per-metric scores keep phoenix-evals' own
direction, which is why they cannot be averaged together and why each
annotation carries its `direction` as metadata.

Best-effort, like the gate verdicts: a Phoenix that is down costs the
annotation and not the run.

---

## How varied the questions are

`make diversity` measures a set of questions the way the DataMorgana paper
(Filice et al., 2025, Appendix E) measures a benchmark, after Shaib et al.
([*Standardizing the Measurement of Text Diversity: A Tool and a Comparative Analysis of Scores*](https://arxiv.org/abs/2403.00553),
2024). It reads a workbook that `make questions-export` wrote, asks no
model, stores nothing, and runs on the host whether or not this phase is
switched on.

```bash
make questions-export OUT=set.xlsx FILTER="--status accepted --answerable --roots-only"
make diversity FILE=set.xlsx SIZE=200
```

| Metric | What it is | More varied when |
|---|---|---|
| NGD, n-gram diversity | For n = 1 to 4, the distinct n-grams over all n-grams, summed. The questions are joined end to end, so an n-gram may run from one question into the next | higher |
| SR, self-repetition | The share of questions holding a four-word run that another question also holds | lower |
| word-CR, compression ratio | The joined text's size over its size gzipped at level 9 | lower |
| PoS-CR | The same ratio over the questions' part-of-speech tags, so it reads the shape of the sentences rather than their words | lower |
| HS, homogenization | The mean cosine between every two questions' vectors | lower |
| held (v0.5.0) | Not a diversity metric: how much of a question its cited evidence already holds, the share of its content lemmas (nouns, proper nouns, adjectives) that the evidence sentences carry too, averaged over the questions that have any | an easier question, when higher |

`held` is an easiness reading after van Elburg et al.
([*Can We Evaluate RAGs with Synthetic Data?*](https://arxiv.org/abs/2508.11758),
2025, section 6.2), who name surface overlap between a generated question
and its source as one reason such questions run easy, without measuring it.
`held` is a proxy for that, not their measure, which needs a chatbot's
scores on real and generated questions. It reads the evidence sentences of
the facts a question cites, from the workbook's "The evidence they rest on"
column, which are narrower than the passages. It is reported per language,
never pooled, because each language's pipeline lemmatises its own way. A
category meant to vary wording, such as distant-from-document, should hold
less than its sibling. Against the evidence "The monthly fee for a current
account is EUR 5.", "What is the monthly fee for a current account?" holds
1.0, and "How much do I pay each month to keep my everyday account?" holds
0.25: of much, month, everyday and account, only account is in the
evidence.

Words are split at whitespace with case and punctuation kept, so "card?" and
"card" are two words. Joining the questions with one space and gzipping at
level 9 are this project's reading of the paper, which does not say. A
language written without spaces between words would need its words split by
its spaCy pipeline first; until one is, its scores mean nothing.

PoS-CR reads UPOS tags from the language's spaCy pipeline in `NLP_MODELS`,
the tagset every language shares; the report names the pipeline and its
version, because another tagset or version moves the ratio. HS embeds each
question with `EMBEDDING_MODEL`, the model that embeds the corpus, rather
than the paper's English-only MiniLM. Its cosines sit higher, so its HS is
on a scale of its own: compare it only between sets embedded alike. The
report loads both models on the host, not in `assess-worker`, so it takes
about a minute.

Each language is measured on its own. The metrics move with the size of a
set, a smaller one looking more varied, so `SIZE=` draws that many questions
from each language, the same ones on every run, and names and leaves out a
language that has fewer. Two sets compare only at one size.

`AGAINST=` compares two workbooks the way the paper (Appendix E.2) tests
two methods. Each language of both is drawn fifty times, without
replacement, to 80% of the smaller set; each draw gets all five scores; and
each metric's two lists of fifty are put to Welch's t-test. The report
prints each side's mean and spread, the difference and p, starred below
0.05, or `-` where neither side varies. The fifty draws overlap, so p is
optimistic, as it is in the paper: read the difference beside it. It
compares the paper's five metrics only, and leaves `held` out.

```bash
make diversity FILE=new.xlsx AGAINST=old.xlsx
```

`BY=category` measures each category of each language on its own, read
from the workbook's Categories column, so a question counts once in each of
its categories and one told none in no group. `BY=kind` measures each kind
of each language on its own (single, needs_both, compound), read from the
Kind column: the paper's judge is not told a question's kind, and a compound
question asks two things it was never shown how to score. And where the
workbook holds the paper's judge (the `rubric_` judgements on its Assessment
sheet), the report ends with that judge's mean scores for the same groups,
per language, per category or per kind: the mean stored score, which is the
paper's normalised mean, from 0 to 1. `BY=` measures one workbook and takes
no `AGAINST=`.

`BY=category` prints a second table, before the judge's, with three shares
per category. Since v0.4.3 `BY=kind` prints one too, with each kind's
factoid and open-ended shares; word bounds are a category's, so it has no
in-bounds column:

| Column | The share of the category's questions |
|---|---|
| in bounds | whose word count is inside the category's `words` bounds in `QUESTIONS_CATEGORIZATIONS`, a dash where it has none. A word is letters and digits, joined across a hyphen or an apostrophe, so `e-mail` and `What's` are one each |
| factoid | whose Answer form is a value or a list |
| open-ended | whose Answer form is an explanation |

The bounds are the ones configured when the report runs, read from the
stored settings through the question stage's own parser, so this table needs
the database the settings live in. A question stores the words its writer
was told and not the bounds, so one written under other bounds is counted
against today's, and the report says so.

```bash
make diversity FILE=set.xlsx BY=category
make diversity FILE=set.xlsx BY=kind
```

`BY=document` draws the paper's Figure 1, which asks whether a set
stays varied when it comes from few documents. For k = 5, 10, 15 ... up to
the language's documents, it draws fifty times k documents and `SIZE`
questions from them (200 unless given), each document giving its share, and
prints the mean part-of-speech compression ratio and its spread. A question
counts under the first document its Citations rows name, so export with
citations. It draws from questions already written, which were
deduplicated against the whole corpus, so it reads lower than writing
`SIZE` questions anew from k documents would. It needs a corpus of many
documents: one of a single document per language has no curve.

```bash
make diversity FILE=pool.xlsx BY=document SIZE=200
```

The export's filter chooses the set; the paper measured answerable
questions, which is the filter above.

---

## Labelled shares corrected by the judge

Since v0.5.0, `make diversity FILE=<workbook> LABELS=<file>` reads
reviewers' labels of some of a workbook's questions and corrects each
labelled share by the paper's judge's verdict on all of them. This is what
ARES (Saad-Falcon et al., [*ARES: An Automated Evaluation Framework for
Retrieval-Augmented Generation Systems*](https://aclanthology.org/2024.naacl-long.20/),
NAACL 2024, section 3.3) does with prediction-powered inference
(Angelopoulos et al., [*Prediction-powered
inference*](https://doi.org/10.1126/science.adi6000), Science 2023). A
judge can score every question, but only a few have a reviewer's label. The
method takes the judge's share on the many and corrects it by how far the
judge is from the labels on the few. The estimate stays unbiased whatever
the judge is like, and it gets a confidence interval.

The labels file is JSON Lines, one question a line: an integer `id`, an
optional `question`, and one field per label. The `question` is checked
against the workbook's text, so labels written for another database, whose
ids overlap, are refused. Every other field is a label, read as yes or true
(1), no or false (0), and na or null (no label), so keep the file to those
fields: a `released` flag in it would be read as a label too.

```
{"id": 9, "question": "Wann wird die Kontoführungsgebühr abgebucht?", "usable": "yes", "key_correct": "yes"}
{"id": 12, "usable": "no", "key_correct": "na"}
```

The predictor is the workbook's Judge column: `approved` is 1, `refused` 0,
and a row `not judged` is left out and counted in a closing line. The report
follows the diversity tables, per language and, with `BY=category` or
`BY=kind`, per group, and pooled as `all`:

| Column | What it is |
|---|---|
| n, N | The labelled rows, and the judged rows without a label |
| judge | The share the judge approves, over every judged row |
| labels | The share labelled yes, over the labelled rows |
| corrected | The labelled share, corrected by the judge's verdict on the rest |
| 95% interval | Its interval, clipped to [0, 1] for display |
| weight | How much of the judge's prediction was kept, from −1 to 1: 0 is the labels alone, 1 the plain method; `-` on a pooled row |

The weight is tuned from the data, as PPI++ (Angelopoulos, Duchi and
Zrnic, [*PPI++: Efficient Prediction-Powered
Inference*](https://arxiv.org/abs/2311.01453), 2023) does. A judge that
agrees poorly with the labels falls back towards the labels' own share
instead of widening the interval, as the plain method would. It can be
negative: a label whose good side is "no", such as `invalid`, is predicted
by the judge's refusal. The `all` row pools the languages by their size,
because a spot check is usually drawn evenly over languages and not in
proportion to their rows. `LABELS=` takes no `AGAINST=` and no
`BY=document`.

```bash
make diversity FILE=set.xlsx LABELS=labels.jsonl BY=category
```

Read it with three caveats:

- The labelled rows must be a random sample of the workbook's rows.
- The guarantee is asymptotic, so an interval on a few dozen labels is
  rough. Each row's interval holds on its own; claiming K rows at once
  needs z at α/(2K).
- What it buys depends on the judge. With the paper's judge on this
  project's labelled review, the intervals narrow by under 3%
  ([Measurements](Measurements#the-judges-verdict-as-a-correction-prediction-powered-inference)).
  Unanswerable questions are never judged, so their shares cannot be
  corrected this way.

---

## Configuration

| Setting | Where | What it does |
|---|---|---|
| `ASSESSMENT_ENABLED` | `.env` | Whether the phase runs at all |
| `ASSESSMENT_JUDGE_MODEL` | `.env` | Who judges on the host. **Not `LLM_MODEL`**: a model asked whether its own facts follow from its own evidence says yes, and a judge named as the writer is warned about. Unset, nothing is judged — the writer never judges itself — and `make assess-status` says so |
| `ASSESSMENT_JUDGE_CONTAINER_MODEL` | `.env` | Who judges in `assess-worker`, which does not read `ASSESSMENT_JUDGE_MODEL`. Unset, the worker judges nothing and its log says it refuses to claim work |
| `ASSESSMENT_KINDS` | `backend.env` | Which artefacts are judged |
| `ASSESSMENT_SAMPLE` | `backend.env` | How many of each kind one `start` enrols, newest first. `0` is all of them |
| `ASSESSMENT_STRATIFY` | `backend.env` | Whether that sample spans every language, and every type of question, in an order fixed by a hash of the id, instead of taking the newest. Drawn again, it is the same rows |

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).
A value the phase cannot read is refused when it is written, as every other
stage's is.

---

## Known edges

- **It decides nothing.** No stage reads `assessments.approved`.
- **`make assess` prints one line and stops** when `ASSESSMENT_ENABLED` is
  not true.
- **A judge that cannot be reached fails a row; it does not refuse an
  artefact.** One that will not answer at the start claims nothing; one
  lost mid-run fails the rows it held. The verdicts already recorded are
  unaffected; `make assess-retry`.
- **A thin verdict is neither approved nor refused.** Its stored
  `approved` is false; every reader counts it as thin.
- **Enrolment is free and judging is not.** `assess-enrol` writes the `new`
  rows and judges none of them.
- **Unanswerable questions are not enrolled.** They have no answer to judge.
- **A question judged under template version 2 carries none of the paper's
  six scores.** The version is on the row;
  `make assess-rerun ONLY="--only kind=question"` asks the new judge of
  questions already judged, clearing and replacing every stored question
  verdict.
- **A question judged under template version 3 or earlier keeps its
  `relevance` row.** Version 4 no longer asks it; the stored ones stay valid
  and counted until a rerun replaces them.

---

## Next

- [Review Workflow](Review-Workflow) — where a person settles the disagreement
- [Evaluation Harness](Evaluation-Harness) — the golden sets, which are a different thing
- [What Is A Question](What-Is-A-Question) — the gates this sits beside
- [Database Schema](Database-Schema)

---

*Authoritative source:
[`backend/assessment/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/assessment/README.md)*
