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
| `ingest_events` | Every upload attempt that declares its length, refused ones included | [Ingestion](Stage-Ingestion) |
| `documents` | One row per kept document, keyed by the SHA-256 of its bytes | ingestion, then each stage's own column |
| `passages` | Text, numbered sentences, lemmas, language, table cells, bbox, heading trail | [Chunking](Stage-Chunking) |
| `facts` | One claim each, with its verdict, rejection code and provenance | [Extraction](Stage-Extraction) |
| `fact_passages` | Which passages a fact rests on, and the span it cited in each | extraction |
| `topics` | Both a fitted topic **and** a request to refit | [Topic modelling](Stage-Topic-Modelling), [question generation](Stage-Question-Generation) |
| `passage_topics` | How much of each topic a passage holds | topic modelling |
| `questions` | The question, its answer, its derived difficulty, its thread, its embedding, its release and the models that wrote and checked it | question generation |
| `question_facts` | Which facts each question cites | question generation |
| `service_settings` | The settings a deployment changed | the API, the CLI, the UI |
| `assessments` | What an independent judge made of one artefact, and the queue the phase claims over. Reaches its artefact through exactly one of three foreign keys, each cascading | [the assessment phase](The-Assessment-Phase) |
| `assessment_metrics` | One judgement one judge made about one artefact. The names, labels and scores are Phoenix's, so a metric means here what it means anywhere else that posts one. The six `rubric_` names (v0.4.2) are the scores of the DataMorgana paper's judge (Filice et al., [*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/), ACL 2025 Industry Track), labelled 1 to 3 and scored (s − 1) / 2 | the assessment phase |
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
| `parse_status`, `parse_error`, `parse_claimed_at`, `parse_trigger` | | parsing's queue |
| `parse_run_id`, `parse_trace_id`, `parse_span_id` | `str?` | parsing — the run and the trace it parsed in |
| `chunk_status`, `chunk_error`, `chunk_claimed_at`, `chunk_trigger` | | chunking's queue |
| `oversized` | `int?` | chunking — **expected to be 0** |

Two stages own different columns of this one row. Chunking reads
`parse_status` to know which documents may be queued; **parsing never reads
`chunk_status`**.

### `passages`

| Column | Type | Holds |
|---|---|---|
| `id`, `doc_sha256`, `ordinal` | | Identity and position, from 1, contiguous |
| `text` | `str` | The string every offset indexes into |
| `language` | `str?` | Detected **per passage**. NULL puts it outside every topic model |
| `sentences` | `list[dict]` | The numbered units, with offsets and finite-verb counts |
| `lemmas` | `list[str]` | The topic vocabulary |
| `page_from`, `page_to` | `int?` | |
| `section_path`, `block_type` | `str?` | The heading trail, its headings joined by ` > ` (one holding ` > ` written ` › `, since v0.4.4), and what kind of block |
| `doc_item_refs` | `list[str]` | The non-fuzzy route back to the converted document |
| `bbox` | `list[dict]` | One per page spanned, top-left origin |
| `table_cells` | `list[dict]` | The grid, with header flags, positions, spans |
| `embedding` | `vector(1024)?` | What a nearest-passage search reads. Written by extraction, not chunking |
| `run_id`, `trace_id`, `span_id` | `str?` | The run and the trace it was chunked in |
| `extract_status`, `extract_error`, `extract_claimed_at`, `extract_trigger` | | extraction's queue |

### `facts`

| Column | Holds |
|---|---|
| `kind` | `atomic`, `summary`, `outline`, `bridge` |
| `bridge` | Nullable JSONB (v0.3.23): `{relation, question, answer}`, what a bridge was named and tested with, refused bridges included, and since v0.4.4 `head`, the id of the passage that headed its link. NULL on every other fact and on a bridge written before the column; a bridge with no `head` reads as headed by the passage it shows first. A CHECK lets only a bridge carry it |
| `statement` | What the model (or the cell reader) wrote |
| `evidence_text` | The cited spans joined in position order |
| `extraction_method` | Which reader produced it |
| `validated` | The checker's verdict |
| `rejection_code`, `validation_error` | Why, when it failed |
| `statement_predicates`, `evidence_predicates` | Finite-verb counts the checks read |
| `units_statement`, `units_added` | **`units_added` empty is what says nothing was invented** |
| `unresolved_references` | Pronouns a reader could not resolve |
| `gate_scores`, `confidence` | Each measuring check's reading and margin, and the smallest margin. NULL when no measuring check read it |
| `reviewed_verdict`, `reviewed_at` | A person's decision. **Its own column** |
| `embedding` | `vector(1024)`, for the dedup gate, served by an HNSW index |
| `extraction_model`, `prompt_version`, `extraction_temperature` | Model provenance. A capped atomic prompt is recorded as `10+cap4`: the cap `EXTRACTION_MIN_OTHER_SHARE` works out to, which a passage stating more sentences and list items was asked to replace with its own count |
| `spacy_model`, `spacy_version` | Parser provenance — **the parser decides the verdict** |
| `settings_version` | What configuration produced it |
| `run_id`, `trace_id`, `span_id`, `created_at` | Which run wrote it, the trace it was checked in, and when |

`reviewed_verdict` is separate from `validated` on purpose: that one is the
checker's, and `extract-revalidate` rewrites it from scratch, so a human
decision recorded there would last until the next re-judgement and then be
gone with nothing saying it had been.

### `fact_passages`

| Column | Holds |
|---|---|
| `fact_id`, `passage_id`, `position` | The link, in the order the model was shown them, from 0. A position above 0 on anything but a bridge is a citation an earlier version's duplicate refusal added to the fact it repeated |
| `sentence_ids` | `list[int]` — what the checks work from |
| `evidence_start`, `evidence_end` | `int?` — NULL exactly when `sentence_ids` is, so a citation naming its sentences carries both bounds |

**The invariant:** for every row whose citation was recorded,

```
passages.text[evidence_start:evidence_end] == the text the claim was read in
```

One row for an atomic fact, a summary and an outline; **two or more for a
bridge**. Before v0.2.2 a duplicate refusal also added its own citation to
the fact it repeated, so a corpus extracted earlier can hold further rows on
the other three kinds. v0.2.2 writes none, and `make extract-dedup` takes
them out.

### `topics`

| Column | Holds |
|---|---|
| `language`, `topic_index` | Identity. Unique together. **NULL `topic_index` = a refit request** |
| `top_terms` | The readable identity. A label is carried across a refit by the passages a topic holds, not by these terms |
| `label`, `labelled_by` | A name, and whether a `person` or a model gave it |
| `include_in_coverage` | Whether this counts as a subject. **A human decision with no rule behind it** |
| `decided_at` | When a person last named the topic or set its coverage. A review pull compares an answer's time with this, so an older answer does not overwrite a newer rename |
| `embedding` | The mean of its passages' vectors. Written by every fit, and read by it to place a passage it put in no topic in the nearest topic of its language |
| `status`, `error`, `claimed_at`, `trigger` | Topic modelling's queue |
| `question_status`, `question_error`, `question_claimed_at`, `question_trigger` | Question generation's queue |
| `requested_at`, `fitted_at` | |
| `corpus_passages`, `corpus_vocabulary`, `passages_without_topics` | What the fit was over |
| `settings_version`, `run_id`, `trace_id`, `span_id` | The configuration, the run and the trace it was fitted in |

`topics` has **no foreign key to anything** — a topic spans passages in many
documents.

### `questions`

| Column | Holds |
|---|---|
| `question_text`, `target_answer`, `answer_chars` | |
| `answer_explanation` | The same answer said at length. NULL on an unanswerable question |
| `answerable` | Whether it was written to have an answer |
| `question_type`, `answer_form`, `cognitive_level` | Declared by the kind |
| `difficulty` | **Derived** from the five points |
| `planned_difficulty` | What the plan asked for. Disagreeing is a measurement, not a fault |
| `passage_scope`, `document_scope`, `topic_scope` | The three criteria |
| `kind` | `single`, `needs_both`, `compound` or `false_premise`, `NOT NULL` (v0.3.20). What the question was written as, backfilled from `passage_scope`; `make questions-rescore` narrows it to `single` when the citations rest on one passage |
| `categories` | JSONB, NULL (v0.4.2, revision `626a5b07ae34`). The categories `QUESTIONS_CATEGORIZATIONS` dealt the question, each as its writer was told it: one object per categorization, with its categorization, category, role, form and description. NULL where none was told: an unanswerable question, a compound one, a follow-up, a run with no categorizations, and every question written before the column |
| `follows_id`, `thread_position` | The follow-up thread |
| `language` | |
| `embedding` | `vector(1024)`, served by an HNSW index |
| `status`, `rejected_reason`, `status_changed_at` | Draft, accepted or rejected, and which gate |
| `gates_ran`, `gates_abstained`, `attempt` | Every gate that read it, every gate that could not answer, and which attempt at its slot wrote it |
| `gate_scores`, `confidence` | Each measuring gate's reading and margin, and the smallest margin. The verifier's `settles` verdicts on a question written to have no answer are kept here too, as opinions with no margin, and move no confidence |
| `reviewed_verdict`, `reviewed_at` | A person's decision, beside the gate's |
| `release_id` | Which balanced release drew it. NULL for the rest. **Only an accepted question carries one** |
| `writer_model`, `verifier_model`, `phrasing_model` | The models that wrote it, verified it and judged its phrasing. NULL for a question written before they were recorded |
| `settings_version`, `prompt_version` | The configuration and the prompt it was written under |
| `run_id`, `trace_id`, `span_id`, `created_at` | Which run wrote it, the trace its gates ran in, and when |

## The two extensions

| Extension | For |
|---|---|
| `vector` | The embedding column on `passages`, `facts`, `topics` and `questions`, and the HNSW indexes the dedup gates probe |
| `pg_trgm` | The trigram indexes behind the substring search on `passages.text`, `facts.statement` and `facts.evidence_text`; every other `q` box matches with no trigram index |

Installed by the initial revision **and** by `configs/postgres/init.sh`.
`tests/static/test_schema_extensions.py` checks the two agree, so a database
built by either route is the same database.

## Cascades and triggers

Deleting a document takes everything derived from it: its passages, their
topic memberships, and — **through two triggers** — the facts on them and the
questions resting on those facts. The assessments of whatever goes cascade
with it.

### Why a trigger, not a cascade

A question rests on **several** facts. `ON DELETE CASCADE` from `facts` would
take the question when its **first** citation went, rather than its last.

The trigger on `question_facts` deletes a question once its **last** fact is
gone, and no sooner. A question that loses a fact and keeps another is
rejected as `source_changed` instead, and leaves the release.

A second trigger, on `fact_passages`, deletes a **bridge** once **any** passage
it rests on is gone — its spans are the whole of what it rests on, so losing
one is losing part of the claim. Any other fact goes only with its **last**
passage: a further citation is one an earlier version's duplicate refusal
added, and the fact still rests on its own.

Since v0.3.36 a third trigger, `questions_release_thread_whole` (revision `d5b2f8a60c14`), runs after an update of a question's status: when a question stops being accepted, every follow-up below it (through `follows_id`) leaves the release too, so a released thread never lacks its root, whether a person, a re-check or the fact trigger moved it. The revision also repaired threads already split when it was applied.

Both triggers lock the fact or the question before deciding, so two
deletions at once leave neither a fact with no citation nor a question with
no fact.

`ingest_events.sha256` is a plain column, not a foreign key, so the record
that an upload happened **outlives the document** and keeps its digest.

### Nothing is deleted without a copy

The thirteen other tables each carry an `AFTER DELETE` trigger that writes the
row into `archived_rows`, without its embedding — see [The Archive](The-Archive).

### What a deletion does *not* take

`topics`. A fit is over the corpus rather than over a file, so deleting every
document leaves the topics standing, describing passages that are gone.

Nothing is broken by that — the next fit replaces the topics and memberships
of each language it fits, and a language it skips keeps its own — but it is
why `make wipe` runs both in order.

## Constraints worth knowing

| Constraint | Enforces |
|---|---|
| `topics_modelled_is_a_topic` | A `modelled` row has an index, a language and at least one term — **so the queue and the result cannot be confused** |
| `passage_topics.weight` in `(0, 1]` | A membership reads as a share |
| CHECKs on `facts` | The kind, the method, the rejection code and the verdict, **so a hand-run `UPDATE` cannot write a row the service would never write** |
| CHECKs mirroring two fact checks | `unsupported_addition` and `unresolved_reference` are constraints **as well as** checks, so a bug in the checker cannot store a fact that contradicts them |
| `(language, topic_index)` unique | NULLs do not collide, so any number of refit requests can coexist |
| `questions_released_is_accepted` | A question in a release is `accepted` |
| `fact_passages_citation_complete` | A citation that names its sentences carries both evidence bounds, and one that names none carries neither |
| `assessment_metrics_metric_valid` | A metric is one of thirteen names: phoenix-evals' seven and, since v0.4.2 (revision `733a3eadef7c`), the paper's six `rubric_` scores. Taking the revision back out deletes the `rubric_` rows first |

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
make schema-down CONFIRM=<database>        # take the newest revision back off
make schema-reset CONFIRM=<database>       # drop every table and rebuild. Irreversible
make schema-stamp                          # adopt a database that already holds the tables
```

**Read the generated revision before applying it.** Autogenerate compares
tables, columns, indexes, foreign keys and column comments; it does **not**
see a CHECK constraint's body, a trigger, a data backfill, an extension, or
anything that has to happen in a particular order. The three trigger
functions, the fifteen triggers and the two extensions in the initial
revision are written by hand for that reason.

Every revision is reversible, and
`tests/integration/database/test_migration_rollback.py` applies and takes back
out every one of them on a real PostgreSQL. **A revision whose `downgrade`
does not work is caught before it is merged, not during an incident.**

### Revisions as documentation

A revision's docstring says **why**, not what — the diff says what.

`/status` and every queue compare the revision the database records with the
head the code carries: until they match, `/status` says so and no queue
claims anything.

### The revisions

Oldest first, in the order the chain applies them. The three v0.2.2 adds
change column comments only: no table, column or constraint moves, and each
downgrades cleanly.

| File | Changes |
|---|---|
| `20260927_1913_initial_schema.py` | Every table, index, constraint and column comment, the two extensions, the three trigger functions and the fifteen triggers |
| `20261001_1730_fact_keeps_its_other_citations.py` | A bridge goes with any citation it loses; any other fact only with its last |
| `20261008_1700_released_question_is_accepted.py` | A CHECK: a question in the release is `accepted` |
| `20261008_1710_question_losing_a_fact_is_rejected.py` | A question that loses one of its facts is rejected as `source_changed` and leaves the release; one left with none is deleted |
| `20261008_1720_upload_keeps_its_digest.py` | `ingest_events.sha256` is a plain column, no longer a foreign key to `documents` |
| `20261008_1730_topic_records_its_decision.py` | Adds `topics.decided_at` |
| `20261008_1800_question_names_its_models.py` | Adds `questions.writer_model`, `verifier_model` and `phrasing_model` |
| `20261008_1810_orphan_triggers_lock_the_parent.py` | Both orphan triggers lock the fact or the question before deciding |
| `20261008_1820_citation_carries_both_bounds.py` | A citation that names its sentences must carry both evidence bounds |
| `20261008_1830_column_comments_say_what_is_there.py` | Comments only: `fact_passages.passage_id`, `assessment_metrics.metric`, `questions.question_type`, `questions.settings_version` |
| `20261008_1840_oversized_names_the_real_budget.py` | Comment only: `documents.oversized` |
| `20261009_1000_settings_version_comments.py` | Comments only: `settings_version` on `facts`, `topics` and `assessments`, and `questions.prompt_version` |
| `20261009_1200_column_comments_after_the_fixes.py` | Comments only: `prompts.version`, `prompts.digest`, `facts.prompt_version`, `topics.embedding` |
| `20261009_2000_refit_and_reader_comments.py` | Comments only: `topics.question_status`, `assessments.topic_id`, `prompts.service`, and the `service_settings` table |
| `20261013_2300_settles_opinion_comment.py` | Comment only: `questions.gate_scores` carries `settles` verdicts as opinions |
| `20261013_1200_a_refusal_cites_nothing.py` | Comment only: `fact_passages.position` says what a later position on an atomic fact, a summary or an outline is |
| `20261013_1210_a_capped_prompt_names_its_floor.py` | Comments only: `facts.prompt_version` and `prompts.version` name the capped atomic prompt as `10+cap4` |
| `20261018_1200_passages_comment_says_what_a_rechunk_keeps.py` | Comment only: the `passages` table says a re-chunk keeps every passage it cuts again unchanged |
| `20261019_2300_question_kind.py` | Adds `questions.kind` (`single`, `needs_both`, `compound`, `false_premise`), `NOT NULL` with a CHECK, backfilled from `passage_scope` in the table and in archived question payloads; the downgrade takes the key out of the payloads again |
| `20261020_0100_a_bridge_keeps_its_reading.py` | Adds `facts.bridge`, a nullable JSONB column holding a bridge's `{relation, question, answer}`, NULL on every other fact and on every bridge already stored, with a CHECK that only a bridge carries it |
| `20261020_1200_a_thread_leaves_the_release_whole.py` | A trigger takes every follow-up below a question that stops being accepted out of the release, and the upgrade does the same for the threads already split |
| `20261021_0100_the_papers_judge_scores_a_question.py` | Revision `733a3eadef7c` (v0.4.2): `assessment_metrics.metric` also accepts the DataMorgana paper's six question scores, `rubric_fluency` to `rubric_answerability`, in its CHECK and its comment. Its downgrade deletes those rows first, because the narrower CHECK refuses them |
| `20261021_0200_a_question_records_its_categories.py` | Revision `626a5b07ae34` (v0.4.2): adds `questions.categories`, a nullable JSONB column holding the categories `QUESTIONS_CATEGORIZATIONS` dealt a question as its writer was told them, NULL where none was rendered and on every question already stored. Taking it out drops them |
| `20261021_0300_column_comments_say_what_is_there.py` | Revision `20e31b1656f7` (v0.4.4), comments only: `questions.categories` is NULL wherever no category was rendered, a compound question included; `topics.top_terms` is not what a label is matched on across a refit; `topics.embedding` is read to place a passage the fit left in no topic; `facts.bridge` also holds the id of the passage that headed the link. The old texts come back on downgrade |

## Connections

Each process opens its **own** pool, sized by `DATABASE_POOL_SIZE` and
`DATABASE_POOL_OVERFLOW`. The total across the API and every worker has to
stay under PostgreSQL's `max_connections`.

Both are read before a service could ask a database for anything, so they are
the deployment's: served read-only through `/settings/platform` and marked
`fixed`. **Changing one needs a restart.**

## Grafana reads as a different role

`grafana_reader` holds `SELECT` and nothing else. **A dashboard is a place
people paste SQL into, and the application role can `DROP`.**

It is granted on two databases, the application's and Phoenix's, which the
Run dashboard reads together. On Phoenix's it reads only the five tables
that dashboard queries, granted by `make up` and `make dev` through
`make grafana-grants` once Phoenix has made them.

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
