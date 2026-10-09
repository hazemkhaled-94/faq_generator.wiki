# What Is A Fact

> **A fact is not what a model said. It is what a model said that survived a
> check against its source.**

One claim drawn out of a passage — not the passage said differently.

## The four kinds

All four live in the same table.

| Kind | What it is | What it is for |
|---|---|---|
| `atomic` | One claim, from one sentence, citing it by number | The unit a question is generated from and scored against |
| `summary` | Two or three sentences standing in for a whole passage | Read instead of the passage, to know what it covers |
| `outline` | The points that passage makes, one bullet each | The same reading, as a list rather than prose |
| `bridge` | One claim **no single passage states** | Questions a retriever cannot answer from one chunk |

Atomic facts are the important ones and the reason the service exists. The
other three exist because a corpus of atomic facts alone is a pile of
sentences with no shape: nothing in it says what a section is about, and
nothing in it needs two places at once.

## Nothing is thrown away

A statement that fails a check is **stored with the code that refused it**.

The share that failed is the only honest measure of how well the reading went,
so it belongs in the data and not in a log. `GET /facts/quality` reports the
rejections by code.

## The checks

Every check is **structural rather than lexical**. A citation is an index, so
it cannot be half-right. What a statement asserts is read off its **spaCy
parse** rather than guessed from how many words it shares with its source.

> No check reads a similarity. The one similarity threshold in this service
> is the `duplicate` refusal, which no check makes.

First the citation is resolved. If it names nothing that exists, that is
`evidence_absent` and no further check runs.

Then the checks that kind calls for, first failure winning:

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

Plus two refusals no check makes — `duplicate` and `over_cap`, below.

### The two no lexical measure could make

**`unsupported_addition`** is the hallucination check. Every accepted fact a
model wrote has an empty `units_added`, which is what says nothing was
invented.

What it compares is **narrow on purpose: numbers and proper nouns only.** Both
are things a writer *reports* rather than chooses, so one appearing in a
statement and nowhere in its source was invented.

- **Common nouns** are excluded, because a statement is supposed to name its
  subject in its own words.
- **Verbs**, because the statement is written rather than quoted, so its
  predicate is the model's to choose.
- **Named entities**, because the tagger's entity decision moves with the
  surrounding words, so the two sides never agree.

A number keeps its surface form, because `12,5` and `12.5` are different
values. A proper noun is lemmatised, so an inflection is not an addition.

**`unresolved_reference`** decides whether a question written from the fact
can be answered on its own — it refuses a statement leaving a pronoun a reader
who cannot see the passage is unable to resolve, or opening on a
demonstrative that points back at it (*Diese Bibliotheken*), unless that
demonstrative names the source document.

Both are **CHECK constraints as well as checks**, so a bug in the checker
cannot store a fact that contradicts them.

### Why `not_atomic` counts verbs

It replaced a similarity threshold, and the replacement is the point.

Counting **finite verbs** is what "one claim" actually means. Measuring how
many words a statement shares with its source rejected genuine narrowings — a
statement that drops a qualifier and keeps the subject's wording scored as a
reword — and let a paraphrase through for swapping a noun.

### The exemptions are the design

- **A summary and an outline are exempt from `not_atomic`.** Carrying several
  claims is what they are for.
- **An outline is exempt from `asserts_nothing`.** A bullet is written as a
  fragment — *Weighs 4 kg* — and spaCy reads a fragment as a noun phrase with
  no verb at all. Requiring one would refuse every well-formed outline. An
  outline is checked on its **shape** instead: at least two lines opening
  with `- `.
- **A summary is exempt from `unresolved_reference`.** It names its subject in
  its first sentence and may refer back in its second; the pronoun resolves
  inside the fact. This is why `QUESTIONS_FACT_KINDS` naming `summary` offers
  the writer facts nothing has checked for standing alone.
- **A summary and an outline are exempt from `copied`.** `not_condensed`
  already catches a copy, which is a digest at 100% of its source.
- **A statement a deterministic reader composed faces only `copied`.** It is
  neither written nor a sentence — `Table 1: Models - Compact - Mass: 4` — so
  nothing can be read off its grammar.

### Judged against what it cited

A statement faces these gates against **the sentences it cited and no
others**. A claim citing 0 and 2 of a three-sentence passage is judged on
those two. The span stored in `fact_passages` still covers all three, because
that is what a reader sees highlighted; `sentence_ids` is what the checks work
from.

## The atomic cap

`over_cap` is the service refusing what the checks already passed.

`EXTRACTION_MIN_OTHER_SHARE` is a **floor on the share of a passage's facts
that are not atomic**. A passage yields a fixed number of digests however
much it says — one per digest kind `EXTRACTION_KINDS` names — so the floor
works out to a **cap on the atomic ones**: at a third with both kinds named,
four of them.

Read without a cap, a passage yields as many atomic facts as it has
sentences — an author list becomes one fact per author — and the digests are
lost among them.

The ones asserting a number, a date or a name are kept first; the rest are
refused rather than dropped, like every other refusal.

```bash
make extract-recap   # apply the cap to stored facts. No model call
```

The capped atomic prompt asks for no more than the cap, and is recorded
under its version with the cap appended, as `9+cap4`. See
[Prompts And Versions](Prompts-And-Versions).

## The duplicate refusal

`duplicate` is the service refusing a statement the corpus already holds.

Each validated candidate's vector is probed through the HNSW index against
every validated passage fact in the corpus that carries a vector, bar those
citing only the passage being re-read, and against the facts this passage
already kept. `EXTRACTION_DUPLICATE_COSINE` is how alike two may be. **A
bridge is never a twin**: a passage fact is not refused for repeating one.

The refused fact is stored like every other refusal, and its citation is
added to the stored fact it repeats, with its evidence.

## Tables are read by a reader, not a model

A deterministic cell reader walks the stored grid and labels each value cell
with **every header above it and to the left of it**.

Both a row label and a column label are required; a cell repeating one of its
own labels states nothing and is dropped. Every header above a cell is used
rather than only the nearest, because a grouped table would otherwise give
several columns the same label — and so several facts identical in wording and
different in value.

Each fact cites the **numbered rendered Markdown line its own value sits in**,
so a table citation is an index like any other. Where one passage holds two
tables, each cites its own rows.

A composed statement does not compete for the atomic cap: that cap exists to
leave room for the digests, and a table yields none.

## Bridges

A bridge is one claim **no single passage states**, resting on two.

Passages are grouped by **the topic they carry most strongly** — the corpus's
own statement that two passages are about the same thing, and a far better
reason to put them together than that they happen to be adjacent — then
paired on their vectors, each head taking whichever unused passage it most
nearly meets. Within a topic the documents are taken in turn, and groups are
strided over the whole topic rather than taken from its start.

The model sees the group as `[P0]`, `[P1]`, … with sentences numbered inside
each, and answers with a claim plus, per passage, the numbers it read it in.

It is told explicitly **not to compute**: a total nobody wrote down is not in
the material, and would be refused as `unsupported_addition` anyway.

`not_bridging` counts the passages that **resolved**, not the ones that were
named — a claim naming two and citing a real sentence in only one rests on
one passage.

A trigger deletes a bridge once **any** passage it rests on is gone. The
spans are the whole of what a bridge rests on, so losing one is losing part
of the claim. Any other fact goes with its last citation: each further one
is a duplicate stating the whole claim again.

```bash
make extract-bridge   # needs topics fitted first
```

## Provenance

Every fact records what produced it, so two generations of a dataset can be
told apart:

`extraction_model` · `prompt_version` · `extraction_temperature` ·
`spacy_model` · `spacy_version` · `settings_version` · `extraction_method` ·
`run_id`

**Changing `NLP_MODELS` changes what a fact is**, in the same way changing the
prompt does — the parser decides the verdicts, and two parsers are two
datasets.

## Re-judging without a model call

Because the checks are structural, a change to them reaches a corpus that was
extracted before it **without calling the model**:

```bash
make extract-revalidate            # every stored fact
make extract-revalidate SHA=<sha>  # one document's
```

It rewrites only the verdict, the resolved span, the counts the checks read
and the parser and settings version it judged under. It leaves the
statement, the kind, the method and the model's own provenance alone.

`extract-rerun` would call the model again over the whole corpus — hours — and
return the same statements when only a check changed.

### Three kinds it steps over

All for the same reason: **there is nothing for the checks to read.**

- **A fact the cap refused.** No check reaches `over_cap`, so they would make
  nothing of it and hand the row back validated, quietly undoing
  `EXTRACTION_MIN_OTHER_SHARE` across the corpus. `make extract-recap` is
  what re-applies it.
- **A fact refused as a duplicate.** The dedup probe decided that, and no
  check reproduces it.
- **A fact whose citation resolved to no sentence** — a refusal for
  `evidence_absent`, or a bridge drawn before prompt version 2. What such a
  fact cited survives nowhere but its own `validation_error`, because the link
  rows carry NULL. Re-judging would reach the same verdict and overwrite the
  only record of what the model named.

## The invariant

For every row of `fact_passages` whose citation was recorded:

```
passages.text[evidence_start:evidence_end] runs from the first sentence the
claim cites there to the last
```

It holds once per row and for all four kinds, and the database refuses a row
naming its sentences without both bounds. `facts.evidence_text` is the cited
sentences alone: a gap between two of them, or a second passage, is a line
break, and a citation a refused duplicate adds brings its evidence with it.

## Reading the quality report

`GET /facts/quality` reports the rejections by code, plus the two numbers that
say whether the model is **decomposing or summarising**:

| Number | Should be |
|---|---|
| claims per statement | 1 |
| claims per cited sentence ÷ claims per statement | well above 1 |

A sentence usually carries several claims. If a statement keeps all of them,
the passage was restated rather than broken up.

The counts are over **every** fact the filter selects; the means over the
**accepted** ones alone. The first is the rate at which the model fails; the
second is what it does when it does not. Averaging them together made the
ratio partly a statement about the refusals — a fact refused for
`evidence_absent` cites nothing and entered both evidence means as a zero.

## A person can overrule the checker

`facts.reviewed_verdict` is its own column, separate from `validated` on
purpose: that one is the checker's, and `extract-revalidate` rewrites it from
scratch, so a human decision recorded there would last until the next
re-judgement and then be gone with nothing saying it had been.

**A person's `rejected` binds.** Question generation never writes from a fact
a person rejected, and re-verifying a question resting on one rejects it as
`source_changed`. A person's `accepted` does not make a refused fact one a
question may rest on.

See [Review Workflow](Review-Workflow).

## Next

- [Stage: Extraction](Stage-Extraction) — how it is produced
- [What Is A Question](What-Is-A-Question) — what is written from it
- [The NLP Layer](The-NLP-Layer)

---

*Authoritative source:
[`backend/extraction/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/README.md)*
