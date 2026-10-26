# Stage 2: Parsing

Turns the uploaded PDF into a structured document: headings in a hierarchy,
tables as cell grids, text in reading order.

**This is the expensive stage.** Converting a PDF means running layout and
table-structure models over every page, and on CPU that is minutes per
document. So it runs in a worker, one document at a time, claimed off a queue
— never in the process serving JSON, where a conversion would hold a request
until it finished.

## The order of operations is the thing worth knowing

The converted document is written to its bucket **before** anything reads
values out of it, because a bug in the reading should not mean paying for the
conversion twice.

Two of the refusals therefore fire **after** the object exists, and leave a
new document's converted form with no row pointing at it. A re-parse is
written only after them, so a refused one leaves the earlier converted
document, which the standing passages were cut from, in place.

## Nothing it does starts the next stage

A row arrives `new` and no worker looks at a `new` row.

Completing deliberately writes **neither** `page_count`, which is ingestion's
column, **nor** `chunk_status`, which is chunking's — so a re-parse leaves the
old passages standing until somebody asks for them to be rebuilt.

## Changed in v0.4.4

What v0.4.4 changed. Each defect and what the fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#fixed-in-v044-parsing-and-chunking).
It reaches stored documents only through `make parse-rerun`.

| Pass | What changed |
|---|---|
| Docling | The image's lock now pins Docling 2.137.0, the version `poetry.lock` holds, where it held 2.132.0, so a document the container worker parses can come out differently from one parsed before |
| The mend | Every format character is dropped (zero-width marks, bidi marks and isolates), and a C1 control is read as the cp1252 character it stands for (`U+0096` as an en dash), so a quote of an isolated phone number matches its passage |
| Tables | A label wrapped over three lines joins line by line, each tail onto the nearest row still standing |
| Scanned pages | A page holding no more than `PARSING_OCR_CHAR_THRESHOLD` characters, a merge tool's `Seite 2 von 3` among them, under pictures covering half of it, is named as image-only like an unstamped one |

## Changed in v0.3.0

What v0.3.0 changed after Docling converts a PDF. Each defect and what the
fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
It reaches stored documents only through `make parse-rerun`.

| Pass | What changed |
|---|---|
| Strike-through | Only the struck letters of a word go, read per character; a bracket or comma printed beside a deletion stays; a struck word is matched however the converter spelled its apostrophe or dash |
| Hidden text | Text the page clips out of view is dropped; an OCR layer drawn invisible is kept |
| Ordinals | A raised ordinal suffix printed after a number joins it, so the text reads `1st` where the converter wrote `1 st` |
| Tables | A table with no header row, right after a table of its width on the same page or the next (a picture between them allowed), joins it as its rest. A row with no label, a cell of which goes on in lower case under a cell ending no sentence, rejoins the row above; a label alone on a row joins the label below it that opens in lower case |

## The shape of a run

One worker process, `parse-worker`, running
`python -m preprocessing.parsing.run --watch`. It claims the next document
whose `parse_status` is `pending` with `FOR UPDATE SKIP LOCKED`.

A worker killed mid-document leaves its row `in_progress` with a timestamp.
The next run's sweep fails any claim older than the lease every stage shares
— see [The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable)
— with *"the worker did not finish"*.

The worker sits on the internal `parsing` network, which holds only
Postgres, the S3 gateway and Phoenix, with the Hugging Face hub offline:
Docling's weights are read from the `models` volume, never fetched.

## Step 1 — Dispatch on the media type

`PipelineRegistry` picks the pipeline that owns that format. A type no
pipeline handles fails the document **with the list of types that are
handled**, which is what says `ALLOWED_MIME_TYPES` has drifted from the
registry.

## Step 2 — Decide whether the document is scanned

```
char_count / page_count < PARSING_OCR_CHAR_THRESHOLD
```

Read from counts ingestion already took, so it costs nothing. A document with
no counts at all counts as scanned.

**OCR is not implemented**, so a scanned document is refused *here*, where the
reason is still known, rather than as "no extractable body text" three steps
later.

## Step 3 — Convert

Docling, built to accept PDF and no other input format, with heading
hierarchy and table structure both on and OCR off.

Any failure becomes a `ConversionFailed` carrying the exception's type and
message. `PARSING_TIMEOUT_SECONDS` is passed to Docling as its own document
timeout. When it runs out, or a page cannot be parsed, Docling returns only
the finished pages **without raising**; a conversion that did not end in
success is failed with Docling's errors rather than stored as the whole
document.

## Step 4 — Remove struck-through words, then repair the text

**Since v0.2.2, a word the page strikes through is removed.** A PDF can mark
a deletion with nothing but a line drawn through the word: no annotation, no
font flag, no colour. Docling keeps the word, so *"a limit of 500 1,000 EUR"*
reached a passage where the page shows only *1,000 EUR*, and a deleted rule
read as a current one.

So the source is read again with pymupdf, and every word a stroke runs
through is found. A stroke qualifies when it:

- is **horizontal** — a line of a stroked path made of nothing but level
  lines, or a filled bar — and longer than 2 pt
- covers **at least 60%** of a run of letters or digits within the word, or
  50% of a punctuation mark. Only the struck segments go, so a stroke through
  *six* in *six/eight* leaves the rest of the word standing
- runs **through the x-height**: between 0.15 and 0.55 × the font size above
  the word's baseline, in any colour

One path may draw many strokes, so each of its lines, and each rectangle of
a filled path made of rectangles alone, is read as a stroke of its own. A
path striking two words of a line keeps the word between them, and one
striking a word on each of two lines strikes both.

So an underline, a table rule and the frame of a highlight remove nothing.
The struck words come out of every text item and its `orig`, **section
headers included**, and out of every table cell. An item left with no text
moves to Docling's invisible layer but keeps its place, so a struck heading
heads nothing and no other item's reference moves.

A page that strikes nothing is never touched. A source pymupdf cannot open,
or a page the two readers measure at different sizes, is left as converted,
with a warning. A document parsed before v0.2.2 keeps its struck words until
it is re-parsed and then re-chunked.

Then, before anything reads it, every string is rewritten:

- compose to **NFC**
- **rejoin words the page broke across two lines** — both the soft-hyphen
  spelling and a real hyphen before a lower-case continuation, *unless a word
  that completes a hanging hyphen follows* (`und`, `als`, `noch`, `bis`,
  `vs.` and their kin), because `Zoll- und Steuerrecht` is not a broken word.
  Since v0.3.2 the same mend runs again after a table cell or a page is
  joined, where the halves of a word first meet, and its completing words are
  a per-language table (`JOINING` in `backend/nlp/text.py`)
- drop control characters and every format character (zero-width marks, bidi
  marks and isolates), and read a C1 control as the cp1252 character it
  stands for, `U+0096` as an en dash, dropping the five it leaves unassigned
  (v0.4.4)
- fold every other kind of space to U+0020

It runs on the text items **and** on the table grid, because a passage's text
comes from the first and its `table_cells` from the second.

**Why this matters is downstream.** A character a model cannot reproduce is
one no quote of it can match, and the evidence gate reports that as the model
inventing a quote.

**Since v0.3.31, a hyphen a font draws as U+00AD is kept.** A font that maps its hyphen glyph to the soft-hyphen code turned *3-5 Werktage* into *35 Werktage*; U+00AD is now spelled `-` before a space, a digit or a capital and dropped everywhere else (a soft hyphen inside a word, in any script, and one after a hyphen). In a table, a label alone on a row joins the row below only when it ends on a word that cannot end a label (an article, preposition or conjunction, from a per-language table) or exactly one lower-case-labelled row with data follows, so a group row such as *Cards* over *debit card* and *credit card* stays its own row; a label-only row that opens in lower case, or closes the bracket the label above left open, joins that label, so a wrapped label's tail is not glued to the next row.

## Step 5 — Store the converted document

The converter's own exported dictionary, into the `parsed` bucket, keyed by
the source digest, carrying the digest and the Docling version that
converted it as its metadata. Re-parsing **overwrites** rather than
accumulating versions, but only once Step 7 has passed.

This is what chunking reads: **re-chunking never re-parses.**

## Step 6 — Read the handful of values the row holds

`DocumentAnalyser` renders the body as text — which **includes table values**
and **excludes running headers and footers** — finds the title, detects the
language, and hashes the body with whitespace collapsed and case folded.

A conversion with no body text fails as `EmptyDocument`.

**Out:** `title`, `language`, `content_sha256`, `parse_confidence`,
`parse_confidence_low`.

## Step 7 — Two refusals after the fact

**Low confidence.** A conversion whose **lower-bound** confidence is under
`PARSING_MIN_CONFIDENCE` fails. The lower bound rather than the mean, because
it is the figure that says how bad the worst of the document is.

**Duplicate by content.** A document whose `content_sha256` another document
already holds fails. Ingestion catches a file uploaded twice by its **bytes**;
the same report released as a second PDF has different bytes and the same
text, and is only knowable here.

`content_sha256` is deliberately **not written** on the copy that fails, so
the copy that parsed keeps the text and every later copy fails against that
one.

Both run after Step 5, so a new document failing either leaves a converted
form in the `parsed` bucket with no row pointing at it. It is collected when
the document is deleted. A re-parse failing either leaves the earlier
converted form untouched.

## Inputs and outputs

**In:** one claimed row of `documents` where `parse_status = 'pending'`, and
the object it names in the `documents` bucket.

**Written, in PostgreSQL:** on `documents` — `title`, `language`,
`content_sha256`, `parse_confidence`, `parse_confidence_low`, the run, trace
and span that parsed it (`parse_run_id`, `parse_trace_id`, `parse_span_id`),
the `parse_status` / `parse_error` / `parse_claimed_at` triple, and the
`parse_trigger` its verbs set. **Nothing else.**

**Written, in SeaweedFS:**

| Bucket | Key | Holds |
|---|---|---|
| `parsed` | `{sha[0:2]}/{sha[2:4]}/{sha}.json` | the converted document, regenerable from the uploaded bytes |

**Read by:** [chunking](Stage-Chunking), which reads the object in `parsed`
and never the original PDF.

## Routes and commands

| Route | What it answers |
|---|---|
| `GET /parsing/status` | The queue depth, and whether a worker is on it |
| `POST /parsing/{action}` | `start`, `stop`, `retry`, `rerun`, `reclaim` |
| `GET\|POST /parsing/document/{sha}/…` | The same, narrowed to one document |

```bash
make parse-start              # queue every document never asked for
make parse                    # drain the queue here, in the foreground
make parse-status
make parse-stop
make parse-retry
make parse-rerun CONFIRM=<database>
make parse-start SHA=<sha256> # any of them but parse, narrowed
```

`make parse` takes no `SHA`: it drains the whole queue on the host, for
developing the stage, and refuses while `parse-worker` runs. The dataset is
built by the container workers, on the image's library lock, and each parsed
object records the Docling version that converted it; see
[The Queue Model](The-Queue-Model#running-a-drain-on-your-host).

## Configuration

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).

| Setting | What it does |
|---|---|
| `PARSING_OCR_CHAR_THRESHOLD` | Characters per page below which a document is treated as scanned and refused, and since v0.4.4 the most a page under pictures covering half of it may hold and still be named as image-only. Also the switch OCR will read when it is added |
| `PARSING_MIN_CONFIDENCE` | Lowest lower-bound confidence a conversion may carry and be kept, in [0, 1]. The lower bounds the measured run saw are on [Measurements](Measurements#parsing) |
| `PARSING_TABLE_MODE` | TableFormer mode: `fast` or `accurate`. Anything else is refused when the pipeline is constructed |
| `PARSING_HEADING_HIERARCHY` | Whether the converter rebuilds the heading tree. Off, every section header comes back at level one. Turning it on also turns on `generate_parsed_pages`, which the hierarchy reads font style from |
| `PARSING_TIMEOUT_SECONDS` | Longest one conversion may run, passed to Docling as its document timeout. Must sit well above an ordinary document on the slowest hardware it will run on. A conversion that runs out fails |
| `DOCLING_ARTIFACTS_PATH` | Where Docling's model weights are. Read by Docling itself, so it must be a real path **or absent** — an empty value resolves to the working directory and every conversion fails |

## Tools

| Tool | Why this one |
|---|---|
| **Docling** | Layout, reading order, heading hierarchy and TableFormer cell grids, with a confidence score per document and per page |
| **pymupdf** | The lines a page draws and where each word sits, which is how a struck-through word is found. Docling does not carry drawn lines into its document |
| **lingua** | The document's language, over the languages `NLP_MODELS` names and no others |
| **SQLAlchemy** | The queue, the claim sweep, and the columns this stage owns |
| **boto3** | Both buckets: read from `documents`, write to `parsed` |

### Two Docling settings that are load-bearing

**The backend is `docling-parse`, not pypdfium2** — that is the backend
reporting the font style heading levels are ranked by and the word cells table
structure is matched against.

**`enforce_same_font` is turned off.** Left on, a text cell is cut wherever
the font changes, and an f-ligature is set in a font of its own, so a word
carrying one arrives split around a bare `f`.

## Known edges

- **A re-parse does not re-chunk.** `parse_status` returning to `parsed`
  leaves the old passages in place. After re-parsing, redo chunking.
- **A failed parse can leave an object in the `parsed` bucket.** A new
  document's converted form is stored before the confidence and
  duplicate-text checks run. It is collected when the document is deleted.
- **A duplicate by content costs a stored file and a failed row.** The
  document stays at `parse_status = failed`, with its object in both buckets,
  until somebody deletes it.
- **Scanned documents are refused, not OCR'd.** See the placeholder in
  `backend/preprocessing/parsing/pipelines/pdf.py`.
- **Only a drawn strike is read.** A deletion marked by a strikeout
  annotation, by a font, or on a line of text that is not horizontal stays
  as text. So does a struck word the converter and pymupdf split or spell
  differently, because the two are aligned word by word.
- **A struck word is removed, not reported.** Nothing in the converted
  document records that the page deleted it.

## Next

- [Stage: Chunking](Stage-Chunking)
- [What Is A Passage](What-Is-A-Passage)

---

*Authoritative source:
[`backend/preprocessing/parsing/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/parsing/README.md)*
