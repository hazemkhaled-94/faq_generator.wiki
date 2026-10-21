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

This is why **no similarity threshold decides a citation** in chunking or
[extraction](Stage-Extraction).

For a table, which has no sentences, the rendered Markdown rows are numbered
the same way — so a table cell is citable by exactly the same mechanism, and
the checks need no rule of their own.

## What a passage carries

| Column | Holds |
|---|---|
| `id`, `doc_sha256` | Its own key, and the document it was cut from |
| `text` | The string every offset indexes into, tables rendered as Markdown |
| `sentences` | The numbered units, each with its character offsets and its finite-verb count |
| `lemmas` | Content lemmas — nouns, proper nouns, adjectives — the topic vocabulary |
| `language` | Detected **per passage**; a table, or a passage too short to judge, takes its document's |
| `ordinal` | Its position in the document, from 1, contiguous |
| `section_path` | The heading trail it sat under, led by its chapter where the running heads name one, joined by ` > `; since v0.4.4 a heading holding ` > ` is written ` › ` there and read back as printed |
| `block_type` | `text`, `table`, `list_item`, `formula`, `code`… |
| `page_from`, `page_to` | The pages it spans |
| `bbox` | One bounding box per page, normalised to a top-left origin |
| `table_cells` | The cell grid, with header flags, positions and spans, and the rendered line each data cell sits on |
| `doc_item_refs` | The non-fuzzy route back to the converted document |
| `embedding` | Its vector, written by extraction rather than by chunking; NULL until then |
| `extract_status` | Extraction's queue column, with its error, claim time and trigger |
| `run_id`, `trace_id`, `span_id` | The run, trace and span that chunked it |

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

### The heading trail

`section_path` is the headings a passage sat under, and both model stages are
shown it beside the text.

**Since v0.2.2 it starts in its own chapter.** Where the document's running
heads or feet name the chapter, its label leads every trail in it, and a new
chapter starts with an empty trail rather than inheriting the last heading of
the one before. A page printing only part of its chapter's label, its number
without its title, stays in that chapter. A document with no running heads
keeps the trail Docling's heading tree gives.

**A list keeps its lead-in.** When the token budget falls between a paragraph
ending in ":" and the list it introduces, the lead-in moves into the list's
passage. When the two do not fit together, it becomes the last segment of
that passage's trail instead, so no item reads as a rule without its
condition. A list longer than one passage carries the lead-in in the trail of
every passage after the first. Since v0.4.4 a list item ending on a colon, as
a page join can leave one, is a lead-in too, and heads the list after it
through the trail. How both are read is on
[Stage: Chunking](Stage-Chunking).

### What is not passage text

Docling's furniture — running heads and feet, page numbers — never is. Since
v0.2.2, neither is:

- a word the PDF **strikes through**, which [parsing](Stage-Parsing) removes;
- a running foot Docling read as body text, page numbers allowed after it,
  though a line that opens with the foot's name and goes on, an imprint or a
  contact line, stays (v0.4.4);
- a glossary's one-letter index divider, where the document holds two or
  more of them in ascending order, and a trail segment that is a lone
  conjunction or holds no letter or digit.

Text an illustration prints as real text, such as a diagram's labels, is
still kept, because the chunker keeps all body text: see
[docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#signal-diagram-labels-become-passage-text).

Passages stored before v0.2.2 keep their old trails and debris until their
document is re-chunked, and their struck words until it is re-parsed first.

### One tokenizer, one embedder

`EMBEDDING_MODEL` names both the model whose tokenizer sizes a passage and
the model that will embed it. A passage sized by one tokenizer and embedded by
another is **silently truncated at embed time**, and a benchmark built on
truncated passages misreports its own coverage.

The budget is `EMBEDDING_MAX_TOKENS` less what the embedder adds, its prefix
and special tokens, so an embedded passage still fits the window.

`documents.oversized` counts passages above the budget. **It should always
read 0** — the chunker splits on the same budget it is counted against, so
anything above means the split did not happen.

There is deliberately **no character floor and no character ceiling**. A
character count is a different unit from the token budget, and being a
different unit is how a ceiling came to fire before the budget it was meant to
back up, discarding whole tables that were within it.

## Language, per passage

Detected on the **passage**, not inherited from its document.

A document can carry an English summary of a German report, plus a language
switcher in every link, and a document-wide label reads those passages with
the wrong pipeline. How many passages sit in a document of the other
language is on [Measurements](Measurements#chunking).

A table passage takes its document's language without detection: its
rendering is padding and terms rather than prose. `make chunk-revocabulary`
gives it its document's language too.

A passage too short to judge — under 40 characters of prose once web addresses
are stripped — takes its document's language, and gets `NULL` only when the
document has none either. That puts it **outside every topic model and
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
are consumed in order, so two identical rows take two different lines, and a
line one table took is no other table's in the same passage.

- A data row this passage **does not render** is dropped: it belongs to
  another piece of a table the chunker split, and keeping it would let the
  extractor describe a value with a row the passage never shows.
- Header rows are kept whether matched or not, and carry no line.
- A `row_header` cell does **not** make its row a header row. It marks the
  stub in the first column of an ordinary data row; reading it as a header
  leaves most of a table's cells with no row label, and so nothing quotable.

The chunker labels a passage `table` if **any** item in it is one, and
`CHUNKING_MERGE_PEERS` puts a table together with the prose around it — so a
passage can be both, and is then read twice: the cell reader for the grid, the
model for the rest. In a newly chunked table passage, a line of that prose
carries the finite-verb count of the sentences on it; a rendered row carries
0.

Otherwise a merged passage takes its first item's label, passing over `code`
and `document_index` items: it is labelled one of those only when every item
it was cut from is.

Most table passages carry text outside their grids, which is why both readers
run over one.

## Re-reading without re-chunking

**Re-chunking replaces what it changes.** A passage whose text, section path,
sentences and table cells come out the same keeps its id and everything
resting on it (since v0.3.6). Every other passage of the document is deleted,
which cascades to the facts drawn from it, the topic memberships it held, and
the questions resting on those facts.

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
