# What Is A Passage

A passage is a chunk of a document with every sentence numbered. It is the
unit that later stages work on: what gets embedded, what a fact is drawn
from, what a topic model is fitted over, and what a question is traced back
to. [Stage: Chunking](Stage-Chunking) describes how passages are cut.

## An example

A passage cut from a disciplinary regulation, under the heading trail
`Part 2 > Penalties`:

```
Clubs must pay a fine for each missed deadline. The fine is 500 EUR.
A second missed deadline doubles the fine.
```

Chunking stores the text, numbers its three sentences from 1 and records each
one's character offsets. A fact drawn from it says "sentence 2", and the
evidence span, "The fine is 500 EUR.", is resolved from the offsets. The
passage also stores its language (`en`), the pages it spans, one bounding box
per page and its content lemmas (`club`, `fine`, `deadline`, `EUR`).

## A citation is an index

Every sentence of every passage is numbered, with its character offsets. A
citation is either a sentence the passage has or one it does not, so it
cannot be approximately right. No similarity threshold decides a citation in
chunking or [extraction](Stage-Extraction).

A table has no sentences, so its rendered Markdown rows are numbered the same
way, and a table cell is citable by the same mechanism.

## What a passage carries

| Column | Holds |
|---|---|
| `id`, `doc_sha256` | Its own key, and the document it was cut from |
| `text` | The string every offset indexes into, tables rendered as Markdown |
| `sentences` | The numbered units, each with its character offsets and finite-verb count |
| `lemmas` | Content lemmas (nouns, proper nouns, adjectives): the topic vocabulary |
| `language` | Detected per passage. A table, or a passage too short to judge, takes its document's |
| `ordinal` | Its position in the document, from 1, without a gap |
| `section_path` | The heading trail, led by its chapter where the running heads name one, joined by ` > `. A heading holding ` > ` is written ` › ` |
| `block_type` | `text`, `table`, `list_item`, `formula`, `code` and others |
| `page_from`, `page_to` | The pages it spans |
| `bbox` | One bounding box per page, normalised to a top-left origin |
| `table_cells` | The cell grid, with header flags, positions and spans, and the rendered line each data cell sits on |
| `doc_item_refs` | The route back to the converted document |
| `embedding` | Its vector, written by extraction. NULL until then |
| `extract_status` | Extraction's queue column, with its error, claim time and trigger |
| `run_id`, `trace_id`, `span_id` | The run, trace and span that chunked it |

## Size

`EMBEDDING_MODEL` names both the model whose tokenizer sizes a passage and
the model that embeds it. A passage sized by one tokenizer and embedded by
another is silently truncated at embed time. The budget is
`EMBEDDING_MAX_TOKENS` less what the embedder adds.

`documents.oversized` counts passages above the budget and should read 0.
There is no character floor or ceiling.

## Language per passage

Language is detected on the passage, not inherited from its document. A
document can carry an English summary of a German report, and a document-wide
label would read those passages with the wrong pipeline. How many passages
sit in a document of the other language is on
[Measurements](Measurements#chunking).

A table passage takes its document's language without detection. A passage
under 40 characters of prose, once web addresses are stripped, takes its
document's language too, and gets `NULL` only when the document has none.
Such a passage is outside every topic model and question generation, because
the topic model is fitted per language. `GET /topics/fit` reports how many
there are, and the Topics page flags it.

## Sentences and the finite-verb count

One spaCy batch per language produces the numbered units. Each carries a
`predicates` count of its finite verbs. The count tells a sentence that
asserts something from a heading or caption, which is how extraction decides a
passage is not worth a model call. It is also what `not_atomic` counts to
decide that a statement carries exactly one claim. See
[The NLP Layer](The-NLP-Layer).

## Tables

A table is rendered into the passage text as Markdown rows, and the grid is
kept separately. A passage is labelled `table` if any item in it is one, and
`CHUNKING_MERGE_PEERS` can put a table together with the prose around it. Such
a passage is read twice: the cell reader for the grid, the model for the rest.
How rows are paired with lines is described in
[Stage: Chunking](Stage-Chunking#step-3-read-each-chunk-into-a-row).

## Re-reading without re-chunking

Re-chunking keeps a passage whose text, section path, sentences and table
cells come out the same, with everything resting on it. It deletes every other
passage of the document, with its facts, topic memberships and questions.

`make chunk-revocabulary` re-reads the language and lemmas of stored passages
in place, for every passage or for one document with `SHA=<sha>`. Sentence
offsets are left alone, because a fact cites a sentence by index. A passage
stored as read because no pipeline named its language goes back to `new` once
it has a language, unless a fact cites it, so `make extract-start` reads it.

## Reading passages

| Route | Answers |
|---|---|
| `GET /passages` | One page, narrowed by document, block type and a text search |
| `GET /passages/types` | The block types the corpus holds |
| `GET /passages/{id}` | One passage in full, with its cell grids and numbered sentences |

The Passages page shows the same data and also runs chunking.

## Next

- [Stage: Chunking](Stage-Chunking)
- [What Is A Fact](What-Is-A-Fact)
- [The NLP Layer](The-NLP-Layer)

---

*Authoritative source:
[`backend/preprocessing/chunking/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/chunking/README.md)*
