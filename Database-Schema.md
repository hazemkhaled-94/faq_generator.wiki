# Database Schema

The PostgreSQL schema: one module per table (`assessments.py` holds both
`assessments` and `assessment_metrics`), the enums, the connection and the
migrations, owned by Alembic. It holds no business logic. Each stage owns a repository over these models.

## Tables

| Table | Holds | Written by |
|---|---|---|
| `ingest_events` | Every upload attempt that declares its length, refused ones too | [Ingestion](Stage-Ingestion) |
| `documents` | One row per kept document, keyed by the SHA-256 of its bytes, with each stage's status | ingestion, then each stage's own column |
| `passages` | Text, numbered sentences, lemmas, language, table cells, bounding box, heading trail; the nearest-twin cosine and its document are kept by [`backend/database/qa_generator/furniture.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/qa_generator/furniture.py) | [Chunking](Stage-Chunking) |
| `facts` | One claim each, with its verdict, rejection code and producing configuration | [Extraction](Stage-Extraction) |
| `fact_passages` | Which passages a fact rests on, and the span cited in each | extraction |
| `topics` | Both a fitted topic and a request to refit | [Topic modelling](Stage-Topic-Modelling), [question generation](Stage-Question-Generation) |
| `passage_topics` | How much of each topic a passage holds | topic modelling |
| `questions` | The question, answer, difficulty, thread, embedding, release and the models that wrote and checked it | question generation |
| `question_facts` | Which facts each question cites | question generation |
| `service_settings` | The settings a deployment changed | the API, the CLI, the UI |
| `assessments` | What an independent judge made of one artefact, and its queue. It reaches the artefact through exactly one of three cascading foreign keys | [the assessment phase](The-Assessment-Phase) |
| `assessment_metrics` | One judgement by one judge about one artefact, with Phoenix's names, labels and scores. The six `rubric_` names are the scores of the judge in Filice et al., [*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/) (ACL 2025 Industry Track), labelled 1 to 3 and scored (s − 1) / 2 | the assessment phase |
| `prompts` | One prompt per version per service, stored as composed (system message, user template, answer JSON schema; [Prompts And Versions](Prompts-And-Versions)) | each stage, once before its first claim |
| `archived_rows` | Every row deleted from any of the thirteen tables above, as JSON, except a topic fit's topics and memberships and the rubric scores a downgrade takes out. See [The Archive](The-Archive) | an AFTER DELETE trigger |

`topics` carries two queues. A row with a NULL `topic_index` is a request to
refit and belongs to topic modelling. A row with an index is a topic and
belongs to question generation, which queues over it by `question_status`.
Every question generation operation on topics tests `topic_index IS NOT NULL`,
or a refit request is queued as a subject.

A fact or question reaches its topics through its passages (`fact_passages`,
then `passage_topics`).

## Columns

### `documents`

The primary key is `sha256`.

| Column | Type | Owner |
|---|---|---|
| `sha256` | `str` | ingestion |
| `mime_type` | `str` | ingestion |
| `page_count`, `char_count` | `int?` | ingestion |
| `title`, `language` | `str?` | parsing |
| `content_sha256` | `str?` | parsing: the text digest, for a duplicate by content |
| `parse_confidence`, `parse_confidence_low` | `float?` | parsing |
| `parse_status`, `parse_error`, `parse_claimed_at`, `parse_trigger` | | parsing's queue |
| `parse_run_id`, `parse_trace_id`, `parse_span_id` | `str?` | parsing: the run and trace |
| `chunk_status`, `chunk_error`, `chunk_claimed_at`, `chunk_trigger` | | chunking's queue |
| `oversized` | `int?` | chunking: expected to be 0 |

Chunking reads `parse_status` to find documents to queue. Parsing never reads
`chunk_status`.

### `passages`

| Column | Type | Holds |
|---|---|---|
| `id`, `doc_sha256`, `ordinal` | | Identity and position, from 1, contiguous |
| `text` | `str` | The string every offset indexes into |
| `language` | `str?` | Detected per passage. NULL puts it outside every topic model |
| `sentences` | `list[dict]` | Numbered units, with offsets and finite-verb counts |
| `lemmas` | `list[str]` | The topic vocabulary |
| `page_from`, `page_to` | `int?` | |
| `section_path`, `block_type` | `str?` | The heading trail (headings joined by ` > `, a heading holding ` > ` written ` › `) and the kind of block |
| `doc_item_refs` | `list[str]` | The route back to the converted document |
| `bbox` | `list[dict]` | One per page spanned, top-left origin |
| `table_cells` | `list[dict]` | The grid, with header flags, positions and spans |
| `embedding` | `vector(1024)?` | Read by nearest-passage search. Written by extraction |
| `run_id`, `trace_id`, `span_id` | `str?` | The run and trace it was chunked in |
| `extract_status`, `extract_error`, `extract_claimed_at`, `extract_trigger` | | extraction's queue |

### `facts`

| Column | Holds |
|---|---|
| `kind` | `atomic`, `summary`, `outline`, `bridge` |
| `bridge` | Nullable JSONB: `{relation, question, answer}` and `head`, the id of the passage that headed the link. NULL on every other fact. A bridge with no `head` reads as headed by the passage it shows first. A CHECK lets only a bridge carry it |
| `statement` | What the model (or the cell reader) wrote |
| `evidence_text` | The cited spans joined in position order |
| `extraction_method` | Which reader produced it |
| `validated` | The checker's verdict |
| `rejection_code`, `validation_error` | Why, when it failed |
| `statement_predicates`, `evidence_predicates` | Finite-verb counts the checks read |
| `units_statement`, `units_added` | Empty `units_added` means nothing was invented |
| `unresolved_references` | Pronouns that could not be resolved |
| `gate_scores`, `confidence` | Each measuring check's reading and margin, and the smallest margin. NULL when none read it |
| `reviewed_verdict`, `reviewed_at` | A person's decision, kept apart because `extract-revalidate` rewrites `validated` |
| `embedding` | `vector(1024)`, for the dedup gate, served by an HNSW index |
| `language` | The language of the passage at position 0 of `fact_passages` |
| `twin_id` | The fact a duplicate refusal repeats. Foreign key, set to NULL when that fact is deleted. Indexed |
| `extraction_model`, `prompt_version`, `extraction_temperature` | Model provenance. A capped atomic prompt is recorded as `10+cap4`, the cap `EXTRACTION_MIN_OTHER_SHARE` gives |
| `spacy_model`, `spacy_version` | Parser provenance. The parser decides the verdict |
| `settings_version` | The configuration that produced it |
| `run_id`, `trace_id`, `span_id`, `created_at` | The run, the trace and the time |

### `fact_passages`

| Column | Holds |
|---|---|
| `fact_id`, `passage_id`, `position` | The link, in the order the model was shown the passages, from 0 |
| `sentence_ids` | `list[int]`: what the checks work from |
| `evidence_start`, `evidence_end` | `int?`, NULL exactly when `sentence_ids` is, so a citation naming its sentences carries both bounds |

For every recorded citation:

```
passages.text[evidence_start:evidence_end] == the text the claim was read in
```

An atomic fact, a summary and an outline have one row. A bridge has two or
more. `make extract-dedup` removes extra rows from older extractions.

### `topics`

| Column | Holds |
|---|---|
| `language`, `topic_index` | Identity, unique together. NULL `topic_index` means a refit request |
| `top_terms` | The readable identity. A label carries across a refit by passages, not by these terms |
| `label`, `labelled_by` | A name, and whether a `person` or a model gave it |
| `include_in_coverage` | Whether this counts as a subject. A human decision |
| `decided_at` | When a person last named the topic or set its coverage |
| `embedding` | The mean of its passages' vectors. Read to place a passage the fit left in no topic |
| `status`, `error`, `claimed_at`, `trigger` | Topic modelling's queue |
| `question_status`, `question_error`, `question_claimed_at`, `question_trigger` | Question generation's queue |
| `requested_at`, `fitted_at` | |
| `corpus_passages`, `corpus_vocabulary`, `passages_without_topics` | What the fit covered |
| `settings_version`, `run_id`, `trace_id`, `span_id` | The configuration, run and trace it was fitted in |

A row with a NULL `topic_index` belongs to topic modelling, and a row with an
index to question generation, whose every operation tests
`topic_index IS NOT NULL`. `topics` has no foreign key.

### `questions`

| Column | Holds |
|---|---|
| `question_text`, `target_answer`, `answer_chars` | |
| `answer_explanation` | The answer at length. NULL on an unanswerable question |
| `answerable` | Whether it was written to have an answer |
| `question_type`, `answer_form`, `cognitive_level` | Declared by the kind |
| `difficulty` | Derived from the five points |
| `planned_difficulty` | What the plan asked for. A mismatch is a measurement, not a fault |
| `passage_scope`, `document_scope`, `topic_scope` | The three criteria |
| `kind` | `single`, `needs_both`, `compound` or `false_premise`, NOT NULL. `make questions-rescore` narrows it to `single` when the citations rest on one passage |
| `categories` | JSONB: the categories `QUESTIONS_CATEGORIZATIONS` dealt the question, one object per categorization (categorization, category, role, form, description). NULL where none was told, as for an unanswerable, compound or follow-up question |
| `source_digests` | Stamped by BEFORE DELETE triggers on `passages`, `facts` and `fact_passages`. Names the documents of a question left with no fact |
| `follows_id`, `thread_position` | The follow-up thread |
| `language` | |
| `embedding` | `vector(1024)`, served by an HNSW index |
| `status`, `rejected_reason`, `status_changed_at` | Draft, accepted or rejected, and which gate |
| `gates_ran`, `gates_abstained`, `attempt` | Gates that read it, gates that could not answer, and the attempt at its slot that wrote it |
| `gate_scores`, `confidence` | Each measuring gate's reading and margin, and the smallest margin. The verifier's `settles` verdicts on an unanswerable question are kept as opinions with no margin |
| `reviewed_verdict`, `reviewed_at` | A person's decision |
| `release_id` | The balanced release that drew it. Only an accepted question carries one |
| `writer_model`, `verifier_model`, `phrasing_model` | The models that wrote it, verified it and judged its phrasing |
| `settings_version`, `prompt_version` | The configuration and prompt it was written under |
| `run_id`, `trace_id`, `span_id`, `created_at` | The run, the trace and the time |

## Extensions

`vector` serves the embedding columns on `passages`, `facts`, `topics` and
`questions` and the HNSW indexes the dedup gates probe. `pg_trgm` serves the
substring search on `passages.text`, `facts.statement` and
`facts.evidence_text`. Every other search box (`q`) matches without a trigram index. The initial revision and `configs/postgres/init.sh`
both install them, and `tests/static/test_schema_extensions.py` checks they
agree.

## Cascades and triggers

Deleting a document deletes its passages and their topic memberships. A
trigger on `fact_passages` then deletes each bridge citing one of those
passages and each other fact left citing none. A trigger on `question_facts`
reaches the questions resting on those facts, and their assessments cascade.

A question that loses a fact is rejected as `source_changed` and leaves its
release. The trigger never deletes a question, so a re-chunk or
re-extraction keeps every accepted, reviewed and released question. A document
deletion by a person deletes the questions resting on its facts explicitly,
before the cascade (`ingestion.repository`).

A third trigger, `questions_release_thread_whole`, removes every follow-up
below a question (through `follows_id`) from the release when that question
stops being accepted. The follow-ups keep their status. A restore applies the
same rule.

The triggers lock the fact or question before deciding. The deleting paths
first call `lock_reached`, which locks the facts, questions and duplicate
refusals the cascade reaches in id order, so two deletions cannot wait on each
other.

`ingest_events.sha256` is a plain column, not a foreign key, so the record of
an upload outlives its document. Topics have no foreign key to a document, so
deleting every document leaves them standing. The next fit replaces the rows
of every language it fits, and `make wipe` runs both in order.

Every table carries an `AFTER DELETE ... FOR EACH ROW` trigger that writes the
row into `archived_rows` ([`backend/database/qa_generator/archived_rows.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/qa_generator/archived_rows.py)) without its
embedding, whatever path deleted it. It is not a soft delete: no table has
`deleted_at`. `make archive-purge` finishes a deletion. See
[The Archive](The-Archive).

## Constraints

| Constraint | Enforces |
|---|---|
| `topics_modelled_is_a_topic` | A `modelled` row has an index, a language and at least one term |
| `passage_topics.weight` in `(0, 1]` | A membership reads as a share |
| CHECKs on `facts` | The kind, the method, the rejection code and the verdict |
| CHECKs mirroring two fact checks | `unsupported_addition` and `unresolved_reference`, so a checker bug cannot store such a fact |
| `(language, topic_index)` unique | NULLs do not collide, so any number of refit requests coexist |
| `questions_released_is_accepted` | A question in a release is `accepted` |
| `fact_passages_citation_complete` | A citation naming its sentences carries both evidence bounds, and one naming none carries neither |
| `assessment_metrics_metric_valid` | A metric is one of thirteen names: phoenix-evals' seven and the six `rubric_` scores |

## Migrations

```bash
make migration m="add the dropped counts"  # write a revision from the models
make schema                                # apply everything outstanding
make schema-status                         # where the database is
make schema-down CONFIRM=<database>        # take the newest revision back off
make schema-reset CONFIRM=<database>       # drop every table and rebuild. Irreversible
make schema-stamp                          # adopt a database that already holds the tables
```

Read the generated revision before applying it. Autogenerate does not see a
CHECK constraint's body, a trigger, a data backfill, an extension, an index
predicate or anything ordered. Column comments live on the models, so `\d+ passages` in `psql` shows what a
column is for. Declare a partial index as `Index(..., postgresql_where=...)` in
`__table_args__`: `index=True` on the column renders a plain index.

Every revision is reversible, and
`tests/integration/database/test_migration_rollback.py` applies and reverses
each one on a real PostgreSQL. `/status` and every queue compare the
database's revision with the head in [`backend/database/qa_generator/revision.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/qa_generator/revision.py). Until they match,
`/status` says so and no queue claims anything.

### The revisions

The initial revision, `20260927_1913_initial_schema.py`, creates every
table, index, constraint and column comment, the two extensions and, by hand,
the three trigger functions and fifteen triggers. File names say what a later
revision changes, and its docstring says why.

Five revisions lose information on the way down:

- `20261019_2300`: re-applying turns every compound question into
  `needs_both`.
- `20261020_0100`: drops each bridge's relation and probe question.
- `20261020_1200`: does not restore removed follow-ups to the release.
- `20261021_0100`: deletes the `rubric_` scores, which the narrower CHECK
  refuses.
- `20261021_0200`: drops the stored categories.

Each revision runs in its own transaction with a 5 second lock timeout and a
10 minute statement timeout (`migrations/env.py`). A revision after
`20261021_0300` therefore:

- adds a CHECK as `NOT VALID` (`op.execute("ALTER TABLE ... ADD CONSTRAINT ...
  CHECK (...) NOT VALID")`) and validates it in a later revision.
  `op.create_check_constraint` scans the table under its lock, and
  `tests/static/test_migrations.py` refuses it;
- backfills many rows in batches, committed one at a time, outside the DDL
  transaction;
- builds an index on a table with data `CONCURRENTLY`, in an autocommit block.

Two revisions on `facts` break the last two rules and hold `facts` for their
whole run: `20261024_0100` (builds `ix_facts_twin_id`) and `20261024_1300`
(backfills `facts.language` in one `UPDATE`). On 13,716 facts each took 21 s
with the workers stopped, as [Operations](Operations) orders. On a much larger
corpus, time them on a copy first.

## Connections

A `Credential` in [`backend/database/qa_generator/engine.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/qa_generator/engine.py) supplies the password of every new
connection (`DATABASE_AUTH`, `url` by default: the password in
`DATABASE_URL`), so a token that expires is renewed. TLS travels in the URL's
query. Only `engine.py` and `migrations/env.py` build an engine, which
`tests/static/test_one_engine_builder.py` checks.

Each process opens its own pool of `DATABASE_POOL_SIZE` plus
`DATABASE_POOL_OVERFLOW` connections. The total across the API and every
worker must stay under PostgreSQL's `max_connections`. Both settings are
read-only in `/settings/platform` (`fixed`) and need a restart to change. The
URL is never a setting.

## Grafana role

`grafana_reader` holds `SELECT` and nothing else, on the application's
database and on Phoenix's, where it reads only the five tables the Run
dashboard queries, granted by `make up` and `make dev` through `make
grafana-grants` once Phoenix has created them.

`configs/postgres/init.sh` creates the role and runs only on the first boot
of an empty volume. On an existing stack:

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
podman compose exec postgres bash /docker-entrypoint-initdb.d/init.sh
```

## Tests

```sh
poetry run pytest tests/integration/database
```

| File | Covers |
|---|---|
| `test_schema.py` | The schema alembic builds on an empty database |
| `test_migration_rollback.py` | Every revision, applied and reversed |
| `test_constraints.py`, `test_fact_constraints.py` | What the database refuses to hold |
| `test_indexes.py` | Indexes and column types |
| `test_trigger.py` | The delete triggers, two deletions at once included |
| `test_queue.py`, `test_question_queue.py` | Claiming, the lease sweep, two queues on one table |
| `tests/integration/test_orphans.py` | What survives deleting every document |
| `tests/static/test_migrations.py`, `tests/static/test_schema_extensions.py` | One revision head. Migrations install the bootstrap's extensions |

These tests skip where no container engine answers.

## Limits

- A CHECK repeats the code check for `unsupported_addition` and
  `unresolved_reference`, so a checker bug cannot store such a fact.
- `make schema-reset` is irreversible. The data is gone; the objects in the
  buckets stay.
- `documents` is the one row two stages write. Parsing owns `parse_status` and
  chunking owns `chunk_status`. Only chunking reads the other's column.

See also [Object Storage](Object-Storage),
[Architecture](Architecture) and
[Development Workflow](Development-Workflow), which covers adding a
migration.

---

*Source:
[`backend/database/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/README.md)*
