# What Is A Question

A question is written from one or more **facts**, and the writer is shown the
**passages** they came from as well.

The facts are what the answer must rest on; the passage is what the question
can be **phrased** from.

## Why both halves

The first version of this stage had only one, and it did not work.

Shown a single atomic statement and nothing else, a model has one triple to
work with, so the only question available is that statement with one part
replaced by a question word:

> `Geopolitische Konflikte schüren Unsicherheit`
> → *"Was schüren geopolitische Konflikte?"*

**Nobody searching a corpus of thousands of pages types that.** The passage
and its heading trail are where the institution, the document and the period
come from — which is what a question has to name to be one somebody could
actually have asked.

## The unit of work is a topic

Because a question's subject is one.

The facts a topic may be asked about are the facts of the passages that topic
is **strongest** in. A passage belongs a little to many topics, and writing a
question for every one of them asks the same thing under a dozen subjects.

A topic with `include_in_coverage = false` is skipped.

## The plan comes first

Before anything is written, a topic gets a **plan**: one slot per question,
each carrying the kind to write, the difficulty band to aim for, and whether
it is meant to have an answer at all.

```ini
QUESTIONS_TYPE_MIX=factoid:1,definition:1,entity:1,...   # thirteen kinds
QUESTIONS_DIFFICULTY_MIX=easy:2,medium:3,hard:3
```

Both are **proportions, not counts**. The weights are spread over the slots by
**highest averages**, so the counts are exact over a whole run and
**interleaved** along it rather than run in blocks.

That second property matters: the unanswerable share and the follow-up share
are both taken by position, so a mix run in blocks would always perturb the
same kind of question.

A weight of `0`, or a name left out, is **never written**. That is the switch
for choosing what a run produces.

`GET /questions/plan` reads a topic's plan back before anything is written.

## The thirteen kinds

Every one is a question **form**, never a subject, so the same list applies to
a manual, a contract, a policy or a report. **Nothing in any prompt names a
domain.**

| Kind | Asks for | Answer | Passages | Level |
|---|---|---|---|---|
| `factoid` | one checkable value — how many, how much, by when | value | 1 | recall |
| `definition` | what a named thing or status is, as the material defines it | explanation | 1 | understand |
| `entity` | who does, decides, owns or must be told something | value | 1 | recall |
| `enumeration` | which things belong to a named set | list | 1 | understand |
| `condition` | when, or under what circumstances, something applies | list | 1 | apply |
| `reason` | why something is required, done, or the way it is | explanation | 1 | analyse |
| `procedure` | how something is done, or in what order | explanation | 1 | apply |
| `consequence` | what happens when something is or is not done | explanation | 1 | analyse |
| `comparison` | how two named things differ | list | 2 | analyse |
| `aggregation` | a total no single fact states on its own | value | 2 | analyse |
| `temporal` | what changed between two periods | list | 2 | analyse |
| `implication` | what must be true when two stated things both hold | explanation | 2 | analyse |
| `application` | which stated rule governs a case the material omits | explanation | 1 | apply |

One shared rule block holds what is true of every question — do not name the
source, name the subject, one question, the language of the facts — and each
kind adds what it asks for, what its answer looks like, and one worked
example. **Two prompts for one rule is how the two come to disagree.**

## The answer form, and why it is a column

`answer_form` is `value`, `list` or `explanation`, **declared by the kind**.
Every gate that reads an answer reads it against that form.

This is the column the old set did not have, and not having it is why every
question in it was a lookup. One prompt demanded *"a short noun phrase, a few
words at most … never anything with a verb in it"*, and one structural gate
enforced it on **every** answer. Measured against six realistic answers, five
were refused as malformed:

```text
'weil die Risiken im Bankensektor gestiegen sind'                    -> malformed
'because risks in the banking sector increased'                      -> malformed
'by notifying the authority within four hours through the portal'    -> malformed
'submit the application, provide the business plan, and pay the fee' -> malformed
'EUR 15,000'                                                         -> accepted
```

Why, how, what-happens-if and which-things were not badly written. They were
**unwritable**.

Now the verb rule applies to a `value` alone; an `explanation` is refused for
carrying **no** verb, which is the opposite failure; and each form has its own
length bounds in `QUESTIONS_ANSWER_CHARS`.

## The two axes

### `difficulty` — how hard the answer is to **find**

**Derived, not judged.** Five things each count one point:

| | |
|---|---|
| `passage_scope` | `multi_passage` |
| `document_scope` | `cross_document` — the one a retriever cannot fake |
| `topic_scope` | `multi_topic` |
| a long answer | past `QUESTIONS_LONG_ANSWER_CHARS` |
| following another question | a thread turn |

The band is the total: **0–1 easy, 2 medium, 3+ hard**.

Three and not four, because `cross_document` implies `multi_passage` — two
documents are two passages, so the three scopes total at most three. A
threshold of four would have made a question spanning two documents *and* two
subjects — the hardest thing a retriever faces — only medium.

**Nothing is weighted**, because a weighting is an opinion, and the point of
deriving difficulty rather than judging it is that nobody has to hold one.

### `cognitive_level` — what has to be **done** once found

Also derived, declared once per kind. `recall`, `understand`, `apply`,
`analyse`.

A question spanning two documents can still be a bare lookup with both in
hand, which is why these are two columns rather than one.

`GET /questions` filters on it and `GET /questions/quality` reports the
spread. That spread is the number saying whether a set is a retrieval
benchmark or a reasoning one: **a set that is all `recall` is a lookup
benchmark however many of its questions reach two documents.**

Eleven of the thirteen kinds are answered by a sentence in the corpus — the
recoverability gate refuses one whose answer is not — so a level on them
describes the shape of a lookup. `implication` and `application` are what make
the column worth having: **the premises are in the material and the conclusion
is not**, so answering means reasoning.

The column is NULL on questions written before it existed, and **deliberately
not backfilled**: a kind's level can change, and a column filled in afterwards
would say a row was judged when nothing had judged it.

## How a band is asked for without being judged

`QUESTIONS_DIFFICULTY_MIX` asks for a band. **Nothing judges one.** What the
plan chooses is the **shape of the sample** the writer is offered, and the
shape is what makes a band reachable at all:

| Band | Shape | What the deal offers | Worth |
|---|---|---|---|
| `easy` | `single` | one passage | 0 |
| `medium` | `cross` | a passage in another document, ranked by shared vocabulary | 2 |
| `hard` | `bridge` | a bridging passage in another document — another file **and** another subject | 3 |

A type needing two passages therefore cannot be `easy`. `application` is the
exception that proves it needs a second rule: it needs **one** passage,
because the rule it applies sits in one, and is still not a lookup, because
the case it puts that rule to is not in the material. So a type declares its
own **floor** and the passage count supplies the default.

The band asked for is stored as `planned_difficulty` beside the `difficulty`
the question turned out to be. **The two disagreeing is a measurement of the
plan, not a fault in the row** — it means the writer cited fewer facts than it
was offered.

A topic sitting in one document has no cross-document question in it. The deal
falls back to the widest sample it can give rather than writing nothing about
that subject.

## What the deal offers

`QUESTIONS_FACT_SAMPLE` caps how many facts the writer sees, **divided between
the passages the sample holds**, so a wide sample offers both sides of what it
is asking about.

That cap is a defect worth recording, because nothing about it looked broken.
The cap used to **flush** a group and then add the next passage **whole**. On
a corpus whose median passage carries ten validated facts and whose cap was
six, every sample was exactly one passage. Over 24 topics, 214 samples:

| | before | after |
|---|---|---|
| multi-passage | 5 (2%) | **183 (50%)** |
| cross-document | 3 (1%) | **122 (33%)** |
| multi-topic | 2 (1%) | **52 (14%)** |
| facts per sample | 1–54 | 1–6 |

Passages are dealt **strided over the whole topic** rather than from its
start. Ten questions used to mean the first ten passages in document order, so
two thirds of a large topic was never asked about.

### The writer's citation is the truth

Which facts a question **actually cites** is the writer's answer, not the
sample's. That distinction was missing at first and produced a measurable lie:
facts paired only because they came from different documents had nothing to do
with each other, the writer answered one and ignored the rest as its prompt
told it to, and the row was stored with a `cross_document` label earned by a
fact the question never used — **91 of the first 140 rows**.

A sample wider than one passage now also carries an instruction to use both
halves.

## The gates

Applied **cheapest first**, because each one that fires saves the cost of
those behind it. A question that fails one is **stored with the gate's name**
rather than dropped.

| Gate | Rejects a question that | Costs |
|---|---|---|
| `malformed` | is not a question, carries no target answer when it claims one, is in the wrong language, or is one of its own facts handed back | nothing |
| `answer_too_short` | is scored against an answer below its form's floor | nothing |
| `answer_too_long` | answers past its form's ceiling — a value answered with a paragraph | nothing |
| `wrong_form` | answers in the wrong shape: a value describing an action, an explanation explaining nothing | nothing |
| `leaks_source` | quotes the title of the document its answer is in | nothing, or the round trip |
| `off_topic` | was written to have no answer and is about nothing the material mentions | nothing |
| `duplicate` | is a near twin of one already accepted | one index probe |
| `answerable_after_all` | was written to have no answer and turns out to have one | the same probe, or the round trip |
| `compound` | asks two things, so half an answer is neither right nor wrong | nothing |
| `unanchored` | nobody could have asked without the passage in front of them | the round trip |
| `not_recoverable` | cites evidence its own answer is not in | the round trip |
| `answerable_elsewhere` | was written to have no answer and a passage it does **not** cite answers it | a lemma probe and a second call |
| `source_changed` | rests on a fact that no longer passes its own checks | nothing |

`source_changed` is the one no run of the writer produces — it is
`make questions-reverify` carrying a change made further up the pipeline
through to the questions resting on it.

The length bounds are per form and **measured rather than guessed**: a floor
of 15 on values refused **41%** of one corpus's accepted answers — `70%`,
`2025` and `Bafin` among them, which are the most unambiguously scoreable
answers there are.

### `compound`, and the gate that was deleted

`compound` is read off the tagger: **a question using more than one
interrogative word is two questions.** A finite-verb count does not separate
them — `Welche Arten von Kryptowerten gelten als reguliert?` carries two verbs
and is one question — and measured over 17 real questions the interrogatives
separated 16.

It replaced `wrong_type`, which is gone, and the reason is worth recording.
The verifier was asked whether a question was the kind it had been planned as,
and answered `true` for a bare *"Wie viele Anlassprüfungen wurden 2025
durchgeführt?"* written into a `reason` slot. It fired **zero times over 71
questions** while the kind was plainly wrong on six of the 27 accepted.

A yes-or-no judgement from a model this size is worth nothing. What survives
is structural: a kind declares an answer form, and `wrong_form` reads the
answer against it.

### There is no gate for "the question is its own fact rearranged"

A **finding**, not an omission. One was written, in two formulations, and
measured against 61 real rows. Both refused questions like

> *"Wie hoch war die Arbeitslosenquote im August 2025?"* → `6,4 Prozent`

which is as good as a benchmark question gets. For a single atomic fact, a
good question **is** the fact minus its answer — that is what asking about a
fact means. What separates a good one from a bad one is whether the answer is
**determinate**, and that is not lexical either. `not_recoverable` already
carries the judgement where it can be made.

## The round trip

`not_recoverable` is the one no similarity measure makes.

A second model is shown **only the cited passages** and asked to answer. The
question survives if what comes back carries every number, name and date the
target answer asserts, and enough of what it is about.

How much is enough depends on the form: a `value` is compared **whole**,
because every word of one is the answer, while a `list` or an `explanation` is
compared by overlap (`QUESTIONS_ANSWER_OVERLAP`) — demanding that every lemma
of prose survive a paraphrase refuses answers the verifier plainly found.
**Numbers are always exact whatever the form**, so `4 hours` never passes for
`48 hours`.

`unanchored` and `leaks_source` ride on that same call, for nothing extra.

### Three things about it are load-bearing

1. **The verifier is a different model.** A model marking its own work
   recovers what it just wrote, and the gate then passes everything.
2. **The escape hatch is explicit** — the verifier answers whether the passage
   states it *at all*, not just what it says — or the model confabulates
   rather than declining.
3. **It sees only the cited passages, never the corpus.** What is being
   measured is the dataset, not a retriever.

### Opinions need an independent holder

`unanchored` and `leaks_source` are **judgements**, not measurements. With
`QUESTIONS_VERIFIER_MODEL` unset the writer marks its own work, and one
measured run rejected

> *"According to the ECB and NCAs, who can conduct the due diligence check for
> an outsourcing arrangement?"*

for naming nothing — **three of four rejections in that topic were false
positives**.

So the factory turns those gates off when no second model is named, and logs
the verdict instead. **Recoverability stays on regardless**, because that one
is checkable against the passage rather than a matter of taste.

### What it catches that nothing else did

> *"Ein Liquiditätsmanagementtool ist eine einjährige Rückgabefrist"*

survived an NLI model, an LLM judge and a structural check, because it reads
exactly like its passage. It does not survive **being asked** — because
recoverability is not similarity, and a paraphrase, a decomposition and a
resolved pronoun all survive it, which a similarity threshold does not let
them do.

## Unanswerable questions

Some questions are written to have **no answer in the corpus**, by perturbing
a verified fact just out of reach. These test whether a chatbot says it does
not know instead of inventing something — **half of what this dataset is
for**.

`QUESTIONS_UNANSWERABLE_SHARE` sets how many are attempted, spread **by
position rather than at random**, so a share of 0.10 is exactly one in ten and
is the same one in ten on a re-run.

An unanswerable question is always planned `easy` and from one passage: it is
written by moving one fact out of reach, so a second passage has nothing to do
with it.

Three gates exist only for these, and each closes a different hole:

| | |
|---|---|
| `answerable_after_all` | the corpus answers it after all |
| `answerable_elsewhere` | a passage it does **not** cite answers it — the nearest `QUESTIONS_ELSEWHERE_PASSAGES` by lemma, then one verifier call |
| `off_topic` | it is about nothing the material mentions at all |

The last matters more than it looks. An unanswerable question that is also
off-topic is **not a test**: a chatbot refusing *"What is the capital of
Mars?"* has demonstrated nothing about whether it knows the limits of **this**
corpus.

## Follow-up threads

A share of accepted questions get a **thread**: the question somebody would
ask next, up to `QUESTIONS_MAX_FOLLOWUPS` deep. `follows_id` and
`thread_position` carry it.

Each turn takes the next kind in `QUESTIONS_FOLLOWUP_TYPES`, **cycled**, so a
conversation moves from a value to the circumstances it applies in to the
reason behind it, rather than asking the same kind three times.

A follow-up **may lean on the conversation** — *"And for an urgent one?"* —
and that is the point: a chatbot answering one has to carry the thread, which
is a real capability no single-turn question tests.

Two consequences follow. The **phrasing gate is not applied** to a follow-up,
because not standing alone is what it is for. And the **verifier is shown the
conversation** when it judges recoverability, because read alone *"And for an
urgent one?"* has no answer in any passage.

Only an accepted, **answerable** root is followed. A thread whose first turn
has no answer has nothing to follow on from — the chatbot was supposed to say
it did not know — and one whose root a gate refused would be a conversation
starting with a question nobody would ask.

A thread stops at the first follow-up a gate refuses: the refused one is
stored as drop-rate evidence, but a third turn after a discarded second is a
conversation with a hole in it.

Each follow-up is another writer call **and** another verifier call, so a
thread multiplies what a topic costs.

## The balanced release

Accepting a question says **it** is sound. It says nothing about what the
**set** looks like, and the two are different problems.

Every gate can do its job and still leave a set that is **45% unanswerable and
96.5% easy**, because what survives a filter is whatever the material happened
to offer. That is what one measured run came out as.

So the run **overgenerates** and the composition is chosen afterwards:

```bash
make questions-balance
```

It fills a quota out of everything accepted and writes `questions.release_id`
on what it drew. Three shares are held at once:

| | |
|---|---|
| `QUESTIONS_RELEASE_UNANSWERABLE` | The most of a release that may have no answer. **A ceiling, not a target** |
| `QUESTIONS_RELEASE_DIFFICULTY` | How it spreads over the bands, over the whole set |
| `QUESTIONS_TYPE_MIX` | Reused, so a type a deployment turned off gets no quota it cannot fill |

They are **marginals, not a joint distribution**, and that is deliberate. An
even spread of kinds *within* each band is not reachable: a `factoid` answers
with a value, a value is short, and a short answer cannot earn the length
point a `hard` question generally needs. Asking for both marginals is
achievable; asking for their product is asking the corpus to be something it
is not.

`QUESTIONS_RELEASE_SIZE=0` draws the **largest release the pool can fill
without missing a quota**, which is usually what is wanted: the size a
balanced set can reach is fixed by whichever bucket is furthest from supplying
its share, and that is a property of the run rather than a number to pick.

Nothing is deleted and nothing is rewritten. A release is a **column on the
rows already there**, so the questions left out stay queryable and available
to the next draw.

**The number to read is the yield** — how much of the accepted pool made it in
— not the share of rows that were accepted.

## Reading it back

| Route | Answers |
|---|---|
| `GET /questions` | One page, filtered by every column a question is classified by |
| `GET /questions/{id}` | One question with the facts it was written from |
| `GET /questions/plan` | What a topic is planned to be asked |
| `GET /questions/quality` | How many hold up, which gate stopped the rest, and how much subject matter is covered |
| `PATCH /questions/{id}` | Accept or reject one |

Every draft the writer produced is stored, **refused ones included** —
including the first attempt where `QUESTIONS_RETRIES` asked for a second —
because they are the drop-rate evidence, and hiding them would make the writer
look better than it is.

## Next

- [Stage: Question Generation](Stage-Question-Generation) — the flow and every setting
- [What Is A Fact](What-Is-A-Fact) — what it is written from
- [Evaluation Harness](Evaluation-Harness)

---

*Authoritative source:
[`backend/question_generation/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/README.md)*
