# The Archive

**Every deletion is the first of two.** This page is what the first one
leaves behind, and the second one that takes it.

```bash
make archive                          # what is held, by table, with its age
make archive-purge TABLE=questions    # one table's rows
make archive-purge DAYS=30            # everything held longer than that
make archive-purge ALL=1              # the whole thing, objects included
```

---

## The archiving is a trigger

```
DELETE on any table  ──▶  archive_deleted_row()  ──▶  archived_rows
                                                       (table_name, payload, archived_at)
```

An `AFTER DELETE … FOR EACH ROW` trigger on all ten of the other tables, one
shared function. Nothing in the pipeline calls it and nothing reads what it
writes.

It is a trigger because **the services are not where most of the deleting
happens.** `make delete SHA=…` removes one row; the foreign keys take its
passages, their topic memberships and their citations, then the orphan
trigger on `fact_passages` takes every fact resting on a passage that is
gone, then the one on `question_facts` takes every question left with no
fact, then the cascade on `follows_id` takes the follow-ups of those. One
command, six tables, and **none of it passes through Python that could have
taken a copy.**

Neither does a re-chunk, a re-extraction, a `questions-rerun`, or a
statement somebody types into Adminer. What a row *was* is known in exactly
one place: the moment PostgreSQL removes it.

The objects are the other half. The removal paths **move** them into the
`archive` bucket rather than dropping them, keyed `{origin}/{key}` — so a
key still says which bucket it came out of. See
[Object Storage](Object-Storage).

| Deletion | What it archives |
|---|---|
| `make delete SHA=` | The document's rows and everything cascading from them; its file and its parsed form |
| `make delete-derived SHA=` | Its passages, and by cascade its facts and questions |
| `make wipe` | All of that for every document, plus the upload history and the topics |
| `make topics-delete` | Every topic and membership, and the pyLDAvis figures |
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

The cost is that there is no undo. Restoring is a person's job, and the
payload is shaped for it — `jsonb_populate_record` takes a row back, in
foreign-key order, primary keys included:

```sql
INSERT INTO questions
SELECT * FROM jsonb_populate_record(NULL::questions, payload)
FROM archived_rows
WHERE table_name = 'questions' AND archived_at > now() - interval '1 day';
```

**The `embedding` comes back NULL.** It is the one column not kept: a vector
renders as about 13 kB of text a row, ten times everything else a fact holds
— 90 MB against 8.6 MB over the corpus this was measured on — and it is
recomputed from the text it belongs to. `make extract-embed` and the
question embedder put it back.

The key is dropped from the jsonb rather than the column named per table.
`jsonb - text` on a row without that key is the row unchanged, so one
function serves the four tables carrying a vector and the six that do not.

---

## What a purge measures age by

Each half measures it **by the clock that wrote it**: `archived_at` against
the database's `now()`, an object's age against its own `LastModified`.

A host computing one cutoff for both would purge by however far its clock
has drifted from theirs, which on a container runtime is minutes.

`TABLE=` is about rows and leaves the bucket alone — an archived upload
belongs to no table. `DAYS=` and `ALL=1` take the objects too.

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

`TRUNCATE` fires no row trigger. Two things in this project use it, and
neither leaves a copy:

```bash
make down-volumes     # the containers' data, all of it
make schema-reset     # every table, rebuilt from the revisions
```

The test fixtures empty tables the same way.

---

## Known edges

- **Nothing is ever purged automatically.** The archive grows until
  `make archive-purge` runs.
- **`TRUNCATE` archives nothing.** See above.
- **The embedding does not come back.** A restored row carries NULL until
  the stage that writes it runs again.
- **A purge is not itself archived.** Otherwise it would write one row for
  every row it took.
- **`make delete` twice is not a way to purge.** The second deletion has no
  document to delete. `make archive-purge` is the only thing that empties
  the archive.

---

## Next

- [Operations](Operations) — the deletions that fill this
- [Database Schema](Database-Schema) — the ten tables the trigger sits on, and the eleventh it fills
- [Object Storage](Object-Storage) — the `archive` bucket
- [Make Reference](Make-Reference)

---

*Authoritative source:
[`backend/archive/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/archive/README.md)*
