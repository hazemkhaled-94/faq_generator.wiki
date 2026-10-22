# CLI Reference

Every stage answers the same command line, and the flags mirror its HTTP
surface **one for one**.

Most of the time you want [`make`](Make-Reference), which wraps these and
sources the configuration for you. This page is what `make` is wrapping.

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
| `--reclaim` | Return a row a dead worker still holds, without waiting out its lease. **Narrow it** with `--only` unless the stage is stopped | yes |
| `--only SCOPE=VALUE` | Narrow the action to one item. Refused on a bare drain | — |
| `--watch` | Drain, and keep draining | — |
| *(no flag)* | **Drain the queue once, in the foreground, and stop** | — |

All six mirror the route beside them. `reclaim` is the only verb that moves
an `in_progress` row, and it is safe only when a person knows the worker
holding that row is gone. The route asks for `?confirm=true` over a whole
stage; the command line's help asks you to narrow it. See
[The Queue Model](The-Queue-Model#reclaim-and-why-it-asks-to-be-narrowed).

`--only` with nothing to narrow is refused: on its own, a drain takes the
whole queue. A narrowed `--rerun` is refused too while rows outside it are
queued, because the drain after it would take them as well; the refusal
names the `--stop` that takes them back.

The actions are **mutually exclusive** — two of them in one command silently
ran only the first, so the parser refuses it.

Run any of them with `--help`.

## The six stage modules

```bash
python -m preprocessing.parsing.run   --status
python -m preprocessing.chunking.run  --start --only document=<sha256>
python -m extraction.run              --retry --only passage=42
python -m topic_modelling.run         --discover
python -m question_generation.run     --rerun --only topic=7
python -m assessment.run              --start --only kind=question
```

### Which scopes each accepts

| Module | `--only` takes |
|---|---|
| `preprocessing.parsing.run` | `document=<sha256>` |
| `preprocessing.chunking.run` | `document=<sha256>` |
| `extraction.run` | `document=<sha256>`, `passage=<id>` |
| `question_generation.run` | `topic=<id>` |
| `assessment.run` | `kind=<fact\|topic\|question>` |
| `topic_modelling.run` | **none** — a fit has no scope to narrow to |

A scope a stage does not accept, and a value its column cannot hold, are both
refused with a message. Topic modelling takes no scope and ignores `--only`. The same refusal reaches the API as `unknown_scope`
and `invalid_value`.

## Stage-specific flags

A stage with an operation nobody else has declares it as one `Extra`, and
the parser grows a flag for it — in the same mutually exclusive group as
the six verbs.

| Module | Extra flag | Does |
|---|---|---|
| `preprocessing.chunking.run` | `--revocabulary` | Re-read stored passages' language and lemmas. No re-chunk |
| `extraction.run` | `--revalidate` | Re-judge every stored fact. **No model call** |
| `extraction.run` | `--bridge` | Read each topic's passage groups for bridges. Checks the model answers before it deletes any bridge, and refuses while an accepted question cites a bridge it would replace |
| `extraction.run` | `--bridge --force` | The same, deleting those cited bridges anyway. `--force` is read off before the shared parser, so `--help` does not list it |
| `extraction.run` | `--bridge --missing` | Read only the topics holding no bridge yet, and delete no bridge. `make extract-bridge MISSING=1` runs it, and `make corpus` runs that. `--missing` is read off before the shared parser too |
| `extraction.run` | `--recap` | Re-apply the atomic cap. No model call |
| `extraction.run` | `--dedup` | Re-decide every stored `duplicate` refusal under today's rule, and take out the citations an earlier refusal folded into the fact it repeated, then re-judge and re-cap the passages of the refusals it gave back. No model call. New in v0.2.2 |
| `extraction.run` | `--embed` | Write the vectors onto passages and facts already stored. No model call, and **it does not apply the dedup gate** |
| `question_generation.run` | `--reverify` | Re-check stored questions. No model call |
| `question_generation.run` | `--rescore` | Rewrite every stored question's scopes and band from what it cites now. No model call, and no verdict moves. For after `--dedup`, and after a topic refit that changed the topics, once `--reverify` has run. New in v0.2.2 |
| `question_generation.run` | `--rejudge` | Ask the verifier whether the passages settle each accepted unanswerable question, and reject those they do. **Calls the verifier**, and proves it answers before the first question. New in v0.2.2 |
| `question_generation.run` | `--balance` | Draw the balanced release over every accepted question. **Refuses `--only`** |
| `assessment.run` | `--enrol` | Create an assessment for every artefact that has none, without queuing any |

**Topic modelling is the exception.** It builds its parser from a set of
actions of its own rather than from the six plus extras, because it has no
`--start` and no `--rerun` to extend. These sit in the same group as
`--status`, `--stop` and `--retry`:

| Module | Action | Does |
|---|---|---|
| `topic_modelling.run` | `--discover` | Queue a fit; with no other flag, queue it **and** run it |
| `topic_modelling.run` | `--visualise` | Write each stored figure to `topics/<language>.html` |
| `topic_modelling.run` | `--render [--language CODE]` | Redraw each language's figure, or one, from its stored model |
| `topic_modelling.run` | `--delete` | Delete every topic, membership, figure and stored model |

## The other command lines

### Ingestion

```bash
python -m ingestion.run --list              # every document with its parse state
python -m ingestion.run --delete <sha256>
python -m ingestion.run --delete-derived <sha256>
python -m ingestion.run --delete-all        # every document. Irreversible
```

`make wipe` runs `--delete-all` and then `topic_modelling.run --delete`,
because deleting every document leaves the topics standing. `make delete` and
`make delete-derived` run `extraction.run --dedup` after `--delete` and
`--delete-derived`, over the whole corpus, since v0.2.2; the module alone
does not, so run it after calling `--delete` or `--delete-derived` directly.

### Settings

```bash
python -m settings.run --service topics
python -m settings.run --service topics --set TOPIC_PASSES=20
python -m settings.run --service topics --unset TOPIC_PASSES
```

Goes through the same validation the worker would have failed at start-up
with. See [Configuration Reference](Configuration-Reference).

### Review

```bash
python -m review.run --push facts        # facts | topic-labels | questions
python -m review.run --push questions --all
python -m review.run --push questions --ids 12,40
python -m review.run --pull questions
python -m review.run --status
python -m review.run --delete            # the three review datasets. Irreversible
```

`--push`, `--pull`, `--status` and `--delete` are mutually exclusive, and
**one is required**. `--all` pushes every row of that kind rather than a
sample; `--ids` pushes exactly those questions. See
[Review Workflow](Review-Workflow).

### Evaluation

```bash
python -m evaluation.run --upload extraction-golden   # extraction-golden | questions-golden | phrasing-golden
python -m evaluation.run --score extraction-golden
python -m evaluation.run --publish-prompts
```

Mutually exclusive, one required. See
[Evaluation Harness](Evaluation-Harness).

### The question export

```bash
python -m question_generation.export --out set.xlsx --status accepted --answerable --roots-only
python -m question_generation.export --help    # every filter there is
```

The questions a filter selects, as a workbook; `make questions-export OUT=
FILTER=` wraps it. Since v0.4.2 its Questions sheet carries a **Categories**
column after Language: the categories each question's writer was told, as
`categorization=category` (`Phrasing=concise-and-natural`), comma-joined,
and blank for a question told none, which is a compound one, a follow-up,
and every question written before writer prompt version 17. Since v0.5.0 an
unanswerable question names only its kind (`Unanswerable=out-of-corpus`):
an unset `QUESTIONS_CATEGORIZATIONS` tells every unanswerable slot the
out-of-corpus kind, and only a configured value naming no kind writes one as
before kinds. Such a question, and an unanswerable one written before writer
prompt version 29, has a blank cell. An unanswerable question's Answer cell
gives what a good reply does for its kind, as `Expected behaviour: …`. See
[Stage: Question Generation](Stage-Question-Generation#categories) and
[Unanswerable kinds](Stage-Question-Generation#unanswerable-kinds).

Since v0.4.3 `--question-type` and `--answer-form` take only the types and
forms that exist and refuse a typo, as `GET /questions/export` does with a
422, where a typo wrote an empty workbook and exited 0. The Questions,
Citations and Summary sheets are read in one database snapshot, so a question
written meanwhile is on all of them or none; a control character in any
text is dropped from its cell, which Excel would otherwise refuse; and a
document with no title is named by the first 12 characters of its digest on
every sheet. The Summary sheet also counts each kind and each
`categorization=category` a question was written as.

### How varied the questions are

```bash
python -m assessment.run --diversity --file set.xlsx [--language CODE] [--size N]
python -m assessment.run --diversity --file new.xlsx --against old.xlsx
python -m assessment.run --diversity --file set.xlsx --by category
python -m assessment.run --diversity --file set.xlsx --by kind
python -m assessment.run --diversity --file pool.xlsx --by document --size 200
```

How varied an exported workbook's questions are, one row per language, as
the DataMorgana paper (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track) measures a benchmark. `--diversity` is read before
the stage's own parser and before the `ASSESSMENT_ENABLED` check, so it runs
with the phase off; it has no route and calls no model. `make diversity`
wraps it. See
[The Assessment Phase](The-Assessment-Phase#how-varied-the-questions-are).

### Archive

```bash
python -m archive.run --status
python -m archive.run --purge --table facts --older-than 30
python -m archive.run --purge --all       # rows and objects alike. Irreversible
python -m archive.restore                 # list the deletions by the minute
SINCE=<time> python -m archive.restore    # put back everything deleted since
```

`--status` and `--purge` are mutually exclusive, one required. A purge names
what it purges — `--table`, `--older-than` or `--all` — and `--all` is
refused beside either of the others. `make restore-documents SINCE=<time>`
wraps the restore. See [The Archive](The-Archive).

## Running these directly

The `make` targets source `configs/env/backend.env`,
`configs/env/deployment.env`, `configs/env/provider.env` where it exists and
`.env` for you, then build the host's addresses — `DATABASE_URL`,
`S3_ENDPOINT`, `PHOENIX_BASE_URL` and the rest — out of the published ports
(`LOADENV` and `DERIVED` in the
[Makefile](https://github.com/hazemkhaled-94/qa_generator/blob/main/Makefile)).
Running a module directly means doing that yourself:

```bash
set -a && . ./configs/env/backend.env && . ./configs/env/deployment.env && . ./.env && set +a
export DATABASE_URL=postgresql+psycopg://$APP_DB_USER:$APP_DB_PASSWORD@localhost:$POSTGRES_PORT/$APP_DB_NAME
PYTHONPATH=backend poetry run python -m extraction.run --status
```

`PYTHONPATH=backend` is needed because the backend packages are rooted there.

**Use `make` unless you have a reason not to.**

## `--watch`, and what the worker containers run

`--watch` is what the six worker containers run:

```
drain the queue  →  sleep WORKER_POLL_SECONDS  →  drain again
```

- `SIGTERM` and `SIGINT` are caught: the worker **finishes the item it holds
  and then stops**, rather than abandoning a claim a sweep would clean up.
- The wait is an `Event`, so a worker asleep between polls **wakes at once**
  rather than serving out its interval.
- A watching worker **rebuilds its service when the settings change**. The
  check sits between drains, where nothing is claimed.

## Why a bare drain on the host is useful

A drain with no flag runs **one pass in the foreground, against the same
database** the containerised workers use.

That is what you want while developing a stage: the traceback is in your
terminal, not in a container's log, and Ctrl-C stops it. **It is the same code
the worker runs** — there is no second path.

`make` refuses a host drain while that stage's container worker is running,
and prints the command that stops it. **The container workers build the
dataset**: a host drain is for developing a stage. Nothing keeps a host run
out of the dataset: a host parse, chunk or extract drain writes the same
tables in the same database as the workers, and the refusal checks only that
the stage's worker is stopped. Do not build the dataset with one.

## Exit codes

`0` on success. Non-zero when the action could not be carried out — an
unparseable `--only`, a scope the stage does not accept, `--only` with
nothing to narrow, a model that does not answer before a one-off drain, or a
service that could not be built because a setting is missing or invalid.

**A failed row is not a non-zero exit.** A drain that processed ten rows and
failed three succeeded: the failures are recorded against the rows, which is
what `--status` and `--retry` are for.

## Next

- [Make Reference](Make-Reference) — the wrappers
- [The Queue Model](The-Queue-Model) — what the verbs mean
- [API Reference](API-Reference) — the same verbs over HTTP

---

*Authoritative source:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)*
