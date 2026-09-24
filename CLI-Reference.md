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
| `--reclaim` | Return a row a dead worker still holds, without waiting out its lease. **Narrow it** | **no** |
| `--only SCOPE=VALUE` | Narrow the action to one item | — |
| `--watch` | Drain, and keep draining | — |
| *(no flag)* | **Drain the queue once, in the foreground, and stop** | — |

Five of the six mirror the route beside them. `reclaim` does not, and
deliberately: it is the only verb that moves an `in_progress` row, and it
is safe only when a person knows the worker holding that row is gone. See
[The Queue Model](The-Queue-Model#reclaim-the-sixth-and-why-it-has-no-route).

The actions are **mutually exclusive** — two of them in one command silently
ran only the first, so the parser refuses it.

Run any of them with `--help`.

## The five stage modules

```bash
python -m preprocessing.parsing.run   --status
python -m preprocessing.chunking.run  --start --only document=<sha256>
python -m extraction.run              --retry --only passage=42
python -m topic_modelling.run         --discover
python -m question_generation.run     --only topic=7
```

### Which scopes each accepts

| Module | `--only` takes |
|---|---|
| `preprocessing.parsing.run` | `document=<sha256>` |
| `preprocessing.chunking.run` | `document=<sha256>` |
| `extraction.run` | `document=<sha256>`, `passage=<id>` |
| `question_generation.run` | `topic=<id>` |
| `topic_modelling.run` | **none** — a fit has no scope to narrow to |

A scope a stage does not accept, and a value its column cannot hold, are both
refused with a message. The same refusal reaches the API as `unknown_scope`
and `invalid_value`.

## Stage-specific flags

A stage with an operation nobody else has declares it as one `Extra`, and
the parser grows a flag for it — in the same mutually exclusive group as
the five verbs.

| Module | Extra flag | Does |
|---|---|---|
| `preprocessing.chunking.run` | `--revocabulary` | Re-read stored passages' language and lemmas. No re-chunk |
| `extraction.run` | `--revalidate` | Re-judge every stored fact. **No model call** |
| `extraction.run` | `--bridge` | Read each topic's passage groups for bridges |
| `extraction.run` | `--recap` | Re-apply the atomic cap. No model call |
| `extraction.run` | `--embed` | Write the vectors onto passages and facts already stored. No model call, and **it does not apply the dedup gate** |
| `question_generation.run` | `--reverify` | Re-check stored questions. No model call |
| `question_generation.run` | `--balance` | Draw the balanced release |

**Topic modelling is the exception.** It builds its parser from a set of
actions of its own rather than from the five plus extras, because it has no
`--start` and no `--rerun` to extend. These sit in the same group as
`--status`, `--stop` and `--retry`:

| Module | Action | Does |
|---|---|---|
| `topic_modelling.run` | `--discover` | Queue a fit; with no other flag, queue it **and** run it |
| `topic_modelling.run` | `--visualise` | Write each stored figure to `topics/<language>.html` |
| `topic_modelling.run` | `--delete` | Delete every topic, membership and figure |

## The other command lines

### Ingestion

```bash
python -m ingestion.run --list              # every document with its parse state
python -m ingestion.run --delete <sha256>
python -m ingestion.run --delete-derived <sha256>
python -m ingestion.run --delete-all        # every document. Irreversible
```

`make wipe` runs `--delete-all` and then `topic_modelling.run --delete`,
because deleting every document leaves the topics standing.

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
python -m review.run --pull questions
python -m review.run --status
```

Mutually exclusive, and **one is required**. See
[Review Workflow](Review-Workflow).

### Evaluation

```bash
python -m evaluation.run --upload extraction
python -m evaluation.run --score extraction
```

Mutually exclusive, one required. See
[Evaluation Harness](Evaluation-Harness).

## Running these directly

The `make` targets source `configs/env/backend.env` and `.env` for you, in the
same order the containers read them. Running a module directly means doing
that yourself:

```bash
set -a && . ./configs/env/backend.env && . ./.env && set +a
PYTHONPATH=backend poetry run python -m extraction.run --status
```

`PYTHONPATH=backend` is needed because the backend packages are rooted there.

**Use `make` unless you have a reason not to.**

## `--watch`, and what the worker containers run

`--watch` is what the five worker containers run:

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

`FOR UPDATE SKIP LOCKED` makes it safe for a host drain and a worker container
to share one queue rather than forbidden.

## Exit codes

`0` on success. Non-zero when the action could not be carried out — an
unparseable `--only`, a scope the stage does not accept, or a service that
could not be built because a setting is missing or invalid.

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
