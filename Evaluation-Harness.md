# Evaluation Harness

The golden cases, and scoring a served model against them in
[Phoenix](http://localhost:6006).

## The problem it solves

`make test-eval` scores a model against the golden cases and **prints** the
numbers.

Printing is the problem: a prompt change, a model change or a quantisation
change moves precision and recall, and **the question anybody has is whether
it moved them up.**

This is the answer to that question.

## Using it

```bash
make eval-upload                                 # the cases become a Phoenix dataset
make eval-score                                  # score the model, and record it
make eval-score EVAL_RUN_NAME=extraction-prompt-v7
```

Underneath:

```bash
python -m evaluation.run --upload extraction
python -m evaluation.run --score extraction
```

Mutually exclusive, one required. Results at <http://localhost:6006>, signed
in as `admin@localhost` with `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD`.

> `--score` needs the set uploaded first. `--upload` is not implied.

## What makes two runs comparable

**Phoenix versions the dataset.** A case added today does not invalidate
yesterday's experiments — they stay attached to the version they scored.

Each run records the **model, the temperature and the structured mode** as
metadata, so two runs are comparable by more than their timestamps.

### `EVAL_RUN_NAME`

Optional, and **its absence means something**.

| | |
|---|---|
| **Unset** | The runner names the experiment after the **model** it scored — which is what makes two runs of two models comparable without anybody typing anything |
| **Set** | Use it when the model is the same and **something else changed** — a prompt, a temperature, a quantisation — because then the model name is not what tells them apart |

## Scored by the pipeline's own checker

**Not by an LLM judge.**

> The checker is what decides whether a fact is kept in production, so a
> golden set scored by anything else measures something this pipeline does not
> use.

## Only the extraction set is scored

A decision rather than a gap.

| Set | Why |
|---|---|
| `extraction` | Its numbers are **pure measurement**, asserted against nothing — which is what is worth comparing between two prompts |
| `questions` | Already **asserts**: the recoverable cases must pass and the rest must be stopped. So it is a **gate that fails a pull request** rather than a trend that draws a line |

The questions set is uploaded anyway, so the cases are browsable and an
experiment can be run against them from the Phoenix UI.

## Never a gate

For the same reason `make test-eval` is not:

> A model's answers move between versions, between quantisations, and between
> two runs at the same temperature. A threshold here would fail on somebody
> else's Tuesday rather than on a regression.

### The one thing `tests/eval/` does assert

That the **round-trip gate splits its golden questions the right way round**.

That is not a measurement of the model's taste — it is **whether the gate is
wired up at all**, and a gate that accepts everything cannot be told from no
gate.

## Layout

| File | Holds |
|---|---|
| `cases.py` | The golden cases, **and nothing that runs them** |
| `experiments.py` | Scoring the cases into Phoenix |
| `config.py` | Where Phoenix is |
| `run.py` | The command line |

`cases.py` holding no runner is what lets **one set of cases serve both the
pytest layer and the Phoenix layer** without either importing the other.

## Configuration

| Setting | Where | Default | What it does |
|---|---|---|---|
| `EVAL_RUN_NAME` | `configs/env/evaluation.env` | unset | What a run is called. **Unset names it after the model** |
| `PHOENIX_BASE_URL` | `.env` | `http://localhost:6006` | Phoenix's HTTP API, as the host reaches it |
| `PHOENIX_ADMIN_SECRET` | `.env` | — | **At least 32 characters, including a digit and a lower-case letter** |
| `LLM_MODEL`, `LLM_BASE_URL` | `.env` | — | The model being scored |

Phoenix is **the same service `OTEL_CONTAINER_ENDPOINT` sends spans to**, read
the other way round.

`PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` is applied **only when Phoenix first
creates its admin user** — changing it afterwards means dropping the `phoenix`
database.

## Tests

```sh
poetry run pytest tests/unit/evaluation   # no network
poetry run pytest tests/eval              # needs a served model
```

| File | Covers |
|---|---|
| `tests/unit/evaluation/test_experiments.py` | The scores an experiment records, and the shape it records them in |
| `tests/eval/test_extraction_quality.py` | How well a real served model reads facts out of a passage |
| `tests/eval/test_question_quality.py` | How a real served model writes and checks questions |

`tests/eval/` is **excluded from `make test`**. The nightly workflow runs it,
and skips itself unless `LLM_MODEL` and `LLM_BASE_URL` are set as repository
variables.

## A workflow for changing a prompt

```bash
make eval-upload                                    # once
make eval-score EVAL_RUN_NAME=extraction-prompt-v6  # baseline

# ...change the prompt, and bump its version...

make eval-score EVAL_RUN_NAME=extraction-prompt-v7
```

Then compare the two in Phoenix. Because every fact records
`prompt_version`, a corpus built across the change can still be read.

## Known edges

- **Nothing here gates a merge, ever.** By design.
- **`--score` needs the set uploaded first.**
- **A case added today does not invalidate yesterday's numbers.**
- **`EVAL_RUN_NAME` unset is the useful default.** Setting it to something
  static makes two runs of two models look like one experiment.
- **Changing `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` after first boot does
  nothing.**

## Next

- [Review Workflow](Review-Workflow) — the human half
- [Testing](Testing)
- [The LLM Layer](The-LLM-Layer)

---

*Authoritative source:
[`evaluation/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/evaluation/README.md)*
