# The Archive

Every deletion keeps a copy of what it removed, except a topic fit's and a
downgrade's (below). The archive lists, restores and purges those copies.

```bash
make archive                                           # what is held, by table, with its age
make archive-purge TABLE=questions CONFIRM=<database>  # one table's rows
make archive-purge DAYS=30 CONFIRM=<database>          # everything held longer than that
make archive-purge ALL=1 CONFIRM=<database>            # the whole thing, objects included
```

A purge deletes 10,000 rows per committed transaction.
`python -m archive.run --size` estimates rows and size.

## How rows are archived

A trigger archives, not application code.

```
DELETE on any table  ──▶  archive_deleted_row()  ──▶  archived_rows
                                                       (table_name, payload, archived_at)
```

An `AFTER DELETE ... FOR EACH ROW` trigger on all thirteen tables calls one
shared function, both from the first migration. It covers deletions that
never pass through Python. [Database Schema](Database-Schema#cascades-and-triggers)
describes what one `make delete SHA=... CONFIRM=<database>` cascades to.

A transaction can leave tables out: the function returns early for the tables
named in `qa.archive_skip`, which is set with `SET LOCAL`. A topic fit sets it
for `topics` and `passage_topics`, since a fit is over the whole corpus and a
restore would not want its rows back. Every other deletion archives as before.
The downgrade past `733a3eadef7c` switches the `assessment_metrics` trigger off
for its one delete, so the rubric scores it removes are not archived.

The removal paths move objects to the `archive` bucket, keyed
`{database}/{origin}/{key}@{UTC time}` (`{database}/{origin}/{key}` for a copy
taken before the stamp existed), so a key says which database and bucket it
came out of. See [Object Storage](Object-Storage).

| Deletion | What it archives |
|---|---|
| `make delete SHA= CONFIRM=<database>` | The document's rows, everything cascading from them, its file and its parsed form |
| `make delete-derived SHA= CONFIRM=<database>` | Its passages, and by cascade its facts and questions |
| `make wipe CONFIRM=<database>` | All of that for every document, plus the upload history and the topics |
| `make topics-delete CONFIRM=<database>` | Every topic and membership, the stored models and the figures |
| A re-chunk, a re-extraction, a rerun, or SQL typed into psql or Adminer | Whatever the new run or statement replaced |

This is not a soft delete: no table has `deleted_at`. There is no undo,
only a restore.

## Restoring

```bash
make restore-documents                         # lists the newest deleting transactions
make restore-documents SINCE=2026-10-07T09:14  # lists every one from then on (only lists)
make restore-documents AT=<archived_at>[,...]  # puts those deletions back
```

The listing names each deleting transaction by its `archived_at` with the
rows it took per table. `AT` is required: it restores those transactions and
nothing archived beside them, with the files, parsed forms, figures and
models they own. `SINCE` only lists, because the archive also holds every row
a rerun replaced. The archive keeps what it held.

- A row whose key a live row holds is skipped, as is an object already in its
  bucket, so a second run restores nothing. An object archived by more than
  one deletion comes back as the copy stamped nearest the latest of the
  chosen deletions that archived it.
- A row whose parent is gone, or a follow-up whose root is gone (with every
  turn below it), stays in the archive and is counted. The rest goes back in
  one transaction.
- A restored question keeps its release only where a live question holds the
  same id. A follow-up also needs its parent turn accepted and released.
- A duplicate refusal whose twin is neither live nor restored comes back with
  `twin_id` NULL.
- A fact left resting on no passage is dropped, with its question links.
- `service_settings` and `prompts` are skipped unless `TABLES=a,b` names them.
  `TABLES` restricts the restore to those tables.
- A refit's transaction is not restorable. A restored document with passages
  is marked `chunked`.
- Rejected questions whose facts are all back are listed. Accept each with
  `PATCH /questions/<id>`: no command reopens them.

The `embedding` comes back NULL. `make extract-embed` recomputes passage and
fact vectors, but nothing recomputes a question's.

## Purging

A purge cuts `archived_at` and an object's `LastModified` at one reading of
the database's clock.

`TABLE=` deletes rows only. `DAYS=` and `ALL=1` also delete objects, and
each warns and pauses first. A purge covers every key of the database in the
archive's bucket, so `S3_BUCKETS` refuses an archive bucket
shared with another role ([Object Storage](Object-Storage#configuration)). `DAYS=0` means everything held until now, and a
negative age is refused, as is `ALL=1` beside `TABLE=` or `DAYS=`.

A re-extraction or re-chunk archives what it replaces, so the archive grows
on ordinary runs. There is no automatic retention,
as with `make logs-retention` for the logs
([Observability](Observability#retention)).

## Limits

- Nothing is purged automatically. A purge is not archived.
- `TRUNCATE` archives nothing, so `make schema-reset CONFIRM=<database>` and
  the test fixtures empty tables without a copy. `make down-volumes
  CONFIRM=all-volumes` removes the archive with all other container data.
- A question that a partial `make delete SHA= CONFIRM=<database>` rejected as
  `source_changed` comes back rejected, because nothing archives an update.
  A person decides it again.
- A column added `NOT NULL` since a row was archived takes its server
  default, or the restore stops and names the column.
- Only `make archive-purge` empties the archive. Running `make delete` twice
  does not.

See also [Operations](Operations) and [Make Reference](Make-Reference).

---

*Source:
[`backend/archive/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/archive/README.md)*
