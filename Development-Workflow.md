# Development Workflow

How to set up the repository, lint, test and commit. For the test layers, see
[Testing](Testing). For the design, see
[the architecture page](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/architecture.md).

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
make test-fast     # no spaCy, no pyright, no containers: seconds
make lint
make typecheck
make test          # everything that gates but smoke
```

`make test-fast` is a check while editing and does not replace `make test`.

### Working on one stage

Run a drain on the host, in the foreground, against the containerised
database:

```bash
make extract-status
make extract-start SHA=<sha256>      # queue one document
make extract                         # drain once; refuses while extract-worker runs
```

The traceback appears in the terminal and Ctrl-C stops the drain. The bare
drain takes the whole queue, so narrow the verb before it. `make` refuses a host drain while that stage's worker is running
and prints the command that stops it.

The container workers build the dataset. A host drain writes the same tables,
so do not build the dataset with one.

## Code conventions

- Every module and public definition has a docstring (ruff's pydocstyle
  rules, Google convention, checked by `make lint`).
- No backend service imports another. Each owns a repository over the shared
  models and passes plain dataclasses across its boundaries.
- A service package re-exports nothing. A caller imports the submodule it
  wants (`from extraction.repository import PassageQueue`), which keeps
  litellm, Docling, gensim and spaCy out of the API process.
- A stage splits database access into a queue (claims rows, records outcomes)
  and a catalogue (reads back what it produced). An API route imports only one.
- There are no defaults in code. A missing setting stops the service at
  start-up, naming itself.
- A shortcut with a known ceiling carries a `ponytail:` comment naming the
  ceiling and the upgrade path.

## Adding a setting

1. Declare it in `configs/env/backend.env`, or the one file its kind belongs
   in. A name appears in exactly one file.
2. Describe it in `backend/settings/catalog.py`: type, bounds and what it
   stales.
3. Read it in the stage's `config.py` with one of the named readers.
4. Document it in the service README and
   [Configuration Reference](Configuration-Reference).

`test_settings_documented` fails on a missed step 1, and
`test_settings_catalogued` on steps 2 and 3. `invalidates` in the catalogue
names the stages whose stored output the setting produced, directly only:
naming `parsing` covers what cascades from it. A setting that only shapes the
next run names nothing. The frontend draws its controls from the catalogue.

## Adding a migration

```bash
make migration m="add the dropped counts"
```

Read the generated revision before applying it. Autogenerate does not see a
CHECK constraint's body, a trigger, a data backfill or an extension. Write
those by hand: `test_schema.py` compares every CHECK body against the models.

```bash
make schema                          # apply
make schema-down CONFIRM=<database>  # take it back off and check that it works
make schema-status
```

Every revision must be reversible:
`tests/integration/database/test_migration_rollback.py` applies and reverses
each one. See [Database Schema](Database-Schema#the-revisions).

## Adding a route

Write it in `backend/api/routes/`, update the committed fixture
`tests/contract/openapi.json`, and spell any filter as a `Literal` listed in
`tests/static/test_api_vocabularies.py`.

## Adding a gate or a check

Add the code to the enum in `backend/database/qa_generator/outcomes.py`, write
the migration that widens the CHECK constraint, implement it in the checker
(cheapest check first), and add it to the frontend's `_GATES` (questions) or
checks list (facts). Add a regression row to
`tests/regression/test_fact_verdicts.py` or
`tests/regression/test_question_verdicts.py`. A refused row is stored, never
dropped.

## Adding a question type

Add the `QuestionType` enum value and its CHECK constraint (by migration), a
`TypeSpec` in `backend/question_generation/types.py`, the route's `Literal`,
the frontend's `_TYPES`, and `QUESTIONS_TYPE_MIX` in `backend.env`.

## Dependencies

```bash
poetry add --group nlp some-package
make lock         # rewrite both image locks under poetry.lock's pins
make audit        # known advisories against both image locks and poetry.lock
```

`make lock` needs the container engine, not compose. It resolves
`backend/api/requirements.lock` and `frontend/requirements.lock` in the
image's base under `poetry.lock`'s pins, and
`tests/static/test_requirements_lock.py` checks them. CI uses `ubuntu-24.04`
and poetry 2.3.2. Torch and torchvision come from PyTorch's CPU index on
Linux, because nothing here uses a GPU.

## Documentation

Each service documents itself beside its code. Update the stage's
`README.md` for a behaviour change, `docs/make.md` for a `make` target, and
`backend.env`, `catalog.py`, the service README and `docs/configuration.md`
for a setting. Five services pin their surface in `test_facts_pinned.py`,
`test_topics_pinned.py` and `test_intake_pinned.py`: changing a pinned surface
fails the test on purpose, so edit the test in the same commit and say why.
Where this wiki and a repository file disagree, the file wins.

## Committing

Stage only what was touched, and write a message that says what changed and
why. CI requires the `gate` job: see
[Testing](Testing#continuous-integration).

## Next

- [Testing](Testing)
- [Architecture](Architecture)
- [Design Decisions](Design-Decisions)

---

*Authoritative source:
[`docs/architecture.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/architecture.md),
[`tests/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/tests/README.md) and the service READMEs*
