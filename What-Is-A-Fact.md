# What Is A Fact

A fact is one claim drawn out of a passage, kept only if it survives a check
against its source. Each fact cites the sentences it rests on, so a reader can
see the exact text behind it.

Example, from a passage on disciplinary rules:

> Passage: "A player who receives a second caution in one match is sent off.
> The player misses the next match."
>
> Fact: "A player who receives a second caution in one match is sent off."
> Cites sentence 1.

[Stage: Extraction](Stage-Extraction) describes how facts are produced. This
page describes what they are.

## The four kinds

All four live in the same table.

| Kind | What it is | What it is for |
|---|---|---|
| `atomic` | One claim, from one sentence, citing it by number | The unit a question is generated from and scored against |
| `summary` | Two or three sentences standing in for a whole passage | Knowing what a passage covers |
| `outline` | The points that passage makes, one bullet each | The same reading, as a list |
| `bridge` | One claim no single passage states | Questions a retriever cannot answer from one chunk |

## Nothing is thrown away

A statement that fails a check is stored with the code that refused it. The
share that failed measures how well the reading went, so it belongs in the data
and not in a log. `GET /facts/quality` reports the rejections by code.

## The checks

Every check is structural. A citation is an index, so it cannot be half-right,
and what a statement asserts is read off a spaCy parse. No check reads a
similarity. The one similarity threshold is the `duplicate` refusal.

A citation naming nothing that exists is `evidence_absent`, and no further
check runs. Otherwise the checks the kind calls for run, and the first failure
wins:

| Check | Refuses | atomic | summary | outline | bridge |
|---|---|:-:|:-:|:-:|:-:|
| citation resolves | `evidence_absent` | ● | ● | ● | ● |
| not copied | `copied` | ● | | | |
| two points or more | `not_listed` | | | ● | |
| asserts something | `asserts_nothing` | ● | ● | | ● |
| exactly one claim | `not_atomic` | ● | | | ● |
| nothing invented | `unsupported_addition` | ● | ● | ● | ● |
| no dangling pronoun or demonstrative | `unresolved_reference` | ● | | | ● |
| shorter than its passage | `not_condensed` | | ● | ● | |
| rests on two passages | `not_bridging` | | | | ● |

Two more refusals come from the service, not from a check: `duplicate` and
`over_cap`.

`not_atomic` counts finite verbs. A rule with its exception (*unless*, *außer*)
and two alternatives joined by *or* are one claim.

`unsupported_addition` is the hallucination check. It compares numbers, proper
nouns and the month and weekday names a language's `CALENDAR_NAMES` lists,
because a writer reports those rather than chooses them. An abbreviation, a
range or a compound in the cited text (`Mo.`, `Dez.`, `Montag-Freitag`,
`Samstagvormittag`, `Sonn-`) supports the full name. The statement's own are
never read. A number is read in any spelling (`1st` and `1 st`, `two` and `2`,
`CHF 1'250.50` and `CHF 1250.50`: an apostrophe between a digit and three
digits groups thousands) and a vulgar fraction as its value (`2½` is `2.5`). A
proper noun is lemmatised. A fact may rest on the sentences it cites, the
passage's heading trail and the document's title. A summary or an outline
cites every sentence of its passage; for a bridge, a name or number found only
in an uncited sentence is an addition. An atomic fact may also rest on the rest
of its passage: a figure the list lead-in states, or a name the sentence before
gives, supports it, unless it is a dotted figure, not an amount, a share or a
period, whose part before its last dot the heading trail writes (3.2 under
Article 3), and a name or number that neither the passage, its trail
nor its title has is still an addition. For an atomic
fact, so is a figure only the rest of the passage states, when the cited sentences state another of its kind: "costs EUR
2" for a cited "costs EUR 5". So is a figure the cited sentences give only
beside another currency, share or period: "12 % for 5 months" for a cited "5 %
for 12 months". So is a figure that keeps its digits and changes its unit of
time or SI measure: "3 weeks" for a cited "3 days", "4 g" for "4 kg". A clock
time written with a colon, and a four-digit year after a month name or a year
word (`since`, `seit`), is a kind of its own, so "since 2023" for a cited
"since 2024" is a swap too. A bare four-digit limit has no kind.

So is a clock time written with a colon and two-digit minutes (`9:30`), or a
date of three runs joined by one repeated `/` or `-` with its four-digit year
at the same end (`01-12-2026`, `2026-12-01`), that the cited text writes only
with its runs in another order: "13:30 to 9:00" for a cited "9:30 to 13:00",
"12-01-2026" for "01-12-2026". A date with a day over 12, a time the cited
text writes with a dot, `24:00` for `0:00`, a ratio whose terms are not a time
(`2:1`), a season and a range are not read. An hour the cited text writes
alone ("8 to 12") counts as a time it writes. A date converted between
conventions with day and month both up to 12 (`01/04/2026` for a cited
`04/01/2026`) reads as a re-pair and is refused. Swaps and re-pairs are read
for atomic facts only.

A list line cited together with the sentence before it is its own piece of
evidence, so a statement that puts an uncited line's figure in place of the
cited line's is refused, as it is when the line is cited alone.

`unresolved_reference` refuses a statement that leaves a pronoun, or opens on a
demonstrative, that a reader without the passage cannot resolve. A pronoun is
resolved when an earlier noun outside its own clause agrees with it ("The card
is blocked if it is reported stolen"). A noun of its own clause never resolves
it ("The operator must return it"). A demonstrative, a pronoun opening the
statement, and a noun whose modifier points outside ("Such a card", a plural
"the following fees") are refused. See
[The NLP Layer](The-NLP-Layer#when-a-pronoun-resolves-itself).

### Exemptions

- A summary and an outline skip `not_atomic`, because carrying several claims is
  their purpose.
- An outline skips `asserts_nothing`. A bullet is a fragment (*Weighs 4 kg*),
  which the parser reads as a noun phrase with no verb. An outline is checked on
  its shape instead: at least two lines opening with `- `.
- A summary skips `unresolved_reference`. It names its subject first and may
  refer back. Naming `summary` in `QUESTIONS_FACT_KINDS` therefore offers the
  writer facts nothing has checked for standing alone.
- A summary and an outline skip `copied`. A statement the table reader composed
  faces only `copied`.

No check reads whether a statement keeps its sentence's scope. A statement that
drops a restrictive clause, a negation or an *only* still validates. See
[docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-015-a-fact-may-drop-its-sentences-scope).

## The atomic cap

`over_cap` refuses what the checks passed. `EXTRACTION_MIN_OTHER_SHARE` is a
floor on the share of a passage's facts that are not atomic, which caps the
atomic ones. A passage's cap is never below its sentences plus its list items.
Facts asserting a number, date or name are kept first. The rest are refused, not
dropped. `make extract-recap` applies the cap to stored facts with no model
call.

## The duplicate refusal

`duplicate` refuses a statement the corpus already holds. A candidate's vector
is probed against every validated passage fact of its own language and kind, and
against facts of another kind the same passage kept.
`EXTRACTION_DUPLICATE_COSINE` is how alike two may be, and it sits near
identity. The refusal names the stored fact it repeats and writes nothing onto
it. Never twins: two atomic facts of one passage, a bridge, a fact naming other
numbers, and a translation in another language. Other numbers are other
digits, months or weekdays that share none (1 January and 1 July), or a value
both read as a currency, a share or a period of different kinds, or both give
a unit of time or measure that differs (14 days and 14 weeks, 3 % for 12
months and 12 % for 3 months). A unit against a currency or a share (2 kg, 2
Euro) stays alike. A date with its weekday, a range against its
enumeration, and `EUR 5` against `USD 5` stay twins.

Deleting a document leaves its duplicates refused against a fact that is gone.
`make extract-dedup` gives them back. See
[Stage: Extraction](Stage-Extraction#replaying-without-redoing).

## Tables

A deterministic cell reader, not a model, reads a table. It walks the stored
grid and labels each value cell with every header above it and to the left. A
row label and a column label are both required, and a cell repeating one of its
own labels is dropped. Each fact cites the numbered Markdown line its value sits
in. Composed statements do not count against the atomic cap.

## Bridges

A bridge is one claim no single passage states, resting on two linked passages.
The model is told not to compute, because a total nobody wrote down is refused
as `unsupported_addition`.

`not_bridging` counts the passages that resolved, not the ones named. It also
refuses a statement naming a cited passage's numbered heading ("Section 7"),
because that is a claim about the document.

A trigger deletes a bridge once any passage it rests on is gone.
`make extract-bridge` needs topics fitted first.

## Provenance

Every fact records what produced it: `extraction_model`, `prompt_version`,
`extraction_temperature`, `spacy_model`, `spacy_version`, `settings_version`,
`extraction_method` and `run_id`. Changing `NLP_MODELS` changes what a fact is,
as changing the prompt does, because the parser decides the verdicts.

## Re-judging without a model call

Because the checks are structural, a change to them reaches a corpus extracted
earlier without a model call:

```bash
make extract-revalidate            # every stored fact
make extract-revalidate SHA=<sha>  # one document's
```

It rewrites the verdict, the resolved span, the counts the checks read and the
parser and settings version. It leaves the statement, kind, method and model
provenance alone. It skips three kinds of fact, because there is nothing for the
checks to read:

- a fact the cap refused (`make extract-recap` re-applies the cap);
- a fact refused as a duplicate (`make extract-dedup` re-decides it);
- a fact whose citation resolved to no sentence, whose only record of what the
  model named is its `validation_error`.

## The invariant

For every `fact_passages` row whose citation was recorded,
`passages.text[evidence_start:evidence_end]` runs from the first sentence the
claim cites there to the last. `facts.evidence_text` is the cited sentences
alone.

## Reading the quality report

`GET /facts/quality` reports the rejections by code, plus two numbers that say
whether the model is decomposing or summarising:

| Number | Should be |
|---|---|
| claims per statement | 1 |
| claims per cited sentence divided by claims per statement | well above 1 |

A sentence usually carries several claims. If a statement keeps all of them, the
passage was restated rather than broken up.

## A person can overrule the checker

`facts.reviewed_verdict` is separate from `validated`, which is the checker's
and is rewritten by `extract-revalidate`. A person's `rejected` binds: question
generation never writes from that fact, and re-verifying a question resting on
it rejects the question as `source_changed`. A person's `accepted` does not make
a refused fact one a question may rest on. See
[Review Workflow](Review-Workflow).

## Next

- [Stage: Extraction](Stage-Extraction): how facts are produced
- [What Is A Question](What-Is-A-Question): what is written from them
- [The NLP Layer](The-NLP-Layer)

---

*Authoritative source:
[`backend/extraction/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/README.md)*
