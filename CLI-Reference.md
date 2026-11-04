# CLI Reference

Every stage answers the same command line, and its flags mirror the stage's
HTTP surface. [`make`](Make-Reference) wraps these commands and sources the
configuration.

## The shared stage command line

```
python -m <stage>.run [--status|--start|--stop|--retry|--reclaim|--rerun|--wait]
                      [--only SCOPE=VALUE] [--watch]
```

| Flag | Does | Has a route |
|---|---|---|
| `--status` | Report the queue depth | yes |
| `--start` | Queue the rows never asked for | yes |
| `--stop` | Take back what has not begun | yes |
| `--retry` | Return failed rows to the queue | yes |
| `--rerun` | Queue every row again, finished ones included, then drain. Runs the preflight first | yes |
| `--reclaim` | Return a row a dead worker still holds, without waiting out its lease. Narrow it with `--only` unless the stage is stopped | yes |
| `--wait` | Wait for the stage's container worker to empty the queue, logging counts. Exits 3 when rows failed meanwhile, 75 when told to stop, and 75 when nothing is in progress and the pending count has not moved for the queue's lease (the worker is not draining). Not in topic modelling | no |
| `--only SCOPE=VALUE` | Narrow the action to one item. Refused on a bare drain, and on `--rerun` while rows outside it are queued. Topic modelling ignores it | no |
| `--watch` | Drain, and keep draining | no |
| (no flag) | Drain the queue once, in the foreground, and stop | no |

`reclaim` moves an `in_progress` row, so use it only when that row's worker is
known to be gone ([The Queue
Model](The-Queue-Model#reclaim-and-why-it-asks-to-be-narrowed)). `--only` with
nothing to narrow is refused. A narrowed `--rerun` is refused while rows
outside it are queued, and names the `--stop` that takes them back. The
actions are mutually exclusive.

## The six stage modules

```bash
python -m preprocessing.parsing.run   --status
python -m preprocessing.chunking.run  --start --only document=<sha256>
python -m extraction.run              --retry --only passage=42
python -m topic_modelling.run         --discover
python -m question_generation.run     --rerun --only topic=7
python -m assessment.run              --start --only kind=question
```

| Module | `--only` takes |
|---|---|
| `preprocessing.parsing.run` | `document=<sha256>` |
| `preprocessing.chunking.run` | `document=<sha256>` |
| `extraction.run` | `document=<sha256>`, `passage=<id>` |
| `question_generation.run` | `topic=<id>` |
| `assessment.run` | `kind=<fact\|topic\|question>` |
| `topic_modelling.run` | none (ignores `--only`) |

A scope a stage does not accept, and a value its column cannot hold, are
refused (the API answers `unknown_scope` and `invalid_value`).

## Stage-specific flags

| Module | Extra flag | Does |
|---|---|---|
| `preprocessing.chunking.run` | `--revocabulary` | Re-read stored passages' language and lemmas. No re-chunk |
| `extraction.run` | `--revalidate` | Re-judge every stored fact. No model call |
| `extraction.run` | `--bridge` | Read each topic's passage groups for bridges. Checks the model answers first, and refuses while an accepted question cites a bridge it would replace. `--force` deletes those anyway, and `--missing` reads only topics holding no bridge and deletes none (what `make corpus` runs). Neither is listed by `--help` |
| `extraction.run` | `--recap` | Re-apply the atomic cap. No model call |
| `extraction.run` | `--dedup` | Re-decide every stored `duplicate` refusal under today's rule, remove citations an earlier refusal folded into the fact it repeated, and re-judge and re-cap the passages of refusals given back. No model call |
| `extraction.run` | `--embed` | Write vectors onto stored passages, facts and questions. No model call. Does not apply the dedup gate |
| `question_generation.run` | `--reverify` | Re-check stored questions. No model call |
| `question_generation.run` | `--rescore` | Rewrite stored scopes and band from what each question cites now. No model call. Run after `--dedup`, and after a topic refit once `--reverify` has run |
| `question_generation.run` | `--rejudge` | Ask the verifier whether the passages settle each accepted unanswerable question, and reject those they do. Proves the verifier answers first |
| `question_generation.run` | `--balance` | Draw the balanced release over every accepted question. Refuses `--only` |
| `assessment.run` | `--enrol` | Create an assessment for every artefact that has none, without queuing any |

Topic modelling has no `--start` or `--rerun`, so its parser has actions of
its own, in the same group as `--status`, `--stop` and `--retry`. It has no `--reclaim`
either: a fit is one request row.

| Action | Does |
|---|---|
| `--discover` | Queue a fit. With no other flag, queue it and run it |
| `--visualise` | Write each stored figure to `topics/<language>.html` |
| `--render [--language CODE]` | Redraw each language's figure, or one, from its stored model |
| `--delete` | Delete every topic, membership, figure and stored model |

## The other command lines

### Ingestion

```bash
python -m ingestion.run --list              # every document with its parse state
python -m ingestion.run --delete <sha256>
python -m ingestion.run --delete-derived <sha256>
python -m ingestion.run --delete-all        # every document. Irreversible
```

`make wipe` runs `--delete-all` and then `topic_modelling.run --delete`. `make
delete` and `make delete-derived` run `extraction.run --dedup` after the
deletion. The module alone does not, so run `--dedup` after calling `--delete`
or `--delete-derived` directly.

### Settings

```bash
python -m settings.run --service topics
python -m settings.run --service topics --set TOPIC_PASSES=20
python -m settings.run --service topics --unset TOPIC_PASSES
```

See [Configuration Reference](Configuration-Reference).

### Review

```bash
python -m review.run --push facts        # facts | topic-labels | questions
python -m review.run --push questions --all
python -m review.run --push questions --ids 12,40
python -m review.run --pull questions
python -m review.run --status
python -m review.run --delete            # the three review datasets. Irreversible
```

The four actions are mutually exclusive, and one is required. `--all` pushes
every row of that kind, not a sample. `--ids` pushes exactly those questions.
See [Review Workflow](Review-Workflow).

### Evaluation

```bash
python -m evaluation.run --upload extraction-golden   # extraction-golden | questions-golden | phrasing-golden
python -m evaluation.run --score extraction-golden
python -m evaluation.run --publish-prompts
```

One flag is required. See [Evaluation Harness](Evaluation-Harness).

### The question export

```bash
python -m question_generation.export --out set.xlsx --status accepted --answerable --roots-only
python -m question_generation.export --help    # every filter there is
```

`make questions-export OUT= FILTER=` wraps it.

- The Questions sheet has a Categories column after Language: the categories
  the writer was told, as `categorization=category`
  (`Phrasing=concise-and-natural`), comma-joined. It is blank for a compound
  question, a follow-up, and any question written before writer prompt version
  17.
- An unanswerable question names only its kind (`Unanswerable=out-of-corpus`),
  and its cell is blank when no kind was told (or before writer prompt version
  29). Its Answer cell reads `Expected behaviour: …`.
- `--question-type` and `--answer-form` refuse a typo, as `GET
  /questions/export` does with a 422.
- The sheets are read in one database snapshot. A document with no title is
  named by the first 12 characters of its digest.

See [Stage: Question Generation](Stage-Question-Generation#categories) and
[Unanswerable kinds](Stage-Question-Generation#unanswerable-kinds).

### How varied the questions are

```bash
python -m assessment.run --diversity --file set.xlsx [--language CODE] [--size N]
python -m assessment.run --diversity --file new.xlsx --against old.xlsx
python -m assessment.run --diversity --file set.xlsx --by category
python -m assessment.run --diversity --file set.xlsx --by kind
python -m assessment.run --diversity --file pool.xlsx --by document --size 200
```

The command measures an exported workbook's questions, one row per language,
as in Filice et al., [*Generating Q&A Benchmarks for RAG Evaluation in
Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/), ACL
2025 Industry Track. It runs with the phase off, has no route and calls no
model. `make diversity` wraps it. See [The Assessment
Phase](The-Assessment-Phase#how-varied-the-questions-are).

### Archive

```bash
python -m archive.run --status
python -m archive.run --purge --table facts --older-than 30
python -m archive.run --purge --all       # rows and objects alike. Irreversible
python -m archive.restore                 # list the deletions by the minute
SINCE=<time> python -m archive.restore    # put back everything deleted since
```

`--status` or `--purge` is required. A purge names what it purges with
`--table`, `--older-than` or `--all` (`--all` excludes the others). `make
restore-documents SINCE=<time>` wraps the restore. See [The
Archive](The-Archive).

## Running these directly

`make` sources the env files and builds the host's addresses from the
published ports (`LOADENV` and `DERIVED` in the
[Makefile](https://github.com/hazemkhaled-94/qa_generator/blob/main/Makefile)).
Running a module directly needs the same by hand:

```bash
set -a && . ./configs/env/backend.env && . ./configs/env/deployment.env && . ./.env && set +a
export DATABASE_URL=postgresql+psycopg://$APP_DB_USER:$APP_DB_PASSWORD@localhost:$POSTGRES_PORT/$APP_DB_NAME
PYTHONPATH=backend poetry run python -m extraction.run --status
```

`PYTHONPATH=backend` is needed because the backend packages are rooted there.

## `--watch`, and a bare drain on the host

`--watch` is what the six worker containers run: drain, sleep
`WORKER_POLL_SECONDS`, drain again. `SIGTERM` and `SIGINT` make the worker
stop claiming and finish the item it holds. A repeat within 2 s of the first is
the same stop and changes nothing. A later second signal, or the stage's grace
after the first (`GRACE_SECONDS`: 90 s for parsing and chunking, 270 s for
stages that call a model), returns the held row to the queue as pending and
exits 75. `compose.yaml` gives each worker a `stop_grace_period` above its
grace by `RELEASE_MARGIN` (30 s), and a test holds the two together. A worker
killed regardless is swept by the lease. A watching worker does not exit after
a stop: it waits the poll interval and tries again. It rebuilds its service
between drains when the settings change, running its `preflight` and recording
its prompts again. A failed build claims nothing and is retried after five
seconds, doubling to an hour.

A drain with no flag runs one pass in the foreground against the workers'
database, with the same code. Before it starts, it prints how many rows are
queued and the estimated cost, and handles `SIGTERM` and `SIGINT` as the
worker does. `make` refuses a host drain while that stage's
container worker runs, and prints the command that stops it. The container
workers build the dataset. A host drain writes the same tables, and nothing
keeps its rows out of the dataset: the refusal checks only that the worker is
stopped. Do not build the dataset with a host drain.

## Exit codes

| Exit | Means |
|---|---|
| `0` | Every row was worked |
| `3` | A row failed and the drain went on past it (`--retry` returns it). Or the start was refused before anything was claimed: a split the production profile cannot run, a stored row the catalogue refuses, or a model that does not answer |
| `75` | The drain stopped itself (model unreachable, no answers, spend cap, or a stop), left what it held in the queue, and wants starting again. Outranks `3` |
| other | The action could not be carried out: a bad `--only`, or a service that could not be built |

A row that fails on an error the stage did not expect stores the exception's
type and a trace id, such as `OSError (the log holds the rest, trace ...)`, and
not its text: the row is served by an open GET, and a driver's text names the
database's host and role or the object store's endpoint. The full traceback is
in the log under that trace id. A failure the stage names itself, such as an
unreadable document, stores its own sentence.

A drain stops itself, and exits 75, in three cases:

- The model could not be reached for five rows in a row (`STOP_AFTER`). The
  five go back to the queue, not to `failed`. An outage is a timeout, a refused
  connection, a 429 past its patience, a 5xx, or bad credentials, deployment
  name or permission. A request the provider rejects for that row (bad
  request, context too long, content filter) is not an outage: the row fails
  and the drain takes the next. One good row ends the count.
- Extraction's model answered nothing for half of the last 50 readable
  passages. Those passages and the one in hand go back to the queue. The stop
  lasts until the worker's settings change.
- `SPEND_CAP` is reached. The drain adds up litellm's price for each call and
  stops before claiming the row that would pass the cap. With a cap set, a
  model litellm cannot price is refused at the start.

The passes that call a model outside the drain loop obey the cap too. Each
keeps what it wrote and exits 75. `--bridge` stops between topics, and `make
extract-bridge MISSING=1` resumes. `--balance` stops between judged pairs. A
rerun pays for the twin pairs again, so the cap must exceed what one balance
costs. `--rejudge` stops between questions, and a rerun asks only for what no
run has done.

## Next

- [Make Reference](Make-Reference): the wrappers
- [The Queue Model](The-Queue-Model): what the verbs mean
- [API Reference](API-Reference): the same verbs over HTTP

---

*Authoritative source:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)*
