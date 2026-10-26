# CLI Reference

Every stage answers the same command line, and its flags mirror the stage's
HTTP surface. [`make`](Make-Reference) wraps these commands and sources the
configuration.

## The shared stage command line

```
python -m <stage>.run [--status|--start|--stop|--retry|--reclaim|--rerun]
                      [--only SCOPE=VALUE] [--watch]
```

| Flag | Does | Has a route |
|---|---|---|
| `--status` | Report the queue depth | yes |
| `--start` | Queue the rows never asked for | yes |
| `--stop` | Take back what has not begun | yes |
| `--retry` | Return failed rows to the queue | yes |
| `--rerun` | Queue every row again, finished ones included | yes |
| `--reclaim` | Return a row a dead worker still holds, without waiting out its lease. Narrow it with `--only` unless the stage is stopped | yes |
| `--only SCOPE=VALUE` | Narrow the action to one item. Refused on a bare drain | no |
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
| `extraction.run` | `--embed` | Write vectors onto stored passages and facts. No model call. Does not apply the dedup gate |
| `question_generation.run` | `--reverify` | Re-check stored questions. No model call |
| `question_generation.run` | `--rescore` | Rewrite stored scopes and band from what each question cites now. No model call. Run after `--dedup`, and after a topic refit once `--reverify` has run |
| `question_generation.run` | `--rejudge` | Ask the verifier whether the passages settle each accepted unanswerable question, and reject those they do. Proves the verifier answers first |
| `question_generation.run` | `--balance` | Draw the balanced release over every accepted question. Refuses `--only` |
| `assessment.run` | `--enrol` | Create an assessment for every artefact that has none, without queuing any |

Topic modelling has no `--start` or `--rerun`, so its parser has actions of
its own, in the same group as `--status`, `--stop` and `--retry`:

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
finish its current item and stop. A watching worker rebuilds its service
between drains when the settings change.

A drain with no flag runs one pass in the foreground against the workers'
database, with the same code. `make` refuses a host drain while that stage's
container worker runs, and prints the command that stops it. The container
workers build the dataset. A host drain writes the same tables, and nothing
keeps its rows out of the dataset: the refusal checks only that the worker is
stopped. Do not build the dataset with a host drain.

## Exit codes

| Exit | Means |
|---|---|
| `0` | Every row was worked |
| `3` | A row failed, or the start was refused (an unrunnable split, a refused stored row, a model that does not answer) |
| `75` | The drain stopped itself (model unreachable, no answers, spend cap, or a stop), and its claimed row is back in the queue. Outranks `3` |
| other | The action could not be carried out: a bad `--only`, or a service that could not be built |

Failures are recorded against the rows.
[`backend/stages/`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md#what-a-drain-exits-with)
has the full list.

## Next

- [Make Reference](Make-Reference): the wrappers
- [The Queue Model](The-Queue-Model): what the verbs mean
- [API Reference](API-Reference): the same verbs over HTTP

---

*Authoritative source:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)*
