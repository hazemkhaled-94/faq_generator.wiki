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
make eval-phrasing                               # the two phrasing judgements, each against its floor
make prompts-publish                             # the recorded prompts, so a span's version opens against one
```

Underneath:

```bash
python -m evaluation.run --upload extraction-golden
python -m evaluation.run --score extraction-golden
python -m evaluation.run --publish-prompts
```

The three are mutually exclusive, and one is required. Results at
<http://localhost:6006>, signed in as `admin@localhost` with
`PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD`.

> `--score` needs the set uploaded first. `--upload` is not implied.

## Publishing the prompts

A span already carries the prompt it sent, filled in with that call's
passages. What it cannot show is the **template**, and
`llm.prompt_template.version` on the span named a version with nothing in
Phoenix under it.

```bash
make prompts-publish
```

Each recorded prompt becomes a Phoenix prompt, so a span's version opens
beside the trace and the playground can select one. It reads from the
**database**, not the code — which is what makes it work for a version the
source has moved past.

A stage publishes what it records when it starts, so this target is the
full republish — for a Phoenix wiped while the rows stayed — rather than
the only way in.

> **The source is the code.** An edit in Phoenix's UI reaches nothing: the
> pipeline composes from the source, the row records what it sent, and the
> next publish writes over whatever the UI did.

See [Prompts And Versions](Prompts-And-Versions).

## Comparing two pipeline runs

Separate from the golden sets, and the thing anybody actually wants after
changing a prompt or a model:

```bash
make questions-runs                              # which runs there are, newest first
make questions-diff RUNS="a-gpt-4.1 b-gemma4-12b"
make questions RUN_ID=b-gemma4-12b               # name a run as it is written
```

Two things made that possible:

- **`questions.run_id`.** `settings_version` names a *configuration*, so two
  runs under one configuration were indistinguishable — which is every A/B
  where only the model moved. `RUN_ID=<name>` names a run; unset mints a
  uuid.
- **[`archived_rows`](The-Archive).** `questions-rerun` deletes what it
  replaces, so producing run B used to destroy run A. The diff reads live
  rows **and** archived ones, so a run deleted an hour ago still answers. A
  run listed `(deleted)` is being read out of the archive.

A run named with `RUN_ID` also sends its spans to a Phoenix project of its
own, `<position>-<stage>-<name>`, which is the half SQL cannot answer: the
gate counts are columns, and the calls, tokens, latency and spend are in the
spans. An unnamed run appends to its stage's own project.

## A second opinion, which is a queue and not a verdict

```bash
make review-push-questions IDS=12,34,56   # the ids the Assessment page marks
```

[The Assessment Phase](The-Assessment-Phase) puts the facts, topics and
answerable questions to an independent judge, and the Assessment page
marks where it **disagrees** with the pipeline. `make second-opinion`,
which did this for one run into a terminal, is gone.

It **settles nothing**, by the same argument as everything else here. What
it produces is a list of ids worth a person's time, which
[Review Workflow](Review-Workflow) takes directly.

Only one direction is reported. A question the gates kept and the judge
refused is either a gate that let something through or a judge that is
wrong; a question the gates *rejected* and the judge approved is usually
neither, because the rejection is for something the judge was never asked
about.

An **LLM judge is the right tool** here because its output is a queue for a
person rather than a gate: no stage reads what it decides.

## What makes two runs comparable

**Phoenix versions the dataset.** A case added today does not invalidate
yesterday's experiments — they stay attached to the version they scored.

Each run records the **model and the temperature** as metadata, with the
structured mode for extraction and the prompt version and the floors for
phrasing, so two runs are comparable by more than their timestamps.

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

## Two of the three sets are scored

A decision rather than a gap.

| Set | Why |
|---|---|
| `extraction` | Its numbers are **pure measurement**, asserted against nothing — which is what is worth comparing between two prompts |
| `phrasing` | The same, and each judgement is scored **beside the floor a judge that ignores its input reaches**. `make eval-phrasing` records four numbers, not two, and a fifth, `answered`, saying how much was judged at all |
| `questions` | Already **asserts**: the recoverable cases must pass and the rest must be stopped. So it is a **gate that fails a pull request** rather than a trend that draws a line |

`eval-phrasing` scores `QUESTIONS_PHRASING_MODEL`, which is the model the
pipeline actually asks — so swapping a 31B for a 12B and running it again is
what decides the swap.

The questions set is uploaded anyway, so the cases are browsable and an
experiment can be run against them from the Phoenix UI.

## Never a gate

For the same reason `make test-eval` is not:

> A model's answers move between versions, between quantisations, and between
> two runs at the same temperature. A threshold here would fail on somebody
> else's Tuesday rather than on a regression.

The figures the measured run produced are on [Measurements](Measurements);
this page carries none.

### What `tests/eval/` does assert

That **each piece is wired up at all**: the round-trip gate splits its
golden questions the right way round, each phrasing judgement beats its
floor and is scored on every case, German ones included, extraction
proposes and keeps something, and the writer writes something for every
kind.

None of that is a measurement of the model's taste — it is **whether the
gate is wired up at all**, and a gate that accepts everything cannot be told
from no gate.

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

| Setting | Where | What it does |
|---|---|---|
| `EVAL_RUN_NAME` | `configs/env/evaluation.env` | What a run is called. **Unset names it after the model** |
| `PHOENIX_BASE_URL` | derived by the Makefile from `PHOENIX_PORT` in `configs/env/deployment.env` | Phoenix's HTTP API, as the host reaches it |
| `PHOENIX_ADMIN_SECRET` | `.env` | **At least 32 characters, including a digit and a lower-case letter** |
| `LLM_MODEL`, `LLM_BASE_URL` | `.env` | The model being scored |

The values are in
[`configs/env/evaluation.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/evaluation.env)
and
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env).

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
| `tests/unit/evaluation/test_evaluation_cli.py` | Which operation each flag selects, and the exit code of a set with no task |
| `tests/eval/test_extraction_quality.py` | How well a real served model reads facts out of a passage |
| `tests/eval/test_question_quality.py` | How a real served model writes and checks questions |
| `tests/eval/test_phrasing_judgements.py` | How well a real served model answers the phrasing judgements, against their floor |

`tests/eval/` is **excluded from `make test`**. The nightly workflow runs it,
and every test in it skips unless `LLM_MODEL` is a repository variable.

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
