# Limitations And Roadmap

Everything here is **known, recorded and deliberate**. Most are properties of
the approach rather than defects, and several have a measurement attached.

## Not implemented

### OCR

**Scanned documents are refused rather than parsed.** A document whose
characters-per-page falls below `PARSING_OCR_CHAR_THRESHOLD` is refused
*where the reason is still known*, rather than as "no extractable body text"
three steps later.

There is a placeholder in
`backend/preprocessing/parsing/pipelines/pdf.py`, and
`PARSING_OCR_CHAR_THRESHOLD` is the switch OCR will read when it is added.

### Any format other than PDF

`ALLOWED_MIME_TYPES` may only name types this build can detect from leading
bytes. Naming one without a pipeline behind it **stops the service at
start-up** rather than reading as support that does not exist.

Adding a format means adding a pipeline module;
`tests/static/test_intake_pinned.py` checks there is one per format.

### Figures

**Figures become no passage of their own.** Doing anything with them needs a
vision model to be worth having.

They are not lost — the converter's complete output is in the `parsed` bucket
and reachable through `passages.doc_item_refs`.

### Key-value form regions

Not modelled, because no document in the reference corpus has any.

## Language limits

### Two languages

German and English, named in `NLP_MODELS`. **The detector may only answer with
a language that list names**, because an answer with no pipeline behind it is
a passage nothing can read.

A French passage in a German corpus is read as German or English, whichever it
scores higher as. Adding French means adding its spaCy pipeline to the image.

### Title-cased foreign text reaches the German vocabulary

German is in `NLP_CAPITALISED_NOUNS`, so a lower-case noun is treated as
foreign and dropped — but **a title-cased English heading defeats that**,
because every word is capitalised.

**Measured:** one real German topic came out as
`market, due, concentration, financial, with, serious, incidents,
consequences, of` — **9.3% of the German corpus spent on an English topic.**

A strict `xfail` reproduces it. **Fixing it needs a signal other than case**,
because every German noun is capitalised. It is not fixable in topic
modelling.

### German compounds fragment the vocabulary

`Gewerbeimmobilienmärkte`, `Terrorismusfinanzierung` and `Unternehmenskredite`
are each **one term**, where English writes `commercial real estate`,
`terrorist financing` and `corporate credit` as words the factorisation can
share across topics.

This is why the English topics separate more cleanly than the German ones on
the same corpus. **A decompounder in the chunking pipeline would be the fix**,
and it would be a substantial change in another service.

## Extraction limits

### A spelled-out number counts as a unit

spaCy's `like_num` is true of *one*, *two*, *both* and *dozen*, so a statement
saying `two parties` drawn from a source writing `2 parties` is refused as an
unsupported addition.

Narrowing the check to digit-bearing tokens would fix it, **at the cost of
missing an invented spelled-out number** — and the field it reads is shared
with question generation, so the change is not extraction's alone to make.

### A bridge cannot aggregate

A total, a difference or an average is a value that **appears in no passage**,
so it is refused.

Bridges **relate** what is written; they do not compute over it. Deliberate —
nothing here can verify arithmetic — but it means the `aggregation` question
type is served by the writer reasoning over several atomic facts, not by a
bridge.

### An outline is checked on its shape, not its content

Two lines of labels with nothing invented will pass. **The parser cannot read
a fragment**, so there is nothing stricter available that does not refuse good
outlines.

### A digest of a very short passage is refused for length

Between one and two claims' worth of text there is a band where a summary
cannot be 40% shorter and still be a sentence.

### The bridge pass depends on topic modelling

With no fit it finds no groups and writes nothing. It says so in the log
rather than failing.

## Topic modelling limits

### Some topics are document apparatus, not subjects

Some topics come out made of table headers, figure captions and front-matter
scaffolding — real repeated text that is not subject matter.

**Anticipated rather than surprising.** It is what `include_in_coverage` is
for, and the Topics page puts the table share and facts-per-passage beside the
checkbox to spot them by.

**It does mean a refit needs a few minutes of review.**

### A fit is all-or-nothing

No partial refit exists, and none can: NMF estimates every component jointly.
A new document does not make one topic stale — it makes all of them stale.

### Label carry-over is greedy

Marked `ponytail:` in the code. A label can land on the **second-best** topic
when two compete for it. **The upgrade is to solve it as an assignment
problem.**

### Topic numbers mean nothing across languages

`de #3` and `en #3` are unrelated, and a topic present in both languages is
two topics. The cost of fitting per language.

## Question generation limits

### No gate for "the question is its own fact rearranged"

**A finding, not an omission.** Two formulations were written and measured
against 61 real rows; both refused questions as good as a benchmark question
gets.

For a single atomic fact, **a good question *is* the fact minus its answer**.
What separates a good one from a bad one is whether the answer is determinate
— and that is not lexical either.

### Three gates are opinions, and need a second model

`unanchored` and `leaks_source` are judgements. With
`QUESTIONS_VERIFIER_MODEL` unset they are **turned off rather than trusted**,
and the verdict is logged instead — one measured run had three of four
rejections in a topic be false positives.

Recoverability stays on regardless, because it is checkable against the
passage.

### `cognitive_level` is NULL on older rows

**Deliberately not backfilled** from `question_type`: a kind's level can
change, and a column filled in afterwards would say a row was judged when
nothing had judged it.

### Re-extracting one document can silently falsify a difficulty

A cross-document question that loses one of two citations is **not deleted**,
and its stored difficulty stops being true. `make questions-reverify` is what
finds it — but it has to be run.

## Platform limits

### `EMBEDDING_MODEL` cannot be changed without a migration

`questions.embedding` is `vector(1024)`. The worker refuses a model of another
width at start-up rather than letting the database refuse it one row at a time
with nothing saying why.

Changing it means altering that column, **re-embedding every stored
question**, and re-chunking if its window differs.

### The model is the bottleneck

Extraction and question generation are one model call per unit of work, and
together they are most of a run — see [Measurements](Measurements). Scaling
workers without scaling the model serving achieves nothing.

### Nothing backs itself up

PostgreSQL and the `documents` bucket are the two things that cannot be
regenerated. See [Operations](Operations#backups).

### The small spaCy models silently change what a fact is

`de_core_news_sm` does not tag a German modal as a finite verb. The medium
pipelines are required, not preferred.

## Operational limits

### Retention is off until asked

**Until `make logs-retention` has run once, nothing is deleted.** That is the
state the stack ships in.

### `init.sh` runs once

`configs/postgres/init.sh` only runs on the first boot of an empty volume.
Every change to it needs re-running by hand on an existing stack.

### A Grafana dashboard edited in the UI is lost on restart

Provisioning is one-way. Edit the JSON.

### There is no `make help`

88 targets and no discovery path from the terminal. See
[Make Reference](Make-Reference).

## Known upgrade paths

Each is marked `ponytail:` in the code, naming the ceiling **and** the
upgrade.

| Shortcut | Ceiling | Upgrade |
|---|---|---|
| Worker poll loop | One cheap query per worker per interval | `LISTEN`/`NOTIFY` on the status column |
| Label carry-over | Greedy; a label can land on the second-best topic | Solve as an assignment problem |
| `pyLDAvis.js_PCoA` | `np.linalg.eig` on a symmetric matrix returns complex values | `eigh` |
| Relevance log-of-zero | Silenced | — |

## Not planned

**Splitting the services further.** They share one PostgreSQL schema, one
`Status` enum and one container image, and two stages own different columns of
the same `documents` row. That is the right shape at this size; splitting
further would mean a schema and a migration history each, and a contract
between them that is not a table.

**Moving the stages into Dagster.** The watch loop, the lease sweep and
`FOR UPDATE SKIP LOCKED` are the execution model and they work.

**A quality threshold on the topics or the model's answers.** Those are
measurements, not assertions. A threshold would fail on somebody else's corpus
rather than on a regression.

## Next

- [Design Decisions](Design-Decisions) — why each of these is where it is
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Assembled from the "Known edges" and "Known limits" sections of the service
READMEs.*
