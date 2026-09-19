# Design Decisions

The decisions that shaped this pipeline, and the measurement behind each.

Most were arrived at by measuring something that did not work. The numbers
below were taken on a real corpus — 501 German and 240 English passages across
a few hundred documents.

---

## A citation is an index, not a quote

Every sentence of every passage is **numbered** and its offsets stored. A fact
says "sentence 4"; the span is resolved afterwards.

**Why:** a citation cannot be approximately right. There is no quote to search
for, nothing to match character for character, and no near miss.

**Consequence:** there is **no similarity threshold anywhere** in chunking or
extraction. Nothing is tuned by a cut-off somebody has to pick.

---

## Nothing that fails is thrown away

A fact that fails a check and a question that fails a gate are both **stored
with the reason**.

**Why:** the rate at which that happens is the only honest measure of how well
the models did. It belongs in the data, not in a log.

**Consequence:** `GET /facts/quality` and `GET /questions/quality` are real
reports rather than guesses, and **the number to read for a release is the
yield** — not the share of rows accepted.

---

## Counting finite verbs replaced a similarity threshold

`not_atomic` counts **finite verbs**, because that is what "one claim"
actually means.

**What it replaced:** measuring how many words a statement shares with its
source.

**Why that failed:** it rejected genuine narrowings — a statement that drops a
qualifier and keeps the subject's wording scored as a reword — **and let a
paraphrase through for swapping a noun.**

---

## `unsupported_addition` compares numbers and proper nouns only

**Why narrow:** both are things a writer *reports* rather than chooses, so one
appearing in a statement and nowhere in its source was invented.

| Excluded | Why |
|---|---|
| Common nouns | A statement is supposed to name its subject in its own words |
| Verbs | The statement is written rather than quoted, so its predicate is the model's to choose |
| Named entities | The tagger's entity decision moves with the surrounding words, so **the two sides never agree** |

---

## The checks are structural, not lexical

Read off a **spaCy dependency parse**, never off an LLM judge or a score.

**Consequence:** a change to the checks reaches a corpus **without calling the
model**. `make extract-revalidate` costs seconds where `extract-rerun` costs
hours and returns the same statements.

**The division:** the reading is the model's job, the judging is the parser's.
Keeping them apart is what makes a re-judgement possible at all.

---

## The atomic cap

**Measured:** read without a cap, this corpus gave **18.4 atomic facts a
passage**, and an author list became fifty facts of the form *X wrote the
original edition*.

`EXTRACTION_MIN_OTHER_SHARE` is a floor on the non-atomic share, which works
out to a cap on the atomic ones. The facts asserting a number, a date or a
name are **kept first**.

---

## NMF, not LDA

**Why:** LDA is defined over **counts** — words drawn from a multinomial. A
tf-idf weighted input contradicts its own likelihood.

**Measured:** feeding LDA a tf-idf input was worse than feeding it counts
(c_v 0.514 against 0.522).

**And weighting matters.** On 501 German passages at twelve topics:

| | unweighted | tf-idf |
|---|---|---|
| term overlap between topics | 32% | **11%** |
| coherence | 0.52 | **0.66** |

---

## One topic model per language

**Why:** a joint model spends its topics **telling the languages apart**
rather than telling subjects apart. "delivery" and "Lieferung" are the same
subject and share no characters.

**Cost:** topic numbers are only meaningful within a language, and a topic
present in both languages is two topics.

---

## A passage, not a sentence, is the document

**Measured:** a sentence averages **5.7 content tokens** — too few to express
a mixture of topics at all — and 6% of sentences hold none of the vocabulary.

German, twelve topics: **c_v 0.522 per passage against 0.396 per sentence**.

---

## Twelve topics

**Measured** over 501 German and 240 English passages, three seeds each:

| k | de coherence | biggest topic | en coherence | biggest topic |
|---|---|---|---|---|
| 8 | 0.704 | 71% | 0.561 | 44% |
| **12** | 0.656 | 46% | 0.553 | 37% |
| 16 | 0.599 | 40% | 0.591 | 29% |
| 20 | 0.613 | 30% | 0.582 | 26% |

**Coherence alone always prefers fewer topics**, because broad topics share
terms trivially — at four, one German topic held 71% of the corpus, which is
no partition at all.

Read beside that share and beside inter-topic overlap, twelve is the best
German point.

---

## `TOPIC_NO_ABOVE=0.5`, and lowering it does not help

**Measured** by sweeping 0.02 to 1.0:

- **Below 0.5** the widespread *real* terms go first, which **promotes the
  noise into the top terms** rather than removing it.
- **At 0.02** coherence collapses and 120 passages fall out of every topic.
- **Above 0.5** nothing changes, because no term reaches half the corpus.

---

## A fit is always the whole corpus

**Why:** NMF estimates every component jointly. Adding a document does not
make one topic stale — **it makes all of them stale.**

Gensim's `update()` is deliberately unused: the vocabulary is fixed at
construction, so a new document's novel terms would be silently dropped, and
**the result would come to depend on ingestion order.**

---

## `answer_form` is a column

**What it fixed:** every question in the old set was a lookup, because one
prompt demanded *"a short noun phrase … never anything with a verb in it"* and
one structural gate enforced it on **every** answer.

**Measured** against six realistic answers, **five were refused as
malformed** — why, how, what-happens-if and which-things were not badly
written, they were **unwritable**.

Now the verb rule applies to a `value` alone, an `explanation` is refused for
carrying *no* verb, and each form has its own bounds.

---

## Difficulty is derived, never judged

Five things each count one point; the band is the total — **0–1 easy, 2
medium, 3+ hard**.

**Three scopes and not four**, because `cross_document` implies
`multi_passage`. A threshold of four would have made a question spanning two
documents *and* two subjects — the hardest thing a retriever faces — only
medium.

**Nothing is weighted**, because a weighting is an opinion, and the point of
deriving difficulty rather than judging it is that **nobody has to hold one**.

---

## `cognitive_level` is a second axis, not a merge

Difficulty says how hard an answer is to **find**. A question spanning two
documents can still be a bare lookup with both in hand.

**The number that matters:** a set that is all `recall` is a lookup benchmark
**however many of its questions reach two documents**.

`implication` and `application` are what make the column a measurement rather
than a label — the premises are in the material and **the conclusion is not**.

---

## The fact sample cap was flushing whole passages

**Nothing about this looked broken.** The cap used to flush a group and add
the next passage **whole**. On a corpus whose median passage carries ten
validated facts and whose cap was six, **every sample was exactly one
passage.**

Measured over 24 topics, 214 samples:

| | before | after |
|---|---|---|
| multi-passage | 5 (2%) | **183 (50%)** |
| cross-document | 3 (1%) | **122 (33%)** |
| multi-topic | 2 (1%) | **52 (14%)** |

`QUESTIONS_BRIDGE_SHARE` asked for a bridge on 35% of samples and **landed
two**, for the same reason. The multi-topic scope existed and was
**unreachable**.

---

## The writer's citation is the truth, not the sample's

**Measured:** facts paired only because they came from different documents had
nothing to do with each other. The writer answered one and ignored the rest,
and the row was stored with a `cross_document` label **earned by a fact the
question never used — 91 of the first 140 rows.**

---

## The verifier must be a different model

**Measured:** with `QUESTIONS_VERIFIER_MODEL` unset, one run rejected

> *"According to the ECB and NCAs, who can conduct the due diligence check for
> an outsourcing arrangement?"*

for naming nothing. **Three of four rejections in that topic were false
positives.**

So the factory **turns the opinion gates off** when no second model is named,
and logs the verdict instead. Recoverability stays on, because it is checkable
against the passage rather than a matter of taste.

**Three things about the round trip are load-bearing:** a different model, an
explicit escape hatch, and seeing **only the cited passages** — what is being
measured is the dataset, not a retriever.

---

## `wrong_type` was deleted

**Measured:** the verifier was asked whether a question was the kind it had
been planned as, and answered `true` for a bare
*"Wie viele Anlassprüfungen wurden 2025 durchgeführt?"* written into a
`reason` slot.

**It fired zero times over 71 questions** while the kind was plainly wrong on
six of the 27 accepted.

**A yes-or-no judgement from a model this size is worth nothing.** What
survives is structural: a kind declares an answer form, and `wrong_form` reads
the answer against it.

`compound` replaced it, read off the tagger — **more than one interrogative
word is two questions**, which separated 16 of 17 real cases.

---

## There is no gate for "the question is its own fact rearranged"

**A finding, not an omission.** One was written in two formulations and
measured against 61 real rows. Both refused questions like

> *"Wie hoch war die Arbeitslosenquote im August 2025?"* → `6,4 Prozent`

which is as good as a benchmark question gets.

**For a single atomic fact, a good question *is* the fact minus its answer.**
What separates a good one from a bad one is whether the answer is
**determinate** — and that is not lexical either.

---

## The length floor was refusing the best answers

**Measured:** a floor of 15 characters on values refused **41%** of the
answers this corpus had accepted — `70%`, `2025` and `Bafin` among them, which
are **the most unambiguously scoreable answers there are**.

---

## The release is drawn after the run, not during it

**Measured:** every gate can do its job and still leave a set that is **45%
unanswerable and 96.5% easy**, because what survives a filter is whatever the
material happened to offer.

So the run overgenerates and the composition is chosen afterwards.

**Marginals, not a joint distribution** — an even spread of kinds *within*
each band is not reachable, because a `factoid` answers with a value, a value
is short, and a short answer cannot earn the length point a `hard` question
generally needs.

---

## The API never does the work

**Measured:** a conversion running inside the process that serves JSON held a
request for **sixteen minutes**.

There is no `run` route. The API reads and writes queues; workers do the work.

---

## Nothing starts by itself

A row arrives `new`, which no worker looks at. A stage **never** sets another
stage going.

**Why:** a stack that starts running the pipeline the moment it comes up is
one nobody chose. It is also why Dagster's schedule and sensor both ship
**stopped**.

---

## The stages did not move into Dagster

The watch loop, the lease sweep and `FOR UPDATE SKIP LOCKED` are the execution
model **and they work**.

Moving the stages into ops would have thrown all three away in exchange for
putting a **473-second model call inside an op**.

The orchestrator is additive, runs in a 372 MB image, and is given **no
database credential** — a process that cannot reach the tables cannot grow a
second way of moving a row.

---

## A lease is derived, never guessed

Extraction's comes from `LLM_TIMEOUT_SECONDS` × `LLM_MAX_ATTEMPTS`; a topic's
from `QUESTIONS_PER_TOPIC` × 2 calls.

**Consequence:** raising a timeout never makes a healthy worker look
abandoned — and a stage may override the **model** but not the timeout,
because a stage that could set its own timeout would be a stage whose lease
nobody could derive.

---

## One name for the tokenizer and the embedder

`EMBEDDING_MODEL` sizes a passage **and** embeds a question.

**Why:** a passage sized by one tokenizer and embedded by another is silently
truncated at embed time, and **a benchmark built on truncated passages
misreports its own coverage.** One name makes that impossible.

---

## The embedding model stays local

**Why:** the dedup gate runs once per candidate question — tens of thousands
of vectors over a corpus. A hosted embedding API would bill for every one of
them to answer *"have I already asked this?"*, which a 560M-parameter model
answers well.

**Cost:** 2.2 GB on first start, and 6 GB of memory per container.

---

## `enforce_same_font` is off in Docling

**Measured:** left on, a text cell is cut wherever the font changes, and an
f-ligature is set in a font of its own — **397 splits on one 73-page
document**, none with the flag off.

---

## Language is detected per passage

**Measured:** 45 of this corpus's passages are German inside an
English-labelled file. **A document-wide label read every one of them with the
wrong pipeline.**

---

## Medium spaCy models, not small

**`de_core_news_sm` does not tag a German modal as a finite verb**, so
`Ein Risikobericht muss erstellt werden` reads as no claim at all.

The small models silently change what a fact is.

---

## There is no character floor or ceiling in chunking

**Why:** a character count is a different unit from the token budget, and
being a different unit is how a ceiling came to fire **before the budget it
was meant to back up** — discarding whole tables that were within it.

---

## A `row_header` cell does not make a header row

**Measured:** reading it as a header left **82% of this corpus's cells with
nothing quotable.**

It marks the stub in the first column of an ordinary data row.

---

## The logs and the tables are separate dashboards

**Logs say what happened once; the tables say what is true now.**

A row a worker died holding **logged nothing** and is still counted in
Pipeline state. That is the difference that matters when a stage has gone
quiet.

---

## `make spend` reads the logs rather than a counter

Cost is a property of what already happened, and the log line already carries
the tokens and the price. A second counter is a second thing to keep in step.

---

## Next

- [Limitations And Roadmap](Limitations-And-Roadmap)
- [Architecture](Architecture)
- [FAQ](FAQ)

---

*Assembled from the service READMEs and the migration docstrings, which are
where each measurement was first recorded.*
