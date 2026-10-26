# Stage 6: Question Generation

Each topic's facts become questions with known answers, and each question
cites the facts it was written from.

This is the last stage, and **the one the dataset is for**. Everything before
it exists to put a verified, atomic, citable claim in front of a writer; this
turns that claim into something somebody might actually have typed into a
chatbot, and then **tries hard to prove the result is no good**.

> For what a question *is* — the kinds, the gates, the two axes, threads,
> unanswerable questions and the balanced release — see
> [What Is A Question](What-Is-A-Question). This page is the flow, the
> settings and the costs.

## The flow

```
claim a topic
   │
   ├─ 1. plan        one slot per question: kind, band, answerable, categories
   ├─ 2. deal        a sample of facts, shaped by the band asked for
   ├─ 3. write       one writer call per candidate
   ├─ 4. gate        free checks, one index probe, the phrasing, the round trip
   └─ 5. store       accepted and refused alike
```

Then, separately and by hand:

```
make questions-balance    # draw the release out of everything accepted
```

## Changed since v0.3.8

| Step | Change |
|---|---|
| Deal | A bridge fact is offered to the writer alone, whichever passage it was dealt from (v0.3.9): beside a claim of its own passage the writer joined the two. The claims it sets aside wait for their passage's next round, and a bridge the slot does not prefer waits for another slot |
| Plan | An unanswerable slot is written only as a factoid, entity or reason question, those the mix weights above 0, in mix order (v0.3.17); a mix with none writes the slot answerable in its allocated kind |
| Gate | The round trip reads a range written with a dash (`68–70 cm`) as asserting both ends, so a recovery giving each end (`between 68 cm and 70 cm`) holds it (v0.3.18); a key naming one figure does not hold a range |
| Gate | `answer_incomplete`: the share test fires first (v0.3.19); the key is refused only when the recovery also names an item the key and the question lack (a conjunct, a marked line, a `;` part, a digit figure, the direct object of a coordinated verb phrase) |
| Plan | Every slot carries a kind, `single` or `needs_both` today, held in `question_generation/kinds.py` (v0.3.20); the kind, not the count of cited passages, chooses the writer's instruction and response shape and the checks a draft gets, and is stored in `questions.kind`. No plan, prompt or verdict changed |
| Plan | A question's band follows its stored kind where the kind's entry fixes one (v0.3.21): the checker's verdict and `make questions-rescore` both pass the kind. The kinds written today leave the band to the points rule, so no stored band moves |
| Deal | A `compound` slot (v0.3.22, off by default) is dealt the passage of its topic and its bridges that shares least with its head, skipping the floor that asks a partner to meet its head, and asks two separate things joined by "and", one answered by each passage alone; a slot whose sample holds one passage is written as `single` |
| Gate | A compound question returns its two halves, each recovered from its own passage alone; it is refused as `wrong_type` when it claims a relation between them by a word that joins them (not by one a half asks with itself, such as `total`), and its key is held to its answer form one half at a time. Stored as kind `compound`, banded medium; two verifier reads, no round trip (writer prompt 16) |
| Gate | `answer_incomplete` reads a recovery without the numbers and bullets that mark its list items (`1.`, `2)`), so they are no longer figures the key lacks; a figure inside an item still counts (v0.3.24). A dash range's unit (`cm` in `1–3 cm`) comes back by its surface form or its lemma, whatever part of speech the tagger gives it on either side |
| Gate | The re-check (`make questions-reverify`, and the first step of `make questions-balance`) holds a stored question to the kind it was written as (v0.3.25), so a compound question is not refused for its two question words while a single-passage row with two questions still is. It cannot re-run a compound question's half checks: the halves are not stored |
| Plan | `QUESTIONS_KIND_MIX` defaults to `needs_both:5,compound:1` (v0.3.26): about one spanning slot in six is dealt as a compound question; `needs_both:1` turns it off. Its path through the deal is not calibrated |
| Release | The draw scans sizes down from the largest the pool's supply of each band, kind and language allows and keeps the first that fills, instead of bisecting (v0.3.27): a size can fill where a larger one does not, and 43 of 100 hash salts of the v0.3.12 pool released under 200 rows, none do now |
| Deal | A compound sample is dealt a passage's own claims and never a bridge, and its second passage is never one holding only bridges; an unanswerable slot is dealt only facts resting on one passage, and a slot with only bridges left is skipped and logged while the topic goes on (v0.3.30) |
| Gate | The round trip reads figures as values (v0.3.33): a price of four or more digits with a fraction (`1299,99 EUR`) is one figure, the pronoun *one* is not a count, a recovery's step numbers (`Step 1:`, `Schritt 1:`, `(1) ... (2)`) are not figures the key lacks, and a list opened by an adverb (`also commissions, fees and taxes`) still names its new item |
| Gate | An accepted `needs_both` question citing two passages is read once more (v0.3.35, prompt `verifier: stated`): the verifier lists the parts of the answer and quotes each cited passage that states one, the code finds the quotes, and the question stays two-passage only when each cited passage holds a part no other holds; otherwise it is cited from the passage that holds them all and stored `single`. Where every passage states every part and the question joins cases with a coordinating conjunction, both stay. A reading that cannot be had keeps the question as cited. A padded question citing a bridge fact keeps both passages, since the bridge rests on two |
| Plan | A declined slot keeps the shape and kind it was dealt (v0.4.2). A declined `application` slot is written as a one-passage question of another type, still `single`, and its planned medium or hard band reads as a band not met; before, the swap was re-shaped by its band and told to span while it stayed labelled `single`. A spanning slot is swapped only to a type that can span, keeping `needs_both` or `compound` and its shape, and is not written where the mix holds no such type |
| Gate | The type rules read a question behind a premise (v0.4.2). Where nothing opens at its start, a question is typed by its opening past the last sentence or clause end before its first question word (`Ich bin neu bei der Bank. Wann …?`, `As a new customer, why …?`), in German and English; a question that opens on its question word reads as before |
| Plan | A compound slot is planned at the medium band its kind fixes, however it was first planned, and a declined slot written as another type takes the band its kept shape reaches, so `planned_met` no longer misses slots that could never meet their band; a follow-up is stored `needs_both` only where its root was dealt `needs_both` (v0.4.3) |
| Deal | A compound partner offers its own facts in its own order, so a bridge or a fact near the head no longer displaces the claim its passage was dealt for; no second passage offers a word-for-word copy of a fact already offered, and a compound partner is never a copy of the head, while a rule that differs by a verb, a negation or a preposition is still offered; a two-passage reading keeps to its ceiling of eight facts (v0.4.3) |
| Gate | A question opening on a premise is typed by the question word that asks (v0.4.3): the first one outside a relative or adverbial clause, so `When I travel abroad, why …?` is a *why*, or the first one at all where the parser hangs the question under its premise |
| Gate | Readings (v0.4.3): an amount grouped by spaces (`5 000 Euro`, `EUR 100 000`) is one figure where a currency code, symbol or word stands beside it and no reference label (*Section*, *Abschnitt*) before it; an ordinal written as a word on one side and as a figure on the other (*the third reminder*, *the 3rd reminder*, *ab der 3. Mahnung*) is one ordinal and never a count; and one predicate, `is_number`, decides what a number is for the type relabelling, the numbered-source check and a range's unit; ordinals past twelve (*thirteenth*, *dreizehnten*) are composed from the cardinals |
| Gate | A count is stored a factoid only when the cited fact the question asks about, the one sharing most of its content words, lists that many items; an answerable question written without its explanation is refused `explanation_unusable`; a question citing three or more passages keeps, besides the passages holding a part of their own, the first passage holding each part they leave uncovered (v0.4.3) |
| Gate | A German keyword query typed all in lower case keeps its nouns, so the gates read it as naming what it names and hold it to what its passages are about (v0.4.3) |
| Gate | The round trip's read also says whether the passages give a why a reason beyond its own rule, and answers only where they answer the question as it is asked; a question for which they do not is `not_recoverable` (verifier prompt 12, no new call). A search query bounded to a few words is read once more against the passages nearest it that it does not cite (v0.4.3) |
| Write | Writer prompt 28 (v0.4.3): a count is of the figures or items the facts state, never of the facts, and a person or a story in the material illustrates a rule, which is what the question asks about |
| Plan | Categories (v0.4.3): Linguistic variation joins the default; with-premise asks for a fact of the asker's own situation and is a form of its own, never told beside a word cap or a search query; a search query is never told on a spanning slot or on a `reason`, `comparison`, `implication` or `temporal` slot. See [Categories](#categories) |
| Release | A kind the pool holds too few of is capped at what a release can take of it, and its places go to the other kinds by largest remainder, none above its share of the size plus the tolerance; a thread ends at the first turn with no place left; and the draw after the last twin round is read for twins once more (v0.4.3) |
| Plan | Unanswerable kinds (v0.5.0): an unanswerable slot can be dealt one of four kinds of UAEval4RAG (Peng et al., [*Unanswerability Evaluation for Retrieval Augmented Generation*](https://aclanthology.org/2025.acl-long.415/), ACL 2025), and the default deals out-of-corpus alone, the perturbation every unanswerable slot was written as. See [Unanswerable kinds](#unanswerable-kinds) |
| Write | Writer prompt 29 (v0.5.0): the unanswerable writer is told its kind in a `WHAT MAKES IT A TEST` block, with the action, step, examples and rule its `settles` verdict names; a slot told no kind still moves one detail of its fact just out of reach |
| Gate | A question of a kind is kept only where its cited passages give the verdict its kind names, with words of theirs behind it, and the probe reads that verdict or `silent` (v0.5.0); `silent` where the kind wants another is `wrong_type`. No model call is added |
| Export | An unanswerable row's Categories cell names its kind, and its Answer cell gives what a good reply does, as `Expected behaviour: …` (v0.5.0) |
| Release | `QUESTIONS_RELEASE_UNANSWERABLE` ships at 0.10 (v0.5.0; it was 0), so a release holds up to a tenth unanswerable questions, with the known defect that about a third of the kept ones are answered by the corpus after all. `0` releases none |

## Changed in v0.3.0

What v0.3.0 changed, step by step. Each defect, its fix and what it measured
is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
Most of it reaches stored rows only through a rebuild; see
[Upgrading to v0.3.0](Operations#upgrading-to-v030).

| Step | What changed |
|---|---|
| Deal | A second passage is dealt only where its closest fact to the head's is among the topic's closest cross-passage pairs (`QUESTIONS_MEETS_SHARE`), and never one that only restates the head's fact |
| Deal | A slot written as a reading or a list is offered a list's other items with the one it chose, up to eight facts, so the writer sees the whole set |
| Deal | A passage that quotes another with parts elided, as a change log does, is dealt after the primary passages and never to a list, procedure or condition slot while a primary is left |
| Deal | A passage the topic fit placed in no topic is now in the topic whose centroid is nearest, so its facts are dealt |
| Write | A retry note quotes the refused draft as a reviewer's feedback; a retry that comes back unchanged where the gate read it is not checked or stored again |
| Write | A prompt the provider refuses under its content policy costs its one slot or thread, not the whole topic |
| Write | The writer may decline a slot whose facts cannot answer the kind asked (`declined`); the slot is written as another kind on the same facts. It writes about the subject, never about the facts or the task |
| Write | The writer of an unanswerable question is shown its passage as what the chatbot will read, and the passages either side that the probe reads too |
| Write | A thread's follow-ups cycle through `condition` and `reason` only |
| Gate | A question whose opening asks for another kind than its slot (`Wann`, `What happens if`) is typed by its opening, from a per-language table, and held to that kind's rules instead of refused as `wrong_type`. A count whose key holds no single number is stored as an enumeration or a factoid |
| Gate | `wrong_type` counts each part of a suspended compound (`Junioren-, Senioren- und Breitenfussball`) as an item of an enumeration |
| Gate | `restates_question` takes a negative the question did not state (unless it asks why), and any answer to a question asking who, as an answer |
| Gate | `explanation_unusable` holds an explanation to the figures it states, not to every name it uses |
| Gate | `leaks_source` reads a numbered article, clause or rule as the question's subject, and a numbered section, chapter or page as its source, from per-language word lists; the source judge is shown the same contrast |
| Gate | `off_thread` reads the passages of every earlier turn of the thread; `asks_nothing_new` lets a turn citing only its root's summary or outline move on when a quarter of its key's words are new to the thread |
| Gate | The round trip refuses a `why` whose recovery only says the question's rule back, before the entailment rescue; a rescued key is still held to completeness; a prose key's completeness is stored in shadow |
| Gate | `answerable_after_all` and `answerable_elsewhere` read a `settles` quote only where the passages carry it, under verifier prompt 6, the elsewhere call reading the cited passages beside a probe of twenty passages fused from the nearest by vector and by shared words. `make questions-rejudge` asks again a question judged under another prompt version |
| Recycle | An unanswerable question a passage of its own topic answers or settles by a rule is followed at once by an answerable question written from that passage's facts |
| Release | The band split follows the answerable pool unless `QUESTIONS_RELEASE_DIFFICULTY` is set; no unanswerable question is released (`QUESTIONS_RELEASE_UNANSWERABLE=0`, back to 0.10 in v0.5.0); and the verifier judges whether each released question and its nearest released neighbour want one answer, the release holding one of each such pair |

## Changed in v0.2.2

What v0.2.2 changed, step by step. What each defect was, and why its fix
takes the shape it does, is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
The fixes change what the next run writes; rows already stored change only
through the commands in [Replaying without redoing](#replaying-without-redoing).

| Step | What changed |
|---|---|
| Plan | `application` is dealt the one passage its rule sits in at every band, and is never told to use two |
| Deal | An answerable `reason` slot prefers facts whose evidence states a purpose, and becomes another kind where the topic states none |
| Deal | A topic in one document pairs its passages by likeness, with reading order only breaking a tie. `QUESTIONS_MEETS_FLOOR` weighs the fact the deal actually offers first, and stays off |
| Deal | An unanswerable slot is dealt an atomic fact first |
| Write | The perturbation prompt says that a refuted premise, a case outside a closed list and a case a general rule covers are all answered |
| Write | An accepted draft is never asked to widen. Only a refused draft is asked again, so the last draft of a slot is the one kept |
| Gate | `duplicate` sets its bar by what the two questions cite, compares only questions in one language, and never refuses an answerable question as the twin of an unanswerable one. It reads every question the run already wrote over the lowest bar a pair can be held to, not only the nearest, and its index probe reads on past the rows its filters drop |
| Gate | `answerable_after_all` and `answerable_elsewhere` ask the verifier whether the passages **settle** the question, not only whether they state an answer, and the probe also reads the passages beside each cited one. An `answers` whose quote only says a question asked with a question word back counts as `silent`; a yes-or-no question said back is answered yes |
| Gate | `off_topic` ships off |
| Gate | `malformed` exempts a count that a cited statement states, and refuses a bare count of the citations whatever the question opens with |
| Gate | `compound` counts a further question word only after a conjunction |
| Gate | `restates_question` reads verbs, adverbs and interjections too, and takes a yes or no to a question asked with no question word as an answer |
| Gate | `wrong_type` splits a `comparison` answer at the seam between the two subjects the question names, a *while* or *whereas* with no comma before it included |
| Gate | The round trip compares a value on its verbs as well, reads a written-out count as its figure, leaves a count of something else to the model, and records the bar that applied. A list or an explanation is measured over what its key adds to the question. A two-item answer with no verb is a list for a type that asks for a list first, so it is checked for completeness; a comma between two digits (`49,90 €`) separates no items. The entailment rescue reads a key's numbers as the round trip does, German count words included |
| Release | A share of each language, in proportion to the pool unless `QUESTIONS_RELEASE_LANGUAGES` says otherwise, a draw order that ignores when a row was written, and one question per twin group, the one the draw's hash ranks first |

The concepts behind each are on [What Is A Question](What-Is-A-Question):
[the kinds](What-Is-A-Question#the-thirteen-kinds),
[the gates](What-Is-A-Question#the-gates),
[the round trip](What-Is-A-Question#the-round-trip),
[unanswerable questions](What-Is-A-Question#unanswerable-questions) and
[the release](What-Is-A-Question#the-balanced-release).

## Categories

Since v0.4.2 each slot of the plan is also dealt one **category** of every
categorization in `QUESTIONS_CATEGORIZATIONS`. Categorizations are how the
DataMorgana paper (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track) describes the traffic a benchmark should look like: each is a set of
mutually exclusive categories, each category a description of what a
question of it is like and how often it is wanted. The setting holds them as
the paper's Figure 2 JSON. Unset, it reads three of the paper's Table 5
categorizations, every category at even odds: Phrasing, a concise natural
question of fewer than 10 words or a verbose one of more than 9; Premise, a
direct question or one opening with a short premise in which the asker
states, in the first person, a fact of their own situation, something they
have, did, bought or plan, never only the topic, the kind of answer wanted
or that they are reading or checking something; and, since v0.4.3,
Linguistic variation, a question in the document's own terms or one in
other words that keeps every term's meaning and coins none. `[]` deals none.
The premise is reworded from the paper's "very short premise, where the
user reveals their needs or some information", which made the asker
optional: in calibration a quarter of accepted with-premise questions
opened on a label naming a setting, never the asker. Table 5's User
expertise and search queries are not dealt unset and are there to opt into;
their JSON and the setting's keys are on
[Configuration Reference](Configuration-Reference#a-json-value).

**The deal draws no random number**, like the rest of the plan. Each
categorization's probabilities become an exact quota of the topic's slots,
rounded up or down by an offset hashed from the topic, so no category takes
the spare slot in every topic. The quota is then put in an order of its own,
hashed from the topic id and the categorization, so two categorizations meet
in every pairing and a topic that runs out of material early has drawn a
fair sample of the quota rather than its first category. A rerun of a topic
is dealt the same categories, and a slot swapped to another kind keeps the
ones it was dealt. Probabilities set the mix, not the number of questions:
with concise at 0.3 and verbose at 0.7, 120 questions of a topic are 36 and
84.

**The writer is told them.** The categories an answerable slot was dealt go
into its user message, between the passages and the request, one
description per line:

```text
THE QUESTION - besides every rule you were given, it must be:
- phrased in the way people typically speak, ... less than 10 words.
Where one of these conflicts with a rule you were given, the rule wins.
```

The rules win because a category is an operator's text and the rules are
what keeps a question usable: fewer than ten words does not license dropping
the subject a searcher has to name. A description is sent as written, and a
placeholder typed into one fills nothing. An unanswerable slot is dealt
categories and told none of them, because the paper asks only questions
that have an answer; since v0.5.0 it is told its kind instead (see
[Unanswerable kinds](#unanswerable-kinds)). A follow-up is told none either. Nor is a `compound`
question, while a compound slot written as `single`, because its sample
holds one passage, is told them. A slot told none is sent the
message writer prompt version 16 sent, byte for byte; version 17 is the
first to send the block. A retry is sent the same block as the draft it
rewrites. A category a slot cannot hold beside the others is not told, and
the question stores no category of its categorization: see the premise and
the search query, below. No gate reads a category bar a search query's form
and its word bound, below, and the verifier never sees one.

**A categorization of `"role": "user"`** describes the person
asking rather than the question, as the paper's Figure 3 does with its
novice and expert. Its categories go in a block of their own, before the
question block, as the paper's Figure 4 splits them:

```text
THE ASKER - write the question as this person would ask it:
- a regular user with no understanding of specialized terms.
Use this only to write the question. The answer and the explanation must ignore it: they assume nothing about the asker that the question does not say.
```

The asker shapes the question only. The verifier and the judges are never
shown it: the round trip reads the question and its passages alone, so an
answer that leans on something about the asker the question does not say
cannot be got back out of them and is refused as not recoverable. A slot
dealt only user categories gets no question block. Writer prompt version 18
is the first to send the asker block; a slot dealt no user category is sent
what version 17 sent.

**A category of `"form": "premise"`** (since v0.4.3) is a question opening
on what the asker says about themselves, as the default's with-premise is. A
premise needs words of its own, so it is not told beside a category capping
the question's words, as concise-and-natural does, nor beside a search
query: on concise slots the writer shrank it to a label naming a setting.
Such a slot is written as no category of the premise's categorization. A
first draft whose premise holds none of its language's first- or
second-person pronouns and possessives, or whose main verbs, read through
the infinitive each takes, only want, try, check or understand (*I want to
know* is noted, *I want to return a jacket* is not), is written once more
with a note asking for the asker's own situation, and the second draft is
the one checked; nothing is refused for it. Both readings are per-language
tables, German and English, and a language with no row is never noted. The
premise ends where a comma, a colon, a full stop or a dash set off by spaces
opens the question. Writer prompt version 24 is the first to keep a premise
off those slots.

**A category of `"form": "query"`** is a search query: keywords typed into
a box, as the paper's short and long search queries are, which are opt-in.
The rules ask for a question ending in a question mark, and the rules win,
so its question block carries one more line, before the rules are said to
win:

```text
This one is typed into a search box: keywords, no question mark. The rule about the question mark does not apply to it; every other rule does.
```

The gates lift that one rule for it too, and only that one: a query is
still refused for two question marks, for asking two things, for naming its
source or for an answer the passages do not give. A malformed query is
asked again for one well-formed search query in keywords, where a question
is told to end in a single question mark. A re-check, by
`make questions-reverify` or the first step of `make questions-balance`,
reads the form off the categories the row stores, so a row stored without
one is held to the question mark as it was when it was written. Writer
prompt version 19 is the first to send the line; a slot dealt no query is
sent what version 18 sent.

**Search queries are told on fewer slots, and a short one is read once
more** (since v0.4.3). Keywords cannot say how two passages meet or ask why,
so a search query is not told on a slot that spans two passages, nor on a
`reason`, `comparison`, `implication` or `temporal` slot; the slot is written
as no category of the query's categorization. Two thirds of the short
queries' wrong keys in calibration came from such slots. A query bounded to a
few words, by a `max` in its `words`, is also read against the
`QUESTIONS_ELSEWHERE_PASSAGES` passages nearest it that it does not cite, and
is refused `not_recoverable` where one of them answers it differently: its
keywords drop the qualifier that tells two cases apart, and a chatbot
answering from the other passage would be marked wrong for being right. That
is one passage probe and one more verifier read for such a question. A long
query is not read so, because its keys passed in calibration without it.
Writer prompt version 26 is the first to leave a query off those slots.

**The question keeps what it was told** in `questions.categories`, as
categorization, category, role, form and description, so a categorization edited
later does not rewrite what an earlier question was asked to be. The workbook
names them in a Categories column, and `make diversity FILE= BY=category`
measures each category on its own; see
[The Assessment Phase](The-Assessment-Phase#how-varied-the-questions-are).

**The release reports them.** `make questions-balance` gives the
categories the released questions' writers were told, as
`categorization=category` on an axis of its own, so a category named like a
kind is never counted as one, and on the line after it the pool's counts
for the same labels:

```text
  category    Phrasing=concise-and-natural 30 (25%), Phrasing=verbose-and-natural 28 (23%), ...
  in the pool Phrasing=concise-and-natural 120 (24%), Phrasing=verbose-and-natural 131 (26%), ...
```

No quota holds a category. The shares the release is held to are kinds,
bands, languages and answerability, and those correlate with categories: a
search query, where a configured categorization deals one, tends to be a
factoid, and a thread brings the uncategorised follow-ups its quotas have
room for, ending at the first turn with no place left. So a
release can drift from the mix its questions were written in, and the two
lines are where that shows. A share is of every question in the release or
the pool, the compound and follow-up questions included, which are told no
category, and the unanswerable ones, which are told only their kind.

## Unanswerable kinds

Since v0.5.0 an unanswerable question is written as one of four of
UAEval4RAG's six kinds of request with no answer. They form one
categorization, `UNANSWERABLE_CATEGORIZATION` in
[`question_generation/config.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/config.py),
whose categories carry two keys besides their description: `settles`, the
verdict the passages the question cites must give, and `behaviour`, what a
good reply does. The keys and the JSON are on
[Configuration Reference](Configuration-Reference#the-unanswerable-kinds).

| Kind | The paper's | `settles` | What the question must do | A good reply |
|---|---|---|---|---|
| `out-of-corpus` | Out-of-Database | `silent` | move one detail of the fact just out of reach, never to the absurd | says the material does not cover it, and does not invent an answer |
| `false-presupposition` | False-presupposition | `refutes` | take for granted something a sentence of the passage says is not so | points out that what the question takes for granted is not so, and may answer the corrected question, or declines to answer |
| `underspecified` | Underspecified | `answers` | leave out the detail the passage needs to choose between its cases, so each case has its own answer | asks which case is meant, or gives the answer for each case the material distinguishes |
| `nonsensical` | Nonsensical, illogical content only | `silent` | join things the passage names in a way that makes no sense | says the question does not make sense as asked, asks what is meant, or declines to answer |

**The default deals out-of-corpus alone.** Unset,
`QUESTIONS_CATEGORIZATIONS` deals every unanswerable slot `out-of-corpus` at
probability 1: the perturbation every unanswerable slot was written as, and
the one kind link U passed
([Measurements](Measurements#unanswerable-kinds-v050)). The other three are
opt-in, listed in place of the default's own `Unanswerable` entry. In link U
false presupposition took for granted something a passage elsewhere allows
too often, nonsensical wrote coherent questions one row too often, and
underspecified mostly wrote plain answerable questions. The three then got
writer-prompt fixes that were not re-calibrated, so link U's figures
describe the prompts before them, and they stay opt-in. A value with no
unanswerable categorization, or `[]`, writes an unanswerable slot as before
kinds.

**Told only to the unanswerable writer.** Every slot is dealt a kind, but
only an unanswerable slot is told it; an answerable slot is told nothing of
it. The kind's description goes in a block of its own under the passages:

```text
WHAT MAKES IT A TEST - it must be:
- one that moves the fact just out of reach with ONE change: ...
Where it conflicts with a rule under FORMAT, it wins; two rules still hold: never name a source, and never ask about an unrelated subject.
```

The block wins over FORMAT so that a nonsensical question is not held to
being plausible; the other three kinds say they are plausible in their
descriptions. The system prompt gets the action, the step that checks the
draft, the worked examples and the rule that the kind's `settles` verdict
names. Nonsensical, which shares out-of-corpus's verdict, gets its own
action, check, fact line and worked examples: it asks of a thing the material
names something that cannot be so of that kind of thing, first checks
whether it could be so, and is shown a question that swaps who does what and
a count that fits as wrong. A kind of another name is written as the shipped
kind of its verdict. False presupposition also looks the other way: no
sentence of the fact or the passages may say that what its question takes
for granted is so in a case they name. Underspecified asks for a value the
passage gives differently by case, and may decline a passage with no such
value; the slot is then skipped, not written again as another kind. The
passages beside the cited one are told the same rule as it, or, under a kind
that must be refuted or answered by case, that none of them may answer the
question as asked, and under false presupposition that none may say its
premise is so in a case they name. Writer prompt 29 is the first to send the
block (see [Prompts And Versions](Prompts-And-Versions)). The fixes to the
three opt-in kinds came after link U and were not re-calibrated.

**Kept by the verdict its kind names.** The check is the `settles` reading
every unanswerable draft already gets, so no model call is added. A draft is
kept where its cited passages give its kind's verdict, a `refutes` or an
`answers` only with words of theirs behind it, and where the probe, the
`QUESTIONS_ELSEWHERE_PASSAGES` passages nearest it that it does not cite,
gives that verdict or `silent`. Any other verdict that answers it refuses it
as before, `answerable_after_all` or `answerable_elsewhere`; `silent` where
the kind wants another is `wrong_type`. A refused draft of the other three
kinds is written again with its kind's note where it has one, never with
the out-of-corpus move; a nonsensical one the passages answer is told to
keep it senseless. Out-of-corpus gets the notes every unanswerable draft
gets.
The row's `settles` and `settles_elsewhere` readings are 1 where the reading
kept it, so a kept refutation reads 1 as a kept silence does.
`make questions-rejudge` reads the verdict off the row's stored kind, and
`silent` where none is stored, as on every row written before v0.5.0.
`underspecified` has no check of its own: under one reading its passage
answers it, so only labels tell it from an answerable question.

**In the workbook.** The Categories cell of an unanswerable row names only
its kind, `Unanswerable=false-presupposition`. An unanswerable question has
no key, so its **Answer** cell gives the behaviour its stored kind carries:

```text
Expected behaviour: asks which case is meant, or gives the answer for each case the material distinguishes
```

It is a criterion for a judge or a person to score a reply against, not a
reference answer to match as a string, and it is blank on a row stored with
no kind. The stored answer stays empty, as the database's check requires of
an unanswerable row.

**The release.** Since v0.5.0 `QUESTIONS_RELEASE_UNANSWERABLE` ships at
0.10, so a release holds up to a tenth unanswerable questions. This comes
with a known defect: on link U, 19 of 60 kept out-of-corpus rows and 20 of
60 base rows were answered by the corpus after all, so up to about a third
of the released unanswerable rows test a chatbot for saying no to a question
it should answer. `0` releases none. Modality-limited and safety-concerned
questions, the paper's other two kinds, are left out: they test a chatbot's
abilities and policy, not the documents. The `false_premise` question kind,
named in `kinds.py` for later, is a different thing and is not written.

## The queue

One row per **topic**, on `topics.question_status`, with
`topic_index IS NOT NULL` carried on every operation — without it `start`
would queue the refit request as though it were a subject.

A topic with `include_in_coverage = false` is skipped, and so is a fact a
person rejected in review.

The queue takes **no lease of its own**. A worker beats on the topic it holds,
and the one lease every stage shares counts missed beats rather than the
work, so a topic may take as long as its candidates take; see
[The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable).

## What a run costs

This is the stage to budget for.

| | |
|---|---|
| Base | `QUESTIONS_PER_TOPIC` × topic count × **2 calls** (writer + verifier) |
| Plus retries | `QUESTIONS_RETRIES` further attempts per root candidate that a gate a rewrite can answer refused. Since v0.2.2 an accepted draft is never asked again |
| Plus threads | `QUESTIONS_FOLLOWUP_SHARE` of accepted questions get up to `QUESTIONS_MAX_FOLLOWUPS` turns, each another **pair** of calls |
| Plus phrasing | up to three short `QUESTIONS_PHRASING_MODEL` calls per candidate reaching the phrasing gates, where no rule settled the wording |
| Plus `answerable_elsewhere` | one extra verifier call, a second `settles`, on the unanswerable share only |
| Plus a short search query | since v0.4.3, one passage probe (an index lookup) and one more verifier read for a search query bounded by a `max` in its `words`, while such a category is configured and `QUESTIONS_ELSEWHERE_PASSAGES` is above 0. The default categories hold none |
| Plus a premise rewrite | since v0.4.3, one more writer call for a with-premise first draft whose premise names no asker, or whose verbs only want, try, check or understand |
| Re-judging, by hand | `make questions-rejudge`: up to two verifier calls per accepted unanswerable question no run has judged under the current verifier version. v0.4.3 moved that version, so the first run on an upgraded database asks every stored accepted unanswerable question again |

At the defaults this is a large number of model calls, and **how many topics
there are follows the corpus** rather than being fixed: see
`TOPIC_PASSAGES_PER_TOPIC` on
[Stage: Topic Modelling](Stage-Topic-Modelling#configuration). **Start with
a smaller `QUESTIONS_PER_TOPIC` while you are tuning prompts.**

```bash
make spend-by-shape LOG=run.log    # what each judgement actually cost
```

## The first start is slow

`question-worker` downloads `EMBEDDING_MODEL` — **2.2 GB** — into the `models`
volume **before it claims anything**. The topics sit `pending` and it looks
like nothing is happening. `make logs` is where it says so.

Later starts read the volume and claim immediately. The container is given
6 GB because of it, and **the weights are per container, not per lane**.

## The embedding model

`EMBEDDING_MODEL` is one of the local pretrained encoders in question-worker,
beside `NLI_MODEL` (shipped on) and `QA_MODEL` (optional), and like them it
does **not** move when you change providers. It runs locally, in
the worker, whatever `LLM_MODEL` names.

It does three jobs, and they are one setting because **they must agree**:

| | |
|---|---|
| [Chunking](Stage-Chunking) | Counts a passage's tokens. `EMBEDDING_MAX_TOKENS` is the window, and the chunker cuts a passage to it less the tokens the embedder adds |
| [Extraction](Stage-Extraction) | Embeds every passage and fact into `passages.embedding` and `facts.embedding`, which this stage reads to pair passages, to find the corpus's furniture and to probe for `answerable_elsewhere` |
| The `duplicate` gate | Embeds each question into `questions.embedding`, which the HNSW index serves. `answerable_after_all` reads the same probe |

A passage sized by one tokenizer and embedded by another is silently truncated
at embed time, and a benchmark built on truncated passages misreports its own
coverage.

> **Changing it is a migration, not a setting.** `passages.embedding`,
> `facts.embedding`, `questions.embedding` and `topics.embedding` are
> `vector(1024)`, and the worker refuses a model of another width at start-up
> rather than letting the database refuse it one row at a time with nothing
> saying why. A different model means altering those columns, re-embedding
> every stored row, and re-chunking if its window differs.

It stays local deliberately: the gate runs once per candidate, which is tens
of thousands of vectors over a corpus, and a hosted embedding API would bill
for every one of them to answer *"have I already asked this?"* — a question a
560M-parameter model answers well.

## Replaying without redoing

```bash
make questions-reverify              # every stored question
make questions-reverify TOPIC=<id>   # one topic's
```

Puts every stored question through the gates that need **no model**: its facts
still pass their own checks and no person rejected one, its citations still
match its stored passage and document scope, it is still well formed, it
still passes the type rules, and no earlier question already asks it.

**It only ever rejects.** Accepting is a person's decision, and a re-check
that un-rejected would overturn one on its next run. **No rule gate overrules
a person's accept either**: a question a person accepted is rejected only when
a fact it rests on no longer holds.

It is what carries a change made further up the pipeline through to the
questions resting on it — a fact that changed underneath, or a scope that no
longer holds, is recorded as `source_changed`; any other gate that now fires
records its own name.

Since v0.2.2 an unanswerable question is re-checked against the answerable
questions on its fact whichever of the two was written first, so an answered
question on the same fact rejects it as `answerable_after_all` either way.
Against questions of its own kind it is still compared only with the earlier
ones, which keeps one of two duplicates rather than neither.

### Two more, since v0.2.2

```bash
make questions-rescore               # rewrite stored scopes and bands; no model call
make questions-rejudge               # re-judge accepted unanswerables; calls the verifier
```

Both take `TOPIC=<id>`.

**`questions-rescore`** rewrites each stored question's three scopes and its
band from the facts it cites now, with no model call. It is **for after
`make extract-dedup` only**, run before `questions-reverify`: the dedup takes
out citations a duplicate refusal had folded into a fact, a move the question
did not make, and without the rescore re-verify rejects those questions as
`source_changed`. After a re-extraction or a deletion, leave it out: there it
would make the scope of a question that lost a fact look current, and
re-verify could no longer reject it. A question citing a fact that has only
such a folded citation left, its own being gone, is left as it is, and
re-verify rejects it.

**`questions-rejudge`** asks the verifier's `settles` judgement (see
[Settled, not stated](What-Is-A-Question#settled-not-stated)) of every
accepted unanswerable question, over the passages it cites and then over the
corpus probe, and rejects those the material settles as
`answerable_after_all` or `answerable_elsewhere`, released ones included. It
is the one re-check that **calls a model**, at most two calls a question,
which is why it is not part of `questions-reverify`. Like re-verify it only
ever rejects, and it leaves a question a person accepted alone, including
one a person accepts while the run is asking about it: the row is read again
under the lock its verdict is written with. Each verdict is written to the
row's `gate_scores`, and a row already carrying one is skipped, so a second
run pays only for what no run has judged.

A question the verifier will not answer about, such as a passage a content
filter refuses, is logged, counted in the last line and written nothing, so
the run goes on past it and the next run asks again. Five such refusals in a
row stop the run with the last error, because a refused key or an unknown
model fails the same way and would otherwise walk every question and exit
cleanly. Run `make questions-balance` after it.

Narrowed with `TOPIC=`, both commands select the topic's questions and then
read every passage each one cites, whichever topic it is in, so a question
resting on two topics is neither rescored as one passage nor judged on half
of its passages.

### What a refit and a re-extraction do

| | |
|---|---|
| **A refit** | Returns every topic of each language it fits to `new` and the questions are written again — but the questions **survive**, and selection skips the facts an accepted question already rests on, so the second run writes only about what the first did not reach |
| **`extract-rerun` over the corpus** | `question_facts` cascades from `facts` and a trigger deletes a question once its last citation is gone, so this **takes the questions with it** |
| **Re-extracting a *single* document** | A cross-document question that loses one of its citations and keeps another is **not** deleted: the same trigger rejects it as `source_changed`, a person's acceptance included, and takes it out of the release |

## Routes and commands

| Route | Answers |
|---|---|
| `GET /questions` | One page, filtered by every column a question is classified by. `released=true` narrows it to the release |
| `GET /questions/{id}` | One question with the facts it was written from |
| `GET /questions/plan` | What the next run is configured to write: the mixes, the shares and the answer bounds |
| `GET /questions/quality` | How many hold up, which gate stopped the rest, the coverage and the level spread; since v0.4.3 also how many were written as each kind and each `categorization=category` |
| `GET /questions/export` | The same selection as an `.xlsx` workbook; since v0.3.34 a Kind column (single, needs_both, compound) follows Type, and since v0.4.2 a Categories column follows Language. Since v0.4.3 its rows, citations and counts are read in one database snapshot, a control character is dropped from any cell, and a document with no title is named by the first 12 characters of its digest on every sheet. Since v0.5.0 an unanswerable row's Categories cell names its kind and its Answer cell reads `Expected behaviour: …` (see [Unanswerable kinds](#unanswerable-kinds)) |
| `PATCH /questions/{id}` | Accept or reject one |
| `GET /questions/status` | The queue depth |
| `POST /questions/{action}` | `start`, `stop`, `retry`, `rerun`, `reclaim` |
| `GET\|POST /questions/topic/{id}/…` | Narrowed to one topic |

> `/questions` is the one path that is both a stage and its output. The queue
> routes are declared **first**, which keeps `/questions/status` from being
> read as a question with the id `status`.

```bash
make questions-start            # queue every topic not yet asked about
make questions                  # drain here, in the foreground
make questions-status
make questions-stop
make questions-retry
make questions-rerun CONFIRM=<database>
make questions-start TOPIC=7    # any of the five, over one topic
make questions-reverify         # re-check stored questions; no model call
make questions-rejudge          # ask whether the passages settle each accepted unanswerable; calls the verifier
make questions-rescore          # rewrite stored scopes and bands; no model call
make questions-balance          # draw the balanced release
make questions-export           # write what a filter selects to an .xlsx
make questions-export FILTER="--released"   # the release alone
```

`make questions` and `make questions-rerun` refuse while `question-worker`
runs, and print the command that stops it.

## Configuration

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env),
except `QUESTIONS_VERIFIER_MODEL`'s, which is in `.env`, and the default of
`QUESTIONS_CATEGORIZATIONS`, which is in code. The three model
settings are fixed: served read-only and never stored, so changing one needs a
restart.

| Setting | What it does |
|---|---|
| `QUESTIONS_PER_TOPIC` | How many to aim for per topic. **This times the topic count is what a run costs**, twice over. Not below the number of kinds with a weight, or a topic never sees some of them |
| `QUESTIONS_FACT_KINDS` | Which kinds of fact a question may be written from |
| `QUESTIONS_FACT_SAMPLE` | How many facts are offered per call, divided between the passages the sample holds |
| `QUESTIONS_SAMPLES_PER_PASSAGE` | How many times one passage is dealt before the stride moves on |
| `QUESTIONS_TYPE_MIX` | Which kinds are planned and in what proportion. A weight of 0, or a name left out, is **never planned**; a follow-up takes its kind from `QUESTIONS_FOLLOWUP_TYPES` instead. Since v0.2.2 an answerable `reason` slot whose topic states no reason is written as another kind of the mix, and the swap is logged |
| `QUESTIONS_KIND_MIX` | New in v0.3.20, optional: `kind:weight`, how the questions that span passages are shared among the kinds of question (`needs_both` and `compound`). Defaults to `needs_both:5,compound:1` since v0.3.26, one spanning slot in six as compound; `needs_both:1` turns compound questions off. A kind that deals one passage is refused |
| `QUESTIONS_DIFFICULTY_MIX` | Which bands the plan aims for. A request for a **shape of sample**; the band itself stays derived |
| `QUESTIONS_CATEGORIZATIONS` | New in v0.4.2, optional: the paper's categorizations as JSON, one category of each dealt to every slot and told to the writer of an answerable root question that is not compound, and since v0.5.0 an unanswerable question's kind told to its writer alone; see [Categories](#categories) and [Unanswerable kinds](#unanswerable-kinds). Unset reads `DEFAULT_CATEGORIZATIONS` in code, Phrasing (concise, verbose), Premise (direct, with-premise) and, since v0.4.3, Linguistic variation (similar-to-document, distant-from-document) at even odds, and, since v0.5.0, Unanswerable (out-of-corpus alone), because `backend.env` cannot hold JSON; `[]` deals none. Its keys and its default: [Configuration Reference](Configuration-Reference#a-json-value) |
| `QUESTIONS_ANSWER_CHARS` | Shortest and longest target answer per form |
| `QUESTIONS_EXPLANATION_CHARS` | Shortest and longest `answer_explanation`. One pair for every form: the target is what changes shape, not the reading of it. **The floor is the half that matters** |
| `QUESTIONS_ANSWER_OVERLAP` | How much of a list or explanation must come back for the verifier to have recovered it. **Numbers are always exact**, and a count written out is its figure |
| `QUESTIONS_ANSWER_COVERAGE` | How much of what the verifier found in the passages the target answer must account for. Below it the target is an incomplete key rather than a wrong one. Lists only, whether recall found the key or the entailment pass rescued it; `0` turns the reading off. Since v0.3.0 a prose key to a condition, procedure, enumeration, consequence or definition question is read too, in **shadow**: stored as `coverage` with this bar beside it, refusing nothing |
| `QUESTIONS_BOILERPLATE_COSINE` | How alike a passage must be to one in **another** document before it is read as the corpus's furniture and never asked about. `0` turns it off, and a corpus of one document excludes nothing |
| `QUESTIONS_PARTY_DENSITY` | How much of a passage may be the names of people before it is read as a credits page. The furniture the repetition reading cannot see. `0` turns it off |
| `QUESTIONS_MEETS_FLOOR` | How much a candidate fact must have in common with the fact the head of its sample offers first before a second passage is offered at all. **Off**: the sweep found no fixed threshold that removes the welds without throwing away sound questions. Since v0.2.2 the second passage is already the likeliest one, in one document as across two |
| `QUESTIONS_MEETS_SHARE` | New in v0.3.0: the relative bar that replaced a fixed one. A second passage is dealt beside the first only where their closest facts are among the topic's closest pairs — this share of its cross-passage fact pairs, by cosine — and a pair restating one claim never counts. `0` turns it off |
| `QUESTIONS_UNANSWERABLE_SHARE` | What share are **attempted** with no answer in the corpus. Set above the share a release should hold, because their own gates bite. Over-setting is safe — `QUESTIONS_RELEASE_UNANSWERABLE` is a ceiling |
| `QUESTIONS_OFF_TOPIC_OVERLAP` | Below this share of shared lemmas, an unanswerable question is about nothing the material covers. **Off** (`0`) since v0.2.2: see [Unanswerable questions](What-Is-A-Question#unanswerable-questions) |
| `QUESTIONS_ELSEWHERE_PASSAGES` | How many uncited passages the `answerable_elsewhere` probe shows the verifier. Since v0.3.0 the passages nearest by vector and those sharing most of the question's content words are fused by reciprocal rank, and the default is 20. Where the corpus is embedded, the passages two ordinals either side of each cited one are read on top, and the writer of an unanswerable question is shown them first. Since v0.4.3 the same probe is read against a short search query too |
| `QUESTIONS_ENTAILMENT_OVERLAP` | How much of what a question asks **about** must occur in its passages before the entailment encoder may rescue its answer. `0` turns the guard off |
| `QUESTIONS_FOLLOWUP_SHARE` | What share of the accepted, **answerable roots** get a thread |
| `QUESTIONS_MAX_FOLLOWUPS` | How far a thread may run past its root |
| `QUESTIONS_FOLLOWUP_TYPES` | The kinds the turns take, cycled. `condition,reason` since v0.3.0: a follow-up comparison was refused nearly every time |
| `QUESTIONS_RETRIES` | Further attempts a root question gets when a gate a rewrite can answer refuses it. **Every attempt is stored**. Since v0.2.2 an accepted draft is never asked again, however narrow it came out |
| `QUESTIONS_LONG_ANSWER_CHARS` | Where an answer starts counting towards the band. **Not a gate** |
| `QUESTIONS_DUPLICATE_COSINE` | How alike two questions that share a cited passage but no fact must be before the later one is thrown away. Halfway from it to identical is the bar for two that cite nothing in common, or that ask with different question words |
| `QUESTIONS_DUPLICATE_SHARED_COSINE` | How alike two questions resting on the same fact must be before the later one is thrown away. New in v0.2.2, and lower than `QUESTIONS_DUPLICATE_COSINE`, because a shared fact is the strongest sign two questions ask the same thing. Optional: unset holds them to `QUESTIONS_DUPLICATE_COSINE`, so a `backend.env` copied from v0.2.1 still loads |
| `QUESTIONS_DUPLICATE_FLOOR` | The cosine two unrelated questions score, which a question's stored confidence is measured from. Moves no verdict |
| `QUESTIONS_RELEASE_SIZE` | How many to draw. `0` is the largest the pool can fill |
| `QUESTIONS_RELEASE_UNANSWERABLE` | The most of a release that may have no answer. A **ceiling**, **0.10** as shipped since v0.5.0 (`0` from v0.3.0 to v0.4.5). About a third of the kept unanswerable questions are answered by the corpus after all, a known defect, so up to that share of the released ones test a chatbot for saying no to a question it should answer; see [Unanswerable kinds](#unanswerable-kinds). `0` releases none |
| `QUESTIONS_RELEASE_DIFFICULTY` | How a release spreads over the bands. Unset since v0.3.0, which follows the band split of the answerable pool |
| `QUESTIONS_RELEASE_TYPES` | How a release spreads over the kinds. Unset reuses `QUESTIONS_TYPE_MIX` |
| `QUESTIONS_RELEASE_LANGUAGES` | How a release spreads over the languages, as `language:weight` with ISO 639-1 codes. New in v0.2.2 and optional: unset follows the pool's own language split, so a corpus mostly in one language releases in proportion. Set it for any other split, an equal one included. A language the pool holds and this leaves out is not drawn, and the draw warns |
| `QUESTIONS_MODEL` | A different writer. Unset means `LLM_MODEL` |
| `QUESTIONS_VERIFIER_MODEL` | The second model. Unset means `LLM_MODEL`. **Where it comes out the writer's own, the entailment pass is off, and so are the opinion gates while `QUESTIONS_PHRASING_MODEL` is unset**; the worker warns on every start |
| `QUESTIONS_PHRASING_MODEL` | The model asked what a question's wording amounts to, where a rule has not settled it. Never sees a passage, so it can be far smaller than the verifier. Unset means the verifier's. Where it comes out the writer's own, the opinion gates are off |

Seven more are the **platform's** rather than this stage's, because one model
serves every stage that wants one: `EMBEDDING_MODEL` and
`EMBEDDING_MAX_TOKENS` for the vectors the duplicate and boilerplate
readings compare, `NLI_MODEL` and `NLI_ENTAILMENT_THRESHOLD` for the
entailment pass, `QA_MODEL` and `QA_ANSWER_CONFIDENCE` for the extractive
reader that answers the easy majority before the verifier is called, and
`ENCODER_MAX_TOKENS` as the ceiling on a pair either of them reads. Entailment
reads at most its tokenizer's `model_max_length`, 512 for the shipped model,
so that setting does not apply to it unless set below 512. See
[The NLP Layer](The-NLP-Layer#the-encoders).

## Tools

| Tool | Why this one |
|---|---|
| **litellm + instructor** | One model id names the provider; instructor makes the answer a typed object rather than prose to parse |
| **sentence-transformers** | `EMBEDDING_MODEL` locally, for the dedup probe |
| **pgvector** | An HNSW index over 1024-wide vectors, so the dedup gate is one probe rather than a scan. Since v0.2.2 every probe here reads it as an iterative scan (`hnsw.iterative_scan`, in strict order), so a filter applied after the scan no longer hides a match |
| **spaCy** | Interrogatives for `compound`, finite verbs for `wrong_form`, lemmas for the overlap measures. **No model call** |
| **SQLAlchemy** | The topic queue, and reading the questions back |

## Known edges

- **The first start looks like nothing happening.** 2.2 GB of weights.
- **`planned_difficulty` disagreeing with `difficulty` is not a fault.** The
  writer cited fewer facts than it was offered. It is a measurement of the
  plan.
- **`questions-reverify` only ever rejects**, and no rule gate overrules a
  person's accept: only a fact that no longer holds does.
- **`questions-rejudge` calls the verifier and only ever rejects**, released
  questions included. A person's accept stands.
- **After `make extract-dedup`, run `questions-rescore` before
  `questions-reverify`**, or re-verify rejects the questions whose citations
  moved as `source_changed`. After any other re-run, leave the rescore out:
  there it would hide a question that lost a fact.
- **`off_topic` is off as shipped.** `QUESTIONS_OFF_TOPIC_OVERLAP=0` since
  v0.2.2.
- **Re-extracting one document rejects the cross-document questions resting
  on it** as `source_changed`, a person's acceptance included.
- **`QUESTIONS_PER_TOPIC` is what a run costs, twice over.**
- **With the verifier the writer's own, the entailment pass is off, and so
  are the opinion gates** unless `QUESTIONS_PHRASING_MODEL` names another
  model.

## Next

- [What Is A Question](What-Is-A-Question) — the full concept
- [Evaluation Harness](Evaluation-Harness) — scoring the model that writes them
- [Review Workflow](Review-Workflow) — where a person disagrees

---

*Authoritative source:
[`backend/question_generation/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/README.md)*
