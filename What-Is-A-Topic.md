# What Is A Topic

A topic is a group of words the corpus uses together. A passage is described by
how much of each topic it holds.

Topics come from the corpus's own vocabulary. No language model decides them,
nothing is pretrained, and no word list or ontology has to be supplied. A
corpus of football rules yields topics such as "offside" or "free kicks". A
corpus of warehouse manuals yields topics about picking and storage.

Example: a topic whose top terms are `penalty`, `kick`, `goalkeeper`, `area` and
`spot` holds the passages about penalty kicks. A passage on both penalties and
substitutions holds both topics, each with a weight.

## Why it matters

[Question generation](What-Is-A-Question) works one topic at a time. The facts a
question may be written from are the ones whose passage has that topic as its
strongest. A topic is therefore the unit of work, the unit of coverage reporting
and what makes a question's subject measurable. A corpus with no topics
generates no questions. Topics also group passages for the
[bridge pass](What-Is-A-Fact#bridges).

## How a fit works

Chunking stores each passage's content lemmas: nouns, proper nouns and
adjectives in dictionary form. For each language separately, the fit builds a
vocabulary from them, drops terms that are too rare or too common, weights the
rest by tf-idf and factorises the passage-by-term matrix into non-negative
components. Each component is a topic, read out as its highest-weighted terms.
The steps are in [Stage: Topic Modelling](Stage-Topic-Modelling).

- One model per language. A mixed corpus fitted as one model spends its topics
  telling the languages apart, because "delivery" and "Lieferung" share no
  characters. Topic numbers mean something only within a language, so `de #3`
  and `en #3` are unrelated.
- A fit is always the whole corpus. Every topic is defined relative to the
  others, so adding a document makes all of them stale. There is no refit of one
  topic.
- Factorisation is used rather than LDA, because LDA assumes word counts and a
  tf-idf input contradicts that. A passage is the unit rather than a sentence,
  because a sentence has too few content words to express a mixture of topics.

## What a topic carries

| Column | Holds |
|---|---|
| `language`, `topic_index` | Its identity. An index means nothing across languages |
| `top_terms` | The `TOPIC_TOP_TERMS` highest-weighted terms, which the naming model is shown |
| `label`, `labelled_by` | A name, and who gave it: `person` or the model |
| `include_in_coverage` | Whether the topic counts as a subject |
| `decided_at` | When a person last named it or set its coverage |
| `embedding` | The mean of its passages' vectors |
| `status`, `question_status` | Topic modelling's queue and question generation's queue |

`passage_topics` holds one row per passage-topic pair whose weight is at least
`TOPIC_RELATIVE_WEIGHT` times the passage's strongest. A passage's dominant
topic, its highest weight, is derived and not stored.

## Naming

Only topics with no label are offered to the model, and only those that are some
passage's strongest, since any other has no excerpt to read a name from. A name
a person typed is never overwritten. The model sees the terms and up to four
excerpts, is told which language to answer in, and sees the names already
given. A topic with no shared subject is flagged `no_subject` and stored with no
name. A fit proves the naming model reachable first: a host fit that cannot reach
it exits 1. With no model configured, naming is skipped.

A refit deletes every topic of the languages it fits, so a person's name and
coverage choice survive by being carried to the new topic that shares most of
the same passages. A decision that finds no such topic is dropped, because a
coverage report is read by its names.

## include_in_coverage

This is a per-topic human decision with no rule behind it. What counts as a
subject belongs to the corpus, not to the pipeline. Question generation skips a
topic with `include_in_coverage` false. The Topics page shows two figures to
decide by: how many of the topic's passages are tables, and validated facts per
passage. A later decision wins: a [review](Review-Workflow) answer older than
`decided_at` is not applied.

## The figure

Each fit draws every language it fits as a
[pyLDAvis](https://github.com/bmabey/pyLDAvis) page in the `export` bucket, at
`topics/<database>/<language>.html`. The factorisation it comes from is kept as
`topics/<database>/<language>.npz` in the `models` bucket. Read the page in the
Topics page, at `GET /topics/visualisation/{language}`, or with
`make topics-visualise`. `make topics-render` redraws it from the stored model
without a refit. A language with no figure gets a 404.

## Known limits of the output

These come from the input, not from defects in the service.

- Title-cased foreign text reaches the German vocabulary, because every word of
  an English heading is capitalised and the rule that drops lower-case foreign
  nouns does not fire.
- German compounds fragment the vocabulary: `Gewerbeimmobilienmärkte` is one
  term where English writes three words, so English topics separate more
  cleanly.
- Some topics are document apparatus (table headers, captions, front matter).
  `include_in_coverage` excludes them, and a refit needs a few minutes of
  review.

Figures for the measured fit are in [Measurements](Measurements#topic-modelling).

## After a refit

A fit replaces every row of the languages it fits, so every topic of those
languages returns to `new` on question generation's queue. Questions are not a
topic's and survive it. Selection skips facts an accepted question already rests
on, so the second run writes only about what the first did not reach.

## Next

- [Stage: Topic Modelling](Stage-Topic-Modelling)
- [What Is A Question](What-Is-A-Question)
- [Design Decisions](Design-Decisions)

---

*Authoritative source:
[`backend/topic_modelling/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/topic_modelling/README.md)*
