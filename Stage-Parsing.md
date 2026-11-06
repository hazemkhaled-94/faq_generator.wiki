# Stage 2: Parsing

Turns the uploaded PDF into a structured document: headings in a hierarchy,
tables as cell grids, text in reading order. It is the expensive stage, so it
runs in a worker, one document at a time, off a queue.

The converted document is stored before anything reads values from it, so
the two refusals in Step 7 fire after the object exists. A re-parse is stored
only after they pass, so a refused one leaves the earlier converted document
in place.

Parsing does not start the next stage. A re-parse leaves the old passages
standing, so chunking must be redone.

The neighbouring stages are [Ingestion](Stage-Ingestion) and
[Chunking](Stage-Chunking).

## What it does

One worker process, `parse-worker`, runs
`python -m preprocessing.parsing.run --watch`. It claims the next document
whose `parse_status` is `pending` with `FOR UPDATE SKIP LOCKED`. A worker
killed mid-document leaves its row `in_progress`, and the next run's sweep
fails any claim older than the shared lease; see
[The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable).

The worker reads Docling's weights from the `models` volume, which
`make docling-weights` fills, and never reaches the Hugging Face hub.

### Step 1: Dispatch on the media type

`PipelineRegistry` picks the pipeline for the media type ingestion detected.
An unhandled type fails the document with the list of handled types.

### Step 2: Decide whether the document is scanned

A document is scanned when `char_count / page_count` is below
`PARSING_OCR_CHAR_THRESHOLD`, or when it has no counts. OCR is not
implemented, so a scanned document is refused here.

A digital PDF page with at most `PARSING_OCR_CHAR_THRESHOLD` characters and a
picture over at least half of it is image-only. The document is parsed for
its text pages, and the page is named in a warning, in the `image-only-pages`
metadata and in `documents.parse_error`, which `make parse-status` shows.

### Step 3: Convert

A document longer than `PARSING_MAX_PAGES` is refused before conversion. The
pipeline counts the pages with pymupdf and fails the row, naming the count
and the setting. `make parse-retry` returns refused documents to the queue.

A document too long for the worker's 4 GB ends the container with the claim
held. Measured offline, a conversion needs 1.5 GB at 35 pages, 2.0 GB at 70,
2.4 GB at 139 and 4.9 GB at 278, so the shipped limit of 180 needs about
3.1 GB. Raise the limit together with the worker's memory limit in
`compose.yaml`.

Docling accepts PDF only, with heading hierarchy and table structure on and
OCR off. Any failure becomes a `ConversionFailed` carrying the exception's
type and message. When `PARSING_TIMEOUT_SECONDS` runs out, Docling returns
the finished pages without raising, and a conversion that did not end in
success is failed and not stored.

### Step 4: Remove struck and hidden words, then repair the text

The converter ignores a line drawn through a word. The stage rereads the
source with pymupdf and removes every word a stroke deletes. A stroke
qualifies when it:

- is horizontal and longer than 2 pt
- covers at least 60% of the width of a run of letters or digits, or 50% of
  a punctuation mark, so a stroke through "six" in "six/eight" leaves "eight"
- sits between 0.15 and 0.55 times the font size above the word's baseline,
  which is through the x-height in any colour

An underline, a table rule and the frame of a highlight are not strikes.
Struck words are removed from every text item, its `orig` and every table
cell. An item left with no text moves to the `invisible` content layer.

Text a clip path hides, such as a diagram's label layer, is removed the same
way, and so is text no reader sees (transparent, under 2 points, or white
with nothing under it). It is dropped only on a page whose other text paints
ink, so a scan's OCR layer stays. The count of dropped characters is noted in
`documents.parse_error` and the metadata `hidden-characters`.

The stage then reads the source again for numbered paragraphs. Regulations
print each paragraph's number (`8.01`) in a column beside it, and the converter
reads it after the paragraph, so the item ends on its own number and the next
sentence opens on it. A dotted number that closes an item's text and that the
page prints left of every other word in the item's box goes to the front of the
item, in the text and in `orig`. A number at the end of the printed line, a
reference, stays. Only a dotted number is read: a paragraph numbered `12.` or
`(a)` in the margin is not moved.

Every string is then rewritten, in the text items and the table grid. The
rewrite composes to NFC, spells ligatures as letters, rejoins words the page
broke at a hyphen (except before a word that completes a hanging hyphen, as
in `Zoll- und Steuerrecht`), drops control and format characters, and folds
every other kind of space to U+0020.

Tables the converter broke are then joined, reading the grid and the case,
never a word. A table with no header row that follows a table of its width,
on the same page or the next, is that table's rest. Its footnotes, which the
page prints under the table's end, and the captions the table does not
already have, become the table's. A row with no label
whose cell continues in lower case joins the row above. A second tier of one
service under an empty label is a known fault.

### Step 5: Store the converted document

The converter's exported dictionary is stored as one JSON object in the
`parsed` bucket, keyed by the source digest, with the digest and the Docling
version as metadata. A re-parse overwrites it only after Step 7 passes.

### Step 6: Read the values the row holds

`DocumentAnalyser` renders the body as text (tables included, running
headers and footers excluded), finds the title, detects the language and
hashes the body with whitespace collapsed and case folded. A conversion with
no body text fails as `EmptyDocument`. A language that `NLP_MODELS` does not
name fails as `UnconfiguredLanguage`.

The title is the first heading when it heads the document, else the cover,
else the running head every page prints. A title another document holds
takes the next candidate, as `Title - Next`. Two-column pages where the
converter joined a line of each column are named in the object's
`interleaved-pages` metadata. Nothing is reordered.

### Step 7: Two refusals after the fact

A conversion whose low score is under `PARSING_MIN_CONFIDENCE` fails. The low
score is Docling's: each page's 5% quantile of its component scores, averaged
over the pages, so one garbled page among many is averaged away. Every page
whose own low score is under the floor is named in `documents.parse_error`
and in the object's `low-confidence-pages` metadata.

A document whose `content_sha256` another document holds fails too, which
catches the same report released as a second PDF. The failed copy's digest is
not written, so every later copy fails against the one that parsed.

The digest is taken over the mended text, so after a change to the mend,
`make parse-rerun` writes every digest anew. A new document that fails either
refusal leaves a converted object in the
`parsed` bucket with no row, collected when the document is deleted.

## Inputs and outputs

The input is one claimed row of `documents` with `parse_status = 'pending'`
and its object in the `documents` bucket. The stage writes only the `title`,
`language`, `content_sha256`, `parse_confidence*`, `parse_run_id`,
`parse_trace_id`, `parse_span_id`, `parse_status`, `parse_error`,
`parse_claimed_at` and `parse_trigger` columns on `documents`. The converted
document goes to `parsed` at
`{database}/{sha[0:2]}/{sha[2:4]}/{sha}.json`.

| Route | Answers |
|---|---|
| `GET /parsing/status` | The queue depth, and whether a worker is on it |
| `POST /parsing/{action}` | `start`, `stop`, `retry`, `rerun`, `reclaim`. A whole-stage `rerun` or `reclaim` needs `?confirm=true` |
| `GET\|POST /parsing/{scope}/{value}/…` | The same, narrowed to one document |

```bash
make parse-start              # queue every document never asked for
make parse                    # drain the queue here, in the foreground
make parse-status
make parse-stop
make parse-retry
make parse-rerun CONFIRM=<database>
make parse-start SHA=<sha256> # any of them but parse, narrowed
```

`make parse` drains the whole queue on the host, for developing the stage,
and refuses while `parse-worker` runs; see
[The Queue Model](The-Queue-Model#running-a-drain-on-the-host).

## Configuration

Values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).

| Setting | What it does |
|---|---|
| `PARSING_OCR_CHAR_THRESHOLD` | Characters per page below which a document is scanned and refused. Also the most text an image-only page may hold |
| `PARSING_MIN_CONFIDENCE` | Lowest low score a conversion may carry, in [0, 1]: Docling's, averaged over the pages. Measured scores are on [Measurements](Measurements#parsing) |
| `PARSING_TABLE_MODE` | TableFormer mode, `fast` or `accurate`. Any other value is refused when the pipeline is built |
| `PARSING_HEADING_HIERARCHY` | Whether the converter rebuilds the heading tree. Off, every section header comes back at level one |
| `PARSING_TIMEOUT_SECONDS` | Longest one conversion may run. Also the longest an upload may spend reading a PDF's text. Keep it well above an ordinary document on the slowest hardware |
| `PARSING_MAX_PAGES` | Longest document converted, in pages; 0 for any. A longer one is refused before conversion and at upload, naming this setting |
| `DOCLING_ARTIFACTS_PATH` | Where Docling's weights are. A real path or absent: an empty value resolves to the working directory and every conversion fails |

Docling uses its own `docling-parse` backend, and `enforce_same_font` is
**off**: on, a text cell is cut wherever the font changes.

## Limits

- A re-parse does not re-chunk. Redo chunking after it.
- A duplicate by content stays `failed` until it is deleted.
- Only a drawn strike is read. A strikeout annotation, a font strike or a
  line that is not horizontal is kept as text.
- A struck word is removed without a record in the converted document.

---

*Authoritative source:
[`backend/preprocessing/parsing/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/parsing/README.md)*
