# What Is A Passage

A passage is a chunk of a document with **every sentence numbered**.

It is the unit everything downstream works in: what gets embedded, what a fact
is drawn from, what a topic model is fitted over, and what a question is
ultimately traced back to.

## The one idea

> **A citation is an index, not a quote.**

Every sentence of every passage is numbered and its character offsets
recorded. A fact says *"sentence 4"*; the evidence span is then resolved from
the stored offsets.

A citation **cannot be approximately right**. There is no quote to search for,
nothing to match character for character, and no near miss. A citation is
either a sentence the passage has, or one it does not.

This is why there is **no similarity threshold anywhere** in chunking or
[extraction](Stage-Extraction).

For a table, which has no sentences, the rendered Markdown rows are numbered
the same way — so a table cell is citable by exactly the same mechanism, and
the checks need no rule of their own.

## What a passage carries

| Column | Holds |
|---|---|
| `text` | The string every offset indexes into, tables rendered as Markdown |
| `sentences` | The numbered units, each with its character offsets and its finite-verb count |
| `lemmas` | Content lemmas — nouns, proper nouns, adjectives — the topic vocabulary |
| `language` | Detected **per passage**, not inherited from the document |
| `ordinal` | Its position in the document, from 1, contiguous |
| `section_path` | The heading trail it sat under |
| `block_type` | `text`, `table`, `list_item`, `formula`, `code`… |
| `page_from`, `page_to` | The pages it spans |
| `bbox` | One bounding box per page, normalised to a top-left origin |
| `table_cells` | The cell grid, with header flags, positions and spans |
| `doc_item_refs` | The non-fuzzy route back to the converted document |
| `extract_status` | Extraction's queue column |

## How it is cut

Docling's `HybridChunker`, **sized by the tokenizer of `EMBEDDING_MODEL`**
rather than by its own English default. It splits on the document's structure
first and only then merges or divides by token count, so a passage keeps the
heading trail it sat under.

`CHUNKING_MERGE_PEERS` decides whether undersized neighbours sharing a heading
are combined. Off leaves one-line passages, which retrieve poorly and carry
too little to draw a fact from.

Every kind of block is serialised into the passage text as Markdown, **tables
included** — because a block either renders into the text or it does not
exist, and evidence has to be a span of the passage text.

### One tokenizer, one embedder

`EMBEDDING_MODEL` names both the model whose tokenizer sizes a passage and
the model that will embed it. A passage sized by one tokenizer and embedded by
another is **silently truncated at embed time**, and a benchmark built on
truncated passages misreports its own coverage.

`documents.oversized` counts passages above the budget. **It should always
read 0** — the chunker splits on the same budget it is counted against, so
anything above means the split did not happen.

There is deliberately **no character floor and no character ceiling**. A
character count is a different unit from the token budget, and being a
different unit is how a ceiling came to fire before the budget it was meant to
back up, discarding whole tables that were within it.

## Language, per passage

Detected on the **passage**, not inherited from its document.

45 of one real corpus's passages are German inside an English-labelled file —
an English summary of a German report, plus a language switcher in every link.
A document-wide label read every one of them with the wrong pipeline.

A passage too short to judge — under 40 characters of prose once web addresses
are stripped — gets `NULL`. That puts it **outside every topic model and
outside question generation**, which is intended: the topic model is fitted
per language.

`GET /topics/fit` reports how many there are and the Topics page flags it.

## Sentences, and the finite-verb count

One spaCy batch per language produces the numbered units. Each carries a
`predicates` count — how many **finite verbs** it holds.

That count is load-bearing twice over:

- It tells a sentence that asserts something from a heading or a caption,
  which is how extraction decides a passage is not worth a model call at all.
- It is what `not_atomic` counts to decide a statement carries exactly one
  claim.

A **trained** pipeline rather than the rule-based splitter, because the
rule-based one breaks German legal text on `Abs.`, `Nr.` and `z. B.`.

The **medium** models are required, not the small ones: `de_core_news_sm` does
not tag a German modal as a finite verb, so
`Ein Risikobericht muss erstellt werden` reads as no claim at all.

## Tables

The fiddliest part of the stage.

A table is rendered into the passage text as Markdown rows, and **the grid is
kept separately** because the rendering loses the header flags, the positions
and the spans.

Each data row of the grid is paired with the rendered line that shows it,
matched **by position** — every one of a row's values must sit at its own
column index, or a table of repeated counts matches nearly every row. Lines
are consumed in order, so two identical rows take two different lines.

- A data row this passage **does not render** is dropped: it belongs to
  another piece of a table the chunker split, and keeping it would let the
  extractor describe a value with a row the passage never shows.
- Header rows are kept whether matched or not, and carry no line.
- A `row_header` cell does **not** make its row a header row. It marks the
  stub in the first column of an ordinary data row; reading it as a header
  left 82% of one corpus's cells with nothing quotable.

The chunker labels a passage `table` if **any** item in it is one, and
`CHUNKING_MERGE_PEERS` puts a table together with the prose around it — so a
passage can be both, and is then read twice: the cell reader for the grid, the
model for the rest.

Measured over one corpus, **161 of 188 table passages carry text outside their
grids**, about 145,000 characters of it.

## Re-reading without re-chunking

**Re-chunking is destructive.** It deletes every passage of the document,
which cascades to the facts drawn from them, the topic memberships they held,
and the questions resting on those facts.

So there is a side door:

```bash
make chunk-revocabulary            # every passage
make chunk-revocabulary SHA=<sha>  # one document
```

It re-reads every stored passage's **language and lemmas** in place. Nothing
else changes.

**Sentence offsets are deliberately left alone.** A fact cites one by index,
so moving them would point every citation in the corpus at different text. A
change to how sentences are split reaches the corpus only through a re-chunk —
and a re-chunk takes the facts with it.

## Reading them

| Route | Answers |
|---|---|
| `GET /passages` | One page, narrowed by document, block type and a text search |
| `GET /passages/types` | The block types the corpus actually holds |
| `GET /passages/{id}` | One passage in full, with its cell grids and numbered sentences |

Or the **Passages** page, which also runs chunking.

## Next

- [Stage: Chunking](Stage-Chunking) — how it is produced
- [What Is A Fact](What-Is-A-Fact) — what is drawn from it
- [The NLP Layer](The-NLP-Layer)

---

*Authoritative source:
[`backend/preprocessing/chunking/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/chunking/README.md)*
