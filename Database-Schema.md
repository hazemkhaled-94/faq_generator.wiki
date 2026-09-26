# Database Schema

One PostgreSQL schema, one module per table. Alembic owns it.

## The fourteen tables

```
ingest_events ──▶ documents ──▶ passages ──▶ facts ──▶ questions
                                    │           │          │
                                    │           └──────────┤
                                    │        fact_passages │ question_facts
                                    │                      │
                              passage_topics ──▶ topics ───┘
                                                              service_settings

           every DELETE above ──▶ archived_rows
```

| Table | Holds | Written by |
|---|---|---|
| `ingest_events` | Every upload attempt, refused ones included | [Ingestion](Stage-Ingestion) |
| `documents` | One row per kept document, keyed by the SHA-256 of its bytes | ingestion, then each stage's own column |
| `passages` | Text, numbered sentences, lemmas, language, table cells, bbox, heading trail | [Chunking](Stage-Chunking) |
| `facts` | One claim each, with its verdict, rejection code and provenance | [Extraction](Stage-Extraction) |
| `fact_passages` | Which passages a fact rests on, and the span it cited in each | extraction |
| `topics` | Both a fitted topic **and** a request to refit | [Topic modelling](Stage-Topic-Modelling), [question generation](Stage-Question-Generation) |
| `passage_topics` | How much of each topic a passage holds | topic modelling |
| `questions` | The question, its answer, its derived difficulty, its thread, its embedding | question generation |
| `question_facts` | Which facts each question cites | question generation |
| `service_settings` | The settings a deployment changed | the API, the CLI, the UI |
| `assessments` | What an independent judge made of one artefact, and the queue the phase claims over. Reaches its artefact through exactly one of three foreign keys, each cascading | [the assessment phase](The-Assessment-Phase) |
| `assessment_metrics` | One judgement one judge made about one artefact. The names, labels and scores are Phoenix's, so a metric means here what it means anywhere else that posts one | the assessment phase |
| `prompts` | One prompt per version per service, stored **as composed** — what a `prompt_version` on a row actually asked for | each stage, once before its first claim — see [Prompts And Versions](Prompts-And-Versions) |
| `archived_rows` | Every row deleted from any of the thirteen above, as JSON, with the table it came from and when it went | an AFTER DELETE trigger — see [The Archive](The-Archive) |

## Column reference

### `documents`

Primary key is `sha256` — the digest of the bytes, not a surrogate id.

| Column | Type | Owner |
|---|---|---|
| `sha256` | `str` | ingestion |
| `mime_type` | `str` | ingestion |
| `page_count`, `char_count` | `int?` | ingestion |
| `title`, `language` | `str?` | parsing |
| `content_sha256` | `str?` | parsing — the **text** digest, for a duplicate by content |
| `parse_confidence`, `parse_confidence_low` | `float?` | parsing |
| `parse_status`, `parse_error`, `parse_claimed_at` | | parsing's queue |
| `chunk_status`, `chunk_error`, `chunk_claimed_at` | | chunking's queue |
| `oversized` | `int?` | chunking — **expected to be 0** |

Two stages own different columns of this one row, and **neither reads the
other's**. That is the whole contract between them.

### `passages`

| Column | Type | Holds |
|---|---|---|
| `id`, `doc_sha256`, `ordinal` | | Identity and position, from 1, contiguous |
| `text` | `str` | The string every offset indexes into |
| `language` | `str?` | Detected **per passage**. NULL puts it outside every topic model |
| `sentences` | `list[dict]` | The numbered units, with offsets and finite-verb counts |
| `lemmas` | `list[str]` | The topic vocabulary |
| `page_from`, `page_to` | `int?` | |
| `section_path`, `block_type` | `str?` | The heading trail and what kind of block |
| `doc_item_refs` | `list[str]` | The non-fuzzy route back to the converted document |
| `bbox` | `list[dict]` | One per page spanned, top-left origin |
| `table_cells` | `list[dict]` | The grid, with header flags, positions, spans |
| `extract_status`, `extract_error`, `extract_claimed_at` | | extraction's queue |

### `facts`

| Column | Holds |
|---|---|
| `kind` | `atomic`, `summary`, `outline`, `bridge` |
| `statement` | What the model (or the cell reader) wrote |
| `evidence_text` | The cited spans joined in position order |
| `extraction_method` | Which reader produced it |
| `validated` | The checker's verdict |
| `rejection_code`, `validation_error` | Why, when it failed |
| `statement_predicates`, `evidence_predicates` | Finite-verb counts the checks read |
| `units_statement`, `units_added` | **`units_added` empty is what says nothing was invented** |
| `unresolved_references` | Pronouns a reader could not resolve |
| `reviewed_verdict`, `reviewed_at` | A person's decision. **Its own column** |
| `extraction_model`, `prompt_version`, `extraction_temperature` | Model provenance |
| `spacy_model`, `spacy_version` | Parser provenance — **the parser decides the verdict** |
| `settings_version` | What configuration produced it |

`reviewed_verdict` is separate from `validated` on purpose: that one is the
checker's, and `extract-revalidate` rewrites it from scratch, so a human
decision recorded there would last until the next re-judgement and then be
gone with nothing saying it had been.

### `fact_passages`

| Column | Holds |
|---|---|
| `fact_id`, `passage_id`, `position` | The link, in the order the model was shown them |
| `sentence_ids` | `list[int]` — what the checks work from |
| `evidence_start`, `evidence_end` | `int?` — NULL when the citation resolved to nothing |

**The invariant:** for every row whose citation was recorded,

```
passages.text[evidence_start:evidence_end] == the text the claim was read in
```

One row for an atomic fact, a summary and an outline; **two or more for a
bridge**.

### `topics`

| Column | Holds |
|---|---|
| `language`, `topic_index` | Identity. Unique together. **NULL `topic_index` = a refit request** |
| `top_terms` | The readable identity, **and** the only signature a label is matched on across a refit |
| `label`, `labelled_by` | A name, and whether a `person` or a model gave it |
| `include_in_coverage` | Whether this counts as a subject. **A human decision with no rule behind it** |
| `status`, `error`, `claimed_at` | Topic modelling's queue |
| `question_status`, `question_error`, `question_claimed_at` | Question generation's queue |
| `requested_at`, `fitted_at` | |
| `corpus_passages`, `corpus_vocabulary`, `passages_without_topics` | What the fit was over |

`topics` has **no foreign key to anything** — a topic spans passages in many
documents.

### `questions`

| Column | Holds |
|---|---|
| `question_text`, `target_answer`, `answer_chars` | |
| `answerable` | Whether it was written to have an answer |
| `question_type`, `answer_form`, `cognitive_level` | Declared by the kind |
| `difficulty` | **Derived** from the five points |
| `planned_difficulty` | What the plan asked for. Disagreeing is a measurement, not a fault |
| `passage_scope`, `document_scope`, `topic_scope` | The three criteria |
| `follows_id`, `thread_position` | The follow-up thread |
| `language` | |
| `embedding` | `vector(1024)`, served by an HNSW index |
| `status`, `rejected_reason`, `status_changed_at` | Accepted, rejected, and which gate |
| `release_id` | Which balanced release drew it. NULL for the rest |
| `holdout_set_id` | Reserved |
| `settings_version` | |

## The two extensions

| Extension | For |
|---|---|
| `vector` | `questions.embedding`, and the HNSW index the dedup gate probes |
| `pg_trgm` | The substring search behind every page's `q` box |

Installed by the initial revision **and** by `configs/postgres/init.sh`.
`tests/static/test_schema_extensions.py` checks the two agree, so a database
built by either route is the same database.

## Cascades, and the one trigger

Deleting a document takes everything derived from it: its passages, their
topic memberships, the facts on them, and — **through a trigger** — the
questions resting on those facts.

### Why a trigger, not a cascade

A question rests on **several** facts. `ON DELETE CASCADE` from `facts` would
take the question when its **first** citation went, rather than its last.

The trigger deletes a question once its **last** citation is gone, and no
sooner.

A second trigger deletes a **fact** once **any** passage it rests on is gone —
the spans are the whole of what a fact rests on, so losing one is losing part
of the claim.

`ingest_events.document_sha256` is `ON DELETE SET NULL`, so the record that an
upload happened **outlives the document**.

### What a deletion does *not* take

`topics`. A fit is over the corpus rather than over a file, so deleting every
document leaves the topics standing, describing passages that are gone.

Nothing is broken by that — the next fit replaces every row — but it is why
`make wipe` runs both in order.

## Constraints worth knowing

| Constraint | Enforces |
|---|---|
| `topics_modelled_is_a_topic` | A `modelled` row has an index, a language and at least one term — **so the queue and the result cannot be confused** |
| `passage_topics.weight` in `(0, 1]` | A membership reads as a share |
| CHECKs on `facts` | The kind, the method, the rejection code and the verdict, **so a hand-run `UPDATE` cannot write a row the service would never write** |
| CHECKs mirroring two fact checks | `unsupported_addition` and `unresolved_reference` are constraints **as well as** checks, so a bug in the checker cannot store a fact that contradicts them |
| `(language, topic_index)` unique | NULLs do not collide, so any number of refit requests can coexist |

## Column comments

Column comments live **on the models** and are carried into the database by
the migrations, so `\d+ passages` in psql and Adminer's column list both say
what a column is for.

That is what makes the database browsable by somebody who has not read the
repository — including anybody writing SQL into a Grafana panel.

## Migrations

```bash
make migration m="add the dropped counts"  # write a revision from the models
make schema                                # apply everything outstanding
make schema-status                         # where the database is
make schema-down                           # take the newest revision back off
make schema-reset                          # drop every table and rebuild. Irreversible
make schema-stamp                          # adopt a database that already holds the tables
```

**Read the generated revision before applying it.** Autogenerate compares
tables, columns, indexes and constraints; it does **not** see a trigger, a
data backfill, or anything that has to happen in a particular order. Both such
cases in this history are written by hand.

Every revision is reversible, and
`tests/integration/database/test_migration_rollback.py` applies and takes back
out every one of them on a real PostgreSQL. **A revision whose `downgrade`
does not work is caught before it is merged, not during an incident.**

### Revisions as documentation

A revision's docstring says **why**, not what — the diff says what.

The one that removed `wrong_type` records the measurement that killed it: the
gate fired zero times over 71 questions while the kind was plainly wrong on
six of the 27 accepted. **That is the only place that finding is written down
where it cannot drift.**

## Connections

Each process opens its **own** pool, sized by `DATABASE_POOL_SIZE` (5) and
`DATABASE_POOL_OVERFLOW` (5). The total across the API and every worker has to
stay under PostgreSQL's `max_connections`.

Both are read before a service could ask a database for anything, so they are
the deployment's: served read-only through `/settings/platform` and marked
`fixed`. **Changing one needs a restart.**

## Grafana reads as a different role

`grafana_reader` holds `SELECT` and nothing else. **A dashboard is a place
people paste SQL into, and the application role can `DROP`.**

The role is created by `configs/postgres/init.sh`, which **only runs on the
first boot of an empty volume**. On a stack that already has one:

```bash
podman compose exec postgres bash /docker-entrypoint-initdb.d/init.sh
```

## Known edges

- **A CHECK constraint duplicating a code check is deliberate.**
- **`make schema-reset` is irreversible.** The rows are gone; the objects in
  the buckets are not.
- **Autogenerate will not notice a trigger.**
- **Deleting every document does not empty the corpus.** The topics survive.

## Next

- [Object Storage](Object-Storage) — what is *not* in the database
- [Architecture](Architecture#what-is-kept-where)
- [Development Workflow](Development-Workflow) — how to add a migration

---

*Authoritative source:
[`backend/database/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/README.md)*
