# What Is A Topic

A topic is a **group of words the corpus uses together**, and a passage is
described by how much of each topic it holds.

Not decided by a language model, and not by comparing the corpus to anything
outside it. Nothing here is pretrained and the fit embeds nothing: the
vocabulary is the corpus's own. Since v0.3.0 a passage the fit places in no
topic joins the topic of its language whose centroid is nearest, by the
vectors `EMBEDDING_MODEL` stored for the passages.

> Point it at a bank's procedures and the topics are about banking. Point it
> at a warehouse's manuals and they are about warehousing. No word list, no
> ontology and no domain model has to be supplied or maintained.

## Why it matters to the rest of the pipeline

[Question generation](What-Is-A-Question) works **one topic at a time**: the
facts a question may be written from are the ones whose passage has that topic
as its strongest.

So a topic is the unit of work, the unit of coverage reporting, and the thing
that makes a question's subject measurable.

**A corpus with no topics generates no questions.**

It is also what groups passages for the [bridge pass](What-Is-A-Fact#bridges).

## How a fit works, in one paragraph

Chunking has already stored each passage's **content lemmas** — nouns, proper
nouns and adjectives, reduced to dictionary form. For each language
separately, this stage builds a vocabulary from them, drops the terms too rare
to mean anything and too common to distinguish anything, weights what is left
by **tf-idf**, and factorises the passage-by-term matrix into a small number
of non-negative components. Each component is a topic, read out as its
highest-weighted terms. Each passage is then scored, and the weights above a
floor are stored. A served model names each topic. Finally the model is drawn
as an interactive figure.

## One model per language

A corpus of German and English passages fitted as one model spends its topics
**telling the two languages apart** rather than telling subjects apart.
"delivery" and "Lieferung" are the same subject and share no characters, so
the factorisation sees two unrelated terms and the strongest signal in the
matrix becomes the language itself.

The cost: topic numbers are only meaningful within a language — `de #3` and
`en #3` are unrelated — and a topic present in both languages is two topics.

A passage with **no language** is in no model. See
[What Is A Passage](What-Is-A-Passage#language-per-passage).

## A fit is always the whole corpus

Non-negative matrix factorisation estimates every component **jointly**. Each
topic is defined relative to all the others over one vocabulary, so there is
no such thing as refitting one topic: adding a document does not make one
topic stale, **it makes all of them stale**.

That is why this stage alone has no per-item controls and no `start`. A fit is
**asked for**, and one ask replaces the model of every language it fits.

Gensim's `Nmf.update()` would allow incremental training and is deliberately
not used: the vocabulary is fixed at construction, so a new document's novel
terms would be silently dropped, and the result would come to depend on
ingestion order — which is exactly what `TOPIC_RANDOM_STATE` exists to
prevent.

## Why factorisation rather than LDA

LDA is defined over **counts** — words drawn from a multinomial. A tf-idf
weighted input contradicts its own likelihood.

Factorisation carries no such assumption, and weighting the input is what
stops one dominant vocabulary spreading across every topic: unweighted, the
topics overlap heavily in their terms and read as one subject seen several
ways.

The weights it returns are normalised, so a membership still reads as a share.

## Why a passage rather than a sentence

A sentence carries too few content tokens to express a mixture of topics at
all, and some hold none of the vocabulary. A passage does, and it is also the
unit a fact cites.

## What a topic carries

| Column | Holds |
|---|---|
| `language`, `topic_index` | Its identity. Unique together; an index means nothing across languages |
| `top_terms` | `TOPIC_TOP_TERMS` highest-weighted terms — its readable identity, and what the naming model is shown. A label is carried across a refit by the passages a topic holds, not by these |
| `label` | A name, from the model or a person |
| `labelled_by` | `person`, or the model identifier |
| `include_in_coverage` | Whether this counts as a subject |
| `decided_at` | When a person last named it or set its coverage |
| `embedding` | The mean of its passages' vectors, written by every fit. The fit reads it to place a passage it put in no topic |
| `status`, `error`, `claimed_at` | Topic modelling's queue |
| `question_status`, … | Question generation's queue |
| `corpus_passages`, `corpus_vocabulary`, `passages_without_topics` | What the fit was over |

`passage_topics` holds one row per passage-topic pair whose weight is at
least `TOPIC_RELATIVE_WEIGHT` times the passage's strongest (since v0.5.2;
`TOPIC_MIN_WEIGHT`, an absolute floor, before), with the weight constrained
to `(0, 1]`.

The **dominant** topic — a passage's highest weight — is derived, not stored.
It is declared once beside the table rather than in either service, because
two services read it, and with `DISTINCT ON` rather than a max-weight join so
two topics tied at the same weight yield one row.

## Naming

Only topics holding **no** label are offered to the model, and since v0.4.4
only those that are some passage's strongest: one that is nobody's strongest
holds no fact and has no excerpt to read a name off, so it stays unnamed. A name a person typed is never overwritten, and neither is one just
carried over. The model is also shown the names already given, and a name it
repeats is not stored.

The terms alone are a thin prompt — a dozen words can read as several subjects
at once — so up to four of the topic's strongest passages go in with them,
truncated to 400 characters each. The model is told which language to answer
in, because the coverage report is read in that language.

It is told to flag a topic whose terms share no subject, in a `no_subject`
field of its answer (prompt 3, v0.4.4), and **a flagged topic is stored with
no name**, in any language: a wrong name is worse than none. Before, only the
words `Mixed` and `gemischt` were read as that answer. Two or more trailing
words more than half the names share are taken off as the corpus's domain
only when they are a prepositional phrase (`im Fussball`, `in banking`), read
from the language's parse, so no name is left as `Fees for` or `Debit`.

A configured naming model is proved before the fit starts: a host fit that
cannot reach it exits 1, and a watching worker waits for it. Only a model lost
in the middle of a fit is logged and the topic left unnamed, since losing the
names is better than losing the fit. With no model configured the step is
skipped entirely.

### Labels survive a refit

A fit deletes every topic of each language it fits, so a name somebody typed
survives only by being re-attached. `carry_labels` moves a person's name and
coverage choice to the new topic holding most of the passages they were made
for: each of the two topics must hold a strict majority of the other's
dominant passages. Each previous label is used at most once, and a model's
name is given again by the next fit.

A decision that finds no such topic **is dropped** rather than kept wrongly,
because a coverage report is read by its names. The `include_in_coverage`
flag and `decided_at` travel with the label.

This is a greedy pass, marked `ponytail:` in the code: a label can land on the
second-best topic when two compete for it. The upgrade is to solve it as an
assignment problem.

## `include_in_coverage`

A **per-topic human decision with no rule behind it**. What counts as a
subject belongs to the corpus, not to the pipeline. Nothing in the code
decides it.

A topic with `include_in_coverage = false` is skipped by question generation —
it is the neutral switch for *"this is not a subject"*.

The Topics page puts the two figures worth reading it off beside the checkbox:
how many of a topic's passages are **tables**, and **validated facts per
passage**.

The later decision wins. `decided_at` records when a person last named a
topic or set its coverage, and a [review](Review-Workflow) answer given before
then is not applied. A review answer without a name keeps the topic's name and
`labelled_by`; one without a coverage answer keeps its coverage.

## The figure

Each fit draws every language it fits as a [pyLDAvis](https://github.com/bmabey/pyLDAvis)
page, stored in the `export` bucket under `topics/<database>/<language>.html`.
The factorisation it is drawn from is kept as
`topics/<database>/<language>.npz` in the `models` bucket, and the previous
fit's two go to the `archive` bucket first. `<database>` is the path of
`DATABASE_URL` (v0.4.4), so two databases on one store keep their own; the
old key `topics/<language>.*` is not read.

Read it in the Topics page's Analysis fold, at
`GET /topics/visualisation/{language}`, or as a file with
`make topics-visualise`.

Drawn **during the fit** rather than on demand, because it needs the weight of
every term in every topic and the database keeps only a topic's top terms.
`make topics-render` redraws a page from the stored model without a refit. A
language with no figure gets a 404 from the route, and the page says so.

The pages are **self-contained** — d3 and the LDAvis script are inlined, so
nothing is fetched when one is opened. Topics keep the numbers they were
fitted with, so topic 3 in the figure is topic 3 in the table beside it.

## Known limits of the output

Properties of the input, not defects in the service. Read off a real fit.

- **Title-cased foreign text reaches the German vocabulary.** German is named
  in `NLP_CAPITALISED_NOUNS`, so a lower-case noun is treated as foreign and
  dropped — but a *title-cased* English heading defeats that, because every
  word is capitalised. One real German topic came out as
  `market, due, concentration, financial, with, serious, incidents,
  consequences, of`: **part of the German corpus spent on an English topic.**
  A strict `xfail` reproduces it. Fixing it needs a signal other than case.
- **German compounds fragment the vocabulary.** `Gewerbeimmobilienmärkte` and
  `Terrorismusfinanzierung` are each one term, where English writes
  `commercial real estate` and `terrorist financing` as words the
  factorisation can share across topics. This is why English topics separate
  more cleanly on the same corpus. A decompounder in chunking would be the
  fix.
- **Some topics are document apparatus rather than subjects** — table
  headers, figure captions, front-matter scaffolding. Anticipated rather than
  surprising: it is what `include_in_coverage` is for, and it means a refit
  needs a few minutes of review.
- **English topics separate more cleanly** on the same corpus, for the reason
  above. Each language's figures for the measured fit are on
  [Measurements](Measurements#topic-modelling).

## What a refit does downstream

A fit replaces every row of the languages it fits, so **every topic of those
languages returns to `new`** on question generation's queue and the questions
are written again.

The questions themselves are **not** a topic's and survive it. Selection skips
the facts an accepted question already rests on, so the second run writes only
about what the first did not reach — without that skip, the writer would be
paid for once per duplicate before the dedup gate could throw it away.

## Next

- [Stage: Topic Modelling](Stage-Topic-Modelling) — the eleven steps in order
- [What Is A Question](What-Is-A-Question)
- [Design Decisions](Design-Decisions)

---

*Authoritative source:
[`backend/topic_modelling/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/topic_modelling/README.md)*
