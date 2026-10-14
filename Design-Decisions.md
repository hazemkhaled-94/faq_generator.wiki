# Design Decisions

The decisions that shaped this pipeline, and the measurement behind each.

Most were arrived at by measuring something that did not work, on a real
corpus. [Measurements](Measurements) is the only page that holds run figures;
anything quoted here that is one links there.

---

## A citation is an index, not a quote

Every sentence of every passage is **numbered** and its offsets stored. A fact
says "sentence 4"; the span is resolved afterwards.

**Why:** a citation cannot be approximately right. There is no quote to search
for, nothing to match character for character, and no near miss.

**Consequence:** **no similarity threshold** decides whether a citation holds
or what a statement asserts, in chunking or extraction. Nothing there is tuned
by a cut-off somebody has to pick. The one cosine in extraction,
`EXTRACTION_DUPLICATE_COSINE`, decides whether a fact repeats another, not
whether it is supported.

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

Read without a cap, a passage yields as many atomic facts as it has
sentences — an author list becomes one fact per author — and the digests are
lost among them.

`EXTRACTION_MIN_OTHER_SHARE` is a floor on the non-atomic share, which works
out to a cap on the atomic ones. The facts asserting a number, a date or a
name are **kept first**.

Since v0.2.2 a passage's cap is **never below what it states**: its
sentences and its list items together. A cap set for a passage of a few long
sentences cut a list to its first few items, and a few items read as the
whole rule.

---

## NMF, not LDA

**Why:** LDA is defined over **counts** — words drawn from a multinomial. A
tf-idf weighted input contradicts its own likelihood.

Weighting the input is also what stops one dominant vocabulary spreading
across every topic: unweighted, the topics overlap heavily in their terms and
read as one subject seen four ways.

---

## One topic model per language

**Why:** a joint model spends its topics **telling the languages apart**
rather than telling subjects apart. "delivery" and "Lieferung" are the same
subject and share no characters.

**Cost:** topic numbers are only meaningful within a language, and a topic
present in both languages is two topics.

---

## A passage, not a sentence, is the document

A sentence carries too few content tokens to express a mixture of topics at
all, and some hold none of the vocabulary. A passage does, and it is also the
unit a fact cites.

---

## How many topics follows the corpus

`TOPIC_PASSAGES_PER_TOPIC` decides the count and `TOPIC_NUM_TOPICS` is only a
ceiling over it. One fit runs per language and two languages are rarely the
same size, so a fixed count gives real subjects on the larger side and slivers
of a few passages on the smaller — and slivers produce almost no questions.

**Tune it against two readings, not one.** Coherence alone always prefers
fewer topics, because broad topics share terms trivially and a handful of them
can put most of a corpus in one, which is no partition at all. Read it beside
the largest topic's share of its language and beside inter-topic overlap.

What the last run fitted is in [Measurements](Measurements).

---

## `TOPIC_NO_ABOVE`, and lowering it does not help

- **Lowered**, the widespread *real* terms go first, which **promotes the
  noise into the top terms** rather than removing it.
- **Low enough**, coherence collapses and passages fall out of every topic.
- **Raised**, nothing changes on a corpus where no term reaches the share it
  names.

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

Against realistic answers it refused most of them as malformed — why, how,
what-happens-if and which-things answers were not badly written, they were
**unwritable**.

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

What the band grades is retrieval spread, not how hard a question is.
Whether it should grade hardness instead is a product decision, and v0.2.2
leaves it open.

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
the next passage **whole**. On a corpus whose median passage carries more
validated facts than the cap, **every sample was exactly one passage.**

Before it, a sample flushed a group and then added the next passage whole, so
almost every sample was one passage and almost no question was cross-document
or multi-topic. Asking for a bridge by share did not help: the multi-topic
scope existed and was **unreachable**.

---

## One document's passages are paired by likeness

A topic sitting in one document can have no cross-document question, so a
wide sample falls back to a second passage of the same document. That
passage used to be the **nearest in reading order**, with no check that the
two had anything in common, and the further apart they sat, the more often
the question welded unrelated facts.

Since v0.2.2 it is the passage **most like** the first, by the same likeness
a cross-document deal ranks by, and reading order only breaks a tie.

`QUESTIONS_MEETS_FLOOR` still ships off. The sweep that found no threshold
worth setting was run on pairs the new ranking no longer deals, so a floor
would have to be measured again before it is turned on.

---

## The writer's citation is the truth, not the sample's

Facts paired only because they came from different documents have nothing to
do with each other. The writer answers one and ignores the rest, and the row
was stored with a `cross_document` label **earned by a fact the question never
used**.

**So a draft that narrowed stands.** A draft citing one passage where its
slot planned two used to be asked again to cite them all, and the accepted
retry replaced it. That asked for the weld the span rules forbid: the writer
narrowed because the facts did not meet. Since v0.2.2 an accepted draft is
never asked again, and its band is read off what it cited. Only a refused
draft is written again, so the last draft of a slot is the one kept and
nothing needs relabelling.

---

## The verifier must be a different model

A model marking its own work recovers what it just wrote, so the gate passes
everything and measures nothing. Unset, with `QUESTIONS_MODEL` unset too, the
writer verifies itself and the worker warns about it on every start.

So the factory **turns the entailment pass off** when the verifier is the
writer, and the opinion gates off when the phrasing model is: that is
`QUESTIONS_PHRASING_MODEL`, or the verifier where it is unset. Recoverability
stays on, because it is checkable against the passage rather than a matter of
taste.

**Three things about the round trip are load-bearing:** a different model, an
explicit escape hatch, and seeing **only the cited passages** — what is being
measured is the dataset, not a retriever.

---

## An unanswerable question is one nothing settles

**"Not stated" is not "no answer".** A passage that refutes a question's
premise, closes a list its case falls outside, or states a general rule that
covers it, answers the question, and a chatbot that says so is right. The
unanswerable checks used to ask only whether an answer was stated outright.

Since v0.2.2 the verifier is asked whether the passages **settle** the
question — `answers`, `refutes`, `rule` or `silent` — over what it cites and
then over a corpus probe. The probe reads the passages beside each cited one
as well as the nearest by vector, because the rest of a rule sits beside the
passage it starts in, wherever the vector ranks it. The writer is told the
same thing, so that fewer of its questions are answered by the very passage
it was shown.

The verdict is an **opinion**, kept on the row with no margin, so it moves no
confidence: a model's verdict is not a measurement.

`off_topic` ships off. It measured an unanswerable question against the
lemmas of one short passage, and a perturbation carries words that passage
lacks by design, so it refused questions about the material and found none
about anything else.

---

## `wrong_type` was deleted

The verifier was asked whether a question was the kind it had been planned
as, and answered `true` for a bare counting question written into a `reason`
slot. **It never fired** while the kind was plainly wrong on part of what it
accepted.

**A yes-or-no judgement from a model this size is worth nothing.** What
survives is structural: a kind declares an answer form, and `wrong_form` reads
the answer against it.

`compound` replaced it, read off the tagger — **a further question word that
a conjunction introduces is a second question**. Until v0.2.2 every question
word counted, and one opening a clause inside the question read as a second
question.

---

## There is no gate for "the question is its own fact rearranged"

**A finding, not an omission.** One was written in two formulations and
tried against real rows. Both refused questions like

> *"Wie hoch war die Arbeitslosenquote im August 2025?"* → `6,4 Prozent`

which is as good as a benchmark question gets.

**For a single atomic fact, a good question *is* the fact minus its answer.**
What separates a good one from a bad one is whether the answer is
**determinate** — and that is not lexical either.

---

## The length floor was refusing the best answers

A floor of any length on a `value` answer refuses the most unambiguously
scoreable answers there are — `70%`, `2025`, a single proper noun. That is
why `QUESTIONS_ANSWER_CHARS` gives `value` the lowest floor there is; the
shape is checked instead of the length.

---

## A twin is judged by what the two cite

A cosine over question text cannot tell a twin from a neighbour.
`EMBEDDING_MODEL` puts every question about one subject close together,
whatever it asks for, and a false duplicate can score above a real twin.

Since v0.2.2 the bar is set by what the two questions cite: a shared fact
takes the lowest, a shared passage a higher one, and nothing in common only
a near-identical pair. A different question word lifts any pair to the
highest. Never across languages, because a question and its translation are
one item each in a bilingual set. And never an answerable question against
an unanswerable one: refusing it keeps the claim that there is no answer and
throws away the question that has one.

**It does not catch every twin.** Most of the ones it misses share only a
passage, or ask with a different question word, and no rule built on cosine,
citations or question words separated them from sound neighbours without
refusing sound questions too.

---

## The release is drawn after the run, not during it

Every gate can do its job and still leave a set skewed to one band or one
kind, because what survives a filter is whatever the material happened to
offer. What the last run's pool looked like beside its release is in
[Measurements](Measurements).

So the run overgenerates and the composition is chosen afterwards.

**Marginals, not a joint distribution** — an even spread of kinds *within*
each band is not reachable, because a `factoid` answers with a value, a value
is short, and a short answer cannot earn the length point a `hard` question
generally needs.

**Four marginals since v0.2.2**: answerability, band, kind and language.
Without a language share a release took whichever language the run wrote
first, because a run writes one language's topics before the next and the
draw went in id order, which is creation order. Unset, the language share
now follows the pool's own split, so a corpus mostly in one language
releases in proportion rather than at a multiple of its smallest language.
The draw goes in the order of an md5 of the id, which is as reproducible and
blind to when a row was written. It also holds one question of each twin
group, read by the duplicate gate's own rule, and keeps the twin the hash
ranks first.

**It does not judge quality**, not even between two twins. Keeping the one
the gates were surer of looked like a quality signal, but a later twin's
weakest margin is its near-duplicate reading against the earlier one, so it
kept the earlier twin nearly every time and let creation order back in. The
stored signals are too weak to rank a bucket by, so the levers are upstream.

---

## The API never does the work

A conversion running inside the process that serves JSON holds that request
until it finishes, which for a real document is minutes.

No route runs a stage. The API reads and writes queues; workers do the work.
`POST /pipeline/run` asks Dagster to launch its corpus job and returns at
once, and the job moves the stages through the same queue routes.

---

## Nothing starts by itself

A row arrives `new`, which no worker looks at. A stage **never** sets another
stage going.

**Why:** a stack that starts running the pipeline the moment it comes up is
one nobody chose. It is also why Dagster's schedule and its `arrivals`
sensor ship **stopped**. The one sensor that ships running, `progress`, only
watches and starts nothing.

---

## The stages did not move into Dagster

The watch loop, the lease sweep and `FOR UPDATE SKIP LOCKED` are the execution
model **and they work**.

Moving the stages into ops would have thrown all three away in exchange for
putting a **long model call inside an op**.

The orchestrator is additive, runs in an image of its own, and is given **no
credential for the application database or the object store** — a process
that cannot reach the tables cannot grow a second way of moving a row.

---

## A lease is a heartbeat, not a worst case

The worker holding a row refreshes its claim every 30 seconds, and a claim
left unrefreshed for five minutes — the same lease for every stage — is
swept as abandoned.

**What it replaced:** a lease per stage, derived from what its work could
cost. That asks "could this still be running?", and the honest answer is the
worst case, which for a stage whose unit is a whole topic is days. A
heartbeat asks "is anyone still on it?", which five minutes answers.

**Consequence:** raising a timeout never makes a healthy worker look
abandoned, and a row a dead worker held is failed by the next run once the
five minutes are up, however long its work takes, for `retry` to return.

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

**Cost:** a download on first start, and the model held in memory by every
`extract-worker` and `question-worker` container.

---

## `enforce_same_font` is off in Docling

Left on, a text cell is cut wherever the font changes, and an f-ligature is
set in a font of its own — hundreds of spurious splits in a single document,
none with the flag off.

---

## Language is detected per passage

A corpus holds passages in one language inside a file labelled the other — a
summary, a quoted clause, a bilingual appendix. **A document-wide label reads
every one of them with the wrong pipeline.**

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

Reading it as a header leaves most of a table's cells with no row label, and
so with nothing quotable.

It marks the stub in the first column of an ordinary data row.

---

## The logs and the tables are separate dashboards

**Logs say what happened once; the tables say what is true now.**

A row a worker died holding **logged nothing** and is still counted in
dashboard 1. That is the difference that matters when a stage has gone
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
