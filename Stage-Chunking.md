# Stage 3: Chunking

Cuts the converted document into passages and reads each one for its
language, the numbered units a fact may cite, and the vocabulary a topic model
is fitted over. For what a passage is, see
[What Is A Passage](What-Is-A-Passage).

Chunking reads the converted document from the `parsed` bucket, never the
PDF. Every later stage works on passages, and re-chunking deletes every
passage of a document that it cuts differently, with the facts, topic
memberships and questions resting on them.

A citation is an index, not a quote: a fact says "sentence 4", and the
evidence span is resolved from the stored offsets.

The neighbouring stages are [Ingestion](Stage-Ingestion) and
[Parsing](Stage-Parsing).

## What it does

One worker process, `chunk-worker`, runs
`python -m preprocessing.chunking.run --watch`. It claims the next document
whose `chunk_status` is `pending` with `FOR UPDATE SKIP LOCKED`. A worker
killed mid-document leaves its row `in_progress`, and the next run's sweep
fails any claim older than the lease; see
[The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable).
Passages arrive with `extract_status = 'new'`, so chunking does not start
extraction.

### Step 1: Cut

Docling's `HybridChunker` splits on the document's structure first and then
merges or divides by token count, using the tokenizer of `EMBEDDING_MODEL`.
`CHUNKING_MERGE_PEERS` decides whether undersized neighbours under one
heading are combined. Every block, tables included, is serialised into the
passage text as Markdown, because evidence must be a span of that text. A list item prints the marker
the document prints, and an item with none prints a dash: the serializer would
otherwise number it by its place in the group, a number the document never
printed.

A flattened list is nested again by its indents. An item whose left edge lies
more than half a line right of the item before it, in the same column and
page, nests under it, and is rendered indented four spaces per level. The converter
starts a new list on every page, so a list that opens on a later page right
where the one before it ends, with nothing between them, goes on at the
levels open there. Each page's indent is read off that page's own column
edge. A page that holds only the list's items has no such edge: it is read off
the nearest page of the same parity that has one, because facing pages mirror
their margins, and else off the page before, but never right of the list's
own leftmost item there. A page whose leftmost item lies further right than
that, and not where a level open before sits, restarts at level 0, as a list
of its own does.

A list keeps its lead-in. The chunker can close a chunk between a paragraph
ending in ":" and the list it introduces. The stage finds a chunk ending on
such a lead-in, followed under the same headings by a chunk that opens with a
list item, and then:

- Moves the lead-in into the list's chunk when both fit the token budget.
- Otherwise appends the lead-in to that chunk's heading trail, which
  extraction and question generation show the model.
- For a list longer than one chunk, or a lead-in followed by a sub-heading,
  appends it to the trail of every later chunk of the list.

A lead-in ends on ":" or the full-width "：". A list item ending on one stays
where it is and heads the list after it through the trail. A footnote the
converter attaches to a table or picture is written beneath it.

### Step 2: Number and count

The stage drops chunks holding only whitespace, numbers the rest from 1
without a gap and counts how many exceed the token budget (`oversized`).
Nothing is discarded on size. A document yielding no passages fails as
`NoPassages`.

### Step 3: Read each chunk into a row

Each row holds the stripped text (the string every offset indexes), the
heading trail, the block type, item references, one bounding box per page
spanned and the cell grid of every table.

**The heading trail starts in its own chapter.** The converter's heading tree
misses a chapter that opens on a decorative title, so the last heading of the
previous chapter would head every passage of the next. The stage therefore
reads the document's running heads and feet before the cut. It splits each
into fields and drops page numbers and any field printed on every page or on
one page only. What is left, printed on a run of pages and changing from one
run to the next, is the chapter label. A page printing only some of the
label's fields belongs to the chapter of the last page that printed one.
Heads that alternate between title and chapter name no chapters.

A page printing only single-page fields belongs to the chapter on both sides of
it when both print the same one. Otherwise it names a one-page chapter only
when its running item is laid out like those of multi-page chapters, and else
it is in no chapter. Beside a page printing a different single-page field it
names one only when each of the two pages holds a heading that says its own
field, as a run of one-page chapters does. Guide words repeat an entry and are
not set as a heading, so they name none.

A title naming the chapter is put before the chapter's first block, so the
chunker never merges across it, and the chapter's fields lead the trail.

**A heading the converter cut into words is joined.** Section headers of one
level that follow one another in reading order with no other block between them
are one heading when the second is on the first's line, right of it by no more
than eight line heights (a justified line's spaces). A header on the line
below, within two line heights and under the line it follows, goes on a heading
that already has two fragments on its line. A justified `Artikel 9 Haftung`
`des` `Kontoinhabers` over `bei Missbrauch` heads its passages whole, article
number first. A heading of one line under another is a sibling, and so is a
column's heading, which its own text follows.

**Debris is not passage text.** These move to the furniture layer before the
cut: a paragraph that is a running head or foot (a line that opens with the
foot's name and goes on, such as an imprint or contact line, stays); a
glossary's one-letter index divider; a paragraph that only repeats a heading
of the document, which gets a heading put before it; a page number (a bare
integer of up to four digits in the top or bottom tenth of its page, equal to
the page number plus the document's offset); and a body paragraph set where
the running items of three or more other pages sit. A value beside or under
its label, a price, a phone number and a date stay.

A trail segment with no letter or digit (an ellipsis) is dropped, and so is a
lone conjunction (`oder`, `or`) unless it is in capitals.

A table is rendered into the passage text as Markdown rows, and the grid is
kept separately, because the rendering loses header flags, positions and
spans. Each data row is paired with the rendered line that shows it, matched
**by position**: every value must sit at its own column index. A data row the
passage does not render belongs to another piece of a split table and is
dropped. A `row_header` cell does **not** make its row a header row. It marks
the stub in the first column of a data row.

### Step 4: Read the linguistic surface

The stage detects each passage's language on its own text and falls back to
the document's language when the passage is too short. A passage surely in a
language `NLP_MODELS` does not name is labelled `None` and stored as already
extracted, so extraction never reads it. The chunk log counts them. Once its
language is configured, such a passage goes back to `new` through `make
chunk-revocabulary` or a `make chunk-rerun` that keeps its row, unless a fact
cites it, and `make extract-start` reads it. A chunk ends where its
paragraphs or list items change language, a foreign one included. A table passage takes the
document's language without detection.

One spaCy batch per language then produces the numbered units a fact may cite
(sentences for prose, rendered lines for a table) and the content lemmas the
topic model is fitted over. Every passage is read for vocabulary.

Web addresses are excluded from lemmas, and so is any lemma without a letter
or of one character. In a language named in `NLP_CAPITALISED_NOUNS`, a
lower-case word tagged as a noun is dropped as foreign. See
[The NLP Layer](The-NLP-Layer).

### Step 5: Store

One transaction deletes the document's old passages, inserts the new ones,
writes `oversized` and sets the status, so a document never reads as chunked
while holding another run's passages.

An old passage that the new set repeats (same text, heading trail, sentences
and cell grid) is kept with its id, facts, topic memberships and embedding. A
re-chunk therefore rebuilds only the passages that changed. The delete of
every other old passage cascades to its facts and topic memberships.

### Step 6: Re-read stored passages

`make chunk-revocabulary` applies a change to how language or vocabulary is
read without re-chunking. It replaces `passages.language` and
`passages.lemmas` in place and moves `facts.language` with the passage each
fact opens on. Sentence offsets are left alone, because moving them would
point every citation at different text. A passage that goes from no language
to a configured one, with no fact citing it, goes back to `new` for `make
extract-start`.

```bash
make chunk-revocabulary            # every passage
make chunk-revocabulary SHA=<sha>  # one document
```

## spaCy

spaCy is used for sentence segmentation (its offsets are what every fact
cites), the finite-verb count per sentence (stored as `predicates`, which
tells a sentence that asserts something from a heading) and the content
lemmas. The medium models are required, because `de_core_news_sm` does not
tag a German modal as a finite verb. Both models must be in the image, and
nothing downloads one at run time.

## Inputs and outputs

The input is one claimed row of `documents` with `chunk_status = 'pending'`
and its object in the `parsed` bucket. [Extraction](Stage-Extraction),
[topic modelling](Stage-Topic-Modelling) and
[question generation](Stage-Question-Generation) read the output.

| Table | Holds |
|---|---|
| `passages` | The text, language, numbered units, lemmas, pages, heading trail, block type, item references, bounding boxes and table grids |
| `documents` | Only `oversized`, `chunk_status`, `chunk_error`, `chunk_claimed_at` and `chunk_trigger` |

| Route | Answers |
|---|---|
| `GET /chunking/status` | The queue depth, and whether a worker is on it |
| `POST /chunking/{action}` | `start`, `stop`, `retry`, `rerun`, `reclaim` |
| `GET\|POST /chunking/{scope}/{value}/…` | The same, narrowed to one document |
| `GET /passages` | One page of passages, narrowed by document, block type and a text search |
| `GET /passages/types` | The block types the corpus holds |
| `GET /passages/{passage_id}` | One passage in full |

```bash
make chunk-start
make chunk                           # drain here, in the foreground
make chunk-status
make chunk-stop
make chunk-retry
make chunk-rerun CONFIRM=<database>  # takes the facts of every passage that changes
make chunk-rerun SHA=<sha256>        # narrowed to one document
```

`make chunk` drains the whole queue on the host, for developing the stage,
and refuses while `chunk-worker` runs. The container workers build the
dataset; see [The Queue Model](The-Queue-Model#running-a-drain-on-the-host).

## Configuration

Values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).

| Setting | What it does |
|---|---|
| `EMBEDDING_MODEL` | The model whose tokenizer sizes a passage and that embeds it |
| `EMBEDDING_MAX_TOKENS` | The model's context window. The chunker cuts a passage to it less the tokens the embedder adds, so an embedded passage fits. Larger silently truncates at embed time. At least 64: a lower value is refused |
| `CHUNKING_MERGE_PEERS` | Whether undersized neighbours under one heading are combined. Off leaves one-line passages |
| `NLP_MODELS` | `language:model` pairs: the spaCy pipeline per language and the languages the detector may answer with. Both models must be in the image |
| `NLP_DEFAULT_LANGUAGE` | The pipeline for a passage whose language neither it nor its document gives. Must be a language `NLP_MODELS` names |
| `NLP_CAPITALISED_NOUNS` | Languages that write every noun with a capital. May be empty |

There is no character floor or ceiling, because a character count is a
different unit from the token budget.

## Limits

- A re-chunk deletes every passage of the document that it does not repeat
  exactly, with the facts, memberships and questions resting on them.
- `oversized` should read 0. Above 0 means those passages will be truncated
  when embedded.
- A passage too short to detect a language for, in a document with none, gets
  `NULL`, which puts it outside every topic model and question generation.
- `make chunk-revocabulary` moves the language label only, so a re-chunk is
  what makes extraction skip a passage already stored in a language
  `NLP_MODELS` does not name.
- `start` and `rerun` skip a document parsing has not finished. The guard is
  `ChunkQueue.ready`.
- `revocabulary` does not renumber sentences. A change to sentence splitting
  reaches the corpus only through a re-chunk.
- Across a column or page break no list level opens. A page of outer items
  alone at one indent, set further right than the page before, with no page
  of its parity holding a block to read the edge off, is read as sub-items of
  the open level: its geometry is the same as theirs.
- A lead-in set as a heading reaches no passage when sub-headings of its own
  level follow it.
- A lead-in that cannot travel with its list is repeated as a heading: it
  becomes the last segment of the `section_path` of the list passage and
  every later passage of the list. A lead-in that does not end in a colon is
  not carried.
- A contact line of the foot's name and a bare phone number
  (`Musterbank AG | 0800 123 456`) is dropped as a foot. A labelled field
  (`Kundenservice: 0800 123 456`) stays.
- A heading that holds ` > ` is spelled ` › ` in `section_path` and written
  back as printed by `headings_of`. A passage stored before this keeps its old
  path until its document is chunked again.
- Text set inside a picture reaches no passage. See
  [docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-140-text-a-converter-nests-in-a-picture-reaches-no-passage).
- A chapter is only as good as its running heads. Heads that return out of
  order, differ on every page, or sit beside guide words name no chapter, and
  their passages keep the unprefixed trail.
- Two columns' headings that follow each other with nothing between them are
  not told apart from the fragments of one line.
- A sentence cut at a page or column break is joined back when the next
  paragraph opens in lower case, or when the tagger reads the first block as
  ending on an article, preposition, conjunction or auxiliary and the second
  as opening with a noun or a figure.
- A release's chunking reaches stored passages only through
  `make chunk-rerun`, which takes their facts with it.

---

*Authoritative source:
[`backend/preprocessing/chunking/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/chunking/README.md)*
