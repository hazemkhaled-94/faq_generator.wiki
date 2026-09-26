# Operations

Running the stack day to day.

## Starting and stopping

```bash
make dev            # certificates, every service, wait for Postgres, create the schema
make up             # start services
make down           # stop services, KEEP data
make down-volumes   # stop services and DELETE all data
make prune          # remove dangling images
```

`make dev` is the one command a first run needs. It pulls several images the
first time and takes a few minutes.

## A normal run

```bash
# 1. put documents in, through the Upload page or the API

# 2. move them through, one stage at a time
make parse-start     && make parse
make chunk-start     && make chunk
make extract-start   && make extract
make topics-discover
make questions-start && make questions

# 3. draw the release
make questions-balance
```

Or switch on the [orchestrator](Orchestration) and let it decide.

### Watching it

```bash
make parse-status
make extract-status        # passages by state, and facts held
make questions-status
make logs                  # everything
make spend LOG=run.log     # what a captured run's model calls cost
```

The **1 · Where the corpus is now** dashboard in Grafana shows every queue at once.

## What to expect

| | |
|---|---|
| Extraction and question generation | The two expensive stages. Per-stage wall clock and spend are in [Measurements](Measurements) |
| First `question-worker` start | **2.2 GB** downloaded before it claims anything |
| A full run | **hours**, not minutes |

## Deleting things

```bash
make delete SHA=<sha256>          # a document and everything from it
make delete-derived SHA=<sha256>  # only its passages and facts
make wipe                         # every document, then the topics
make topics-delete                # every topic, membership and figure
```

Each of those is the **first of two deletions**. An AFTER DELETE trigger on
every table copies the row into `archived_rows`, and the removal paths move
the objects into the `archive` bucket instead of dropping them:

```bash
make archive                      # what is held, by table, with its age
make archive-purge DAYS=30        # the second deletion. This one is final
```

Nothing purges itself, so the archive grows — on ordinary runs too, because
a re-extraction and a re-chunk delete what they replace. `make archive` is
how you see it. See [The Archive](The-Archive).

These two are still irreversible and **archive nothing** — `TRUNCATE` and a
dropped volume fire no row trigger:

```bash
make down-volumes                 # the containers' data, all of it
make schema-reset                 # every table, rebuilt from the revisions
```

Deleting a document takes **everything derived from it**: its passages, their
topic memberships, the facts on them, and — through the trigger on
`question_facts` — the questions resting on those facts.

**What it does not take is `topics`.** A fit is over the corpus rather than
over a file, so deleting every document leaves the topics standing, describing
passages that are gone. Nothing is broken by that — the next fit replaces
every row — but it is why `make wipe` runs both.

## Applying a configuration change

A worker picks a change up **on the row it claims next**. **Nothing is
requeued.**

If the change means what a stage already produced was made under the old
value, the surface you used says so and **names the stage**. Then:

| If you changed | Run |
|---|---|
| a fact check or a digest bound | `make extract-revalidate` — **no model call** |
| `EXTRACTION_MIN_OTHER_SHARE` | `make extract-recap` — no model call |
| how vocabulary or language is read | `make chunk-revocabulary` — no re-chunk |
| a question gate's bounds | `make questions-reverify` — no model call |
| `EXTRACTION_KINDS`, or a prompt | `make extract-rerun` — **hours** |
| how sentences are split | `make chunk-rerun` — **takes the facts with it** |

See [Configuration Reference](Configuration-Reference).

## Schema changes

```bash
make schema-status     # where the database is
make schema            # apply everything outstanding
```

After pulling a change that adds a migration, run `make schema`. The workers
will fail against a database that is behind.

## Backups

Nothing here backs itself up. The three things that hold state:

| | Holds | Regenerable |
|---|---|---|
| PostgreSQL | every row | **no** |
| SeaweedFS `documents` | the uploaded bytes | **no** — this is the source of truth |
| SeaweedFS `parsed` | converted documents | yes, by re-parsing (expensive) |
| SeaweedFS `export` | topic figures | yes, by refitting |

**`documents` and PostgreSQL are what to back up.** A corpus can be rebuilt
from the uploaded bytes, but only by paying for every conversion and every
model call again.

## Log retention

```bash
make logs-retention                        # 30 days in Elasticsearch
make logs-retention LOGS_RETENTION_DAYS=90
make logs-prune                            # 30 days of files on the volume
make logs-prune LOGS_KEEP_DAYS=7
```

**Retention has two halves and these are both of them.** `logs-retention`
ages what **Elasticsearch** holds and deletes no file; `logs-prune` ages the
**files** the shipper read them out of, in both directories. Each process
writes `{service}-{host}-{pid}.log`, so a recreated container and a host
command each leave a file behind for ever.

`logs-retention` is **run once**, against a running stack, after the shipper
has written something. Elasticsearch remembers it, and every backing index
the stream rolls over to afterwards inherits it.

**Until it has run, nothing is deleted.** That is the state the stack ships
in.

## Grafana's database role

Grafana reads the application database as `grafana_reader`, which holds
`SELECT` and nothing else — **a dashboard is a place people paste SQL into,
and the application role can `DROP`.**

The role is created by `configs/postgres/init.sh`, which **only runs on the
first boot of an empty volume**. On a stack that already has one:

```bash
podman compose exec postgres bash /docker-entrypoint-initdb.d/init.sh
```

## Failure, and why every one is recoverable

A row a worker died holding is **failed by the next run of that stage**, with
the reason recorded, rather than being left claimed and invisible. `retry`
then returns it to the queue.

**There is no state a row can reach that nothing can move it out of.**

A stage's failure is **never an HTTP 500**. It is recorded against the row and
read back through `/{stage}/status` — a document that failed to parse is a 200
with a reason in it.

```bash
make parse-retry              # every failed document
make extract-retry PASSAGE=42 # one passage
```

## Upgrading

1. `make down`
2. pull the change
3. `make install` — if dependencies moved
4. `make up`
5. `make schema` — if migrations were added

An image change needs a rebuild:

```bash
podman compose build api
```

`make lock` rewrites `backend/api/requirements.lock` when the API's
dependencies change.

## Next

- [Scaling](Scaling)
- [Observability](Observability)
- [Troubleshooting](Troubleshooting)
- [Make Reference](Make-Reference)

---

*Authoritative source:
[`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md)*
