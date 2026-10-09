# Stage 3: Chunking

Cuts the converted document into passages, and reads each one for the
language, the numbered units a fact may cite, and the vocabulary a topic model
is fitted over.

This is the stage whose decisions are **hardest to undo**: re-chunking deletes
every passage of a document, and the facts, the topic memberships and the
questions resting on them go with it.

It reads the converted document out of the `parsed` bucket and **never the
original PDF**, so re-chunking never re-parses.

> For what a passage *is*, see [What Is A Passage](What-Is-A-Passage). This
> page is the mechanics.

## The shape of a run

One worker process, `chunk-worker`, running
`python -m preprocessing.chunking.run --watch`. It claims the next document
whose `chunk_status` is `pending` with `FOR UPDATE SKIP LOCKED`.

A worker killed mid-document leaves its row `in_progress`; the next run's
sweep fails any claim older than the lease every stage shares — see
[The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable)
— with *"the worker did not finish"*.

Nothing this stage does starts extraction. The passages arrive with
`extract_status = 'new'`.

## Step 1 — Cut

Docling's `HybridChunker`, sized by the tokenizer of `EMBEDDING_MODEL` rather
than by its own English default, with `CHUNKING_MERGE_PEERS` deciding whether
undersized neighbours sharing a heading are combined. The budget it cuts to
is `EMBEDDING_MAX_TOKENS` less what the embedder adds, its prefix and special
tokens, so an embedded passage still fits the window.

It splits on the document's **structure first** and only then merges or
divides by token count, so a passage keeps the heading trail it sat under.

Every kind of block is serialised into the passage text as Markdown, tables
included — because a block either renders into the text or it does not exist,
and evidence has to be a span of the passage text.

## Step 2 — Number and count

Drops chunks holding only whitespace, numbers the rest **from 1
contiguously**, and counts how many exceed the token budget.

**Nothing is discarded on size.** `oversized` is a tripwire: the chunker
splits on the same budget it is counted against, so anything above it means
the split did not happen, and those passages will be truncated when embedded.

A document that yields no passages at all fails as `NoPassages` rather than
being stored empty.

## Step 3 — Read each chunk into a row

**Out:** the stripped text (the string every offset indexes), the heading
trail, the block type, the converter's item references, one bounding box per
page spanned normalised to a top-left origin, and the cell grid of every
table.

The table handling is the fiddliest part of the stage and is spelled out in
[What Is A Passage](What-Is-A-Passage#tables).

## Step 4 — Read the linguistic surface

Detects each passage's language **on its own text**, falling back to the
document's when the passage is too short to judge. A table passage takes the
document's language without detection: its rendering is padding and terms
rather than prose.

Per passage rather than per document because these documents carry an English
summary of a German report and a language switcher in every link, so a
document-wide label sends half the passages to the wrong pipeline.

Then one spaCy batch per language, producing:

- the **numbered units** a fact may cite — sentences for prose, each with its
  finite-verb count; the rendered lines for a table, a line of prose among
  them carrying the finite-verb count of the sentences on it
- the **content lemmas**, which are the vocabulary the topic model is fitted
  over

Every passage is read for vocabulary, **a table included**, since its headings
and cell values are what it is about.

## Step 5 — Store

**One transaction** deletes the document's old passages, inserts the new ones,
writes `oversized` and sets the status — so a document can never read as
chunked while holding another run's passages.

The delete **cascades** to the facts drawn from the old passages and the topic
memberships they held. This is why re-chunking is destructive and is offered
separately from re-parsing.

## Step 6 — Re-read stored passages (a side door)

Applies a change to how language or vocabulary is read **without re-chunking**:

```bash
make chunk-revocabulary            # every passage
make chunk-revocabulary SHA=<sha>  # one document
```

Replaces `passages.language` and `passages.lemmas` in place. Nothing else.
Unlike a chunking run, it detects a table passage's language on its own text
too, so it can rewrite one a chunking run gave its document's.

**Sentence offsets are deliberately left alone.** A fact cites one by index,
so moving them would point every citation in the corpus at different text.

## Inputs and outputs

**In:** one claimed row of `documents` where `chunk_status = 'pending'`, and
the JSON object it names in the `parsed` bucket.

**Written, in PostgreSQL:**

| Table | Holds |
|---|---|
| `passages` | the text, the language, the numbered units, the lemmas, the pages, the heading trail, the block type, the item references, the bounding boxes and the table grids |
| `documents` | `oversized`, the `chunk_status` / `chunk_error` / `chunk_claimed_at` triple, and the `chunk_trigger` its verbs set. **Nothing else** |

**Written, in SeaweedFS:** nothing.

**Read by:** [extraction](Stage-Extraction) (the text, numbered units, table
grids and language), [topic modelling](Stage-Topic-Modelling)
(`passages.lemmas`, partitioned by `passages.language`),
[question generation](Stage-Question-Generation) (through `fact_passages`).

## Routes and commands

| Route | What it answers |
|---|---|
| `GET /chunking/status` | The queue depth |
| `POST /chunking/{action}` | `start`, `stop`, `retry`, `rerun`, `reclaim` |
| `GET\|POST /chunking/document/{sha}/…` | The same, narrowed |
| `GET /passages` | One page of passages, narrowed by document, block type and a text search |
| `GET /passages/types` | The block types the corpus holds |
| `GET /passages/{id}` | One passage in full, with its table cells and numbered sentences |

```bash
make chunk-start
make chunk                     # drain here, in the foreground
make chunk-status
make chunk-stop
make chunk-retry
make chunk-rerun               # DESTRUCTIVE — takes the facts with it
make chunk-revocabulary        # the side door
make chunk-rerun SHA=<sha256>  # any of them but chunk, narrowed
```

`make chunk` takes no `SHA`: it drains the whole queue on the host, for
developing the stage, and refuses while `chunk-worker` runs. The dataset is
built by the container workers; see
[The Queue Model](The-Queue-Model#running-a-drain-on-your-host).

## Configuration

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).

| Setting | What it does |
|---|---|
| `EMBEDDING_MODEL` | The model whose tokenizer sizes a passage, **and** the model that will embed it. One name for both |
| `EMBEDDING_MAX_TOKENS` | The model's context window. The chunker cuts a passage to it **less what the embedder adds**, its prefix and special tokens, so an embedded passage still fits. Keep it equal to the model's context window: larger silently truncates at embed time, smaller wastes the window and fragments tables for nothing |
| `CHUNKING_MERGE_PEERS` | Whether undersized neighbours sharing a heading are combined. Off leaves one-line passages, which retrieve poorly and carry too little to draw a fact from |
| `NLP_MODELS` | The spaCy pipeline per language, **and** the list the detector may answer with |
| `NLP_DEFAULT_LANGUAGE` | The pipeline that reads a passage whose language neither it nor its document gives, and any language `NLP_MODELS` does not name. Must be one of the languages `NLP_MODELS` names |
| `NLP_CAPITALISED_NOUNS` | Languages that write every noun with a capital |

### What is not configurable, on purpose

**There is no character floor and no character ceiling.** A character count is
a different unit from the token budget, and being a different unit is how a
ceiling came to fire before the budget it was meant to back up — discarding
whole tables that were within it.

**There are no similarity thresholds.** A fact cites a numbered sentence
rather than quoting one, so a citation is either exact or names a sentence
that does not exist.

## Tools

| Tool | Why this one |
|---|---|
| **docling-core** | `HybridChunker`, which cuts on structure before merging by token count; and the Markdown serialisers, which put table and picture content into the passage text |
| **transformers** (tokenizer only) | Sizes a passage with the tokenizer of the model that will embed it. **No model weights are loaded here** |
| **lingua** | Per-passage language detection, over the languages `NLP_MODELS` names |
| **spaCy** | Sentence boundaries, the finite-verb count, and the content lemmas |
| **SQLAlchemy** | The queue, the transactional passage replacement, the listings |
| **boto3** | Reads the `parsed` bucket. Writes nothing |

spaCy's three uses here, and the three deliberate choices inside the
vocabulary rule, are in [The NLP Layer](The-NLP-Layer).

## Known edges

- **A re-chunk is destructive.** It deletes every passage of the document,
  which cascades to the facts drawn from them, the topic memberships they held
  and the questions resting on those facts.
- **`oversized` should always read 0.** Anything above means the chunker's
  split did not happen and those passages will be truncated when embedded.
- **A passage too short to detect a language for, in a document with none,
  gets `NULL`**, which puts it outside every topic model and outside question
  generation. That is intended.
- **`revocabulary` does not renumber sentences.** A change to how sentences
  are split reaches the corpus only through a re-chunk.

## Next

- [Stage: Extraction](Stage-Extraction)
- [What Is A Passage](What-Is-A-Passage)
- [The NLP Layer](The-NLP-Layer)

---

*Authoritative source:
[`backend/preprocessing/chunking/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/chunking/README.md)*
