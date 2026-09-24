# Testing

Eleven directories, eight markers. `make test` runs everything that gates a
merge; the three that do not are excluded from it.

```bash
make test             # everything that gates; starts containers of its own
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
| `static/` | **The repository against itself**: settings declared where they are read, the migration chain, the extensions the schema needs, the locks, the workflows, the provisioned dashboards against the datasources and fields that serve them, the pinned surface of three services, the frontend's gate list, the two import contracts, every relative link in a README, and pyright at zero | nothing |
| `unit/` | One module at a time, no I/O. Includes the Dagster code location, the review round trip and the experiment evaluators | spaCy, for some |
| `property/` | Invariants over generated input, with Hypothesis | spaCy, for some |
| `regression/` | The verdicts the checks have always reached, **pinned as a table** | spaCy |
| `contract/` | The OpenAPI surface, the paths the frontend builds, and the refusals each route declares | a container |
| `integration/` | The database, the object store and the HTTP surface, against the images compose runs | a container |
| `e2e/` | One document through every stage in this process, with the converter and the model stood in for | a container |
| `frontend/` | Each Streamlit page against a scripted backend | nothing |
| `smoke/` | Both images built and looked inside, and the compose file resolved | a container engine |
| `eval/` | How a real served model reads the golden passages, and whether the round-trip gate splits the golden questions. Also the two encoders against real weights | **a served model** |
| `perf/` | The ceilings the code already names in a comment — the combination search in `adds_up`, the release draw, the composition report — as **loose wall-clock budgets**. They fail on a change of order, not on a slow laptop | nothing |

## The markers

`--strict-markers` is on, so a typo is an **error** rather than a test that
silently never runs.

| Marker | Means |
|---|---|
| `nlp` | Loads a spaCy pipeline |
| `types` | Shells out to pyright |
| `integration` | Needs a container runtime |
| `frontend` | Runs a Streamlit view |
| `e2e` | Drives the whole pipeline in this process |
| `smoke` | Builds images and reads the compose file |
| `eval` | Scores a real served model; **never gates** |
| `perf` | Times the ceilings the code names; **never gates** |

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
| `test_facts_pinned.py`, `test_topics_pinned.py`, `test_intake_pinned.py` | The pinned surface of three services — settings, routes, answer shapes, modules |
| `test_types.py` | pyright, at zero |
| `test_workflows.py` | The CI workflows, read as the files they are |

> Two of those exist because a vocabulary drifted. `implication` and
> `application` were written, stored and constrained for a day before the
> route's list knew about them. `wrong_type` was removed from the schema and
> stayed on the Questions page.

## A prompt is pinned, not just versioned

`static/test_prompts_pinned.py` pins every prompt a stage sends by
**digest**, under the `PROMPT_VERSION` its module declares.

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

## What never gates, and why

`tests/eval/` prints its numbers and asserts almost nothing.

> A model's answers move between versions, between quantisations and between
> two runs at the same temperature. A threshold there would fail on somebody
> else's Tuesday rather than on a regression.

The one thing it **does** assert is that the round-trip gate splits its golden
questions the right way round. That is not a measurement of the model's taste
— it is **whether the gate is wired up at all**, and a gate that accepts
everything cannot be told from no gate.

`tests/perf/` **does** assert, but never on a pull request: a wall-clock
budget on a shared runner measures the runner. It runs nightly, and by hand
with `make test-perf`.

## Two tests that skip rather than download 2.2 GB

- `unit/nlp/test_embedding.py` skips unless `EMBEDDING_MODEL` is already
  in the Hugging Face cache.
- `e2e/test_pipeline.py` stands the embedder in for with a digest.

The entailment and QA tests load **no** weights at all. What they cover is
the label handling and the span decode — the half that is ours. The
encoders against real checkpoints are `tests/eval/`.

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
| `drivers.py` | `Checker`, `Model`, `Queue`, `Catalogue`, `Extraction` |
| `unit/intake/intake_drivers.py` | `IngestDriver`, `ParseDriver`, `ChunkDriver`, `RemovalDriver` |
| `unit/topics/topic_drivers.py` | `FitterDriver`, `FittingDriver`, `LabellerDriver`, `ServiceDriver` |
| `integration/seed.py` | Rows to test against, with only the columns the schema insists on |
| `frontend/pages.py` | One page object over every view |

**A layout or schema change is one edit in a driver rather than one per test.**

Only the database, the buckets and the served model are ever stood in for. The
checks, the readers and the orderings are **the real code**.

## What the layers are for

The split is **by what can go wrong where**:

| Layer | Catches |
|---|---|
| Unit | The real gensim and real pyLDAvis over a four-passage corpus, in under a second. No reason for a fitter test to reach a database |
| Integration | What only SQL can get wrong: which rows a `DELETE` takes, whether a membership points at the right key, whether a `CHECK` fires |
| Property | The corpora nobody thought to write down — **it is what found the `NaN` model** in the vocabulary filter |
| Regression | A change to one check that quietly moves another, as a diff |
| Frontend | The half no integration test reaches: what a page does with an answer, **including the answers that are refusals** |
| Smoke | What an image actually contains. **A lock that does not install is not worth finding out about after the merge** |

## Coverage

| Package | Statement coverage |
|---|---|
| `backend/extraction` | 99% — everything but the `--watch` loop |
| `backend/topic_modelling` | 99% (538 of 539) |
| `backend/preprocessing` | 99% |
| `backend/ingestion` | 99% |

```bash
make test-coverage
```

> These figures are **snapshots**. Nothing asserts them, so re-measure rather
> than trusting the number.

## What is deliberately not tested

**The quality of the topics themselves.** Whether twelve is the right number,
and whether the topics a corpus produces are the subjects a reader would name,
are **measurements rather than assertions**. The numbers are in the docs and
were taken by sweeping settings over a real corpus. A threshold on coherence
would fail on somebody else's corpus rather than on a regression.

**The served model's taste.** What *is* asserted is that the prompt carries
what it should, that `Mixed` is stored as no name, and that an unreachable
model does not lose the fit.

**OCR**, which is not implemented, and any format other than PDF, for which no
pipeline exists.

## Continuous integration

`.github/workflows/ci.yml` runs on every pull request and every push to
`main`:

| Job | Runs |
|---|---|
| `setup` | Installs dependencies, caches the virtualenv against `poetry.lock` and the Makefile |
| `static` | The `static/` layer, pyright included |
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
| `everything` | Every layer, images included |
| `mutation` | `make mutation`, and puts the survivors in the job summary |
| `ceilings` | `make test-perf` |
| `evaluate` | The model evaluation — **skips itself** unless `LLM_MODEL` and `LLM_BASE_URL` are set as repository variables |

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
  its own job; the nightly run takes the other two.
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
