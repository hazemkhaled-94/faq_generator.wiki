# What Is A Question

A question is a request a person might type into a chatbot, written from facts
in a corpus and stored with the answer the corpus gives. This page explains
what a question is, the kinds it comes in, how its difficulty and answerability
are described, and what makes the pipeline keep or refuse one. The mechanics
(commands, settings, costs) are on
[Stage: Question Generation](Stage-Question-Generation).

The examples use an imaginary bank's current account.

## Facts and passages

A question is written from one or more **facts**. The writer also sees the
**passages** the facts came from. The facts are what the answer must rest on.
The passage and its heading trail supply the institution, document and period
a question has to name to be one somebody could have asked.

A model shown one fact can only write that statement with one part
replaced by a question word:

> Fact: `Geopolitische Konflikte schüren Unsicherheit`
> Question: *"Was schüren geopolitische Konflikte?"*

Nobody searching a corpus types that. With the passage the writer can ask *"What does the account's card insurance cover abroad?"*,
which names its subject.

## The unit of work is a topic

A topic is asked about the facts of the passages it is strongest in. A passage
belongs a little to many topics, and a question for every one would ask the
same thing under a dozen subjects. A topic with `include_in_coverage = false`
is skipped, and so is a fact a person rejected in review.

## The plan

Before anything is written, a topic gets a plan: one slot per question. Each
slot carries the kind to write, the difficulty band to aim for, and whether it
is meant to have an answer. `QUESTIONS_TYPE_MIX` and `QUESTIONS_DIFFICULTY_MIX`
are proportions, not counts. A weight of `0` means the kind is never planned.
Each slot is also dealt categories, which say how a question is put (concise,
verbose, or opening with the asker's situation). See
[Categories](Stage-Question-Generation#categories).

## The thirteen kinds

Every kind is a question form, never a subject, so the list applies to a
manual, a contract, a policy or a report.

| Kind | Asks for | Example | Answer | Passages | Level |
|---|---|---|---|---|---|
| `factoid` | one checkable value | How many working days does a replacement card take? | value | 1 | recall |
| `definition` | what a named thing is | What is a standing order? | explanation | 1 | understand |
| `entity` | who does, decides or owns something | Who must be told when a card is lost? | value | 1 | recall |
| `enumeration` | which things belong to a set | Which fees does the account charge? | list | 1 | understand |
| `condition` | when something applies | When is the replacement fee waived? | list | 1 | apply |
| `reason` | why something is the way it is | Why must a lost card be blocked at once? | explanation | 1 | analyse |
| `procedure` | how something is done | How is a lost card blocked? | explanation | 1 | apply |
| `consequence` | what happens if | What happens if a lost card is not blocked? | explanation | 1 | analyse |
| `comparison` | how two things differ | How do the fees for a stolen and a damaged card differ? | list | 2 | analyse |
| `aggregation` | a total no fact states | What do the replacement fee and the monthly fee cost together? | value | 2 | analyse |
| `temporal` | what changed between periods | What changed in the card fee between the 2025 and 2026 terms? | list | 2 | analyse |
| `implication` | what follows when two things hold | With a daily limit of EUR 500 and a monthly limit of EUR 2,000, can a holder withdraw EUR 500 on five days? | explanation | 2 | analyse |
| `application` | which rule governs a case the material omits | Is the replacement fee charged for a card its holder damaged? | explanation | 1 | apply |

A kind that needs two passages cannot be planned `easy`. `application` needs
one passage, because the rule it applies sits in one. It is still not a
lookup, because the case it puts to that rule is not in the material.

### A reason needs a stated reason

A `reason` question is only as good as the reason the material states. Given a
bare rule, the writer returns the rule restated or a reason it invented, and
no gate tells either from a sound answer. So an answerable `reason` slot is
dealt a passage whose evidence states a purpose (*so that*, *in order to*,
*because*; *um … zu*, *damit*). Where no passage states one, the slot is
written as another kind.

### Kind and type

The thirteen types say what a question asks. A question's kind says how it
rests on the passages: `single` (one passage), `needs_both` (something from
each of two passages, so the answer is incomplete with only one) or `compound`
(two separate asks joined by "and", each answered by one passage: *"How long
does a replacement card take, and who must be told when it is lost?"*).

## The answer form

`answer_form` is `value`, `list` or `explanation`. The kind declares the form
it asks for, and the form stored is the one the answer fits, so a `factoid`
answered with three things is stored as a `list`. Every gate reads an answer
against that form.

| Form | Example answer |
|---|---|
| `value` | `EUR 15` |
| `list` | `if the card was stolen; if the bank issued the wrong card` |
| `explanation` | `So that nobody else can use the card. The bank cannot tell a finder from the holder, and the holder is not liable for payments made after the block.` |

The form matters because a rule demanding a short noun phrase for every answer
would make why, how and what-happens-if questions unwritable. So the verb rule
applies to a `value` alone, an `explanation` is refused for carrying no verb,
and each form has its own length bounds.

Each question carries two answers. `target_answer` is short, and is the key a
chatbot is scored against. `answer_explanation` is three to six sentences
saying what the thing is, for a reader who never saw the passage. Every figure
and date in the explanation must be in the cited passages.

## Difficulty and cognitive level

Two columns describe how a question differs from another.

**`difficulty` says how hard the answer is to find.** It is derived, not
judged. One point each for resting on more than one passage, on more than one
document and on more than one topic, for an answer past
`QUESTIONS_LONG_ANSWER_CHARS`, and for following another question. The band is
the total: 0-1 `easy`, 2 `medium`, 3 or more `hard`. Nothing is weighted,
because a weighting is an opinion. The band grades retrieval spread, not
hardness: a `hard` question is spread over passages, documents or topics, or is
long, and may be easy to answer once the material is found. The workbook calls
the column "Retrieval spread".

**`cognitive_level` says what must be done once the answer is found.** It is
derived from the type: `recall` (factoid, entity), `understand` (definition,
enumeration), `apply` (condition, procedure, application) and `analyse` (the
rest). A question spanning two documents can still be a bare lookup with both
in hand, which is why these are two columns. A set that is all `recall` is a
lookup benchmark however many of its questions reach two documents.

The answers to `implication`, `application` and `aggregation` are not in the
material: the premises are, and the conclusion is not. Answering means
reasoning. Recoverability asks them the wrong question, so each faces its own:
whether the figures come to the total (`aggregation`), or whether the
conclusion follows from the premises (the other two).

### How a band is asked for

`QUESTIONS_DIFFICULTY_MIX` asks for a band, and nothing judges one. What the
plan chooses is the shape of the sample the writer is offered:

| Band | Shape | What the writer is offered |
|---|---|---|
| `easy` | `single` | one passage |
| `medium` | `cross` | a passage in another document, ranked by likeness |
| `hard` | `bridge` | a bridging passage in another document and another subject |

The band asked for is stored as `planned_difficulty` beside the `difficulty`
the question turned out to be. The two differ when the writer cited fewer facts
than it was offered. That is a measurement of the plan, not a fault in the row.
Which facts a question cites is the writer's answer, not the sample's, so a
question is labelled `cross_document` only when it cites facts from two
documents.

## The gates

Gates run cheapest first, because each one that fires saves the cost of those
behind it. A question that fails one is stored with the gate's name, not
dropped, because the rate of refusals is the evidence on the writer. The first
five are one structural step.

| Gate | Rejects a question that |
|---|---|
| `malformed` | is not a question, has no target answer, is in the wrong language, is one of its own facts, or answers with the number of facts it cites |
| `compound` | asks two things, so half an answer is neither right nor wrong |
| `answer_too_short`, `answer_too_long`, `wrong_form` | answers below its form's floor, past its ceiling, or in the wrong shape |
| `off_topic` | was written to have no answer and is about nothing the material mentions. Off as shipped |
| `wrong_type` | is not the kind it was planned as, where a rule can say so |
| `restates_question` | is answered with almost no word the question did not already carry |
| `explanation_unusable` | is answerable and has no long answer, or one of the wrong length, with an unsupported figure, or restating the key |
| `asks_nothing_new`, `off_thread` | is a follow-up citing nothing new, or resting on no passage an earlier turn used |
| `duplicate` | is a near twin of an accepted question |
| `answerable_after_all` | was written to have no answer but has one |
| `leaks_source` | names the material its answer is in |
| `unanchored` | nobody could have asked without the passage in front of them |
| `not_recoverable` | cites evidence its answer is not in |
| `answer_incomplete` | has a `list` key naming far less than the verifier found |
| `answerable_elsewhere` | was written to have no answer and an uncited passage settles it |
| `source_changed` | rests on a fact that no longer holds |

No run of the writer produces `source_changed`. `make questions-reverify`
carries a change made further up the pipeline through to the questions resting
on it, and the database's own trigger rejects a question that loses one of its
facts and keeps another.

### Duplicate: what the two cite sets the bar

Two questions about one subject sit close whatever they ask for, so a cosine
over the text alone cannot tell a twin from a neighbour. The bar depends on
what the two questions cite:

| The two share | Refused at or above |
|---|---|
| a cited fact | `QUESTIONS_DUPLICATE_SHARED_COSINE` |
| a cited passage, but no fact | `QUESTIONS_DUPLICATE_COSINE` |
| nothing | halfway from `QUESTIONS_DUPLICATE_COSINE` to identical |

A different question word lifts any pair to the last bar: a *when* and then a
*why* about one fact is what a thread is. Only questions in the same language
are compared, so a translation is never a duplicate. An answerable question is
never the duplicate of an unanswerable one. The gate does not catch every twin,
so the release checks for twins again.

### Compound: a second question word

`compound` reads a question word introduced by a conjunction after the first as
a second question: *When is it due and for how long?* A question word anywhere
else opens a clause inside one question: *How do the two accounts differ in
where they can be opened?*

### No gate for a question that is its own fact rearranged

For a single atomic fact, a good question is the fact minus its answer
(*"What was the unemployment rate in August 2025?"* with the answer `6.4
percent`). A gate refusing that refuses good questions. What separates a good
one from a bad one is whether the answer is determinate, and `not_recoverable`
carries that judgement where it can be made.

## The round trip

`not_recoverable` is the one gate no similarity measure can replace. A second
model is shown only the cited passages and asked to answer. The question
survives if what comes back carries every number, name and date the target
answer asserts, and enough of what it is about.

How much is enough depends on the form. A `value` is compared whole, because
every word of one is the answer. A `list` or an `explanation` is compared by
overlap (`QUESTIONS_ANSWER_OVERLAP`), because demanding that every word of
prose survive a paraphrase refuses answers the verifier plainly found. Numbers
are always exact: `4 hours` never passes for `48 hours`.

The verifier is not asked to give back what only the writer was shown. A name
the question carries, or every heading trail of the cited passages, need not
come back. A figure is never excused this way, so a `30-Day Return Policy`
heading does not make `30 days` pass for `14 days`. For a question that asks
why, the read also says whether the passages give a reason beyond the rule
asked about, and a question for which they give none is refused.

`answer_incomplete` is the same read the other way: a list whose key names much
less than the verifier found in the same passages would mark a chatbot that
names everything wrong.

Three properties matter:

1. The verifier should be a different model from the writer. A model marking
   its own work recovers what it just wrote, and the gate then passes
   everything. The worker warns when the two are the same.
2. The verifier can answer that the passage does not state the answer at all.
   Without that, it invents one.
3. The verifier sees only the cited passages, never the corpus. What is being
   measured is the dataset, not a retriever.

`unanchored` and `leaks_source` are judgements, not measurements, and are asked
of `QUESTIONS_PHRASING_MODEL` before the round trip. With the writer judging its
own phrasing, most rejections in one measured topic were false positives, such
as *"According to the regulator, who can conduct the due diligence check?"*
refused for naming nothing. So the two are off when the phrasing model is the
writer's own. The rule half of `leaks_source` still fires, because a pattern
is a measurement. Recoverability stays on regardless.

## Unanswerable questions

Some questions are written to have no answer in the corpus, by perturbing a
verified fact just out of reach. They test whether a chatbot says it does not
know instead of inventing something. `QUESTIONS_UNANSWERABLE_SHARE` sets how
many are attempted, spread by position, so a share of 0.10 is exactly one in
ten, the same one on a re-run. An unanswerable question is planned
`easy` from one passage, and written from an atomic fact first.

Not stated is not unanswered. The material answers a question when it states
the answer. It also answers when it contradicts the premise, names a closed
list or rule the case falls outside (*only*, *every*, *no other*), or states a
general rule that covers the case. *Only account holders may raise a request*
settles a question about a visitor's request as surely as a sentence naming the
visitor would. Swapping the party or the period is the move that most often
lands on one of these.

Three gates exist only for these questions: `answerable_after_all` (the
passages it cites settle it, or an accepted answerable question on the same fact
sits near it), `answerable_elsewhere` (a passage it does not cite settles it) and
`off_topic`. The kinds an unanswerable question can take (`out-of-corpus`,
`false-presupposition`, `underspecified`, `nonsensical`) are on
[Stage: Question Generation](Stage-Question-Generation#unanswerable-kinds).

### Settled, not stated

The first two gates ask the verifier one question, `settles`: do the passages
settle this question, and how?

| Verdict | The passages |
|---|---|
| `answers` | state the answer |
| `refutes` | contradict its premise, or decide its case by a closed list or an exception |
| `rule` | cover its case by a general rule, though none names it |
| `silent` | settle nothing. The only verdict that keeps the question |

A verdict other than `silent` carries the words it rests on, and they must be in
what was shown. It is asked first over the passages the question cites, and
where they are silent, over the passages nearest it in the corpus. An `answers`
whose quote only says a question asked with a question word back reads as
`silent`: a why the passage gives no reason for comes back as the rule itself,
and declining it is what a chatbot should do. A yes-or-no question is not read
so, because saying it back is the answer.

Each verdict is stored in `gate_scores` as `settles` and `settles_elsewhere`. It
is an opinion: it takes no part in confidence. Being near an accepted answerable
question is not an answer by itself, because a perturbation sits near the
question about its own fact by construction. Nearness refuses it only when the
two rest on the same fact.

### `off_topic`, and why it ships off

An unanswerable question that is also off-topic is not a test: a chatbot refusing
*"What is the capital of Mars?"* has shown nothing about whether it knows the
limits of this corpus. The gate ships off (`QUESTIONS_OFF_TOPIC_OVERLAP=0`),
because what it compares against, the lemmas of the cited passages, is too
small to tell. A perturbation moves one fact out of that passage by design, so
it always carries words the passage lacks, and the gate refused questions about
the material and found none about anything else.

## Follow-up threads

A share of accepted questions get a thread: the question somebody would ask
next, up to `QUESTIONS_MAX_FOLLOWUPS` deep. Each turn takes the next kind in
`QUESTIONS_FOLLOWUP_TYPES`, cycled, so a conversation moves from a value to the
circumstances it applies in to the reason behind it.

A follow-up may lean on the conversation (*"And for an urgent one?"*). A chatbot
answering one has to carry the thread, which no single-turn question tests. So
`unanchored` is not applied to a follow-up, and the verifier is shown the
conversation. Only an accepted, answerable root is followed. A thread stops at
the first follow-up a gate refuses. Each follow-up is another writer call and
another verifier call.

## The balanced release

Accepting a question says it is sound. It says nothing about what the set looks
like. Every gate can do its job and still leave a set skewed to one band or one
kind, because what survives a filter is whatever the material offered. So the
run overgenerates and the composition is chosen afterwards with
`make questions-balance`.

It fills a quota out of everything accepted and writes `questions.release_id`
on what it drew. Four shares are held at once: the unanswerable share (a
ceiling, 0.10 as shipped), the bands, the kinds and the languages. They are
marginals, not a joint distribution, because an even spread of kinds within
each band is not reachable: a `factoid` answers with a value, and a short answer
cannot earn the length point a `hard` question needs.

A release holds one question of each twin group, and the verifier is asked
whether each released question and its nearest neighbour want one answer.
Nothing is deleted: a release is a column on rows already there, and drawing
again replaces the last release. Two release writes at once take turns, so
they never leave both draws released. A released question is always accepted, so one
that a person or a re-check moves off `accepted` leaves the release. The number
to read is the yield, how much of the accepted pool made it in.
[Measurements](Measurements) shows a run's pool beside its release.

## Reading it back

Every draft the writer produced is stored, refused ones included, because they
are the drop-rate evidence, and hiding them would make the writer look better
than it is. A question also records the models behind it: `writer_model`,
`verifier_model` and `phrasing_model`, the last empty when the phrasing
judgements were not asked because that model was the writer's own. The routes
are on [Stage: Question Generation](Stage-Question-Generation#routes-and-commands).

## Next

- [Stage: Question Generation](Stage-Question-Generation): the flow and every setting
- [What Is A Fact](What-Is-A-Fact): what it is written from
- [Evaluation Harness](Evaluation-Harness)

---

*Authoritative source:
[`backend/question_generation/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/README.md)*
