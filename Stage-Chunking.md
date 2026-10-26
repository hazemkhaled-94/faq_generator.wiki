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

## Changed in v0.4.4

What v0.4.4 changed. Each defect and what the fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#fixed-in-v044-parsing-and-chunking).
All of it reaches stored passages only through `make chunk-rerun`.

| Where | What changed |
|---|---|
| Page numbers | A lone integer is a page number only in the top or bottom tenth of its page, and, where the running page numbers show an offset, only when it equals its page's number plus that offset; where they show none, not right after a block ending on a lead-in's colon. A value beside or under its label stays |
| Sentences | A rest opening in capitals is joined across a page or column break too, where the language's tagger reads the first block as ending on an article, a preposition, a conjunction or an auxiliary and the second as opening with a noun (a proper noun only, in a language `NLP_CAPITALISED_NOUNS` does not name). Sentences end where they do after abbreviations: `incl. VAT` and `Mo.–Fr. 8–18 Uhr` are one sentence |
| Debris | A paragraph is furniture only when it is a running head or foot, page numbers allowed after it; a line that opens with the foot's name and goes on, an imprint or a contact line, stays |
| Chapters | The chapter's own heading is matched to its running head on letters and digits, either holding the other, so `B. Geschäftskunden` under `B Geschäftskunden` opens its chapter where it stands |
| Lead-ins | A list item ending on a colon, as a page join leaves one, heads the list after it through the trail |
| Trails | A heading holding ` > ` is written ` › ` in `section_path` and read back as printed, so no reader splits it |
| Pictures | A footnote the converter attaches to a picture is written beneath its caption, as a table's is |
| Languages | A chunk also ends where its list items change language, so a bilingual list is not one passage read as one language |

## Changed in v0.3.0

What v0.3.0 changed. Each defect and what the fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
All of it reaches stored passages only through `make chunk-rerun`.

| Where | What changed |
|---|---|
| Chapters | A field a running foot prints on one page names a chapter of one page when the foot is laid out as the feet naming longer chapters, and no page beside it prints a field of its own, so guide words still name none |
| Chapters | A label set in a tracked font (`Sav ings ac counts`) takes the spaces the body puts in the same words, keeping its own letters and case |
| Lead-ins | A lead-in followed by a sub-heading travels into the chunk the sub-heading opens and heads each later list under a heading below it, until a heading at its own depth. A full-width colon counts |
| Sentences | A paragraph or list item a page or column break cut mid-sentence takes the paragraph that finishes it, opening in lower case on the next page or column |
| Debris | A paragraph that only repeats a running field or a heading of its document heads the passage after it; a paragraph with a page number's shape - a bare integer, framed at most by dashes or brackets - is dropped, while a price, a rate, a phone number or a date with no letter stays (since v0.3.2); an elision mark such as `(…)` stays |
| Index letters | Read from the headings the converter made of some of them as well as from its paragraphs; the longest run in order is the index, so one stray letter no longer keeps them all |
| Lists | An item printed indented under the one before it nests under it, and is rendered indented, as a list the converter nested itself is |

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

**A list keeps its lead-in.** Since v0.2.2. The chunker closes a chunk
wherever the budget runs out, which can fall between a paragraph ending in
":" and the list it introduces — and every item of that list then reads as a
rule of its own, without its condition. Where a chunk ends on such a lead-in
and the next, under the same headings, opens with a list item:

- the lead-in **moves into the list's passage** when the two fit the budget
  together, measured as the chunker measures;
- otherwise it is **appended to that passage's heading trail**, which
  extraction and question generation both show the model.

A list longer than one passage carries its lead-in on: every later passage,
under the same headings, that opens with a list item and follows one ending
on a list item has the lead-in appended to its trail, wherever the lead-in
itself was kept. So an item three passages down still reads under the
condition that introduces it.

A lead-in followed by a sub-heading introduces what the sub-heading opens: it
moves into that passage the same way, and heads every later passage that opens
with a list item under a heading below its own, until a heading at or above
its own depth ends what it introduces.

Since v0.4.4 a list item ending on a colon, as a page join leaves
`bestehen, wenn:` at the end of a list, is a lead-in too: it stays where it is
and heads the list after it through the trail. A lead-in the converter labels
a heading is not read as a paragraph: with flat heading levels nothing says
where its scope ends.

**Since v0.3.32, a table keeps its footnote and its lead-in.** A footnote the converter attached to a table (*1) Alle Entgelte inkl. MwSt.*) is written beneath the table in its passage, unless it sits outside the body layer or is the table's caption already. A lead-in ending in a colon that introduces a table travels with every piece of it, as a list's does. Text the converter nests inside a picture (diagram labels, logos, banner text) is not written into passages: on the football PDFs it was mostly labels and page numbers. Since v0.4.4 a footnote the converter attaches to a picture, an offer's conditions under a banner, is written beneath its caption, as a table's is.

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

**The heading trail starts in its own chapter.** Since v0.2.2. Docling's
heading tree misses a chapter that opens on a decorative title, so the last
numbered heading of one chapter used to head every passage of the next. The
page's running heads and feet name the chapter, so they are read first, from
the document's own `page_header` and `page_footer` items:

- each is split into fields — on its bars when it has any, otherwise on tabs
  and runs of spaces;
- page numbers are dropped, and so are fields printed on every page that
  prints any (the title, the edition) and fields printed on a single page;
- what is left, printed on a run of pages and changing from one run to the
  next, is the **chapter label**.

A page printing only the title is in the chapter of the page before it, and
so is a page printing only part of that chapter's label after pages printing
all of it — its number without its title. A page printing only single-page
fields is in the chapter printed either side of it when both sides print the
same one, as a facing page is; otherwise it
is in none, and its passages keep the trail Docling's heading tree gives. If
a field comes back after another took over, as on pages whose
heads alternate between title and chapter, the heads name no chapter at all.

Each chapter then starts with an **empty heading trail**, never merged with
the passage before it, and its label leads every trail in it. A document
with no running head or foot keeps the trail Docling's heading tree gives.

**Debris is not passage text.** Since v0.2.2 these are dropped too:

- a paragraph that is one of the document's own running heads or feet, field
  for field with page numbers allowed after it — Docling reading furniture as
  body text. Since v0.4.4 a line that opens with the foot's name and goes on,
  an imprint or a contact line, stays;
- a paragraph of one letter followed by text starting with that letter — a
  glossary's index divider — where the document holds two or more such
  letters, each after the one before in code-point order once case is
  folded. A lone letter followed by anything else, such as an energy class,
  is content and stays, and so is every such letter of a document holding
  only one, or whose letters repeat or run backwards;
- a trail segment with no letter or digit, such as an ellipsis, and one that
  is a lone conjunction, unless it is written in capitals.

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
As in a chunking run, a table passage takes its document's language without
detection.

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
make chunk                           # drain here, in the foreground
make chunk-status
make chunk-stop
make chunk-retry
make chunk-rerun CONFIRM=<database>  # takes the facts of every passage that changes
make chunk-revocabulary              # the side door
make chunk-rerun SHA=<sha256>        # any of them but chunk, narrowed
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
| **spaCy** | Sentence boundaries, the finite-verb count, the content lemmas, and whether a heading trail segment is a lone conjunction |
| **SQLAlchemy** | The queue, the transactional passage replacement, the listings |
| **boto3** | Reads the `parsed` bucket. Writes nothing |

spaCy's four uses here, and the three deliberate choices inside the
vocabulary rule, are in [The NLP Layer](The-NLP-Layer).

## Known edges

- **A re-chunk replaces only what it changes.** Since v0.3.6 a passage whose
  text, section path, sentences and table cells come out the same keeps its
  id, its facts, its topic memberships and the questions on them. Every other
  passage of the document is deleted, which cascades to the facts drawn from
  it, the memberships it held and the questions resting on those facts.
- **`oversized` should always read 0.** Anything above means the chunker's
  split did not happen and those passages will be truncated when embedded.
- **A passage too short to detect a language for, in a document with none,
  gets `NULL`**, which puts it outside every topic model and outside question
  generation. That is intended.
- **A lead-in that cannot travel with its list is repeated as a heading.**
  When the two do not fit one budget, the lead-in stays at the end of the
  passage before and becomes the last segment of the list passage's
  `section_path`, and of every later passage of the same list. A lead-in
  that does not end in ":", or one split across two chunks, is not carried.
- **A chapter is only as good as its running heads.** One whose opening
  pages print none stays in the chapter before until its first page that
  does. Heads that come back out of order, or differ on every page, name no
  chapter, and those passages keep the trail Docling's heading tree gives.
  A page printing part of its chapter's label stays in that chapter only
  after pages printing all of it, and the rule reads only the fields: a
  chapter's opening page printing just *Part 1*, after pages printing
  *Part 1* and *Chapter A*, is filed into the chapter before, and the one it
  opens starts on the page after it.
- **An index letter out of order stays as text.** Since v0.3.0 the longest
  run of the document's index letters in code-point order is its index, and
  a letter outside the run stays as text — a stray one the page hides, or a
  letter an index whose language files it outside code-point order puts
  there, as Swedish files *Å* before *Ä*.
- **A running foot is recognised by the document's own.** One the converter
  read as body text is dropped only when it repeats one the document prints
  as furniture. Another document's foot printed over a page is kept as text.
  A contact line of the foot's name and a bare number, `Musterbank AG | 0800
  123 456`, reads as the foot with a page number and is dropped; one with a
  labelled field, `Kundenservice: 0800 123 456`, stays.
- **A lead-in set as a heading reaches no passage when sub-headings of its
  own level follow it.** The chunker replaces it with the next heading.
- **A list item heavy with another language's words can cut its list.** A
  German item of product names (`Premium Card mit Cashback, Travel Insurance
  und Priority Pass Lounge Access`) detects surely as English and ends the
  chunk around it.
- **A lone conjunction is told by the language's pipeline.** In a language
  `NLP_MODELS` names no pipeline for, only a segment with no letter or digit
  leaves the trail.
- **Text an illustration prints is passage text.** A diagram whose labels
  are real text, rather than part of the image, is read as body text, and
  the chunker keeps all body text. Since v0.3.0 the parser drops text the PDF
  clips out of view, and since v0.3.6 a clipped character counts as shown only
  where the visible page has the same character in the same place, so a label
  hidden over visible text goes too; a label printed in view is still kept. See
  [docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#signal-diagram-labels-become-passage-text).
- **A release's chunking reaches stored passages only through a re-chunk.**
  The lead-ins, the chapter-led trails, the nested lists and the dropped
  debris are written when a document is cut, so a corpus chunked earlier
  keeps its old passages until `make chunk-rerun`, which takes their facts
  with it.
- **`revocabulary` does not renumber sentences.** A change to how sentences
  are split reaches the corpus only through a re-chunk.

## Next

- [Stage: Extraction](Stage-Extraction)
- [What Is A Passage](What-Is-A-Passage)
- [The NLP Layer](The-NLP-Layer)

---

*Authoritative source:
[`backend/preprocessing/chunking/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/chunking/README.md)*
