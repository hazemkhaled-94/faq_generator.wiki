# Glossary

Terms as this project uses them. Several mean something narrower here than
they do generally.

---

**Accepted** — A fact that passed every check, or a question that passed every
gate. Says the row is sound; **says nothing about what the set looks like**,
which is what the [balanced release](What-Is-A-Question#the-balanced-release)
is for.

**Answer form** — `value`, `list` or `explanation`. **Declared by the question
kind**, not chosen per question. Every gate that reads an answer reads it
against this.

**Atomic** — A fact carrying **exactly one claim**, measured as exactly one
finite verb. The unit a question is generated from.

**Atomic cap** — The most atomic facts one passage keeps, which
`EXTRACTION_MIN_OTHER_SHARE` works out to. **Since v0.2.2 never below what the
passage states**: its sentences plus its list items. A fact past it is refused
as `over_cap`.

**Bridge** — A fact stating a claim **no single passage states**, resting on
two. Produced by a separate pass over topic groups, not by the passage queue.

---

**Balanced release** — A quota drawn out of everything accepted, written as
`questions.release_id`. Nothing is deleted; the rows left out stay queryable.
A released question is always accepted.

**Band** — See *difficulty*.

**Block type** — What kind of thing a passage is: Docling's label for the
item it was cut from, such as `text`, `table`, `list_item`, `section_header`
or `code`. Routes a passage to an extractor. A passage is labelled `table` if
**any** item in it is one.

---

**Catalogue** — A stage's read-side repository, as opposed to its *queue*. The
API imports only one of the two per route.

**Chapter label** — The fields of a document's running heads or feet that
change from one run of pages to the next. Since v0.2.2 it leads every *section
path* in its chapter, and a new chapter starts with an empty trail. A page
printing only part of the label, its number without its title, stays in its
chapter.

**Citation** — **A sentence number, not a quote.** Resolved to a character
span from stored offsets.

**Claim** — One assertion. Counted as one finite verb.

**Cognitive level** — `recall`, `understand`, `apply`, `analyse`. **Derived
from the question's kind**, never judged per row. A different axis from
*difficulty*: what has to be **done** with an answer, not how hard it is to
find.

**Compound** — A question asking two things: a further question word that a
conjunction introduces, as in *When is it due and for how long?* **Since
v0.2.2** a question word anywhere else opens a clause inside the one question
and does not count. A gate.

**Content lemma** — A noun, proper noun or adjective, reduced to dictionary
form. The vocabulary a topic model is fitted over.

**Correlate** — A pronoun standing in for the clause or object beside it
rather than for a noun: German `es` in *sofern es die Bedingungen gestatten*.
Since v0.2.2 **not read as dangling**.

**Corpus** — Every document in one deployment.

---

**Deal** — What question generation offers the writer: a sample of a topic's
facts, shaped by the band the plan asked for.

**Derived** — Computed from other columns by a rule, never judged. *Difficulty*
and *cognitive level* are both derived, so nobody has to hold an opinion about
a row.

**Difficulty** — `easy`, `medium`, `hard`. **Derived** from five points: three
scopes, a long answer, and being a follow-up. 0–1 easy, 2 medium, 3+ hard.
Says how far an answer is **spread** — how hard it is to *find*.

**Digest** — A `summary` or an `outline`: a fact standing in for a **whole
passage** rather than asserting something about it.

**Document** — One kept file. **Identified by the SHA-256 of its bytes**,
which is its primary key and its object key.

**Dominant topic** — A passage's highest-weighted topic. **Derived, not
stored.**

---

**Evidence span** — The characters of a passage a fact rests on, resolved from
its cited sentence numbers.

---

**Fact** — One claim drawn out of a passage, with a pointer back to the exact
text supporting it. **Not what a model said — what a model said that survived
a check against its source.** Four kinds: `atomic`, `summary`, `outline`,
`bridge`.

**Fit** — One run of topic modelling, over the whole corpus, replacing every
topic. Always all-or-nothing.

**Fixed (setting)** — Served read-only as the deployment's, and never stored.
The pool sizes, read before a service could ask a database for anything; the
addresses and host names; the eight model settings, so the host and the
containers each keep their own; the three spaCy pipeline settings and
`WORKER_POLL_SECONDS`.

**Fold** — A citation a `duplicate` refusal added to the fact it repeated,
before v0.2.2: a `fact_passages` row at a position above 0 on anything but a
bridge. It counted the refused passage towards the scope of every question
asked of that fact. **v0.2.2 writes none**, and `make extract-dedup` takes
them out.

**Furniture** — What a page prints around its content: running heads and
feet, page numbers. Docling keeps it out of the body and chunking keeps it
out of the passages, since v0.2.2 also where Docling read it as body text. In
question generation, the corpus's own boilerplate — a contents page, a
copyright notice — found as a passage whose vector nearly matches one in
another document, and never offered to the writer. A passage's translation
can match that closely, so in a corpus of one document per language it reads
as furniture too: **not fixed in v0.2.2**, see
[docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#a-translation-read-as-furniture).

---

**Gate** — A check a candidate question must pass. Eighteen of them, applied
cheapest first. **A question that fails one is stored with the gate's name**,
not dropped.

**Golden cases** — Hand-written cases in `evaluation/cases.py`, used to score
a served model. Read by both the pytest layer and Phoenix.

---

**Heading trail** — See *section path*.

---

**Kind** — Of a fact: `atomic`, `summary`, `outline`, `bridge`. Of a question:
one of the thirteen forms. **Always a form, never a subject.**

---

**Lead-in** — A paragraph ending in ":" that introduces a list. **Since v0.2.2
it travels with its list** across a passage boundary: into the list's passage,
or onto its heading trail when the two do not fit together. A list longer than
one passage carries it on the trail of every passage after the first. Since
v0.4.4 a list item ending on a colon, as a page join leaves one, is a lead-in
too and heads the list after it.

**Lease** — How many heartbeats a claim may miss before another run sweeps it
and fails the row. **One for every stage**, neither configured nor derived: a
live worker refreshes its claim every `HEARTBEAT_SECONDS` and keeps it however
long the work runs.

---

**Narrowing** — Running a queue verb against one item instead of the whole
queue. A `WHERE` on the stage's own table and nothing more.

---

**Oversized** — A count of passages above the token budget. **Expected to be
0**; anything above means the chunker's split did not happen and those
passages will be truncated when embedded.

---

**Passage** — A chunk of a document **with every sentence numbered**. The unit
everything downstream works in.

**Plan** — One slot per question for a topic, each carrying the kind, the
band, and whether it is meant to have an answer. Made before anything is
written.

**Planned difficulty** — The band the plan asked for, stored beside the band
the question turned out to be. **The two disagreeing is a measurement of the
plan, not a fault in the row.**

**Predicates** — The finite-verb count stored on each numbered sentence.

**Provenance** — What produced a row: the model, the prompt version, the
temperature, the spaCy model and version, the settings version.

---

**Queue (as a component)** — A stage's write-side repository: claims rows and
records outcomes. As opposed to its *catalogue*.

**Queue (as a concept)** — A status column, a worker that drains it, and a way
to put rows on or off it. **Nothing starts by itself.**

---

**Recoverability** — Whether a second model, shown **only the cited
passages**, can get the answer back out. The gate no similarity measure makes.

**Refused / rejected** — Stored with the reason, never dropped. The rate at
which it happens is the measurement.

**Release** — See *balanced release*.

**Rescore** — Rewrite stored questions' scopes and difficulty from the facts
they cite now, **without calling a model**. **For after `make extract-dedup`
only**, and before *reverify*: the fold citations the dedup takes out would
otherwise have re-verify reject sound questions as `source_changed`. After a
re-extraction or a deletion, leave it out: the question lost a fact it rested
on, and `source_changed` is right.

**Revalidate** — Re-judge stored facts **without calling the model**, because
the checks are structural.

**Reverify** — Re-check stored questions through the gates that need no model.
**Only ever rejects.**

**Revocabulary** — Re-read stored passages' language and lemmas **without
re-chunking**. Leaves sentence offsets alone.

---

**Sample** — The facts the writer is shown for one candidate question.
`QUESTIONS_FACT_SAMPLE` caps it, **divided between the passages it holds**.

**Scope (narrowing)** — `document`, `passage` or `topic`. Which a stage
accepts is its own.

**Scope (of a question)** — `passage_scope`, `document_scope`, `topic_scope`.
The three criteria difficulty is derived from.
**`cross_document` is the one a retriever cannot fake.**

**Section path** — The headings a passage sat under, stored as
`section_path` and shown to both model stages. Since v0.2.2 it is led by its
*chapter label* where the document's running heads name one. Its headings are
joined by ` > `, and since v0.4.4 one holding ` > ` is written ` › `.

**Settles** — The verifier's judgement on a question written to have no
answer: the passages `answers` it, `refutes` its premise (a closed list or an
exception included), cover its case by a general `rule`, or are `silent`.
**Only `silent` keeps the question.** Kept in `gate_scores` as an opinion,
with no margin, so it moves no confidence. New in v0.2.2;
`make questions-rejudge` asks it of questions already accepted.

**Shape (of a sample)** — `single`, `cross` or `bridge`. What the band asked
for actually chooses.

**Stale** — What a setting change leaves behind: stored output produced under
the old value. **Nothing is requeued**; the surface says what went stale and
names the stage.

**Stage** — One of six: ingestion, parsing, chunking, extraction, topic
modelling, question generation, with assessment a seventh run after them.
Each but ingestion runs off a queue, drained by a worker of its own;
ingestion is synchronous.

**Sweep** — Failing a claim that outlived its lease, so a row a dead worker
held is recoverable rather than invisible.

---

**Thread** — A follow-up conversation. `follows_id` and `thread_position`
carry it. **A follow-up may lean on the conversation** — that is the point.

**Topic** — A group of words the corpus uses together. **The unit of work for
question generation**, and the unit of coverage reporting.

**Twin** — Of a fact, the stored fact a `duplicate` refusal names; since
v0.2.2 the refusal writes nothing onto it. Of a question, an accepted question
near enough to refuse it as `duplicate`; the release keeps one question of
each twin group, the one the draw's hash ranks first.

---

**Unanswerable** — A question written to have **no answer in the corpus**, by
perturbing a verified fact just out of reach. Tests whether a chatbot says it
does not know.

**Unplaced passage** — One with no topic membership: it holds none of the
surviving vocabulary, or every weight fell below the floor.

---

**Verifier** — The **second** model, which checks that a question's answer is
in the passages it cites. **Meant to be different from the writer** — a model
marking its own work recovers what it just wrote, and the worker warns when
it is the writer's.

---

**Writer** — The model that writes a candidate question from a sample of
facts.

---

## Status values

| Status | Means |
|---|---|
| `new` | Arrived. **No worker looks at it** |
| `pending` | Asked for. The only status a worker claims |
| `in_progress` | Claimed, with a timestamp |
| `parsed` / `chunked` / `extracted` / `modelled` / `generated` / `assessed` | Done, per stage |
| `failed` | With a reason recorded. `retry` moves it back |

## Fact rejection codes

`evidence_absent` · `copied` · `asserts_nothing` · `not_atomic` ·
`unsupported_addition` · `unresolved_reference` · `not_condensed` ·
`not_listed` · `not_bridging` · `over_cap` · `duplicate`

## Question rejection codes

`malformed` · `compound` · `answer_too_short` · `answer_too_long` ·
`wrong_form` · `off_topic` · `wrong_type` · `restates_question` ·
`explanation_unusable` · `asks_nothing_new` · `off_thread` · `duplicate` ·
`answerable_after_all` · `leaks_source` · `unanchored` · `not_recoverable` ·
`answer_incomplete` · `answerable_elsewhere` · `source_changed`

## Ingest outcomes

`stored` · `duplicate_bytes` · `too_large` · `unsupported_type`

---

*See [What Is A Fact](What-Is-A-Fact) and
[What Is A Question](What-Is-A-Question) for what each code means.*
