# Testing

Twelve layers and nine markers. `make test` runs every layer that gates a
merge except `smoke`, which CI runs as its own job. `eval` and `perf` never
gate.

```bash
make test           # everything that gates but smoke; starts its own containers
make test-fast      # no spaCy, no pyright, no containers
make test-unit      # all but integration, smoke, eval and perf
make test-integration
make test-e2e
make test-smoke     # build both images and look inside them
make test-eval      # score the served model on the golden passages
make test-perf      # time the ceilings named in the code
make test-coverage  # the gating layers, with a coverage report
make mutation       # change a gate and see whether a test notices. Hours
```

## The layers

| Directory | What it covers | Needs |
|---|---|---|
| `static/` | The repository against itself: settings, migrations, locks, workflows, env files, compose, Makefile recipes, dashboards, prompt digests, import contracts, documentation links and pyright at zero | nothing |
| `unit/` | One module at a time, with no network or disk. Includes the Dagster code location | spaCy, for some |
| `property/` | Invariants over generated input, with hypothesis, the text readers' among them: figures, dates, units, ranges, references, sentence cuts, list depth and headings, in five languages | spaCy, for some |
| `regression/` | The verdicts the checks have always reached, and the `duplicate` and `over_cap` refusals. An open defect is a strict expected failure, so its fix fails the table until the row is moved | spaCy, and the embedder for the fact refusals |
| `contract/` | The OpenAPI surface, declared refusals, and calls generated from the OpenAPI document against every read route (`unsupported_method` is off, because `POST /questions/{action}` is a real route) | a container |
| `integration/` | The database, the object store and the HTTP surface | a container |
| `e2e/` | One document through every stage in this process, then the bridge pass, release draw, assessment and workbook export, with models stood in | a container |
| `golden/` | Real PDFs through the real converter and chunker, against stored snapshots (CC BY 4.0, see `pdfs/ATTRIBUTION.txt`). `make test-golden` runs it; `make golden-refresh` updates the snapshots | the cached Docling and tokenizer weights |
| `frontend/` | Each Streamlit page, against a scripted backend | nothing |
| `smoke/` | Both images built and inspected, and the compose file resolved | a container engine |
| `eval/` | A real served model reading the golden passages, judging phrasing and writing questions | a served model |
| `perf/` | The ceilings named in the code, as budgets of five times the measured mean | nothing |

## The markers

`--strict-markers` is on: a misspelled marker is an error.

| Marker | Means |
|---|---|
| `nlp` | Loads a spaCy pipeline or a sentence-transformer |
| `types` | Shells out to pyright |
| `integration` | Needs a container runtime |
| `frontend` | Runs a Streamlit view |
| `e2e` | Drives the whole pipeline in this process |
| `smoke` | Builds images and reads the compose file |
| `slow` | Converts real PDFs with Docling. `make test` leaves it out, `make test-golden` runs it |
| `eval` | Scores a real served model. Never gates |
| `perf` | Times the named ceilings. Never gates |

## What the static layer catches

| Test | Checks |
|---|---|
| `test_settings_documented.py` | Every setting the code reads is named in a file that declares it |
| `test_settings_catalogued.py` | Every setting is described, and every description is read |
| `test_api_vocabularies.py`, `test_frontend_vocabularies.py` | Every filter `Literal` and the Questions page's gate list against the enum they must match |
| `test_migrations.py`, `test_schema_extensions.py` | One revision head with no gaps, and every extension the bootstrap installs |
| `test_dashboards.py` | Each dashboard panel against its datasource and fields |
| `test_requirements_lock.py` | Every declared requirement is pinned in its lock |
| `test_api_stays_light.py` | The API loads no model, converter or inference library |
| `test_facts_pinned.py`, `test_topics_pinned.py`, `test_intake_pinned.py` | The pinned surface of five services: settings, routes, answer shapes, modules |
| `test_types.py` | pyright, at zero |
| `test_workflows.py` | The CI workflows |
| `test_language_tables.py` | Every word table keyed by language has a row for each language `NLP_MODELS` names |
| `test_env_files.py` | Every `${...}` compose interpolates is declared, and `.env.example` holds a placeholder for every secret |
| `test_makefile.py` | The Makefile read through `make -n` |
| `test_import_contracts.py`, `test_architecture.py` | The two contracts in `.importlinter`, and the architecture page's layer graph |
| `test_prompts_pinned.py` | Every recorded prompt, by digest |
| `test_prompts_are_rascef.py`, `test_prompts_name_no_domain.py` | Every prompt follows the RASCEF shape and names no subject |
| `test_log_fields.py` | Every log field is declared to the shipper |
| `test_tool_names.py`, `test_review_datasets.py` | Stage names agree across Dagster, Argilla and other tools, and no two names in an Argilla dataset collide |
| `test_the_image_carries_the_backend.py` | Every first-party backend module is in the image |
| `test_doc_links.py` | Every relative link in a README resolves, with the headings it names |
| `test_pages_are_the_only_way_in.py` | No frontend test reaches past the page object or imports the bare name `conftest` |
| `test_fake_backend_matches_the_api.py` | Every fake response in the frontend tests against the dataclass the API serialises |

## A prompt is pinned, not just versioned

`static/test_prompts_pinned.py` pins the digest of every stage prompt (system
prompt, user template and response schema) under its module's
`PROMPT_VERSION`. After changing a prompt, bump the version and write down the
new digest. See [Prompts And Versions](Prompts-And-Versions).

## Import and dependency checks

`make lint-imports` runs import-linter over `.importlinter`: a stage sits
above what it shares, and no backend service imports another. `make deps` runs
deptry: an unused declared dependency, an undeclared import, or a package
reached only through another. CI runs `make deps` in the `static` job.

## What never gates

`tests/eval/` prints its numbers and asserts little, because a model's
answers vary between runs. It asserts only that each piece works: the
round-trip gate splits the golden questions, each phrasing judgement beats a
constant judge, and extraction and the writer produce something. Every eval
test skips when `LLM_MODEL` is unset.

`tests/perf/` runs nightly and by hand, not on pull requests: a wall-clock
budget on a shared runner measures the runner.

## Tests that skip rather than download 2.2 GB

`unit/nlp/test_embedding.py` and `regression/test_fact_refusals.py` skip
unless `EMBEDDING_MODEL` is cached. Skips on a missing weight go through
`weights.unavailable`, which fails when `REQUIRE_MODELS=1`, as in the nightly
`weights` job.

## How the tests are written

`conftest.py` sets the environment, and `factories.py` and
`integration/seed.py` build rows. Drivers (`drivers.py` and the `*_drivers.py`
files under `unit/`) hold one object per thing under test, and
`frontend/pages.py` is one page object over every view. A layout or schema
change is then one edit in a driver.

Stood in: the database and buckets in layers that start no container, the
backend in `frontend/`, the served models, and in `e2e` the PDF converter,
the embedder and the topic fit.

## Tests written against mutants and missed branches

`make mutation` changes six modules one mutant at a time: the question
gates, `balance`, `selection`, `models` and `planning`, and
`extraction.validation`. A mutant that no test notices is a survivor. The
unit tests of those modules in `unit/questions/` and
`unit/extraction/test_fact_checker.py` include tests written to kill
survivors: each asserts the behaviour one surviving mutant changed. The
nightly `mutation` job lists the survivors left.

26 files test the branches a coverage report showed missed: 20 named
`*_branches.py`, three named `*_refusals.py` (an opinion, a restore and the
orchestrator's stop) and three more (a stopped worker giving its row back,
a vocabulary re-read of deleted passages, and a raised ordinal in a table
cell). They cover PDF repair and table joins, chunking's language split,
validation's copy check, document removal, the archive and backups, the
object-store and model clients, the question gates (abstaining judges, empty
answers and text, planned types), the export, review, the stages' announce,
publish and heartbeat, and telemetry's evaluations.
`make test-coverage` shows what is still missed.

## Not tested

The quality of the topics and the served model's taste are measurements, not
assertions. See [Measurements](Measurements).

## Continuous integration

`.github/workflows/ci.yml` runs on every pull request and push to `main`:

| Job | Runs |
|---|---|
| `setup` | Installs the dependencies |
| `static` | The `static/` layer, `make lint`, `make lint-imports` and `make deps` |
| `unit` | Everything that needs no container or served model |
| `integration` | The container layers, against pulled images |
| `smoke` | Builds and inspects both images |
| `stack` | On a push to `main` and manual runs: starts the stack from the images alone, uploads two PDFs and waits for them to be parsed and chunked |
| `coverage` | Combines the other jobs' coverage |
| `gate` | Waits for the rest. Require this job in branch protection |

`.github/workflows/nightly.yml` runs at 03:00:

| Job | Runs |
|---|---|
| `audit` | Known advisories in both locks |
| `everything` | Every layer but `eval` and `perf` |
| `mutation` | `make mutation`, with survivors in the summary |
| `ceilings` | `make test-perf` |
| `weights` | Fetches the embedding, NLI and Docling weights, then runs the tests that need them with `REQUIRE_MODELS=1` |
| `evaluate` | The model evaluation. Skips unless `LLM_MODEL` is a repository variable |

These jobs are stopped after at most these minutes, so a hung test ends its
job instead of holding a runner for six hours: `unit` 60, `integration` 30,
`smoke` 30 and `stack` 30 in CI, and `everything` 110, `mutation` 300,
`weights` 20 and `ceilings` 120 in the nightly. A job stopped this way shows
as cancelled, not failed. The short jobs have no limit, and neither has
`evaluate`: it has never scored a model, so no run gives its length. Pytest
prints every thread's stack for a test that runs over ten minutes. A manual
run of the nightly takes an optional integer `seed`, which repeats the test
order of an earlier run.

In `static/test_hosted_profile.py`, a test that waits on a background process
waits only as a hang guard, not as a bound on the host's speed: it gives a
background `make corpus-hosted` 300 s, under the ten minutes, and reaps every
process a test started, pass or fail, so a run that never ends fails its own
test and leaves nothing for a later one to trip on.
`integration/database/test_furniture_locks.py` asserts that two languages'
scoring windows overlap, not how long both take.

`[tool.mutmut]` in `pyproject.toml` sets which modules mutation covers.

## Limits

- The integration layers start their own PostgreSQL and SeaweedFS through
  testcontainers and never touch a running stack. With no container engine
  the whole layer skips, with a reason. A skip is not a pass.
- `filterwarnings = error`, with five ignores in `pyproject.toml`, each for
  one third-party module.
- `tests/contract/openapi.json` is a committed fixture: a new route fails the
  contract test until it is updated.
- The coverage figures in [Measurements](Measurements) are a snapshot:
  `make test-coverage` re-measures.

## Next

- [Development Workflow](Development-Workflow)
- [Evaluation Harness](Evaluation-Harness)

---

*Authoritative source:
[`tests/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/tests/README.md)*
