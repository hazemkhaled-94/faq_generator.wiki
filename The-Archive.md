# The Archive

**Every deletion is the first of two.** This page is what the first one
leaves behind, and the second one that takes it.

```bash
make archive                                           # what is held, by table, with its age
make archive-purge TABLE=questions CONFIRM=<database>  # one table's rows
make archive-purge DAYS=30 CONFIRM=<database>          # everything held longer than that
make archive-purge ALL=1 CONFIRM=<database>            # the whole thing, objects included
```

---

## The archiving is a trigger

```
DELETE on any table  ──▶  archive_deleted_row()  ──▶  archived_rows
                                                       (table_name, payload, archived_at)
```

An `AFTER DELETE … FOR EACH ROW` trigger on all thirteen of the other tables, one
shared function, both created by the first migration. Nothing in the pipeline
calls it, and only the restore reads what it writes.

It is a trigger because **the services are not where most of the deleting
happens.** `make delete SHA=… CONFIRM=<database>` removes one row; the foreign keys take its
passages, their topic memberships and their citations, then the orphan
trigger on `fact_passages` takes every bridge resting on a passage that is
gone and every other fact left resting on none, then the one on
`question_facts` takes every question left with no fact, then the cascade on
`follows_id` takes the follow-ups of those and the cascades on `assessments`
their judgements. One command, up to nine tables, and **only the first row
passes through Python.**

The same holds for a re-chunk, a re-extraction, a `questions-rerun`, or a
statement somebody types into Adminer. What a row *was* is known in exactly
one place: the moment PostgreSQL removes it.

The objects are the other half. The removal paths **move** them into the
`archive` bucket rather than dropping them, keyed `{origin}/{key}@{UTC time}`
— so a key still says which bucket it came out of, and a second deletion of
the same key keeps a second copy. A copy taken before the stamp is keyed
`{origin}/{key}`. See [Object Storage](Object-Storage).

| Deletion | What it archives |
|---|---|
| `make delete SHA= CONFIRM=<database>` | The document's rows and everything cascading from them; its file and its parsed form |
| `make delete-derived SHA= CONFIRM=<database>` | Its passages, and by cascade its facts and questions |
| `make wipe` | All of that for every document, plus the upload history and the topics |
| `make topics-delete` | Every topic and membership, the stored factorisations and the pyLDAvis figures |
| A re-chunk, a re-extraction, a rerun | Whatever the new run replaced |
| Anything typed into psql or Adminer | The same, because it is not the caller that decides |

---

## Not a soft delete

There is no `deleted_at` column anywhere, deliberately. That would be a
predicate every query in every repository has to grow and one of them will
forget, and the partial indexes serving the [queue](The-Queue-Model) columns
would have to carry it too.

The live tables still lose the row, so **nothing that already works reads
differently**, and `archived_rows` is a table nothing joins to.

The cost is that there is no undo, only a restore:

```bash
make restore-documents                         # the deletions held, by minute
make restore-documents SINCE=2026-10-07T09:14  # everything archived from then on
```

It puts every row archived at or after `SINCE` back with
`jsonb_populate_record`, in foreign-key order, primary keys included, and
copies the files, parsed forms, figures and models of the documents and
topics among them back out of the bucket. It is a copy: the archive keeps
what it held.

- **A row whose key a live row holds is skipped**, and so is an object
  already in its bucket. A second run restores nothing.
- **A row or an object archived twice comes back as its newest copy.** The
  newest object is the one the store wrote last, whatever `SINCE` says.
- **A row whose parent is gone is left behind.** It rests on nothing, so it
  stays in the archive and the run counts it; the other rows go back in one
  transaction.
- **A restored question keeps its release only where it still belongs to
  one.** The release stays where a question live all along holds the same id,
  and since v0.4.4 a follow-up also needs the turn it follows still accepted
  and released in it; otherwise the question, and every turn below it, comes
  back accepted but undrawn.
- **A fact left resting on no passage is dropped.** Its citations were left
  behind, and the trigger that drops such a fact fires only on `DELETE`, so
  the restore does it, with the question links that cascade from it.
- **`SINCE` is required.** The archive also holds every row a rerun
  replaced, and restoring those would put them beside their replacements.

**The `embedding` comes back NULL.** It is the one column not kept: a vector
renders as about 13 kB of text a row, ten times everything else a fact holds,
and it is recomputed from the text it belongs to. `make extract-embed` puts
the passages' and the facts' back; nothing writes a stored question's again.

The key is dropped from the jsonb rather than the column named per table.
`jsonb - text` on a row without that key is the row unchanged, so one
function serves the four tables carrying a vector and the nine that do not.

---

## What a purge measures age by

**The database's clock, read once.** The purge reads `now()` less the age
from the database and cuts both halves at that moment: `archived_at` and an
object's `LastModified` alike. The host running the purge is not asked.

`TABLE=` is about rows and leaves the bucket alone — an archived upload
belongs to no table. `DAYS=` and `ALL=1` take the objects too.

`DAYS=` refuses an age below zero, and `DAYS=0` is everything held until
now. `DAYS=` and `ALL=1` each warn and pause first, and `ALL=1` beside
`TABLE=` or `DAYS=` is refused.

---

## It grows on ordinary runs

By design, and worth knowing before the disk says so. A re-extraction
deletes the facts it replaces, a re-chunk deletes the passages, and the
topic queue deletes its own pending rows. All of that is archived.

`make archive` is how you see it, and there is **no automatic retention** —
nothing is purged until somebody purges it. That is the same bargain
`make logs-retention` makes for the logs; see
[Observability](Observability#retention).

---

## What is *not* archived

`TRUNCATE` fires no row trigger, and the test fixtures empty tables with it.
Two commands go further and take `archived_rows` itself, so neither leaves a
copy:

```bash
make down-volumes CONFIRM=all-volumes  # the containers' data, all of it
make schema-reset CONFIRM=<database>   # every table dropped, rebuilt from the revisions
```

---

## Known edges

- **Nothing is ever purged automatically.** The archive grows until
  `make archive-purge` runs.
- **`TRUNCATE` archives nothing.** See above.
- **The embedding does not come back.** Restored passages and facts carry
  NULL until `make extract-embed`; a restored question keeps NULL.
- **A restore after `make delete-derived` leaves the document marked `new`
  for chunking.** That was an update, which nothing archives, so the next
  `chunk-start` re-chunks the restored passages.
- **A question the deletion rejected comes back rejected.** A partial
  `make delete SHA= CONFIRM=<database>` rejects, as `source_changed`, every question that loses
  one fact and keeps another. That was an update, which nothing archives, so
  the restore puts every fact link back and leaves the status as it is; a
  person decides it again.
- **A column added `NOT NULL` since a row was archived rolls the whole
  restore back.** The older payload has no value for it, and it is filled
  with NULL rather than the column's default.
- **A purge is not itself archived.** Otherwise it would write one row for
  every row it took.
- **`make delete` twice is not a way to purge.** The second deletion has no
  document to delete. `make archive-purge` is the only thing that empties
  the archive.

---

## Next

- [Operations](Operations) — the deletions that fill this
- [Database Schema](Database-Schema) — the tables the trigger sits on, and the one it fills
- [Object Storage](Object-Storage) — the `archive` bucket
- [Make Reference](Make-Reference)

---

*Authoritative source:
[`backend/archive/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/archive/README.md)*
