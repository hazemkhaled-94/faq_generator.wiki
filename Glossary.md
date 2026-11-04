# Glossary

Terms as this project uses them. Several mean something narrower here than
in general use.

**Accepted**: a fact that passed every check, or a question that passed every
gate. It says nothing about the shape of the set: see [balanced
release](What-Is-A-Question#the-balanced-release).

**Answer form**: `value`, `list` or `explanation`. The question kind declares
it, and every gate that reads an answer reads it against the form.

**Atomic**: a fact with exactly one claim, measured as one finite verb. A
question is generated from an atomic fact.

**Atomic cap**: the most atomic facts one passage keeps, set by
`EXTRACTION_MIN_OTHER_SHARE` and never below the passage's sentences plus list
items. A fact past it is refused as `over_cap`.

**Balanced release**: a quota drawn from everything accepted and written as
`questions.release_id`. Nothing is deleted. A released question is always
accepted.

**Band**: see *difficulty*.

**Block type**: Docling's label for the item a passage was cut from (`text`,
`table`, `list_item`, `section_header`, `code`). A passage with any table item
is `table`.

**Bridge**: a fact stating a claim no single passage states, resting on two. A
separate pass over topic groups produces it.

**Catalogue**: a stage's read-side repository, as opposed to its *queue*.

**Chapter label**: the part of a document's running heads or feet that changes
between runs of pages. It leads each *section path* in its chapter.

**Citation**: a sentence number, not a quote, resolved to a character span
from stored offsets.

**Claim**: one assertion, counted as one finite verb.

**Cognitive level**: `recall`, `understand`, `apply` or `analyse`. Derived
from the question kind. It says what must be done with an answer, not how hard
it is to find.

**Compound**: a gate for a question asking two things, where a conjunction
introduces a further question word.

**Content lemma**: a noun, proper noun or adjective in dictionary form. A
topic model is fitted over these.

**Correlate**: a pronoun standing for a clause, such as German `es` in "sofern
es die Bedingungen gestatten". It is not read as dangling.

**Corpus**: every document in one deployment.

**Deal**: what question generation offers the writer: a sample of a topic's
facts, shaped by the planned band.

**Derived**: computed from other columns by a rule, never judged, as
*difficulty* and *cognitive level* are.

**Difficulty**: `easy`, `medium` or `hard`, derived from five points: three
scopes, a long answer and being a follow-up. 0 to 1 is easy, 2 medium, 3 or
more hard. It says how far an answer is spread.

**Digest**: a `summary` or an `outline`, a fact standing in for a whole
passage.

**Document**: one kept file, identified by the SHA-256 of its bytes, which is
its primary key and object key.

**Dominant topic**: a passage's highest-weighted topic, derived and not
stored.

**Evidence span**: the characters of a passage a fact rests on.

**Fact**: one claim drawn from a passage, with a pointer to the supporting
text. Kinds: `atomic`, `summary`, `outline`, `bridge`.

**Fit**: one run of topic modelling over the whole corpus, replacing every
topic.

**Fixed (setting)**: served read-only and never stored: pool sizes, addresses,
host names, the eight model settings, the three spaCy pipeline settings and
`WORKER_POLL_SECONDS`.

**Fold**: a citation a `duplicate` refusal added to the fact it repeated: a
`fact_passages` row at a position above 0 on anything but a bridge. `make
extract-dedup` removes them.

**Furniture**: what a page prints around its content, such as running heads
and page numbers. Chunking keeps it out of passages. Question generation also
never offers the writer a passage whose vector nearly matches one in another
document in the same language, so a passage and its translation are not
furniture. A language held by one document gets no such filtering: see
[docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-292-a-language-held-by-one-document-gets-no-boilerplate-filtering).

**Gate**: a check a candidate question must pass. There are eighteen, applied
cheapest first. A question that fails one is stored with the gate's name.

**Golden cases**: hand-written cases in `evaluation/cases.py` that score a
served model.

**Heading trail**: see *section path*.

**Kind**: of a fact, `atomic`, `summary`, `outline` or `bridge`. Of a
question, one of thirteen forms, never a subject.

**Lead-in**: a paragraph or list item ending in ":" that introduces a list. It
travels with its list across a passage boundary, on the heading trail when
needed.

**Lease**: how long a claim may go unrefreshed before another run sweeps it
and fails the row. It is the same for every stage. A live worker refreshes its
claim every `HEARTBEAT_SECONDS`.

**Narrowing**: running a queue verb on one item instead of the whole queue.

**Oversized**: a count of passages above the token budget. Expected to be 0.
Above 0, those passages are truncated when embedded.

**Passage**: a chunk of a document with every sentence numbered. Everything
downstream works in passages.

**Plan**: one slot per question for a topic, each with a kind, a band and
whether it has an answer. It is made before anything is written.

**Planned difficulty**: the band the plan asked for, stored beside the actual
band. A mismatch measures the plan.

**Predicates**: the finite-verb count stored on each sentence.

**Provenance**: what produced a row: model, prompt version, temperature, spaCy
model and settings version.

**Queue (component)**: a stage's write-side repository, which claims rows and
records outcomes.

**Queue (concept)**: a status column, a worker that drains it, and a way to
put rows on and off it. Nothing starts by itself.

**Recoverability**: whether a second model, shown only the cited passages, can
get the answer back out.

**Refused, rejected**: stored with the reason, never dropped.

**Release**: see *balanced release*.

**Rescore**: rewrite stored questions' scopes and difficulty from the facts
they cite, without a model call. Run it only after `make extract-dedup`,
before *reverify*. After a re-extraction or deletion, skip it:
`source_changed` is then correct.

**Revalidate**: re-judge stored facts without a model call.

**Reverify**: re-check stored questions through the gates that need no model.
It only rejects.

**Revocabulary**: re-read stored passages' language and lemmas without
re-chunking.

**Sample**: the facts the writer sees for one candidate question, capped by
`QUESTIONS_FACT_SAMPLE` and divided between its passages.

**Scope (narrowing)**: `document`, `passage` or `topic`; each stage accepts
its own.

**Scope (question)**: `passage_scope`, `document_scope` or `topic_scope`, the
criteria difficulty derives from.

**Section path**: the headings a passage sat under, stored as `section_path`
and joined by ` > `. A heading containing ` > ` is written ` › `. Chapter
label leads it.

**Settles**: the verifier's judgement on a question written to have no answer.
The passages `answers` it, `refutes` its premise, cover it by a general
`rule`, or are `silent`. Only `silent` keeps the question. It is an opinion
with no margin. `make questions-rejudge` asks it of accepted questions.

**Shape (sample)**: `single`, `cross` or `bridge`.

**Stale**: stored output made under a setting's old value. Nothing is
requeued.

**Stage**: one of ingestion, parsing, chunking, extraction, topic modelling
and question generation, with assessment run after them. Each but ingestion
runs off a queue with its own worker. Ingestion is synchronous.

**Sweep**: failing a claim that outlived its lease.

**Thread**: a follow-up conversation, carried by `follows_id` and
`thread_position`.

**Topic**: a group of words the corpus uses together. It is the unit of
question generation and of coverage reporting.

**Twin**: of a fact, the stored fact a `duplicate` refusal names. Of a
question, an accepted question near enough to refuse another as `duplicate`.
The release keeps one question per twin group.

**Unanswerable**: a question written to have no answer in the corpus, by
perturbing a verified fact just out of reach.

**Unplaced passage**: a passage in no topic.

**Verifier**: the second model, which checks that a question's answer is in
the passages it cites. It should differ from the writer. The worker warns when
it does not.

**Writer**: the model that writes a candidate question from a sample of facts.

## Status values

| Status | Means |
|---|---|
| `new` | Arrived. No worker looks at it |
| `pending` | Asked for. The only status a worker claims |
| `in_progress` | Claimed, with a timestamp |
| `parsed`, `chunked`, `extracted`, `modelled`, `generated`, `assessed` | Done, per stage |
| `failed` | A reason is recorded. `retry` moves it back |

## Fact rejection codes

`evidence_absent`, `copied`, `asserts_nothing`, `not_atomic`,
`unsupported_addition`, `unresolved_reference`, `not_condensed`,
`not_listed`, `not_bridging`, `over_cap`, `duplicate`

## Question rejection codes

`malformed`, `compound`, `answer_too_short`, `answer_too_long`,
`wrong_form`, `off_topic`, `wrong_type`, `restates_question`,
`explanation_unusable`, `asks_nothing_new`, `off_thread`, `duplicate`,
`answerable_after_all`, `leaks_source`, `unanchored`, `not_recoverable`,
`answer_incomplete`, `answerable_elsewhere`, `source_changed`

## Ingest outcomes

`stored`, `duplicate_bytes`, `too_large`, `unsupported_type`

See [What Is A Fact](What-Is-A-Fact) and
[What Is A Question](What-Is-A-Question) for what each code means.
