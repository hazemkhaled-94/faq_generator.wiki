# Stage 2: Parsing

Turns the uploaded PDF into a structured document: headings in a hierarchy,
tables as cell grids, text in reading order.

**This is the expensive stage.** Converting a PDF means running layout and
table-structure models over every page; on two CPU cores a 56-page document
has taken over **990 seconds**. So it runs in a worker, one document at a
time, claimed off a queue — never in the process serving JSON, where a
conversion once held a request for sixteen minutes.

## The order of operations is the thing worth knowing

The converted document is written to its bucket **before** anything reads
values out of it, because a bug in the reading should not mean paying for the
conversion twice.

Two of the refusals therefore fire **after** the object exists, and leave a
converted form with no row pointing at it.

## Nothing it does starts the next stage

A row arrives `new` and no worker looks at a `new` row.

Completing deliberately writes **neither** `page_count`, which is ingestion's
column, **nor** `chunk_status`, which is chunking's — so a re-parse leaves the
old passages standing until somebody asks for them to be rebuilt.

## The shape of a run

One worker process, `parse-worker`, running
`python -m preprocessing.parsing.run --watch`. It claims the next document
whose `parse_status` is `pending` with `FOR UPDATE SKIP LOCKED`.

A worker killed mid-document leaves its row `in_progress` with a timestamp.
The next run's sweep fails any claim older than the lease — **four times
`PARSING_TIMEOUT_SECONDS`** — with *"the worker did not finish"*.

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

Docling, with heading hierarchy and table structure both on and OCR off.

Any failure becomes a `ConversionFailed` carrying the exception's type and
message, and the call is bounded by `PARSING_TIMEOUT_SECONDS` — **Docling has
no timeout of its own**, so one pathological file would occupy a worker
indefinitely.

## Step 4 — Repair the text

Before anything reads it, every string is rewritten:

- compose to **NFC**
- **rejoin words the page broke across two lines** — both the soft-hyphen
  spelling and a real hyphen before a lower-case continuation, *unless a
  coordinating conjunction follows*, because `Zoll- und Steuerrecht` is not a
  broken word
- drop control and zero-width characters
- fold every other kind of space to U+0020

It runs on the text items **and** on the table grid, because a passage's text
comes from the first and its `table_cells` from the second.

**Why this matters is downstream.** A character a model cannot reproduce is
one no quote of it can match, and the evidence gate reports that as the model
inventing a quote.

## Step 5 — Store the converted document

The converter's own exported dictionary, into the `parsed` bucket, keyed by
the source digest. Re-parsing **overwrites** rather than accumulating
versions.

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

Both run after Step 5, so a document failing either leaves a converted form in
the `parsed` bucket with no row pointing at it. It is collected when the
document is deleted.

## Inputs and outputs

**In:** one claimed row of `documents` where `parse_status = 'pending'`, and
the object it names in the `documents` bucket.

**Written, in PostgreSQL:** on `documents` — `title`, `language`,
`content_sha256`, `parse_confidence`, `parse_confidence_low`, and the
`parse_status` / `parse_error` / `parse_claimed_at` triple. **Nothing else.**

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
| `POST /parsing/{action}` | `start`, `stop`, `retry`, `rerun` |
| `GET\|POST /parsing/document/{sha}/…` | The same, narrowed to one document |

```bash
make parse-start              # queue every document never asked for
make parse                    # drain the queue here, in the foreground
make parse-status
make parse-stop
make parse-retry
make parse-rerun
make parse-start SHA=<sha256> # any of them, narrowed
```

## Configuration

| Setting | What it does |
|---|---|
| `PARSING_OCR_CHAR_THRESHOLD` | Characters per page below which a document is treated as scanned and refused. Also the switch OCR will read when it is added |
| `PARSING_MIN_CONFIDENCE` | Lowest lower-bound confidence a conversion may carry. Measured over one corpus the lower bounds run **0.72 to 0.94**, so 0.5 refuses a genuinely broken conversion and nothing merely untidy |
| `PARSING_TABLE_MODE` | TableFormer mode: `fast` or `accurate`. Anything else is refused when the pipeline is constructed |
| `PARSING_HEADING_HIERARCHY` | Whether the converter rebuilds the heading tree. Off, every section header comes back at level one. Turning it on also turns on `generate_parsed_pages`, which the hierarchy reads font style from |
| `PARSING_TIMEOUT_SECONDS` | Longest one conversion may run. Must sit well above an ordinary document on the slowest hardware it will run on. **The parsing lease is four times this** |
| `DOCLING_ARTIFACTS_PATH` | Where Docling's model weights are. Read by Docling itself, so it must be a real path **or absent** — an empty value resolves to the working directory and every conversion fails |

## Tools

| Tool | Why this one |
|---|---|
| **Docling** | Layout, reading order, heading hierarchy and TableFormer cell grids, with a confidence score per document and per page |
| **lingua** | The document's language, over the languages `NLP_MODELS` names and no others |
| **SQLAlchemy** | The queue, the claim sweep, and the columns this stage owns |
| **boto3** | Both buckets: read from `documents`, write to `parsed` |

### Two Docling settings that are load-bearing

**The backend is `docling-parse`, not pypdfium2** — that is the backend
reporting the font style heading levels are ranked by and the word cells table
structure is matched against.

**`enforce_same_font` is turned off.** Left on, a text cell is cut wherever
the font changes, and an f-ligature is set in a font of its own: **397 splits
on one 73-page document**, none with the flag off.

## Known edges

- **A re-parse does not re-chunk.** `parse_status` returning to `parsed`
  leaves the old passages in place. After re-parsing, redo chunking.
- **A failed parse can leave an object in the `parsed` bucket.** The converted
  document is stored before the confidence and duplicate-text checks run. It
  is collected when the document is deleted.
- **A duplicate by content costs a stored file and a failed row.** The
  document stays at `parse_status = failed`, with its object in both buckets,
  until somebody deletes it.
- **Scanned documents are refused, not OCR'd.** See the placeholder in
  `backend/preprocessing/parsing/pipelines/pdf.py`.

## Next

- [Stage: Chunking](Stage-Chunking)
- [What Is A Passage](What-Is-A-Passage)

---

*Authoritative source:
[`backend/preprocessing/parsing/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/parsing/README.md)*
