# Limitations And Roadmap

Everything here is **known, recorded and deliberate**. Most are properties of
the approach rather than defects. Defects in what a run produced are in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).

## Closed in v0.3.0

v0.3.0 fixed the defects a hand review of the v0.2.2 rebuild traced to their
causes. What each was, what the fix does and what it measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
In short:

- **Parsing** removes only the struck letters of a word, drops text the page
  clips out of view, joins a raised ordinal suffix to its number, and joins
  a table broken at a page or inside a wrapped cell.
- **Chunking** names a one-page chapter from its own foot, respaces a
  letter-spaced label, carries a lead-in across a sub-heading, joins a
  sentence a page break cut, turns a paragraph repeating a heading into one,
  reads index letters from headings too, and nests an indented list.
- **Extraction** keeps a rule whole with its exception and its conditions,
  states what an excerpt establishes in its summary, and stops refusing
  sound facts for a pronoun, a verb form, a sentence cut or a heading's word.
- **Topics** are fitted on the passages that carry facts, named in one call
  per language off their fact-bearing passages, and place a passage the fit
  dropped at the nearest centroid.
- **Question generation** deals a second passage only beside a close fact,
  offers a list whole, keeps a change log's quotations for last, skips one
  slot rather than the whole topic when the provider refuses a prompt, lets
  the writer decline a slot, types a question by its opening, turns an
  unanswerable question its topic answers into an answerable one, and asks
  the verifier which released questions want one answer.
- **A passage beside its own translation** is no longer read as furniture:
  repetition is read within one language. A corpus holding one document per
  language therefore has no repetition filter.
- **`explanation_unusable`** reads an explanation's figures, not its names.
- **A refusal used as a key**: the writer declines the slot instead.
- **`asks_nothing_new`** lets a turn citing only its root's summary or
  outline move on when its key says something new to the thread.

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

### Questions that need three passages

**No question cites three passages, and none is made to need three.** A
question is single- or two-passage, and a bridge rests on two passages. A
three-passage question would take one of three shapes: a chain, where one
passage defines the subject of a second whose rule depends on a third; an
intersection, where a case meets conditions from three passages; or a
comparison or total across three cases. It is only worth its label if a test
shows that no two of its passages answer it: the per-passage recovery run with
each passage left out in turn, at about USD 0.54 to 0.97 per build.

That test is the two-passage check run three times over, and the two-passage
check does not yet separate honest questions from padded ones. In the v0.3.13
cycle, no recall rule tried on 31 honest and 45 padded questions kept 75% of the
honest ones two-passage while relabelling 70% of the padded ones.

Once it does, the first shape to build is a comparison or a total across three
sections under one parent heading, made at the question stage. A total can be
checked without a model call: each cited passage must hold one of its numbers.
The Laws of the Game hold 36 (German) and 37 (English) parent headings with
three or more such sections. They hold only 12 and 15 directed chains of
references, nearly all of them through a passage that only lists headings, and
whose middle passage a chatbot does not need.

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

**Narrowed in v0.3.0 and v0.3.6, open.** The parser drops text the page clips
out of view. Since v0.3.6 a clipped character counts as shown only where the
visible page has the same character in the same place, so a label hidden over
a visible line or inside a large letter's box goes too. A label printed in
view is still body text, and the chunker keeps all body text. See
[docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#signal-diagram-labels-become-passage-text).

## Extraction limits

### A fact may drop its sentence's scope

**Narrowed in v0.3.0, open.** The atomic prompt now keeps a rule whole with
its conditions, its exception and the set an *only* closes. Validation still
never checks that a statement keeps its sentence's scope, so a fact that drops a restrictive clause, a negation,
"only", one condition of two or most of a list still validates. A
deterministic check was built and measured, and missed the precision bar:
a marker in another clause or another list line looks the same to it. An
entailment version did worse. **A check that aligns clause by clause**, each
list line its own unit, is the next step.

### A near statement of another rule is refused as a duplicate

**Open after v0.3.0.** Fact dedup refuses a statement close enough to a
stored one as its twin, whatever words the two differ by, so a rule that
differs from a stored one by a condition or a party can be lost. A guard
that kept two statements apart when every word one lacks is in the other's
passage was built for v0.3.0 and reverted: on the rebuilt facts it kept
far more restatements of one rule apart than distinct rules it saved
([the counts](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#extraction)).

### A spelled-out number counts as a unit

**Narrowed in v0.3.0, open for bridges.** A fact drawn from one passage reads
a number word as its figure wherever the language's number-word table names it
— German and English, up to twelve, ordinals included — so `two parties` drawn
from a source writing `2 parties` validates. A bridge's check reads its cited
sentences alone and no number word as a figure, and spaCy's `like_num` is true
of *two*, so the same claim written as a bridge is still refused as an
unsupported addition. Outside the table a number word is read as written, for
any fact.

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

**It does mean a refit needs a few minutes of review.** Since v0.3.0 the fit
reads only the passages that carry a validated fact, which keeps headings,
page numbers and contents pages out of it.

### A fit is all-or-nothing

No partial refit exists, and none can: NMF estimates every component jointly.
A new document does not make one topic stale — it makes all of them stale.

### Label carry-over is greedy

Marked `ponytail:` in the code. A label can land on the **second-best** topic
when two compete for it. **The upgrade is to solve it as an assignment
problem.**

It also carries the old naming. A topic whose top terms still match keeps
the name an earlier fit gave it, so after an upgrade only the topics named
afresh are named the v0.3.0 way; the topic review renames the rest.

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
`tests/regression/test_question_verdicts.py`. Since v0.3.0 the release asks
the verifier whether each released question and its nearest released
neighbour want one answer, and keeps one of each pair it says do; the pool
still holds both.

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

### Unanswerable questions are not released

**Open after v0.3.0.** The `settles` judgement that keeps a question written
to have no answer still reads too many of the ones the material does
answer as silent, and a second opinion from another model narrowed that but
did not close it ([the rates](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#unanswerable-questions-the-passages-answer)).
A release holding such questions would
test a chatbot for saying no to questions it should answer, so
`QUESTIONS_RELEASE_UNANSWERABLE` ships at 0 until the rate is at or below
0.15 in every release language.

### Heading levels read off numbering out of sequence

**Open after v0.3.0.** Docling puts numbering levels and style levels on one
scale, so a quoted `5.3` heading becomes the parent of the section it is
quoted in, and in a change log a stale numbered heading parents the rules
after it. Validating the numbering in sequence would remove the wrong parent;
it needs Docling's style inference, which is not a public interface, and the
right parent needs words.

### Two-column pages and a group heading set like its children

**Open after v0.3.0.** A two-column page can come out interleaved, and a
group heading in the same size as its children (a different family or
colour only) gets their level. Both need a better layout or heading model.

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
