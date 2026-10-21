# Testing

Eleven directories, eight markers. `make test` runs everything that gates a
merge but `smoke`, which CI runs as a job of its own; `eval` and `perf` never
gate and are excluded too.

```bash
make test             # everything that gates but smoke; starts containers of its own
make test-fast        # only the fast layers: no spaCy, no pyright, no containers
make test-unit        # everything but integration, smoke, eval and perf
make test-integration
make test-e2e
make test-smoke       # build both images and look inside them
make test-eval        # score the served model. NEVER gates
make test-perf        # time the ceilings the code names. NEVER gates
make test-coverage    # the gating layers, with a report
make mutation         # change a gate and ask whether a test notices. Hours
```

## The layers

| Directory | Covers | Needs |
|---|---|---|
| `static/` | **The repository against itself**: settings declared where they are read, the migration chain, the extensions the schema needs, the locks, the workflows, the env files and the compose file, the Makefile's recipes, the provisioned dashboards against the datasources and fields that serve them, the pinned surface of five services, every prompt pinned by digest, the frontend's gate list, the two import contracts, every relative link and heading a README names, and pyright at zero | nothing |
| `unit/` | One module at a time, no I/O. Includes the Dagster code location, the review round trip and the experiment evaluators | spaCy, for some |
| `property/` | Invariants over generated input, with Hypothesis | spaCy, for some |
| `regression/` | The verdicts the checks have always reached, **pinned as a table**, and since v0.2.2 the `duplicate` and `over_cap` refusals extraction makes of facts the checks passed. A defect still open is pinned as a **strict expected failure**, so its fix fails the table until the row is moved | spaCy, and the embedder for the fact refusals |
| `contract/` | The OpenAPI surface, the paths the frontend builds, the refusals each route declares, and generated calls against every read route | a container |
| `integration/` | The database, the object store and the HTTP surface, against the images compose runs | a container |
| `e2e/` | One document through every stage in this process, with the PDF converter, the served models, the embedder and the topic fit stood in for | a container |
| `frontend/` | Each Streamlit page against a scripted backend | nothing |
| `smoke/` | Both images built and looked inside, and the compose file resolved | a container engine |
| `eval/` | How a real served model reads the golden passages, answers the phrasing judgements and writes questions, and whether the round-trip gate splits the golden questions | **a served model** |
| `perf/` | The ceilings the code already names in a comment — the combination search in `adds_up`, the release draw, the composition report — as wall-clock budgets of **five times each one's measured mean**. They fail on a change of order, not on a slow laptop | nothing |

## The markers

`--strict-markers` is on, so a typo is an **error** rather than a test that
silently never runs.

| Marker | Means |
|---|---|
| `nlp` | Loads a spaCy pipeline or a sentence-transformer |
| `types` | Shells out to pyright |
| `integration` | Needs a container runtime |
| `frontend` | Runs a Streamlit view |
| `e2e` | Drives the whole pipeline in this process |
| `smoke` | Builds images and reads the compose file |
| `eval` | Scores a real served model; **never gates** |
| `perf` | Times the ceilings the code names; **never gates** |

## New in v0.2.2

No new marker and no new layer. The fixes brought these modules:

| Module | Covers |
|---|---|
| `unit/parsing/test_strikethrough.py` | Removing the words a PDF strikes through. An underline or a table rule removes nothing, and a page with no strokes comes out unchanged |
| `unit/chunking/test_furniture.py` | What a document's running heads and feet change about its passages: the chapter each page is in, and a running foot read as body text |
| `unit/extraction/test_dedup.py` | `make extract-dedup`: re-deciding every stored `duplicate` refusal, and taking the folded citations out first |
| `unit/nlp/test_numbers.py` | The numbers a statement states, a number word read as the value it names |
| `unit/nlp/test_references.py` | When a German correlate `es` is read as standing for no noun |
| `unit/questions/test_reasons.py` | Whether the evidence states a purpose, which is what a `reason` slot is dealt |
| `unit/questions/test_settles.py` | The verifier's `settles` judgement: what it is asked, and what is made of its answer |
| `unit/questions/test_rejudge.py` | `make questions-rejudge` over the accepted unanswerable questions |
| `unit/questions/test_rescore.py` | `make questions-rescore`, and the re-verify after it |
| `regression/test_fact_refusals.py` | The `duplicate` and `over_cap` refusals on stored rows, with the real checker and embedder |
| `regression/test_reason_markers.py` | Which stored `reason` questions rested on evidence that states a reason |
| `static/test_language_tables.py` | Every word table keyed by language holds a row for each language `NLP_MODELS` names |

`integration/database/test_question_queue.py` follows a folded citation
`make extract-dedup` takes out through `questions-rescore` and
`questions-reverify` against PostgreSQL. It replaced a unit test that could
not tell a fold from a single citation.

## What the static layer catches

This is the layer worth knowing about, because it catches the failures nothing
at run time would report.

| Test | Checks |
|---|---|
| `test_settings_documented.py` | Every setting the code reads is **named in a file that declares it** — the start-up failure moved to the pull request |
| `test_settings_catalogued.py` | Every setting is **described**, and every description is **read** |
| `test_api_vocabularies.py` | Every filter `Literal` against the enum it has to agree with |
| `test_frontend_vocabularies.py` | The Questions page lists **exactly** the gates the checker can reject under |
| `test_migrations.py` | The revision chain: one head, no gaps |
| `test_schema_extensions.py` | The migrations install every extension the bootstrap does |
| `test_dashboards.py` | Each panel against the datasource and fields that serve it |
| `test_requirements_lock.py` | Every requirement a service declares is pinned in the lock it installs |
| `test_api_stays_light.py` | The API loads **no model, no converter, no inference library** |
| `test_facts_pinned.py`, `test_topics_pinned.py`, `test_intake_pinned.py` | The pinned surface of five services — ingestion, parsing and chunking share the third — settings, routes, answer shapes, modules |
| `test_types.py` | pyright, at zero |
| `test_workflows.py` | The CI workflows, read as the files they are |
| `test_language_tables.py` | Every word table keyed by language — the counts, the polarity words, the purpose markers, the number words — holds a row for each language `NLP_MODELS` names, so a language added there without its rows fails here, naming each table, rather than leaving those rules silently off for it |
| `test_env_files.py` | **One name, one file.** Every `${...}` compose interpolates is declared, and one with no fallback is set; `.env.example` holds a placeholder for every secret; the image bakes the pipelines `NLP_MODELS` loads |
| `test_makefile.py` | The Makefile read through `make -n`, which runs no recipe; the one command executed is the worker guard, against a stand-in for compose |
| `test_import_contracts.py` | The two import contracts in `.importlinter`, through import-linter. deptry has no such wrapper |
| `test_architecture.py` | The architecture page's layer graph against those contracts |
| `test_prompts_pinned.py` | Every recorded prompt, by digest — see below |
| `test_prompts_are_rascef.py` | Every prompt is written to the RASCEF shape and says so in its headings |
| `test_prompts_name_no_domain.py` | No prompt names a subject: the pipeline is bound to none |
| `test_log_fields.py` | Every field a log line is labelled with is one the shipper declares |
| `test_tool_names.py` | The names one stage goes by in Dagster, Argilla and the rest, held against each other |
| `test_review_datasets.py` | No two names in an Argilla dataset's settings collide |
| `test_the_image_carries_the_backend.py` | Every first-party backend module is in the image and under the mounts |
| `test_doc_links.py` | Every relative link in a README resolves, and every heading one names |
| `test_pages_are_the_only_way_in.py` | No frontend test reaches past the page object, or imports the bare name `conftest` |
| `test_fake_backend_matches_the_api.py` | Every fake response the frontend tests use against the dataclass the API serialises |

> Two of those exist because a vocabulary drifted. `implication` and
> `application` were written, stored and constrained for a day before the
> route's list knew about them.

## A prompt is pinned, not just versioned

`static/test_prompts_pinned.py` pins every prompt a stage records by
**digest**, under the `PROMPT_VERSION` its module declares — over all three
halves that are stored: the system prompt, the user template and the response
schema.

"Two prompts are two datasets" is what the version is for, and nothing
checked it: a rule could be added to `types.py`, every question written
after it would differ from every question written before, and **both would
carry version 8**. Changing a prompt now fails this file, and the only way
to make it pass is to bump the version and write the new digest down —
which is the decision the version exists to record.

The digest and not the text, because the prompts run to hundreds of lines.
It is spelled the way `stages/prompts.py` spells it, so a pin and a stored
row compare without converting either. See
[Prompts And Versions](Prompts-And-Versions).

## Containers

The integration layers start a PostgreSQL and a SeaweedFS of their own through
**testcontainers** and **skip, with a reason**, where no container engine
answers.

**Nothing they do touches a running stack.**

> A skipped layer is not a passing one. Read the reason.

## Every warning is an error

`filterwarnings = error`, with **five ignores** in `pyproject.toml`, each
pinned to what one third-party module raises rather than to a built-in
category, so the same category from this code still fails.

## Two checks that are a tool rather than a test

import-linter runs in `make test` too, through the thin wrapper
`static/test_import_contracts.py`. deptry has **no wrapper**: CI runs
`make deps` as a step of the `static` job. Each has a target of its own that
prints the finding itself — `make lint-imports` and `make deps`.

## What never gates, and why

`tests/eval/` prints its numbers and asserts almost nothing.

> A model's answers move between versions, between quantisations and between
> two runs at the same temperature. A threshold there would fail on somebody
> else's Tuesday rather than on a regression.

What it **does** assert is that the round-trip gate splits its golden
questions the right way round, that each phrasing judgement beats a judge
answering the same way every time, that extraction proposes and keeps
something, and that the writer writes something for every kind. That is not
a measurement of the model's taste — it is **whether each piece is wired up
at all**, and a gate that accepts everything cannot be told from no gate.
Every eval test skips only when `LLM_MODEL` is unset.

`tests/perf/` **does** assert, but never on a pull request: a wall-clock
budget on a shared runner measures the runner. It runs nightly, and by hand
with `make test-perf`.

## Three tests that skip rather than download 2.2 GB

- `unit/nlp/test_embedding.py` skips unless `EMBEDDING_MODEL` is already
  in the Hugging Face cache.
- `regression/test_fact_refusals.py`, new in v0.2.2, skips the same way.
- `e2e/test_pipeline.py` stands the embedder in for with a digest.

The entailment and QA tests load **no** weights at all. What they cover is
the label handling and the span decode — the half that is ours. No test
loads a real encoder checkpoint.

## How the tests are written

Non-UI tests follow the same **page-object** structure the UI tests do: one
*driver* per thing under test, exposing the operations a reader cares about
and holding the wiring out of the test body.

```python
fitter.with_passage(99, "zzz").fit("de")     # not: build a TopicFitter
checker.summary(...)                          # not: assemble a CandidateFact
page.press("Save")                            # not: find a selector
```

| File | Holds |
|---|---|
| `conftest.py` | The environment every test runs in, and the containers some need |
| `factories.py` | Builders the tests share |
| `drivers.py` | `Checker`, `Model`, `Queue`, `Catalogue`, `Vectors`, `Extraction` |
| `unit/intake/intake_drivers.py` | `IngestDriver`, `ParseDriver`, `ChunkDriver`, `RemovalDriver` |
| `unit/topics/topic_drivers.py` | `FitterDriver`, `FittingDriver`, `LabellerDriver`, `ServiceDriver` |
| `integration/seed.py` | Rows to test against, with only the columns the schema insists on |
| `frontend/pages.py` | One page object over every view |

**A layout or schema change is one edit in a driver rather than one per test.**

What is stood in for: the database and the buckets in the layers that start
no container, the backend in `frontend/`, the served models, and in `e2e` the
PDF converter, the embedder and the topic fit. The checks, the readers and
the orderings are **the real code**.

## What the layers are for

The split is **by what can go wrong where**:

| Layer | Catches |
|---|---|
| Unit | The real gensim and real pyLDAvis over a four-passage corpus. No reason for a fitter test to reach a database |
| Integration | What only SQL can get wrong: which rows a `DELETE` takes, whether a membership points at the right key, whether a `CHECK` fires |
| Property | The corpora nobody thought to write down — **it is what found the `NaN` model** in the vocabulary filter |
| Regression | A change to one check that quietly moves another, as a diff |
| Frontend | The half no integration test reaches: what a page does with an answer, **including the answers that are refusals** |
| Smoke | What an image actually contains. **A lock that does not install is not worth finding out about after the merge** |

## Coverage

The figures are in [Measurements](Measurements).

```bash
make test-coverage
```

> They are **snapshots**. Nothing asserts them, so re-measure rather than
> trusting the number.

## What is deliberately not tested

**The quality of the topics themselves.** Whether the topic count is right,
and whether the topics a corpus produces are the subjects a reader would name,
are **measurements rather than assertions**. The numbers are in
[Measurements](Measurements) and were taken by sweeping settings over a real
corpus. A threshold on coherence
would fail on somebody else's corpus rather than on a regression.

**The served model's taste.** What *is* asserted is that the prompt carries
what it should, that a topic flagged `no_subject` is stored as no name, and that an unreachable
model does not lose the fit.

**OCR**, which is not implemented, and any format other than PDF, for which no
pipeline exists.

## Continuous integration

`.github/workflows/ci.yml` runs on every pull request and every push to
`main`:

| Job | Runs |
|---|---|
| `setup` | Installs dependencies, caches the virtualenv against `poetry.lock` and the Makefile |
| `static` | The `static/` layer, pyright included, and `make lint`, `make lint-imports` and `make deps` |
| `unit` | Everything needing neither a container nor a served model |
| `integration` | The container layers, against pulled images |
| `smoke` | Builds both images and looks inside them |
| `coverage` | Combines the three jobs' shares into one figure and puts it in the job summary |
| `gate` | Waits for the rest. **This is the one a branch protection rule needs to require** |

`smoke` is the slow one. It is also the **only layer that can see what an
image contains**.

`.github/workflows/nightly.yml` runs at 03:00 what is worth knowing but not
worth blocking on:

| Job | Runs |
|---|---|
| `audit` | Known advisories against both locks |
| `everything` | Every layer but `eval` and `perf`, images included |
| `mutation` | `make mutation`, and puts the survivors in the job summary |
| `ceilings` | `make test-perf` |
| `evaluate` | The model evaluation — every test **skips** unless `LLM_MODEL` is set as a repository variable |

**Mutation is the one worth reading.** Line coverage says a line ran;
mutation changes it and asks whether anything fails. Which modules and
which layers it covers are `[tool.mutmut]` in `pyproject.toml`, and
`mutmut browse` reads the survivors afterwards.

### The torch source

torch arrives through Docling and **nothing here uses a GPU**, so
`pyproject.toml` declares PyTorch's CPU index as an explicit source and names
torch and torchvision against it **for Linux**.

Without that, the wheel PyPI serves on Linux brings the whole CUDA runtime
with it — eighteen packages and some three gigabytes, downloaded on every
cache miss and shipped in nothing. macOS keeps PyPI's build, which has no CUDA
variant to avoid.

## Known edges

- **A skipped integration test is not a passing one.**
- **`make test` excludes `smoke`, `eval` and `perf`.** CI runs `smoke` as
  its own job; the nightly `ceilings` and `evaluate` jobs take the other two.
- **`tests/contract/openapi.json` is a committed fixture.** A route added
  without updating it fails the contract test. That is the point.
- **`make test-fast` skips spaCy, pyright and every container.** A
  smoke-check while editing, not a substitute for `make test`.

## Next

- [Development Workflow](Development-Workflow)
- [Evaluation Harness](Evaluation-Harness)

---

*Authoritative source:
[`tests/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/tests/README.md)*
