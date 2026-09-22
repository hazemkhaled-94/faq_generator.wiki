# Stage 4: Extraction

Turns passages into facts: short written statements, each carrying a pointer
back to the exact text that supports it.

This is the stage that **decides what the benchmark is made of**. Everything
downstream — the questions, their answers, the score a chatbot gets — rests on
a fact being true of the corpus and traceable to a place in it.

> For what a fact *is*, the four kinds, and every check, see
> [What Is A Fact](What-Is-A-Fact). This page is the mechanics.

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
that follows runs for minutes. A later run sweeps a claim that outlived its
lease and fails it.

The lease is derived from `LLM_TIMEOUT_SECONDS` and `LLM_MAX_ATTEMPTS`, so a
healthy worker taking the timeout on every attempt is **never mistaken for a
dead one**.

The passage's language selects the spaCy pipeline everything below is read
with.

## Step 2 — Skip what asserts nothing

One model call costs minutes. A passage is skipped when:

- it has **no numbered sentences** — nothing can cite it, whatever it is.
  Checked *before* the table exemption: a table read without line numbers once
  produced a fact per cell, every one citing a row that did not exist;
- it **is its own heading** — the text equals a segment of its own section
  path;
- **none of its sentences carries a finite verb** — a caption, a navigation
  line, a bare list fragment. It names things; it asserts nothing.

A table is exempt from the last two: it is read from its cell grid, not from
its prose.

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

The prompt asks for one claim per statement, the subject named rather than
pronouned, and nothing added. **Returning no facts is stated to be a correct
answer**, because a weak fact is worse than a missing one.

## Step 4 — Read the digest

If the passage carries **at least two claims**, one call produces both the
`summary` and the `outline`.

They are the same reading of the same passage — *what is this about* — so
asking twice would cost twice for nothing. That is also why naming both kinds
in `EXTRACTION_KINDS` costs no more than naming one.

A passage carrying fewer than two claims is **not digested at all**: it is
already as short as its own summary.

## Step 5 — Check everything

Every check is **structural rather than lexical**, read off a spaCy parse.
There are no similarity thresholds anywhere in this service.

The full matrix, the exemptions and the reasoning are in
[What Is A Fact](What-Is-A-Fact#the-checks).

## Step 6 — Store

**One transaction.** The passage's existing facts are deleted and the new ones
written, **scoped to that passage** so two workers on two passages of one
document do not delete each other's work.

Bridge facts resting on the passage are **not** deleted: they belong to the
bridge pass.

Every fact is written with one `fact_passages` row per passage it rests on.
That link is the only route from a fact to a passage, and so to a document and
to a topic.

## Step 7 — The bridge pass

Passages are grouped by **the topic they carry most strongly**. Within a topic
the documents are taken in turn, so a group spans as many files as the topic
does; the groups are strided over the whole topic rather than taken from its
start.

See [What Is A Fact](What-Is-A-Fact#bridges) for how one is judged.

Re-running the pass **replaces** what the previous one wrote rather than
adding to it.

> **A narrowed bridge run reads whole topics**, not the passages `--only`
> selects. Clearing bridges deletes any bridge resting on a selected passage,
> and a bridge rests on two — so reading back one document would leave half of
> each cross-document bridge in hand and no way to write it again. It costs
> more and it finishes what it starts.

## Replaying without redoing

| Command | Does | Calls the model |
|---|---|---|
| `make extract-revalidate` | Re-judges every stored fact | no |
| `make extract-recap` | Re-applies the atomic cap | no |
| `make extract-bridge` | Reads every topic's groups | **yes** |
| `make extract-rerun` | Reads every passage again | **yes** |

`extract-revalidate` rewrites only the verdict, the resolved span and the
counts the checks read — leaving the statement, the kind, the method and the
model's provenance alone. Two kinds it steps over, and why, are in
[What Is A Fact](What-Is-A-Fact#two-kinds-it-steps-over).

## Routes and commands

| Route | What it answers |
|---|---|
| `GET /facts` | One page of facts, narrowed by document, kind, method and a text search |
| `GET /facts/quality` | The figures under that same filter |
| `GET /facts/{id}/passages` | The passages one fact rests on |
| `GET /extraction/status` | The queue depth |
| `POST /extraction/{action}` | `start`, `stop`, `retry`, `rerun` |
| `GET\|POST /extraction/{scope}/{value}/…` | Narrowed to one document **or one passage** |

```bash
make extract-start                  # queue every passage never asked for
make extract                        # drain here, in the foreground
make extract-status                 # passages by state, and facts held
make extract-stop
make extract-retry
make extract-rerun
make extract-revalidate             # re-judge stored facts; no model call
make extract-recap                  # re-apply the atomic cap; no model call
make extract-bridge                 # read every topic's groups

make extract-retry PASSAGE=<id>     # narrowed to one passage
make extract-rerun SHA=<sha256>     # or to one document
```

## Configuration

Four settings of its own. Everything else is shared: `LLM_*` for the model,
`NLP_*` for the pipelines.

### `EXTRACTION_KINDS`

```ini
EXTRACTION_KINDS=atomic,summary,outline,bridge
```

`atomic` is **mandatory**; naming anything else is refused at start-up with
the list of what is valid.

- Naming `summary` or `outline` adds **one model call per passage**, roughly
  doubling what a corpus costs to read. Naming **both** costs no more than
  naming one: they come from the same call.
- Naming `bridge` costs nothing on the passage queue. It enables a separate
  pass, run by hand.
- `atomic` alone is the cheapest configuration.

### `EXTRACTION_DIGEST_MAX_SHARE`

```ini
EXTRACTION_DIGEST_MAX_SHARE=0.75
```

The longest a summary or outline may be, as a share of its passage. Measured
in characters after collapsing whitespace, so it reads the same in both
languages. Above it the fact is refused as `not_condensed`.

Lower is stricter. **At 1.0 nothing is refused for length**, and a summary
that is its passage copied out becomes valid — which defeats the point.

### `EXTRACTION_MIN_OTHER_SHARE`

The floor on the share of a passage's facts that are **not** atomic, which
works out to a **cap on the atomic ones**. See
[What Is A Fact](What-Is-A-Fact#the-atomic-cap).

### `EXTRACTION_BRIDGES_PER_TOPIC` and `EXTRACTION_BRIDGE_PASSAGES`

```ini
EXTRACTION_BRIDGES_PER_TOPIC=12
EXTRACTION_BRIDGE_PASSAGES=2
```

The first × the topic count is the number of model calls a bridge run makes.

The second **must be at least 2**; at 3 and above the model tends to write a
claim resting on two of the passages and name the third anyway, which the
checks cannot catch because the claim is supported.

### Applying a change

| Changing | Reaches the corpus by |
|---|---|
| `EXTRACTION_KINDS` | the **next** run. `make extract-rerun` re-reads |
| `EXTRACTION_DIGEST_MAX_SHARE` | `make extract-revalidate` — **no model call** |
| `EXTRACTION_MIN_OTHER_SHARE` | `make extract-recap` — no model call |
| either bridge setting | the next `make extract-bridge`, which replaces every bridge |
| `EXTRACTION_DUPLICATE_COSINE` | `make extract-embed`, then a re-judgement. It does **not** apply the dedup gate retroactively: a fact accepted before that gate existed was accepted |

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

- **A spelled-out number counts as a unit.** spaCy's `like_num` is true of
  *one*, *two*, *both* and *dozen*, so a statement saying `two parties` drawn
  from a source writing `2 parties` is refused as an unsupported addition.
  Narrowing to digit-bearing tokens would fix it, at the cost of missing an
  invented spelled-out number — and the field is shared with question
  generation, so the change is not this service's alone to make.
- **A bridge cannot aggregate.** A total, a difference or an average appears
  in no passage, so it is refused. Bridges **relate** what is written; they do
  not compute over it. This is deliberate — nothing here can verify arithmetic
  — but it means the `aggregation` question type is served by the writer
  reasoning over several atomic facts, not by a bridge.
- **An outline is checked on its shape, not its content.** Two lines of labels
  with nothing invented will pass.
- **A digest of a very short passage is refused for length.**
- **The bridge pass depends on topic modelling.**

## Next

- [Stage: Topic Modelling](Stage-Topic-Modelling)
- [What Is A Fact](What-Is-A-Fact)
- [The LLM Layer](The-LLM-Layer)

---

*Authoritative source:
[`backend/extraction/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/README.md)*
