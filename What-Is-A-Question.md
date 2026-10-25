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

A topic with `include_in_coverage = false` is skipped, and so is a fact a
person rejected in review: a person's `rejected` on a fact binds, and nothing
is written from it.

## The plan comes first

Before anything is written, a topic gets a **plan**: one slot per question,
each carrying the kind to write, the difficulty band to aim for, and whether
it is meant to have an answer at all.

```ini
QUESTIONS_TYPE_MIX=factoid:<weight>,definition:<weight>,entity:<weight>,...   # thirteen kinds
QUESTIONS_DIFFICULTY_MIX=easy:<weight>,medium:<weight>,hard:<weight>
```

Both are **proportions, not counts**. The weights are spread over the slots by
**highest averages**, so the counts are exact over a whole run and
**interleaved** along it rather than run in blocks.

That second property matters: the unanswerable share and the follow-up share
are both taken by position, so a mix run in blocks would always perturb the
same kind of question.

A weight of `0`, or a name left out, is **never planned**. That is the switch
for choosing what a run produces; a follow-up takes its kind from
`QUESTIONS_FOLLOWUP_TYPES` instead.

`GET /questions/plan` reports the mixes, shares and answer bounds the next run
will read, before anything is written.

### Categories

Since v0.4.2 a slot also carries one **category** of each categorization
`QUESTIONS_CATEGORIZATIONS` holds. Categorizations come from the DataMorgana
paper (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track), which describes with them the traffic a benchmark
should look like: a concise question or a verbose one, say. The kind says what a
question asks for; a category says how it is put. The two are dealt
independently, and a category never moves a slot's kind, band or
answerability. Unset, the setting deals three of the paper's
categorizations: Phrasing (concise or verbose), Premise (a direct question,
or one opening with a short premise in which the asker states a fact of
their own situation) and, since v0.4.3, Linguistic variation (in the
document's own terms, or in other words that keep every term's meaning); the
paper's others are opt-in. Since v0.5.0 it also holds an `Unanswerable`
categorization of one kind, out-of-corpus, dealt to every unanswerable slot.

The writer of an answerable slot is told its categories' descriptions after
the passages, with the rule that where a description conflicts with a rule
it was given, the rule wins. A follow-up and a `compound` question are told
none, while a compound slot written as `single` is told them. Since v0.5.0
an unanswerable slot is told only its kind, in a block of its own: an unset
`QUESTIONS_CATEGORIZATIONS` tells every unanswerable slot the out-of-corpus
kind, and only a configured value naming no kind writes one as before kinds
(see [Stage: Question Generation](Stage-Question-Generation#unanswerable-kinds)).
A categorization of `"role": "user"`
describes the person asking instead, a novice or an expert, say: the writer
is told the asker in a block of its own, and that the answer and its
explanation assume nothing about the asker the question does not say. The
verifier is never shown the asker, so an answer leaning on one fails the
round trip. The question stores what it was told, in
`questions.categories`. Since v0.4.3 a category that cannot hold beside the
others on a slot is not told, and the question stores no category of its
categorization: a premise beside a category capping the question's words or
beside a search query, and a search query on a slot spanning two passages or
of a kind whose question word is the ask (`reason`, `comparison`,
`implication`, `temporal`). A category may carry word bounds, which
are never sent and refuse nothing: `make diversity BY=category` reports how
many of its questions keep to them, and how many are factoid (a value or a
list) or open-ended (an explanation) by the answer form they were stored
with. A `max` also keeps a premise from being told beside it. No
gate reads a category bar one: a question is held to the same rules whatever it was
asked to be, except that a category of form `query`, a search
query typed as keywords, is not `malformed` for ending without a question
mark, when it is written or re-checked, and since v0.4.3 one bounded to a
few words is read once more against the passages it does not cite. The deal and the setting are on
[Stage: Question Generation](Stage-Question-Generation#categories).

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
| `aggregation` | a total no single fact states on its own, of figures or items the facts state and never of the facts themselves | value | 2 | analyse |
| `temporal` | what changed between two periods | list | 2 | analyse |
| `implication` | what must be true when two stated things both hold | explanation | 2 | analyse |
| `application` | which stated rule governs a case the material omits | explanation | 1 | apply |

One shared rule block holds what is true of every question — do not name the
source, name the subject, ask about the rule a person or a story in the
material illustrates and never about the person or a page's contact box,
legend or list of changes (since v0.4.3), one question, the language of the
facts — and each
kind adds what it asks for, what its answer looks like, and one worked
example. **Two prompts for one rule is how the two come to disagree.**

### A `reason` needs a stated reason

A `reason` question is only as good as the reason the material states. Dealt
a bare rule, the writer returns the rule restated or a reason it invented,
and no gate tells either from a sound answer.

So since v0.2.2 an answerable `reason` slot is dealt from a passage holding a
fact whose **evidence** states a purpose — *so that*, *in order to*,
*because*; *um … zu*, *damit* — read per language as lemmas and tokens, so
*For the purposes of* is not one. Those facts are offered first, and which
ones the question cites is still the writer's answer. Where no passage left
in the topic states a reason, the slot is written as another kind of the mix
that does not span, and the swap is logged. A thread whose material states
none drops `reason` from its follow-up cycle.

It is a **preference over what is dealt, not a gate**, and a language with no
marker table is dealt as before.

## The answer form, and why it is a column

`answer_form` is `value`, `list` or `explanation`. **The kind declares the
form it asks for** and the others it will take, and the form stored is the one
of those the answer turns out to fit, so a `factoid` answered with three
things is stored as a `list`. Every gate that reads an answer reads it against
that form.

This is the column the old set did not have, and not having it is why every
question in it was a lookup. One prompt demanded *"a short noun phrase, a few
words at most … never anything with a verb in it"*, and one structural gate
enforced it on **every** answer. Measured against realistic answers, every one
but the bare value was refused as malformed:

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

What the band grades is **retrieval spread, not hardness**. `hard` says the
answer is spread over passages, documents or topics, or is long; it does not
say the question is hard to answer once the material is found. Whether the
band should grade hardness instead is a product decision, and v0.2.2 leaves
it as it is.

### `cognitive_level` — what has to be **done** once found

Also derived, declared once per kind. `recall`, `understand`, `apply`,
`analyse`.

A question spanning two documents can still be a bare lookup with both in
hand, which is why these are two columns rather than one.

`GET /questions` filters on it and `GET /questions/quality` reports the
spread. That spread is the number saying whether a set is a retrieval
benchmark or a reasoning one: **a set that is all `recall` is a lookup
benchmark however many of its questions reach two documents.**

Ten of the thirteen kinds are answered by a sentence in the corpus — the
recoverability gate refuses one whose answer is not — so a level on them
describes the shape of a lookup. `implication` and `application` are what make
the column worth having: **the premises are in the material and the conclusion
is not**, so answering means reasoning. `aggregation`'s total is not in the
material either. Recoverability asks those three the wrong question, so each
faces one of its own instead: whether the figures come to the total, for
`aggregation`, and whether the conclusion follows from the premises, for the
other two. Since v0.2.2 a count is asked of the model rather than refused as
a sum that does not add up where there is no sum to compute: the passages
hold fewer than two figures, or every figure in them counts something else,
as a height in metres does beside a question asking how many.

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
| `medium` | `cross` | a passage in another document, ranked by likeness: cosine over the passages' vectors, shared lemmas where they carry none | 2 |
| `hard` | `bridge` | a bridging passage in another document — another file **and** another subject | 3 |

A type needing two passages therefore cannot be `easy`. `application` is the
exception that proves it needs a second rule: it needs **one** passage,
because the rule it applies sits in one, and is still not a lookup, because
the case it puts that rule to is not in the material. So a type declares its
own **floor** and the passage count supplies the default.

Since v0.2.2 that floor is the work the type asks for, not a wider sample:
at `medium` and `hard` an `application` is still dealt the one passage its
rule sits in, and is never told to use two. Sent through the two-passage deal
with an instruction to span it, it welded unrelated facts more often than any
other kind. Since v0.4.2 that holds when the writer declines the slot too: it
is written as a one-passage question of another type, still `single`, and
its planned band reads as a band not met.

The band asked for is stored as `planned_difficulty` beside the `difficulty`
the question turned out to be. **The two disagreeing is a measurement of the
plan, not a fault in the row** — it means the writer cited fewer facts than it
was offered.

A topic sitting in one document has no cross-document question in it. The deal
falls back to the widest sample it can give rather than writing nothing about
that subject. Since v0.2.2 that is the passage of the same document **most
like** the first, by the same likeness, and reading order only breaks a tie.
It used to be the nearest passage by reading order, with no check that the
two had anything in common, and the further apart they sat, the more often
the question welded unrelated facts.

An accepted draft that cited fewer passages than it was offered **stands**.
Since v0.2.2 nothing asks it to widen: asking a writer that narrowed because
the facts did not meet to cite them all asks for the weld the span rules
forbid.

## What the deal offers

`QUESTIONS_FACT_SAMPLE` caps how many facts the writer sees, **divided between
the passages the sample holds**, so a wide sample offers both sides of what it
is asking about.

That cap is a defect worth recording, because nothing about it looked broken.
The cap used to **flush** a group and then add the next passage **whole**. On
a corpus whose typical passage carried more validated facts than the cap,
every sample was exactly one passage, and almost no question could be
multi-passage, cross-document or multi-topic. Divided between passages, the
same cap made wide samples common and kept every sample within it.

Passages are dealt **strided over the whole topic** rather than from its
start. Ten questions used to mean the first ten passages in document order, so
most of a large topic was never asked about.

### The writer's citation is the truth

Which facts a question **actually cites** is the writer's answer, not the
sample's. That distinction was missing at first and produced a measurable lie:
facts paired only because they came from different documents had nothing to do
with each other, the writer answered one and ignored the rest as its prompt
told it to, and the row was stored with a `cross_document` label earned by a
fact the question never used — **most of the first rows written**.

A sample wider than one passage now also carries an instruction to use both
halves.

## The gates

Applied **cheapest first**, in this order, because each one that fires saves
the cost of those behind it. A question that fails one is **stored with the
gate's name** rather than dropped. The first five are one structural step, and
the free half of `leaks_source` — a question quoting the title of its own
document — runs in it too.

| Gate | Rejects a question that | Costs |
|---|---|---|
| `malformed` | is not a question, carries no target answer when it claims one, is in the wrong language, is one of its own facts handed back, or answers with the number of facts it cites where no cited fact states that number — whether it asks how many or the answer is that count alone | nothing |
| `compound` | asks two things, so half an answer is neither right nor wrong | nothing |
| `answer_too_short` | is scored against an answer below its form's floor | nothing |
| `answer_too_long` | answers past its form's ceiling — a value answered with a paragraph | nothing |
| `wrong_form` | answers in the wrong shape: a value describing an action, an explanation explaining nothing | nothing |
| `off_topic` | was written to have no answer and is about nothing the material mentions. **Off** as shipped — see [Unanswerable questions](#unanswerable-questions) | nothing |
| `wrong_type` | is not the kind it was planned as, where a rule can say so | nothing |
| `restates_question` | is answered with almost no word the question did not already carry, counting nouns, proper nouns, adjectives, verbs, adverbs and interjections. An answer with a number, one saying a yes or no the question did not to a question asked with no question word, and a `comparison`, are not read | nothing |
| `explanation_unusable` | is answerable and carries no long answer (since v0.4.3), or carries one that is the wrong length, asserts a figure or a name the passages do not — every proper noun it carries counts as a name — or only restates the key | nothing |
| `asks_nothing_new` | is a follow-up citing nothing its root did not | nothing |
| `off_thread` | is a follow-up resting on no passage the turn before it used | nothing |
| `duplicate` | is a near twin of one already accepted in its own language and of its own answerability, by a bar set by what the two cite — see [below](#duplicate-what-the-two-cite-sets-the-bar) | one index probe; two for an unanswerable question |
| `answerable_after_all` | was written to have no answer and turns out to have one: an accepted answerable question resting on the same fact sits near it, or its own passages settle it | the same probe, or one `settles` call |
| `leaks_source` | names the material its answer is in | nothing, or one question-only call |
| `unanchored` | nobody could have asked without the passage in front of them | nothing, or up to two question-only calls |
| `not_recoverable` | cites evidence its own answer is not in, or asks why where the passages give no reason beyond its rule, or is a search query bounded to a few words that a passage it does not cite answers differently (both since v0.4.3) | the round trip; for such a query, a passage probe and one more read |
| `answer_incomplete` | has a `list` key naming far less than the verifier found | the same round trip |
| `answerable_elsewhere` | was written to have no answer and a passage it does **not** cite settles it | a passage probe and a second `settles` call |
| `source_changed` | rests on a fact that no longer passes its own checks or that a person rejected, or whose citations no longer match its stored passage or document scope | nothing |

`source_changed` is the one no run of the writer produces — it is
`make questions-reverify` carrying a change made further up the pipeline
through to the questions resting on it, or the database's own trigger
rejecting a question that loses one of its facts and keeps another.

The length bounds are per form. The `value` floor is kept as low as it goes:
any higher refuses the most unambiguously scoreable answers there are —
`70%`, `2025`, a single proper noun.

The count rule in `malformed` catches a question about the prompt rather than
the corpus: a key that is only the number of facts the writer was shown.
Since v0.2.2 a count that a cited statement states is exempt, because the
material gives it, and a bare count of the citations is refused whatever the
question opens with — *Which two…?* counts the prompt as surely as *How
many…?*. A count word counts only where the tagger marks it a number.

### `duplicate`: what the two cite sets the bar

A cosine over the question text alone does not tell a twin from a neighbour:
two questions about one subject sit close whatever they ask for. So since
v0.2.2 the bar depends on what the two questions cite:

| The two share | Refused at or above |
|---|---|
| a cited fact | `QUESTIONS_DUPLICATE_SHARED_COSINE` |
| a cited passage, but no fact | `QUESTIONS_DUPLICATE_COSINE` |
| nothing | halfway from `QUESTIONS_DUPLICATE_COSINE` to identical |

A different question word lifts any pair to the last bar: a *when* and then
a *why* about one fact is what a thread is.

Only questions in the same language are compared, so a translation is never
a duplicate. And an answerable question is **never the duplicate of an
unanswerable one**: refusing it would keep the claim that there is no answer
and throw away the question that has one. An unanswerable candidate is
probed twice, once among the unanswerable questions for a twin and once among
the answerable ones for a question on its own fact, so the nearest of one
kind cannot hide the other.

Since the bar depends on what the two cite, the nearest question is not
always the one that refuses: a closer question on another fact can sit under
its bar while a farther one on the same fact is over its own. So beside the
nearest stored question, the gate reads every question the run has already
written that is over the lowest bar a pair can be held to. And the index
probe reads on past the rows its filters drop — another language, the other
answerability, a rejected draft — so a near question behind many closer ones
that do not count is still found.

It does not catch every twin. Most of the twins it misses share only a
passage, or ask with a different question word, and no rule built on cosine,
citations or question words separated them from sound neighbours. The
release checks for twins again; see [The balanced release](#the-balanced-release).

Two drafts of one slot are never both accepted, so none is refused as the
other's duplicate. A draft a gate refused for how it was written is written
again, and since v0.2.2 an accepted draft never is: the drafts of a slot
before its last were all refused, and the last is the one kept. The widen
retry this replaced asked an accepted draft again, kept the second draft and
filed the first, often the better one, as the duplicate.

### `compound`, and the gate that was deleted

`compound` is read off the tagger: **a further question word that a
conjunction introduces is a second question** — *When is it due and for how
long?* A finite-verb count does not separate them — `Welche Arten von
Kryptowerten gelten als reguliert?` carries two verbs and is one question —
and over the real questions it was measured on, the interrogatives separated
nearly all of them.

Changed in v0.2.2: it used to count every question word, so one opening a
clause inside the question read as a second question — *How do the two
accounts differ in where they can be opened?*, *Wovon hängt ab, wann …?*.
Now only one after a conjunction counts. The trade-off is a comma splice
with no conjunction, *When is it due, how much does it cost?*, which passes
as one question.

It replaced a model-judged `wrong_type`, and the reason is worth recording.
The verifier was asked whether a question was the kind it had been planned as,
and answered `true` for a bare *"Wie viele Anlassprüfungen wurden 2025
durchgeführt?"* written into a `reason` slot. It **never fired**, while the
kind was plainly wrong on several of the questions it let through.

A yes-or-no judgement from a model this size is worth nothing. What survives
is structural: a kind declares an answer form, and `wrong_form` reads the
answer against it. `wrong_type` came back as rules a parse can settle — a
question word asking for another kind, an `entity` question asking after no
party, an `enumeration` answered with one thing, a `comparison` stating no
difference, a `temporal` answer carrying fewer than two periods. Since v0.4.2
the question word is read behind a premise too: where nothing opens at a
question's start, its opening is read past the last sentence or clause end
before its first question word, so *As a new customer, why …?* is typed by
its *why*. Since v0.4.3 that question word is the one that asks: the first
outside a relative or adverbial clause, so the *When* opening *When I travel
abroad, why …?* is the premise's own and the question is a *why*. Where the
parser hangs the question under its premise, the first question word at all
is read.

Since v0.2.2 a `comparison` answer is split at the seam between the two
subjects the question names, and it states a difference when:

- a comparative has one subject before it and the other after, within its
  stretch between seams — *Card payments settle faster than bank transfers,
  which take a day*;
- across a seam that divides the subjects, each side has a comparative of
  its own, or one comparative stands where the seam opens a subordinate
  clause — *…, while …*, or a *while* or *whereas* with no comma before it,
  as in *Card payments take one day while bank transfers take three*;
- or the two sides share a word the question does not.

An answer with no seam and no dividing comparative is refused. A sound
comparison whose axis only the question carries — each side gives a value,
and only the question says what they are values of — is still refused: the
rule that would read the axis out of the question was deferred.

### There is no gate for "the question is its own fact rearranged"

A **finding**, not an omission. One was written, in two formulations, and
measured against real rows. Both refused questions like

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

Changed in v0.4.3:

- for a question that asks why, the read also says whether the passages give
  a reason beyond the rule asked about, and a question for which they give
  none is refused `not_recoverable`. Before, a key that said the rule again
  in the passage's words added the new words the overlap counts, and was
  accepted. The answer rides on the same call;
- the read answers only where the passages answer the question as it is
  asked, not a narrower one, so a question reworded until it drifted from
  its passage comes back `not_recoverable` instead of being mapped back to
  it;
- a search query bounded to a few words is read once more, against the
  passages nearest it that it does not cite, and refused where one of them
  answers it differently;
- an amount grouped by spaces (`5 000 Euro`, `EUR 100 000`) is one figure
  where a currency code, symbol or word stands beside it, and an ordinal
  written as a word on one side and as a figure on the other (*the third
  reminder*, *the 3rd reminder*, *ab der 3. Mahnung*) is one ordinal, never
  the count of its digits, so a key is not refused for the form its verifier
  chose and *the 5th day* is not *5 days*.

Ordinals past twelve (*thirteenth*, *dreizehnten*) are composed from the
cardinals, in both languages.

Changed in v0.3.4: the verifier is not asked to give back what only the
writer was shown. A name the question carries, or every heading trail of the
cited passages, need not come back, unless the recovery says something the
key and the question do not; a lemma only the headings carry is not looked
for; a lemma may come back as an adjective or adverb, where nothing negates
it. A figure is never excused this way, so a `30-Day Return Policy` heading
does not make `30 days` pass for `14 days`. And a key the verifier found **not
in the passages** is refused outright, never rescued by the entailment pass.

Changed in v0.2.2:

- a `value` is compared on its **verbs** as well as its nouns and
  adjectives, so *a report* is what a passage saying *must be reported*
  says;
- a count written out is its figure — *two conditions* is *2 conditions* —
  where the tagger marks the word a number, for the languages whose number
  words the gates hold;
- the `recall` reading stored beside the verdict is held to the bar that
  applied: all of it for a `value`, `QUESTIONS_ANSWER_OVERLAP` otherwise. For
  a `list` or an `explanation` it is measured over what the key adds to the
  question, the same share the verdict reads, so a key that says the question
  back before it answers is not held to the restatement;
- the counts written out are read off one table of cardinals, nought to
  twelve, which the fact dedup's number guard reads too, so *one replacement
  card* agrees with *1 replacement card*. An ordinal stays out of the gates,
  so *second half* is not read as a count.

The same read the other way is `answer_incomplete`: a list whose key names
much less than the verifier found in the same passages
(`QUESTIONS_ANSWER_COVERAGE`) would mark a chatbot that names everything
wrong.

Only a `list` is checked for completeness, so the form an answer is read as
decides whether it is checked at all. Three items punctuated apart make a
list. Since v0.2.2 two items carrying no verb make one too, where the type
asks for a list first, so a `condition` answered with two of its passage's
conditions is held to `answer_incomplete` rather than compared as a value.
Two clauses carrying verbs stay an explanation where the type takes one. A
comma between two digits separates no items, so *49,90 €* is one amount and
*von 6,4 % auf 6,1 %* two values rather than three items.

`unanchored` and `leaks_source` are not on that call. They are asked of
`QUESTIONS_PHRASING_MODEL`, one judgement per call, **before** it, because
neither reads a passage.

### Three things about it are load-bearing

1. **The verifier is meant to be a different model.** A model marking its own
   work recovers what it just wrote, and the gate then passes everything; the
   worker warns when it is the writer's.
2. **The escape hatch is explicit** — the verifier answers whether the passage
   states it *at all*, not just what it says — or the model confabulates
   rather than declining.
3. **It sees only the cited passages, never the corpus.** What is being
   measured is the dataset, not a retriever.

### Opinions need an independent holder

`unanchored` and `leaks_source` are **judgements**, not measurements. With
the writer judging its own phrasing, one measured run rejected

> *"According to the ECB and NCAs, who can conduct the due diligence check for
> an outsourcing arrangement?"*

for naming nothing — **most of the rejections in that topic were false
positives**.

So the factory turns those judgements off when `QUESTIONS_PHRASING_MODEL` —
the verifier's model when unset — comes out the writer's own, and then does
not ask for them at all: a verdict that may not reject is a call per question
buying a log line. The rule half of `leaks_source` still fires, because a
pattern is a measurement. **Recoverability stays on regardless**, because that
one is checkable against the passage rather than a matter of taste. The
entailment pass, which can only rescue an answer recall missed, sits with the
verifier — the `NLI_MODEL` encoder, or the verifier where no encoder is
named — and is off when the verifier is the writer's own.

Before the pass is asked, every number the key asserts must be in the
passages, read as the round trip reads them. Since v0.2.2 that includes a
count the key writes out in German, so *zehn Sekunden* against a passage
saying *höchstens 6 Sekunden* is refused before the encoder sees it.

The pass reads the key alone against the passages. Reading the question
beside the key was tried for v0.2.2, over several multilingual encoders and
phrasings, and none rescued more sound answers than it let bad ones through
in both languages, so the rescue is unchanged.

The verifier's `settles` verdicts on unanswerable questions are opinions too,
kept on the row with no margin; see
[Settled, not stated](#settled-not-stated).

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
with it. Since v0.2.2 it is dealt an **atomic** fact first: a summary
perturbed moves a whole passage's claims at once, and the move lands on one
of them.

**Not stated is not unanswered.** The material answers a question when it
states the answer, and also when it **contradicts its premise**, names a
**closed list or rule** its case falls outside — *only*, *every*, *no other*
— or states a **general rule** that covers its case. Since v0.2.2 the writer
is told so, with a wrong example of a swapped party that an *only* refutes.
Swapping the party or the period is the move that most often lands on one of
those, so neither the prompt nor the retry note after `answerable_after_all`
prescribes it.

Three gates exist only for these, and each closes a different hole:

| | |
|---|---|
| `answerable_after_all` | the passages it cites settle it after all, or an accepted answerable question resting on the same fact sits near it |
| `answerable_elsewhere` | a passage it does **not** cite settles it — where the corpus is embedded, the `QUESTIONS_ELSEWHERE_PASSAGES` best by reciprocal rank over the nearest by cosine and those sharing most of the question's content lemmas, plus the passages two ordinals either side of each cited one; where it is not, those sharing most lemmas alone |
| `off_topic` | it is about nothing the material mentions at all. **Off** as shipped |

### Settled, not stated

Since v0.2.2 the first two ask the verifier one question, `settles`, rather
than the round trip's *what is the answer*: do the passages settle this
question, and how?

| Verdict | The passages |
|---|---|
| `answers` | state the answer |
| `refutes` | contradict its premise, or decide its case by a closed list or an exception |
| `rule` | cover its case by a general rule, though none names it |
| `silent` | settle nothing. **The only verdict that keeps the question** |

*Only account holders may raise a request* settles a question about a
visitor's request as surely as a sentence naming the visitor would. The
reading it replaced asked only whether an answer was stated outright, so a
refuted premise, a closed list and a general rule all went unnoticed.

A verdict other than `silent` carries the words it rests on, and they must
be in what was shown. Since v0.3.5 a quote taken from two bullets, two cells
of a row or a passage and its continuation is looked for piece by piece, each
piece as whole words of one shown passage, so a reply that quotes a fee list
item by item settles the question; a short piece counts only where the
longest piece is, and `Ja` is never found inside `Jahresgebühr`.

It is asked first over the passages the question cites, and where they are
silent, over the probe. The probe reads the passages beside each cited one
because the rest of a rule sits beside the passage it starts in, wherever the
vector ranks it. Its index scan reads on past the passages its filters drop,
so a language holding a small share of the corpus still gets its nearest
passages, where it used to get none and fall back to the lemma probe.

An `answers` whose quote only says a question asked with a question word
back reads as `silent`: a *why* the passage gives no reason for comes back as
the rule itself, and declining it is what a chatbot should do. A yes-or-no
question is not read so, because saying it back is the answer: *May a card
be used abroad?* is answered yes by *A card may be used abroad.* Nor is a
`refutes` or a `rule`, because its quote is the rule.

Each verdict is stored in `gate_scores`, as `settles` and
`settles_elsewhere`, so a row says what the verifier made of it. It is an
**opinion**: kept with no margin, it moves no confidence.

Being near an accepted answerable question is not an answer by itself. A
perturbation sits near the question about its own fact by construction, so
since v0.2.2 nearness refuses it only when the two rest on the **same fact**,
and otherwise the checks that read passages decide.

`make questions-rejudge` asks `settles` of the unanswerable questions already
accepted, through the same sequence the checker runs, and rejects those the
material settles; see
[Stage: Question Generation](Stage-Question-Generation#two-more-since-v022).

### `off_topic`, and why it ships off

The last gate matters more than it looks. An unanswerable question that is
also off-topic is **not a test**: a chatbot refusing *"What is the capital of
Mars?"* has demonstrated nothing about whether it knows the limits of **this**
corpus.

It ships **off** since v0.2.2 (`QUESTIONS_OFF_TOPIC_OVERLAP=0`), because what
it compares against is too small to tell. It read the lemmas of the cited
passages' text, usually one short passage and never its section heading. A
perturbation moves one fact out of that passage by design, so it always
carries words the passage lacks: the gate refused questions about the
material and found none about anything else. Measured against the vocabulary
of the corpus's language, headings included, it could be turned back on.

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

Two consequences follow. **`unanchored` is not applied** to a follow-up,
because not standing alone is what it is for; `leaks_source` still is, because
leaning on the conversation is allowed and naming the file is not. And the
**verifier is shown the conversation** when it judges recoverability, because
read alone *"And for an urgent one?"* has no answer in any passage.

Only an accepted, **answerable** root is followed. A thread whose first turn
has no answer has nothing to follow on from — the chatbot was supposed to say
it did not know — and one whose root a gate refused would be a conversation
starting with a question nobody would ask.

A thread stops at the first follow-up a gate refuses: the refused one is
stored as drop-rate evidence, but a third turn after a discarded second is a
conversation with a hole in it.

`asks_nothing_new` reads citations, not words. So a follow-up citing an
outline or summary fact its root also cited is refused even when it asks
about another item of it. The gate works as specified; keeping those facts
out of a follow-up's deal is the proposed fix, and v0.2.2 does not make it.

Each follow-up is another writer call **and** another verifier call, so a
thread multiplies what a topic costs.

## The balanced release

Accepting a question says **it** is sound. It says nothing about what the
**set** looks like, and the two are different problems.

Every gate can do its job and still leave a set skewed to one band or one
kind, because what survives a filter is whatever the material happened to
offer. [Measurements](Measurements) shows the last run's pool beside its
release.

So the run **overgenerates** and the composition is chosen afterwards:

```bash
make questions-balance
```

It fills a quota out of everything accepted and writes `questions.release_id`
on what it drew. It always draws over **every** accepted question: `--only` is
refused, and `make questions-balance` takes no `TOPIC=`. A root brings its
thread's turns, and since v0.4.3 the thread ends at the first turn whose
band, kind or language has no place left, the test a root passes. Four
shares are held at once:

| | |
|---|---|
| `QUESTIONS_RELEASE_UNANSWERABLE` | The most of a release that may have no answer. **A ceiling, not a target**: 0.10 as shipped since v0.5.0, with the known defect that about a third of the kept unanswerable questions are answered by the corpus after all ([Measurements](Measurements#unanswerable-kinds-v050)). `0` releases none |
| `QUESTIONS_RELEASE_DIFFICULTY` | How it spreads over the bands, over the whole set |
| `QUESTIONS_RELEASE_TYPES` | How it spreads over the kinds. Unset reuses `QUESTIONS_TYPE_MIX`, so a type a deployment turned off gets no quota it cannot fill |
| `QUESTIONS_RELEASE_LANGUAGES` | How it spreads over the languages. New in v0.2.2. Unset follows the pool's own language split, so a corpus mostly in one language releases in proportion |

They are **marginals, not a joint distribution**, and that is deliberate. An
even spread of kinds *within* each band is not reachable: a `factoid` answers
with a value, a value is short, and a short answer cannot earn the length
point a `hard` question generally needs. Asking for both marginals is
achievable; asking for their product is asking the corpus to be something it
is not.

**The draw order says nothing about when a row was written.** Within a
bucket the draw goes in the order of an md5 of the question's id, since
v0.2.2. Ids are creation order, and a run writes one language's topics
before the next, so the id-order draw it replaced, with no language share,
filled every bucket with whichever language was written first. The hash is
as reproducible: the same pool and settings draw the same release twice.

**A release holds one question of each twin group**, since v0.2.2. Twins are
read by the [`duplicate` gate's own rule](#duplicate-what-the-two-cite-sets-the-bar),
over each accepted question's few nearest of its language and answerability,
so a twin the gate let past behind a closer question is caught here. A root
whose twin is already in is skipped, a thread ends at a turn that twins what
is already in, and of a group the question the draw's hash ranks first is
the one kept where it fits. Not the one the gates were surest of: a later
twin's weakest margin is its near-duplicate reading against the earlier one,
so preferring confidence kept the earlier twin nearly every time and let
creation order back into the draw. The twin read probes the index as the gate
does, past the rows its filters drop. Since v0.3.0 the draw also asks the
verifier whether each released question and its nearest released neighbour
want one answer, and draws again over the twins it finds, up to three rounds,
so `make questions-balance` calls a model. Since v0.4.3 the last draw is
asked about too, in a fourth round that does not draw: of each pair it reads
as one answer, the question the draw's hash ranks later is dropped with the
turns that follow it, or the turn where a question and its own follow-up are
the pair. So the release handed back holds no pair the verifier read as one,
and is a little smaller than the draw.

**Beyond that, the draw does not judge quality.** Every accepted question in
a bucket is as good as another to it, and a bucket short of its quota is
drained whole. The
stored signals are too weak to rank by, so v0.2.2 leaves this as it is: the
levers are upstream.

`QUESTIONS_RELEASE_SIZE=0` draws the **largest release the pool can fill to
within a fixed tolerance of every quota**, which is usually what is wanted:
the size a balanced set can reach is fixed by whichever bucket is furthest
from supplying its share, and that is a property of the run rather than a
number to pick. The command reports its spread over every share, the
languages included, and any quota the pool came up short on.

Since v0.3.27 the draw **scans sizes down** from the largest the pool's supply of each band, kind and language allows, and keeps the first that fills. It used to bisect, which assumes a size fills whenever a larger one does; a thread's follow-ups overfill their kind, so that is not so, and on the v0.3.12 pool 43 of 100 hash salts released under 200 rows. A pool whose stored draw already filled is released the same. The scan takes seconds at one or two thousand rows and minutes at ten thousand.

Since v0.4.3 **a kind the pool holds too few of does not cap the release**.
Before, it asked for its whole share at every size, refused every large size
and held the release to a fraction of what was accepted. Now a kind short of
its share beyond what the tolerance allows is asked for the rows a release
can take of it (not the spare members of twin groups, not rows in a language
the release gives no weight), and the places it frees go to the other kinds
by largest remainder, none asked for more than its share of the size plus
the tolerance. The downward scan then finds the largest size that fills
under those caps, so the release grows only as far as that balance allows.
Since v0.5.2 it starts at the size the pool can place and, from 2,000 rows,
steps down a hundredth of the size at a time and then by ones over the last
stride, so a pool of 21,750 accepted questions draws in about ten seconds
where the scan took 39 minutes; below 2,000 rows it steps by ones as before.
Over 100 paired hash salts of the labelled v0.3.0 snapshot the mean release
grew from 371.1 to 453.3 rows at an unchanged welded share (22.72% to
22.77%); see [Measurements](Measurements#the-release-draw-over-100-salts).

Nothing is deleted. The draw **re-checks first**, as `questions-reverify`
does, so a question that no longer passes the free gates is rejected before it
can be drawn. Beyond that, a release is a **column on the rows already
there**, so the questions left out stay queryable and available to the next
draw, and drawing again replaces the last release.

**A released question is always accepted.** One that a person or a re-check
moves off `accepted`, or that loses one of its facts, leaves the release, and
the table refuses a released row that is not accepted.

`FILTER="--released"` on `make questions-export`, `released=true` on
`GET /questions` and **Released** on the Questions page each narrow to the
release, and every workbook carries a Released column.

**The number to read is the yield** — how much of the accepted pool made it in
— not the share of rows that were accepted.

## Reading it back

| Route | Answers |
|---|---|
| `GET /questions` | One page, filtered by every column a question is classified by |
| `GET /questions/{id}` | One question with the facts it was written from |
| `GET /questions/plan` | What the next run is configured to write: the mixes, the shares and the answer bounds |
| `GET /questions/quality` | How many hold up, which gate stopped the rest, and how much subject matter is covered |
| `GET /questions/export` | The same selection as an `.xlsx` workbook of four sheets: Questions, Citations, Assessment and Summary |
| `PATCH /questions/{id}` | Accept or reject one |

Every draft the writer produced is stored, **refused ones included** —
including the first attempt where `QUESTIONS_RETRIES` asked for a second —
because they are the drop-rate evidence, and hiding them would make the writer
look better than it is.

A question written now also records the models behind it: `writer_model`,
`verifier_model` and `phrasing_model` — the last empty when the phrasing
judgements were not asked because that model was the writer's own.

## Next

- [Stage: Question Generation](Stage-Question-Generation) — the flow and every setting
- [What Is A Fact](What-Is-A-Fact) — what it is written from
- [Evaluation Harness](Evaluation-Harness)

---

*Authoritative source:
[`backend/question_generation/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/README.md)*
