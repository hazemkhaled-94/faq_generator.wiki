# Development Workflow

## Setting up

```bash
git clone https://github.com/hazemkhaled-94/qa_generator.git
cd qa_generator
make setup      # writes .env and configs/env/provider.env, fills every placeholder
                # then name the model in .env
make install
make doctor     # checks the tools and the config, then asks each model one question
make dev
```

See [Getting Started](Getting-Started).

## The loop

```bash
# edit

make test-fast     # no spaCy, no pyright, no containers — seconds
make lint
make typecheck

make test          # everything that gates but smoke
```

`make test-fast` is a smoke-check while editing, **not a substitute for
`make test`**.

### Working on one stage

Run a drain **on your host, in the foreground**, against the containerised
database:

```bash
make extract-status
make extract-start SHA=<sha256>      # queue one document
make extract                         # drain once; refuses while extract-worker runs
```

The traceback is in your terminal, not in a container's log, and Ctrl-C stops
it. **It is the same code the worker runs** — there is no second path. The
bare drain takes the whole queue, so narrow the verb before it, not the
drain. `make` refuses a host drain while that stage's container worker is
running and prints the command that stops it.

A host drain is for developing a stage. **The container workers build the
dataset**. Nothing keeps a host parse, chunk or extract run out of it: each
writes the same tables in the same database, so do not build the dataset with
one.

## What CI requires

`gate` is the job a branch protection rule needs to require. It waits for:

| Job | Runs |
|---|---|
| `setup` | Installs the dependencies and caches the virtualenv |
| `static` | The `static/` layer, pyright included, and `make lint`, `make lint-imports` and `make deps` |
| `unit` | Everything needing neither a container nor a served model |
| `integration` | The container layers |
| `smoke` | Builds both images and looks inside them |
| `coverage` | Combines the three jobs' shares into one figure |

See [Testing](Testing#continuous-integration).

## Code conventions

### Every module and every public definition has a docstring

ruff's pydocstyle rules (`D`, Google convention) hold every module and
public definition to it in `make lint`.

A docstring says **what**, and where there is a decision worth recording, it
says **why that decision** — not what the code does line by line.

### No backend service imports another

Each owns a repository over the shared models and passes **plain dataclasses**
across its own boundaries.

[`database/`](Database-Schema), [`blob_store/`](Object-Storage) and
[`llm/`](The-LLM-Layer) build the connections, and [`nlp/`](The-NLP-Layer)
loads the language models, beside the two a stage loads itself: parsing's
Docling converter and chunking's tokenizer.

### A service package re-exports nothing

```python
from extraction.repository import PassageQueue     # yes
from extraction import PassageQueue                # no
```

A caller names the submodule it wants, so it pays for that submodule and no
more. **That is what keeps litellm, Docling, gensim and spaCy out of the API
process.**

### Queue and catalogue are separate

A stage splits its database access in two — a **queue** that claims rows and
records outcomes, and a **catalogue** that reads back what it produced. The
API imports only one of them per route.

### There are no defaults in code

A missing setting **stops the service at start-up naming itself**.
`tests/static/test_settings_documented.py` moves that failure to the pull
request.

### Mark intentional simplifications

A shortcut with a known ceiling carries a `ponytail:` comment naming the
ceiling **and the upgrade path**:

```python
# ponytail: a poll, not LISTEN/NOTIFY. At this interval an idle worker costs
# one cheap query every few seconds; NOTIFY on the status column is the
# upgrade if that ever matters.
```

## Adding a setting

Four places, and two tests enforce three of them:

1. **`configs/env/backend.env`** — or the one file its kind belongs in; a
   name appears in exactly one. The long form, with the paragraphs
   explaining how the value was arrived at
2. **`backend/settings/catalog.py`** — the one-line version, its type, its
   bounds, and **what it stales**
3. The stage's **`config.py`** — read it with one of the named readers
4. Document it — the service README and
   [Configuration Reference](Configuration-Reference)

| Miss step | And |
|---|---|
| 1 | The service stops at start-up; `test_settings_documented` fails first |
| 2 | It **cannot be configured at all**; `test_settings_catalogued` fails |
| 3 | It is **a control that does nothing**; `test_settings_catalogued` fails |

`invalidates` in the catalogue names the stages whose stored output this
setting produced. **Direct staleness only** — naming `parsing` names the
passages, facts and questions that cascade from it. A setting that only shapes
the next run names nothing.

Adding it to the catalogue **adds it to the UI**. The pages hold no list of
settings.

## Adding a migration

```bash
make migration m="add the dropped counts"
```

**Read the generated revision before applying it.** Autogenerate compares
tables, columns, indexes, foreign keys and column comments. It does **not**
see:

- a CHECK constraint's body
- a trigger
- a data backfill
- an extension
- anything that has to happen in a particular order

The three trigger functions, the fifteen triggers and the two extensions in
the initial revision are written out by hand for that reason, and
`test_schema.py` compares every CHECK body against the models.

```bash
make schema                          # apply
make schema-down CONFIRM=<database>  # take it back off — and check that it works
make schema-status
```

Every revision is reversible, and
`tests/integration/database/test_migration_rollback.py` applies and takes back
out every one. **A revision whose `downgrade` does not work is caught before
it is merged.**

### A revision's docstring says *why*

The diff says what. Each revision after the initial one says what it
changes and what was wrong before it — see
[Database Schema](Database-Schema#the-revisions).

## Adding a route

1. Write it in `backend/api/routes/`
2. Update `tests/contract/openapi.json` — it is a **committed fixture**, and
   the contract test failing is the point
3. If it offers a filter, spell it as a `Literal` and add it to
   `tests/static/test_api_vocabularies.py`

> Two copies of one vocabulary is the failure mode. `implication` and
> `application` were written, stored and constrained for a day before the
> route's list knew about them.

## Adding a gate or a check

1. Add the code to the enum in `backend/database/qa_generator/outcomes.py`
2. Write the migration that widens the CHECK constraint
3. Implement it in the checker, in **cost order** — cheapest first
4. Add it to the frontend's `_GATES` (questions) or the checks list (facts)
5. Add a regression row to `tests/regression/test_fact_verdicts.py` or
   `tests/regression/test_question_verdicts.py`

`tests/static/test_frontend_vocabularies.py` will fail until step 4 is done.

**A refused row is stored, never dropped** — the rate at which a gate fires is
the measurement.

## Adding a question type

1. The `QuestionType` enum
2. The CHECK constraint, by migration
3. A `TypeSpec` in `backend/question_generation/types.py` — its answer form,
   its passage count, its cognitive level, and a **floor** if needing one
   passage is not the whole story
4. The route's `Literal`
5. The frontend's `_TYPES`
6. `QUESTIONS_TYPE_MIX` in `backend.env`

Steps 1 and 4 disagreeing is exactly what `test_api_vocabularies` exists to
catch.

## Dependencies

```bash
poetry add --group nlp some-package
make lock         # rewrite both image locks under poetry.lock's pins
make audit        # known advisories against both image locks and poetry.lock
```

`make lock` needs the **container engine**, not compose — compose has no
equivalent of `--target`.

`tests/static/test_requirements_lock.py` checks every requirement a service
declares is pinned in the lock it installs, and since v0.4.4 that every package
an image lock shares with `poetry.lock` is pinned at the same version: `make
lock` resolves both image locks, `backend/api/requirements.lock` and
`frontend/requirements.lock`, in the image's base under `poetry.lock`'s pins,
torch included. CI runs every job on `ubuntu-24.04` and installs poetry 2.3.2,
the version that wrote `poetry.lock`.

> **torch**: nothing here uses a GPU, so `pyproject.toml` declares PyTorch's
> CPU index as an explicit source for Linux. Without it, PyPI's Linux wheel
> brings the whole CUDA runtime — eighteen packages, three gigabytes, shipped
> in nothing.

## Documentation

Each service documents itself, **beside its code**. The root README points.

| Change | Update |
|---|---|
| A stage's behaviour | that stage's `README.md` |
| A setting | `backend.env`, `catalog.py`, the service README, `docs/configuration.md` |
| A `make` target | `docs/make.md` |
| Anything a reader would meet | the relevant wiki page |

Five services pin their README's existence and surface, in three tests —
`test_facts_pinned.py`, `test_topics_pinned.py`, and `test_intake_pinned.py`
for ingestion, parsing and chunking.
Changing a pinned surface **fails that test on purpose**: unfreezing means
editing the test in the same commit and saying why.

> Where this wiki and a repository file disagree, **the file wins**. It is
> next to the code and is the one a test can check.

## Committing

Commit at the end of a task that changed files. Stage what you touched, and
write a message describing **what actually changed** and why.

The repository's own history is worth reading as an example — the commit
messages carry the measurements behind the decisions.

## Next

- [Testing](Testing)
- [Architecture](Architecture)
- [Design Decisions](Design-Decisions)

---

*Authoritative source:
[`README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md#how-it-is-put-together),
[`tests/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/tests/README.md) and the service READMEs*
