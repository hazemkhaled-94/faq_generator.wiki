# Limitations And Roadmap

Everything here is **known, recorded and deliberate**. Most are properties of
the approach rather than defects. Defects in what a run produced are in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).

## Closed in v0.2.2

v0.2.2 fixed the defects a hand review of one run traced to their causes in
the code. What each was, and what the fix does, is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
In short:

- **Parsing** removes a word struck through with a drawn line.
- **Chunking** keeps a list with its lead-in, reads each page's chapter off
  the document's own running heads and feet, and drops running feet read as
  body text, index letters, and heading segments that are a lone conjunction
  or no word at all.
- **Extraction** keeps two items of one list as two claims, and never caps a
  passage below its own sentences and list items. A `duplicate` refusal
  never pairs two facts naming different numbers, reads only the candidate's
  own language and kind, and writes nothing onto the fact it repeats. A
  pronoun an earlier noun of its statement resolves is no longer dangling.
- **The release** holds a share of each language, in proportion to the pool
  unless set, draws in hash order rather than creation order, and keeps one
  question of each twin group.
- **The duplicate gate** sets its bar by what two questions cite, and never
  refuses an answerable question as the duplicate of an unanswerable one.
- **Unanswerable questions** face a verifier judgement, `settles`, that reads
  a refuted premise, a closed list and a general rule as answers, over a
  wider probe.
- **Generation** no longer replaces an accepted draft with a widened retry. It
  pairs passages by likeness rather than reading order, deals `application`
  one passage, deals a `reason` slot facts whose evidence states a purpose,
  and tells the perturbation prompt what "answered" means.
- **The gates**: the count rule, the comparison seams, the two-item list,
  `restates`, the round trip and `compound` were each corrected, and
  `off_topic` is off.

Stored rows improve only through the re-runs
[Operations](Operations#upgrading-to-v022) lists. What v0.2.2 left open is
below, under its stage, marked **Open after v0.2.2**.

## Not implemented

### OCR

**Scanned documents are refused rather than parsed.** A document whose
characters-per-page falls below `PARSING_OCR_CHAR_THRESHOLD` is refused
*where the reason is still known*, rather than as "no extractable body text"
three steps later.

There is a placeholder in
`backend/preprocessing/parsing/pipelines/pdf.py`, and
`PARSING_OCR_CHAR_THRESHOLD` is the switch OCR will read when it is added.

### Any format other than PDF

`ALLOWED_MIME_TYPES` may only name types this build can detect from leading
bytes. Naming one without a pipeline behind it **stops the service at
start-up** rather than reading as support that does not exist.

Adding a format means adding a pipeline module;
`tests/static/test_intake_pinned.py` checks there is one per format.

### Figures

**Figures become no passage of their own.** Doing anything with them needs a
vision model to be worth having.

They are not lost — the converter's complete output is in the `parsed` bucket
and reachable through `passages.doc_item_refs`.

### Key-value form regions

Not modelled, because no document in the reference corpus has any.

## Language limits

### Two languages

German and English, named in `NLP_MODELS`. **The detector may only answer with
a language that list names**, because an answer with no pipeline behind it is
a passage nothing can read.

A French passage in a German corpus is read as German or English, whichever it
scores higher as. Adding French is the short list of edits in
[`backend/nlp/`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md#adding-a-language).

### Title-cased foreign text reaches the German vocabulary

German is in `NLP_CAPITALISED_NOUNS`, so a lower-case noun is treated as
foreign and dropped — but **a title-cased English heading defeats that**,
because every word is capitalised.

A strict `xfail` reproduces it. **Fixing it needs a signal other than case**,
because every German noun is capitalised. It is not fixable in topic
modelling.

### German compounds fragment the vocabulary

`Gewerbeimmobilienmärkte`, `Terrorismusfinanzierung` and `Unternehmenskredite`
are each **one term**, where English writes `commercial real estate`,
`terrorist financing` and `corporate credit` as words the factorisation can
share across topics.

This is why the English topics separate more cleanly than the German ones on
the same corpus. **A decompounder in the chunking pipeline would be the fix**,
and it would be a substantial change in another service.

## Chunking limits

### Another document's running foot printed over a page stays as text

**Open after v0.2.2.** A running foot the converter read as body text is
dropped only when it repeats one the document prints as its own furniture. A
foot from another document — another language's edition, say — printed over
one of its pages repeats none of the document's own, so it is kept as text
in that passage.

### Diagram labels become passage text

**Open after v0.2.2.** An illustration that prints its labels as text puts
them in a passage, because the chunker keeps all body text. A narrow filter
for runs of short, verbless, upper-case items is the proposed fix.

## Extraction limits

### A fact may drop its sentence's scope

**Open after v0.2.2.** Validation never checks that a statement keeps its
sentence's scope, so a fact that drops a restrictive clause, a negation,
"only", one condition of two or most of a list still validates. A
deterministic check was built and measured, and missed the precision bar:
a marker in another clause or another list line looks the same to it. An
entailment version did worse. **A check that aligns clause by clause**, each
list line its own unit, is the next step.

### A spelled-out number counts as a unit

spaCy's `like_num` is true of *one*, *two*, *both* and *dozen*, so a statement
saying `two parties` drawn from a source writing `2 parties` is refused as an
unsupported addition.

Narrowing the check to digit-bearing tokens would fix it, **at the cost of
missing an invented spelled-out number** — and the field it reads is shared
with question generation, so the change is not extraction's alone to make.

### A bridge cannot aggregate

A total, a difference or an average is a value that **appears in no passage**,
so it is refused.

Bridges **relate** what is written; they do not compute over it. Deliberate —
nothing here can verify arithmetic — but it means the `aggregation` question
type is served by the writer reasoning over several atomic facts, not by a
bridge.

### An outline is checked on its shape, not its content

Two lines of labels with nothing invented will pass. **The parser cannot read
a fragment**, so there is nothing stricter available that does not refuse good
outlines.

### The bridge pass depends on topic modelling

With no fit it finds no groups and writes nothing. It says so in the log
rather than failing.

## Topic modelling limits

### Some topics are document apparatus, not subjects

Some topics come out made of table headers, figure captions and front-matter
scaffolding — real repeated text that is not subject matter.

**Anticipated rather than surprising.** It is what `include_in_coverage` is
for, and the Topics page puts the table share and facts-per-passage beside the
checkbox to spot them by.

**It does mean a refit needs a few minutes of review.**

### A fit is all-or-nothing

No partial refit exists, and none can: NMF estimates every component jointly.
A new document does not make one topic stale — it makes all of them stale.

### Label carry-over is greedy

Marked `ponytail:` in the code. A label can land on the **second-best** topic
when two compete for it. **The upgrade is to solve it as an assignment
problem.**

### Topic numbers mean nothing across languages

`de #3` and `en #3` are unrelated, and a topic present in both languages is
two topics. The cost of fitting per language.

## Question generation limits

### No gate for "the question is its own fact rearranged"

**A finding, not an omission.** Two formulations were written and measured
against real rows; both refused questions as good as a benchmark question
gets.

For a single atomic fact, **a good question *is* the fact minus its answer**.
What separates a good one from a bad one is whether the answer is determinate
— and that is not lexical either.

### Two gates are opinions, and need a second model

`unanchored` and `leaks_source` are judgements, asked of
`QUESTIONS_PHRASING_MODEL`. When that is the writer's own model — which it
is with it and `QUESTIONS_VERIFIER_MODEL` unset — they are **turned off
rather than trusted**, and not asked at all. The rule half of `leaks_source`
still fires.

Recoverability stays on regardless, because it is checkable against the
passage.

### `cognitive_level` is NULL on older rows

**Deliberately not backfilled** from `question_type`: a kind's level can
change, and a column filled in afterwards would say a row was judged when
nothing had judged it.

### Near-twin questions that share only a passage

**Open after v0.2.2.** The duplicate bar now follows what two questions cite.
Twins that share only a passage and sit below `QUESTIONS_DUPLICATE_COSINE`,
or ask with a different question word, still pass: no rule built on cosine,
citations or question words separated them from sound neighbours without
rejecting usable questions. They are pinned as strict expected failures in
`tests/regression/test_question_verdicts.py`.

### A comparison whose axis only the question names

**Open after v0.2.2.** `_contrasts` now splits an answer at the seam between
the two subjects the question names. A sound comparison whose axis lives only
in the question — each side gives a value on it, and the answer never says
what is compared — is still refused, because the rule that would subtract the
question's words was deferred. These rows are pinned as expected failures.

### A list answer's item count is not checked against its passage

**Open after v0.2.2.** `fitting` now reads a two-item answer with no verb as
a list, for a type that asks for a list first. Checking the number of items
against an enumerated passage waits for re-extracted facts: until a corpus is
extracted again, the evidence itself can be incomplete.

### A passage beside its own translation reads as furniture

**Open after v0.2.2.** The boilerplate filter calls a passage furniture when
a passage of another document scores above `QUESTIONS_BOILERPLATE_COSINE`
against it. In a corpus holding one document in two languages, subject
passages sit just above that bar against their own translation, and are
never offered to the writer. Requiring the twin to share a language would
turn the filter off on a corpus of one document per language and let the
real furniture back in. Telling the two apart needs another reading first.

### The band grades spread, not hardness

**Open after v0.2.2.** Difficulty adds a point each for spanning passages,
documents and topics, for a long answer and for being a follow-up. That is
retrieval spread, not how hard a question is to answer, and the release's
band share is drawn on it. Which of the two the band should grade is a
product decision, not yet taken. The spread the fold citations used to add
is gone: see `make questions-rescore`.

### The entailment rescue scores a bare answer

**Open after v0.2.2.** When the round trip fails, the entailment pass scores
the bare key against the passage. The alternatives were calibrated — other
multilingual entailment models, the key read with its question, other
hypothesis shapes — and none rescued more sound rows than it admitted bad
ones in both languages without being tuned to the rows it was measured on.
The rescue is unchanged.

### The release reads no quality signal

**Open after v0.2.2.** The draw reads answerability, band, kind, language
and thread, and not how good a question is: even of two twins it keeps the
one its hash ranks first. It drains any bucket short of its quota, so a scarce kind is
released whole, and a thread is debited for its turns without checking them,
so a kind can be released past its quota. The stored confidence is too weak
to order by. The levers are upstream.

### `explanation_unusable` reads any proper noun as a name

**Open after v0.2.2.** The gate treats every proper-noun token as a name the
passages must carry, and a tagger marks some common nouns as proper nouns, so
a sound question can be refused. Neither matching entities only nor reading
the section paths as well measured cleanly.

### A refusal used as a key

**Open after v0.2.2.** A writer that answers with a refusal sentence — "I
cannot write a valid total from these facts" — writes a key that, as a
reason, procedure, condition or factoid, would pass every structural gate. A
`declined` field in the writer's answer shape is the proposed fix.

### `asks_nothing_new` on outline and summary facts

**Open after v0.2.2.** A follow-up citing an outline or summary fact that its
root also cited reads as asking nothing new, even when it asks about another
item of it. The gate works as specified; the deal offers it those facts.
Keeping outline and summary facts out of follow-up deals is the proposed
fix.

## Platform limits

### `EMBEDDING_MODEL` cannot be changed without a migration

The embedding columns on `passages`, `facts`, `questions` and `topics` are
`vector(1024)`. The worker refuses a model of another width at start-up rather
than letting the database refuse it one row at a time with nothing saying why.

Changing it means altering those columns, **re-embedding every stored
passage, fact and question**, and re-chunking if its window differs.

### The model is the bottleneck

Extraction and question generation are model calls, and question generation
takes most of a run's wall clock and spend — see [Measurements](Measurements).
A locally served model is one to two orders slower per call than a hosted
one. Scaling workers without scaling the model serving achieves nothing.

### Nothing backs itself up

PostgreSQL and the `documents` bucket are the two things that cannot be
regenerated. See [Operations](Operations#backups).

### The small spaCy models silently change what a fact is

`de_core_news_sm` does not tag a German modal as a finite verb. The medium
pipelines are required, not preferred.

## Operational limits

### Retention is off until asked

**Until `make logs-retention` has run once, nothing is deleted.** That is the
state the stack ships in. It ages what Elasticsearch holds; the log files are
`make logs-prune`'s.

### `init.sh` runs once

`configs/postgres/init.sh` only runs on the first boot of an empty volume.
Every change to it needs re-running by hand on an existing stack.

### A Grafana dashboard edited in the UI is lost when its JSON changes

The edit is kept until the provisioned file changes, which overwrites it.
Write a kept edit back to the JSON.

## Known upgrade paths

Each is marked `ponytail:` in the code, naming the ceiling **and** the
upgrade.

| Shortcut | Ceiling | Upgrade |
|---|---|---|
| Worker poll loop | One cheap query per worker per interval | `LISTEN`/`NOTIFY` on the status column |
| Label carry-over | Greedy; a label can land on the second-best topic | Solve as an assignment problem |
| `pyLDAvis.js_PCoA` | `np.linalg.eig` on a symmetric matrix returns complex values | `eigh` |
| Relevance log-of-zero | Every divide-by-zero inside `pyLDAvis.prepare` is silenced, not only that one | Floor the topic-term matrix at an epsilon before the call |

## Not planned

**Splitting the services further.** They share one PostgreSQL schema, one
`Status` enum and one container image, and two stages own different columns of
the same `documents` row. That is the right shape at this size; splitting
further would mean a schema and a migration history each, and a contract
between them that is not a table.

**Moving the stages into Dagster.** The watch loop, the lease sweep and
`FOR UPDATE SKIP LOCKED` are the execution model and they work.

**A quality threshold on the topics or the model's answers.** Those are
measurements, not assertions. A threshold would fail on somebody else's corpus
rather than on a regression.

## Next

- [Design Decisions](Design-Decisions) — why each of these is where it is
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Assembled from the "Limits" sections of the service READMEs and of
[`README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md#limitations).*
