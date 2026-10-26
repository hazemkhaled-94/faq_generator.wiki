# Stage 4: Extraction

Turns passages into facts: short written statements, each carrying a pointer
back to the exact text that supports it.

This is the stage that **decides what the benchmark is made of**. Everything
downstream — the questions, their answers, the score a chatbot gets — rests on
a fact being true of the corpus and traceable to a place in it.

> For what a fact *is*, the four kinds, and every check, see
> [What Is A Fact](What-Is-A-Fact). This page is the mechanics.

## Changed in v0.4.4

What v0.4.4 changed. Each defect and what the fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#fixed-in-v044-fact-validation-extraction-and-the-link-pass).
The checks apply to every fact judged after the upgrade, and to stored facts
through `make extract-revalidate`; the bridge changes reach stored bridges
through `make extract-bridge FORCE=1`. No prompt moved: atomic stays at 12.

| Where | What changed |
|---|---|
| `unresolved_reference` | An opening *Sie* is read against the passage it was drawn from; a noun modified by *such*, *solcher*, *aforementioned* or a plural *following* points outside, as an opening demonstrative does; a German *dies* after a free relative clause stands for that clause |
| Sentence boundaries | Two abbreviation tables: those that never end a sentence on their line (`incl.`, `Ziff.`), and those that end none before a lower-case word or a figure (`Art.`, `max.`, the weekdays) |
| A bridge's head | `facts.bridge` records the passage that headed the link (`head`); a narrowed pass clears only the bridges headed in its scope, and `MISSING=1` counts the head's topic as bridged |
| The link pass | Links are dealt as if nothing were held; a dealt link on a held pair then goes to its head's next free link, so a hold moves no other link |
| `not_bridging` | A section named in a list, *Sections 7 and 9*, is read as the link pass reads it, and after a singular label a number that counts what follows names no section |
| Quoted headings | A single-quoted heading ending in a possessive, *‘Customers’ fees’*, is read to its later closing mark |
| Relation names | The bridge prompt's FORMAT line and its answer schema read them off `llm/spans.py`; the prompt is byte-identical |

## Changed in v0.3.0

What v0.3.0 changed. Each defect and what the fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
The prompts reach stored facts only through a re-extraction; the checks
apply to every fact written after the upgrade.

| Where | What changed |
|---|---|
| Atomic prompt (11) | The fact unit is the smallest statement whose truth read alone equals its truth in the excerpt: a rule stays whole with its conditions, its exception and the set an *only* closes; a list's lead-in is restated in each item and cited; *should* stays *should*; claims about the document itself are left out |
| Digest prompt (4) | The summary states what the excerpt establishes and opens on its subject, never on "the excerpt" |
| `not_atomic` | Counts claims structurally: a rule with its exception (*unless*, *außer*, *es sei denn*) and two alternatives joined by *or* are one claim |
| `unresolved_reference` | Resolves a pronoun by its language's grammar: a singular *their*, the *es* of *es sei denn*, a placeholder subject before its clause, German *sie* for a feminine or a plural noun; since v0.3.29 a capitalised polite form (German *Sie*, *Ihnen*, *Ihr*, *Ihre*; English has none) is no pronoun pointing outside the statement, the clause an exceptive run opens (*es sei denn*, *außer*, *except where*, *provided*, *unless*) is a clause of its own, and a German *dies* standing for an earlier clause of its sentence resolves |
| `asserts_nothing` | A statement whose one verb the tagger read as a bare form still counts when its root verb has a subject, or stands second with words after it in a language whose plural is spelled as the infinitive |
| Sentence boundaries | No cut inside a slash-joined word, before a clause opened by a comma, after an abbreviation followed by a lower-case word, or between an item's number and the item |
| `unsupported_addition` | Names and numbers are read against the cited sentences, the passage's section path and the document's title, and a number in any spelling; since v0.3.33 figures are compared by value in the text's language (`1,000` and `1000`, `2.50%` and `2.5%`, German `4,90` and `4,9`), a count written out is its number past twelve (`thirty`, `dreißig`, `twenty thousand`, from per-language `_SPELLING` rows), and a word counts as a number only with a digit, the tag NUM or an ordinal, so the pronoun *one* is not a count |
| Bridges | `make corpus` runs the bridge pass for the topics holding no bridge once the topics are known; `make extract-bridge MISSING=1` does the same on its own |

## Two passes, and they are independent

### The passage pass — a queue

Extraction claims **one passage at a time, not one document**, so the work
divides evenly between workers and a passage nobody can read fails only
itself.

Each claimed passage is routed to a reader by its block type, read for its
claims, read again for its digest, everything is checked, and the whole lot is
written in one transaction that also marks the passage done.

### The bridge pass — not a queue

Its unit of work is a **group** of passages the topic model put together, so
it cannot be driven by a per-row status column. It is an operation of its own:

```bash
make extract-bridge
```

**Topics must be fitted before it will find anything.** With no fit it finds
no groups and writes nothing — it says so in the log rather than failing.

## Step 1 — Claim a passage

`SELECT … FOR UPDATE SKIP LOCKED` on `extract_status = 'pending'`, marked
`in_progress` with the time of the claim.

The claim is **timestamped rather than held as a row lock**, because the work
that follows runs for minutes. The worker refreshes that timestamp on a
heartbeat for as long as it holds the passage, and a later run sweeps a claim
whose beats stopped and fails it.

The lease is the one every stage shares, neither configured nor derived: it
counts missed beats, so a healthy worker however slow its model is **never
mistaken for a dead one**. See [The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable).

The passage's language selects the spaCy pipeline everything below is read
with.

## Step 2 — Skip what asserts nothing

One model call costs minutes. A passage is skipped when:

- it has **no numbered sentences** — nothing can cite it, whatever it is.
  Checked *before* the table exemption: a table read without line numbers once
  produced a fact per cell, every one citing a row that did not exist;
- its block type is **`document_index` or `code`** — navigation rather than
  content;
- it **is its own heading** — the text equals a segment of its own section
  path;
- **none of its sentences carries a finite verb** — a caption, a navigation
  line, a bare list fragment. It names things; it asserts nothing;
- it carries a **copyright notice** — it is about the document;
- it reads as **an index, a bibliography or a contents page** — long for the
  claims it carries, and dense with digits.

A table is exempt from the last four: it is read from its cell grid, not from
its prose. It is skipped for one reason of its own: a grid whose filled cells
are more than half identifiers — a learning-objective code, a level, a tick —
states nothing a reader would look up.

A skipped passage is marked **read with nothing found**, not failed. There was
nothing there, which is an answer.

## Step 3 — Read the claims

Routed by block type:

**`table` → the deterministic reader.** Walks the stored cell grid, no model
involved. See [What Is A Fact](What-Is-A-Fact#tables-are-read-by-a-reader-not-a-model).

**everything else → the model.** It is shown one passage's numbered sentences
and its heading trail, **never the whole document**, and answers with a
statement plus the *numbers* of the sentences it came from. It copies nothing:
the evidence is resolved from the numbers afterwards.

The heading is **fenced off and labelled as context**, because run together
with the excerpt the model cited it as a sentence that does not exist.

A table passage that also carries prose outside its grid gets both: the
deterministic reader for the grid, and the model shown only the prose lines
that carry a finite verb.

The prompt asks for one claim per statement, the subject named rather than
pronouned, and nothing added. **Returning no facts is stated to be a correct
answer**, because a weak fact is worse than a missing one.

## Step 4 — Read the digest

If the passage carries **at least two claims**, one call produces both the
`summary` and the `outline`.

They are the same reading of the same passage — *what is this about* — so
asking twice would cost twice for nothing. That is also why naming both kinds
in `EXTRACTION_KINDS` costs no more than naming one.

A passage carrying fewer than two claims, or shorter than
`EXTRACTION_DIGEST_MIN_CHARS`, is **not digested at all**: it is already as
short as its own summary.

`EXTRACTION_DIGEST_MODEL` names a model of its own for this call; unset, it
goes to whichever model reads the passage.

## Step 5 — Check everything

Every check is **structural rather than lexical**, read off a spaCy parse.
No check reads a similarity: the one similarity threshold in this service is
the `duplicate` refusal, which compares a candidate's vector against the
facts already stored.

The full matrix, the exemptions and the reasoning are in
[What Is A Fact](What-Is-A-Fact#the-checks).

Changed in v0.2.2: a pronoun the statement resolves itself is no longer
`unresolved_reference`, though one inside a to-infinitive or a participle is
read in the clause it hangs in; the `duplicate` refusal probes only facts of
the candidate's own language and kind, reading past the rest of the index,
and never refuses one naming other numbers; and the atomic cap is never below
what a passage states. Each is
described on [What Is A Fact](What-Is-A-Fact).

## Step 6 — Store

**One transaction.** The passage's existing citations are deleted and the new
facts written, **scoped to that passage** so two workers on two passages of
one document do not delete each other's work. A fact left citing nothing goes
with them; one another passage still cites stays.

Bridge facts resting on the passage keep their citation: they belong to the
bridge pass.

Every fact is written with one `fact_passages` row per passage it rests on.
That link is the only route from a fact to a passage, and so to a document and
to a topic.

**Since v0.2.2 a refused duplicate writes nothing onto the stored fact it
repeats**; its refusal only names that fact. Before, its citation and
evidence were added there, so a passage that stated another rule counted
towards the scope and difficulty of every question asked of the stored fact.
`make extract-dedup` takes those citations out of a corpus extracted earlier.

So a claim two documents hold rests on the first alone, and deleting that
document leaves the second copy refused against a fact that is gone.
`make delete` and `make delete-derived` therefore run `make extract-dedup`
afterwards, which gives the copy back. A deletion through the API or the UI
does not: run `make extract-dedup` after it. It is also the recovery when the
replay of a `make delete` fails, since the document is gone by then.

Since v0.3.3 the extract worker also replays the dedup gate by itself, once
its queue is empty after a run that replaced facts, so a re-extraction no
longer leaves facts refused as twins of the ones it deleted. The replay runs
under a database lock, so two workers never run it at once.

> **Since v0.3.10** a statement the model wrote that the checker refuses as `not_atomic` is sent back once per passage under the repair prompt; what comes back faces every check, the duplicate gate and the cap, and the refusal is stored as it was. A condition the parser hangs as a conjunct ("but only if", "es sei denn, A und B") no longer counts as a second claim.

> **Since v0.3.14** a fact the repair call wrote skips the cap: the passage's room counted the refused statement once. A piece still joining two claims is refused again and not sent back.

## Step 7 — The bridge pass

Since bridge prompt 5 (v0.3.9) a bridge is a claim in which one excerpt changes what the other says: it defines the other's term, limits or excepts its rule, or states what follows from it. Two facts set side by side are the prompt's wrong example.

Passages are paired by the documents' own links (`extraction/links.py`), per language and across topics: a reference (a passage naming another section's numbered or quoted heading), a sibling (two sections under one parent heading) or a shared term (one almost no other passage uses). The model is shown the link and each excerpt's validated facts, and writes one bridge or `none`.

A pass narrowed by `TOPIC`, `SHA` or `PASSAGE` clears only the bridges headed by a passage of the topics it reads again, so a bridge headed outside the scope stays whichever passage it shows first (since v0.4.4; v0.3.28 read the passage it opens on, which heads only a reference link), and no pass offers a pair that already holds a stored bridge, whichever side heads it. The links are dealt as if nothing were held, and a dealt link on a held pair goes to its head's next free link, so a hold moves no other link. `MISSING=1` reads a topic as holding a bridge when one of its passages headed one.

See [What Is A Fact](What-Is-A-Fact#bridges) for how one is judged.

Since v0.3.23 a bridge's fact row keeps its reading in `facts.bridge`: the relation the model named (`defines`, `limits`, `consequence`, `applies`, `parallel` or `contrast`), the question it was tested with and the short answer, refused bridges included, so `make extract-revalidate` re-tests the same thing. Since v0.4.4 the reading also holds the id of the passage that headed the link (`head`): a sibling or a term link shows the earlier passage first, whichever headed it, and a bridge written before reads as headed by the passage it shows first. The six relations are held in one table, `llm/spans.py`, which only the bridge pass reads: its prompt's list of relations, its FORMAT line and its answer schema all read the names off it. A bridge written before v0.3.23 has no reading until `make extract-bridge FORCE=1` rewrites it.

For a bridge's words and numbers, the heading trail and the title of each cited passage count as carried text, as they do for an atomic fact. A bridge whose statement writes a cited passage's numbered heading whole (the label word followed by its number, "Section 7", or by a list holding it, "Sections 7 and 9" under Section 9, since v0.4.4) is refused as `not_bridging`: it is a claim about the document. After a singular label word a joined number that counts what follows ("Section 7, 3 transfers a month") names no section.

Re-running the pass **replaces** what the previous one wrote rather than
adding to it. So it **refuses, deleting nothing, while an accepted question
cites a bridge in scope**; `make extract-bridge FORCE=1` replaces them anyway,
and those questions are rejected or deleted with them. It also asks the model
one question first, and deletes nothing if the model does not answer.

> **A narrowed bridge run reads whole topics**, not the passages `--only`
> selects. Clearing bridges deletes any bridge resting on a selected passage,
> and a bridge rests on two — so reading back one document would leave half of
> each cross-document bridge in hand and no way to write it again. It costs
> more and it finishes what it starts.

> **Fixed: a bridge pass scoped to some topics dropped bridges headed in other topics.** v0.3.28 cleared only the bridges opening in the scope, and v0.4.4 only those headed in it, so a sibling or term bridge headed outside the scope whose earlier passage sits inside is no longer deleted and never written back.

## Replaying without redoing

| Command | Does | Calls the model |
|---|---|---|
| `make extract-revalidate` | Re-judges every stored fact, and since v0.3.3 puts what it validates through the duplicate gate and the per-passage cap | no |
| `make extract-recap` | Re-applies the atomic cap | no |
| `make extract-dedup` | Re-decides every `duplicate` refusal, takes out the citations an earlier version's refusal added to the fact it repeated, and re-judges and re-caps the passages of the refusals it gives back | no |
| `make extract-bridge` | Reads every topic's groups | **yes** |
| `make extract-rerun` | Reads every passage again | **yes** |

`extract-revalidate` rewrites only the verdict, the resolved span, the
counts the checks read and the parser and settings version it judged under —
leaving the statement, the kind, the method and the model's provenance alone. Three kinds it steps over, and why, are in
[What Is A Fact](What-Is-A-Fact#three-kinds-it-steps-over).

`extract-dedup` is new in v0.2.2, and is how a corpus extracted before it is
repaired without reading it again:

1. Every citation an earlier refusal added to the fact it repeated is taken
   out, and that fact's evidence is rebuilt from the citation it keeps. A
   fact whose own citation is gone, because its passage was read again,
   keeps them: taking them out would delete it and the questions resting on
   it. The command logs how many, and `make extract-rerun` over those
   passages replaces them.
2. Every `duplicate` refusal is probed again under the rule as it stands,
   and one the rule would no longer make is given back, validated as it was
   judged when extracted.
3. A fact given back was judged by the checks of its own extraction and
   never counted against the cap, so the passages of the refusals given
   back, and no others, are then judged again and re-capped, as
   `make extract-revalidate` and `make extract-recap` would. A replay after
   a deletion re-stamps what it moved rather than the corpus.

The questions resting on a fact that lost a folded citation had their scopes
read off it, so run `make questions-rescore` before
`make questions-reverify`, or re-verify rejects them as `source_changed`.

`extract-dedup`, `extract-revalidate` and `extract-recap` each refuse to run
while the `extract-worker` container drains the queue, since each rewrites
stored verdicts across the corpus.

## Routes and commands

| Route | What it answers |
|---|---|
| `GET /facts` | One page of facts, narrowed by document, kind, method and a text search |
| `GET /facts/quality` | The figures under that same filter |
| `GET /facts/{id}/passages` | The passages one fact rests on |
| `GET /extraction/status` | The queue depth |
| `POST /extraction/{action}` | `start`, `stop`, `retry`, `rerun`, `reclaim` |
| `GET\|POST /extraction/{scope}/{value}/…` | Narrowed to one document **or one passage** |

```bash
make extract-start                  # queue every passage never asked for
make extract                        # drain here, for developing the stage
make extract-status                 # passages by state, and facts held
make extract-stop
make extract-retry
make extract-rerun CONFIRM=<database>
make extract-revalidate             # re-judge stored facts; no model call
make extract-recap                  # re-apply the atomic cap; no model call
make extract-dedup                  # re-decide the duplicate refusals, then re-judge and re-cap what moved; no model call
make extract-bridge                 # read every topic's groups
make extract-bridge FORCE=1         # even over bridges accepted questions cite
make extract-embed                  # write vectors onto rows already stored

make extract-retry PASSAGE=<id>     # narrowed to one passage
make extract-rerun SHA=<sha256>     # or to one document
```

`make extract` refuses while the extraction worker container is running. The
container workers build the dataset. Nothing keeps a host extract run out of
it: it writes the same tables in the same database, so do not build the
dataset with one.

## Configuration

Ten settings of its own, named here without their values: those are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).
Everything else is shared: `LLM_*` for the model, `NLP_*` for the pipelines,
`EMBEDDING_MODEL` and `EMBEDDING_MAX_TOKENS` for the vectors.

### `EXTRACTION_KINDS`

`atomic` is **mandatory**; naming anything else is refused at start-up with
the list of what is valid.

- Naming `summary` or `outline` adds **one model call per passage**, roughly
  doubling what a corpus costs to read. Naming **both** costs no more than
  naming one: they come from the same call.
- Naming `bridge` changes nothing: it is accepted and read by nothing, and
  `make extract-bridge` runs the bridge pass whether it is named or not.
- `atomic` alone is the cheapest configuration.

### `EXTRACTION_DIGEST_MAX_SHARE`

The longest a summary or outline may be, as a share of its passage. Measured
in characters after collapsing whitespace, so it reads the same in both
languages. Above it the fact is refused as `not_condensed`.

Lower is stricter. **At 1.0 only a digest longer than its passage is refused
for length**, and a summary that is its passage copied out becomes valid —
which defeats the point.

### `EXTRACTION_MIN_OTHER_SHARE`

The floor on the share of a passage's facts that are **not** atomic, which
works out to a **cap on the atomic ones**. Since v0.2.2 a passage's cap is
never below its own sentences plus list items, so the share binds only where
a model writes more facts than the passage states. See
[What Is A Fact](What-Is-A-Fact#the-atomic-cap).

### `EXTRACTION_BRIDGES_PER_TOPIC` and `EXTRACTION_BRIDGE_PASSAGES`

The first × the topic count is the most model calls a bridge run makes; a
topic holding fewer groups yields fewer.

The second **must be at least 2**; at 3 and above the model tends to write a
claim resting on two of the passages and name the third anyway, which the
checks cannot catch because the claim is supported.

### The other five

| Setting | What it does |
|---|---|
| `EXTRACTION_DIGEST_MIN_CHARS` | The shortest passage worth digesting |
| `EXTRACTION_DUPLICATE_COSINE` | How alike two facts may be before the second is refused as `duplicate`. Set near identity, because the vector is read off the bare statement and two statements about one subject score high on the subject alone; v0.2.2 raised it. 0 turns the gate and the vectors off |
| `EXTRACTION_DUPLICATE_FLOOR` | The cosine two unrelated facts score. Calibrates the stored confidence; refuses nothing |
| `EXTRACTION_MODEL` | A different reader. Unset means `LLM_MODEL` |
| `EXTRACTION_DIGEST_MODEL` | The model the digest call goes to. Unset means the reader's |

### Applying a change

| Changing | Reaches the corpus by |
|---|---|
| `EXTRACTION_KINDS` | the **next** run. `make extract-rerun` re-reads |
| `EXTRACTION_DIGEST_MAX_SHARE` | `make extract-revalidate` — **no model call** |
| `EXTRACTION_MIN_OTHER_SHARE` | `make extract-recap` — no model call |
| either bridge setting | the next `make extract-bridge`, which replaces every bridge |
| `EXTRACTION_DUPLICATE_COSINE` | the next read of each passage; `make extract-rerun` reads them all. `make extract-dedup` re-decides the stored refusals under it with no model call, but only gives back: it never refuses a fact stored as validated. `make extract-embed` writes vectors onto rows stored without one and does **not** apply the dedup gate retroactively: a fact accepted before that gate existed was accepted |

## Tools

| Tool | Why |
|---|---|
| **spaCy** | The verdicts are read off a dependency parse. This is the whole reason the checks are structural rather than a similarity score. The model and version are recorded on every fact |
| **litellm + instructor** | One client for any provider, and a declared answer shape. A malformed answer is a retry, not a parse |
| **Pydantic** | The answer shapes. **The field descriptions are part of the prompt** |
| **SQLAlchemy** | The queue claim, the shared filters, the bulk write a re-judgement makes |
| **PostgreSQL** | `CHECK` constraints on the kind, method, rejection code and verdict, so a hand-run `UPDATE` cannot write a row the service would never write |
| **OpenTelemetry** | One span per passage, carrying the id, block type, facts yielded, facts passed, and why it was skipped |

> **spaCy is not used to decide *what* to extract**, only to judge what was
> extracted. The reading is the model's job and the judging is the parser's,
> and keeping those apart is what makes a re-judgement possible without a
> model call.

## Known limits

Properties of the approach, recorded rather than fixed.

- **A number word counts as a unit in a bridge, and past the table.** Since
  v0.3.0 a fact drawn from one passage reads a number word the language's
  table names as its figure, so `two parties` drawn from `2 parties` is
  supported. A bridge's check reads no number word as a figure, so the same
  claim as a bridge is still refused as an unsupported addition, and a number
  word outside the table is read as written for any fact.
- **A bridge cannot aggregate.** A total, a difference or an average appears
  in no passage, so it is refused. Bridges **relate** what is written; they do
  not compute over it. This is deliberate — nothing here can verify arithmetic
  — but it means the `aggregation` question type is served by the writer
  reasoning over several atomic facts, not by a bridge.
- **An outline is checked on its shape, not its content.** Two lines of labels
  with nothing invented will pass.
- **A fact may drop its sentence's scope.** No check compares what a
  statement leaves out of its sentence, so one that drops a restrictive
  clause, a negation, an *only*, one of two conditions or most of a list
  still validates. A check was built and measured for v0.2.2, and did not
  reach the precision bar, so none shipped; see
  [docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#a-fact-may-drop-its-sentences-scope).
- **A restatement inside one passage is kept twice.** Two atomic facts of one
  passage are never duplicates of each other, so a claim the model wrote
  twice survives as two facts. The question `duplicate` gate refuses the
  second question it yields.
- **A very short passage gets no digest.** Below `EXTRACTION_DIGEST_MIN_CHARS`
  none is asked for, because a digest of fixed size cannot be shorter than
  it.
- **A list said to follow is taken as given wherever a figure or a colon
  stands.** A fact opening on "the following fees" is not refused when a
  figure counts the noun or a colon follows, even where the list is given
  elsewhere: "The following fees apply: see the price list."
- **A document name after a joined section number hides that number.** In
  "Ziffer 4 und 5 AGB" the 5 reads as counting the name after it, so neither
  the link pass nor the bridge check reads a Ziffer 5 there.
- **The bridge pass depends on topic modelling.**

## Next

- [Stage: Topic Modelling](Stage-Topic-Modelling)
- [What Is A Fact](What-Is-A-Fact)
- [The LLM Layer](The-LLM-Layer)

---

*Authoritative source:
[`backend/extraction/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/README.md)*
