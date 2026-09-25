# Frontend Guide

A Streamlit application at <http://localhost:8501>: **one page per stage, and
a page runs that stage and no other.**

It holds **one address** — `BACKEND_URL` — and no knowledge of the database,
the object store, or the services behind the API. Everything it shows, it
asked the API for.

## The seven pages

| Page | Lists | Runs | Over | Configures |
|---|---|---|---|---|
| **Upload** | — | ingestion | the files you choose | ingestion |
| **Documents** | documents | parsing | a document | parsing |
| **Passages** | passages | chunking | a document | chunking |
| **Facts** | facts | extraction | a passage | extraction |
| **Topics** | topics | topic modelling | the whole corpus | topics |
| **Questions** | questions | question generation | a topic | questions |
| **Assessment** | what an LLM judge said about each artefact | the evaluation phase | one kind of artefact | assessment |
| **System health** | components, and every container with a link to it | nothing | — | the platform all seven share |

**Documents carries one control that is not a stage's**: the **Pipeline**
panel, which takes the corpus through every stage in order. It is not an
exception to the rule above, because it reaches no stage — it asks the
[orchestrator](Orchestration) to decide that the pipeline should run, which
is the same decision `make corpus` and the nightly schedule make.

That distinction is why a Run button can exist and a "start chunking"
button cannot: running the corpus means waiting for one stage to drain
before starting the next, and nothing in a browser can hold that wait.
Closing the tab would abandon it half way, so the wait lives in a Dagster
run. Without an orchestrator, Run is disabled and says why; Start, Stop and
Retry are queue verbs and go on working over every stage at once.

The **Assessment** page is a tab per artefact kind, a search over the
judge's own reasoning, and a checkbox per kind deciding what the queue
verbs act on — see [The Assessment Phase](The-Assessment-Phase).

**Nothing on a page can reach another page's stage.**

The queue's unit is not always the row: chunking replaces **all** of a
document's passages at once, and extraction reads a passage and writes all of
its facts together. So a row picked on those pages is run through the thing
its stage actually queues over — and the page says so where it offers the
control.

## Every page is the same shape

```
the few figures worth seeing on arrival
an `Analysis` fold nobody has to open
the stage's controls, with a `Configuration` fold beside them
the search box
the filters
the table
— only once a row is picked —
everything held about that row, as one table of every field it has
```

### Why configuration sits beside the controls

**The remedy for changing a setting is directly above it.** A setting that
stales what the stage already produced is rebuilt by the Redo button in the
same panel.

The controls are drawn from what the API says each setting is, so the page
holds **no list of settings** — adding one to `settings/catalog.py` adds it to
the page.

### What can be deleted

Two pages carry a delete box, because two things can be deleted:

- a **document**, with or without what was derived from it
- the **topics**, all at once

A passage, a fact and a question have no delete. A passage belongs to its
document, and **a rejected question is kept because the share that was thrown
away is the evidence behind the coverage report.**

## Running a stage

Each stage can be run over everything it owns or over the one row picked.

**No verb does the work.** They move rows between statuses, and a worker picks
up what became claimable.

While a stage has anything queued or in hand, its panel carries a spinner and
its counts, and **redraws every few seconds** until the queue is empty. The
page stays usable throughout, and **Stop stays live**.

> Closing the tab does not stop the worker. The spinner is polling `/status`,
> not doing the work.

## Page by page

### Upload

Pick files, submit. This is the one stage a person waits on — it answers in
about a second. A refusal says which check failed: too large, unsupported
type, or already held.

### Documents

Every document with the state of each stage. Runs **parsing**. Pick a row to
see the title, the language, the confidence figures and any parse error, and
to parse that document alone.

Carries the delete box.

### Passages

Runs **chunking**. Filter by block type. Pick a passage to see its numbered
sentences, its cell grid and its heading trail.

Watch `oversized` — it should always read 0.

### Facts

Runs **extraction**. Its Analysis fold carries the quality report: the
rejections by code, and the two numbers that say whether the model is
decomposing or summarising. **It says plainly when a number is wrong.**

Every check is listed, whether or not anything failed it.

### Topics

Runs **topic modelling**, and it is the whole service in one screen:

1. **The stored topic model** — five figures, each with a tooltip saying what
   it counts
2. **Model health** — one row per thing that has to hold, reading `OK` or
   `Attention` with what to do. Stale models, unplaced passages, passages with
   no language and a failed fit all surface here
3. **Every topic in the model** — terms, size, table share, facts per passage
4. **Topic map** — the pyLDAvis figure, with a caption explaining how to read
   it, **including what the λ slider does**, which is the one control nobody
   guesses
5. **One topic** — its figures, its terms, and the two controls that change
   it: a label and the coverage checkbox
6. **Fit the model** — three corpus-wide controls, with a note saying why none
   can be per-topic
7. **Delete** — behind a confirmation, warning that labels go with the topics

### Questions

Runs **question generation**. Filter by every column a question is classified
by — status, answerable, the three scopes, the band, the planned band, the
kind, the cognitive level, the answer form, and whether it follows another.

The Analysis fold carries which gate stopped what, the coverage, the
cognitive-level spread, and the share where the planned band matched the
derived one.

Every gate is listed whether or not anything failed it. That list is pinned
against the schema by `tests/static/test_frontend_vocabularies.py`, so a gate
the checker can reject under cannot go missing from the page.

### A picked question links out to what produced it

Two things the row carries that nothing else on a page does:

| | From | Opens |
|---|---|---|
| The calls | `questions.span_id` and `questions.trace_id` | Phoenix. **Two links**, because they answer different questions: the span is the gate decision, the trace is the whole topic — the writer call with its prompt, the verifier's, and the phrasing judgements |
| The prompt | `questions.prompt_version` and `question_type`, through `GET /prompts` | The prompt **as it was sent**, inline |

Both degrade rather than break. A question written before the columns
existed says so; a deployment with no `PHOENIX_BASE_URL` on the
`streamlit` service shows the ids as text, because an unreachable link is
worse than none.

`PHOENIX_BASE_URL` is the one address here compose does **not** set over to
a container name: it goes into a link a *browser* follows, not a call the
container makes.

"Which prompt wrote this?" used to be answered by a git checkout — see
[Prompts And Versions](Prompts-And-Versions).

### System health

Runs nothing. It reports two different things and says which is which:

| | From | Answers |
|---|---|---|
| Components | `GET /status` | What the pipeline **holds**, counted out of the database |
| Services | `GET /services` | What is **up** — every container the deployment runs, whether it is listening, and a link to open it |

It asks the API for the second rather than probing anything itself: the
topology puts the api between the browser and everything else, and a page
reaching twenty-odd hosts of its own would be the one thing on the network
that ignores it. A worker serves no port and is reported as neither up nor
down; its stage page is what says whether it is working.

The links come from `SERVICE_URLS`, built by compose out of the published
ports. A service nobody published simply gets no link.

This page also configures the **platform** settings the six stages share —
the model, the encoders, the tokenizer and the language pipelines.

## Themes and colour

The app comes in **light and dark**. Streamlit picks between them from the
browser's `prefers-color-scheme` or the toolbar menu, per page.

`styles.css` reads its own palette off `light-dark()`, which resolves against
the `color-scheme` Streamlit sets from the theme it actually settled on — so
the custom styling follows the chrome **whichever way the chrome was
decided**. A `prefers-color-scheme` media query would have got the menu wrong,
staying light while everything around it went dark.

> Put a colour in `[theme]` itself, or set `theme.base`, and it applies to
> **both** themes — which is what pinned this app to light before.

**Colour carries one meaning.** Purple fills the one control that commits
something in a group — Start, Fit, Save, Accept — and **red is spent only on
deletion**. Everything else is an outlined button, and a control that would do
nothing right now is **greyed rather than hidden**, so a row keeps its shape.

The topic map stays on white in either theme: it is a pyLDAvis document inside
an iframe, so nothing outside it can restyle it. It is framed and given a
background of its own so it reads as a figure printed on white.

## Configuration

| Setting | Where | What it does |
|---|---|---|
| `BACKEND_URL` | `.env` | The one address. `http://api:8000` from a container |
| `PAGE_SIZE` | `.env` | Rows per page in the listings |
| `PHOENIX_BASE_URL` | `.env` | Where a **browser** reaches Phoenix, for the trace and span links on a picked question. Optional: unset shows the ids as text. Taken as it stands rather than set over to a container name |
| `LOG_LEVEL` | `.env` | The frontend logs through the same telemetry configuration as everything else |

Both of the first two are **required**, and the error names the trap: being in
`.env` alone is **not enough** — the variable also has to be listed in the
`streamlit` service's `environment` in `compose.yaml`.

`server.maxUploadSize` in `frontend/.streamlit/config.toml` must be kept in
step with `MAX_FILE_SIZE_MB`, **or Streamlit rejects the file before the API
sees it.**

## How it is built

A view is a **script**, not a component tree. Streamlit runs it top to bottom
on every interaction, which is why the tests run each one the same way.

| Path | Holds |
|---|---|
| `app.py` | `st.navigation` over the views |
| `views/` | One module per page |
| `lib/page.py` | The shared layout every view calls |
| `lib/stage.py` | The one service a page runs, and the controls that move its queue |
| `lib/catalog.py` | The search panel, the filter panel and the pager |
| `lib/configure.py` | The configuration panel |
| `lib/backend/` | The API clients, one module per group of calls |
| `styles.css` | The custom styling |

## Known edges

- **A variable in `.env` that is not in `compose.yaml` does not reach the
  frontend.** The error says so by name, because it has caught people.
- **`MAX_FILE_SIZE_MB` and `server.maxUploadSize` are two numbers for one
  limit.** Streamlit enforces its own first.
- **A page showing a spinner is not doing the work.** It moved rows and is
  polling.
- **Every listing filters server-side** — apart from `/topics`, which returns
  every topic at once.
- **A rejected question stays visible on purpose.**

## Next

- [API Reference](API-Reference) — what every page calls
- [Configuration Reference](Configuration-Reference)

---

*Authoritative source:
[`frontend/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/frontend/README.md)*
