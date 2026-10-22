# Frontend Guide

A Streamlit application at <http://localhost:8501>: **one page per stage, and
a page runs that stage and no other.**

It holds **one address it calls** — `BACKEND_URL` — and no knowledge of the
database, the object store, or the services behind the API. Everything it
shows, it asked the API for. `PHOENIX_BASE_URL` is a second address and not a
second exception: nothing here calls it, it is written into a link a browser
follows.

## The eight pages

| Page | Lists | Runs | Over | Configures |
|---|---|---|---|---|
| **Upload** | — | ingestion | the files you choose | ingestion |
| **Documents** | documents | parsing | a document | parsing |
| **Passages** | passages | chunking | a document | chunking |
| **Facts** | facts | extraction | a passage | extraction |
| **Topics** | topics | topic modelling | the whole corpus | topics |
| **Questions** | questions | question generation | a topic | questions |
| **Assessment** | what an LLM judge said about each artefact | the evaluation phase | the kinds of artefact ticked | assessment |
| **System health** | components, and every container with a link to it | nothing | — | the platform all seven share |

**Documents carries one control that is not a stage's**: the **Pipeline**
panel, which takes the corpus through every stage but the topic fit, in
order. It is not an exception to the rule above, because it reaches no stage
— it asks the [orchestrator](Orchestration) to decide that the pipeline
should run, which is the same decision `make pipeline` and the nightly
schedule make. A refit is Fit all on Topics.

That distinction is why a Run button can exist and a "start chunking"
button cannot: running the corpus means waiting for one stage to drain
before starting the next, and nothing in a browser can hold that wait.
Closing the tab would abandon it half way, so the wait lives in a Dagster
run. Without an orchestrator, Run is disabled and says why; Start, Stop and
Retry are queue verbs and go on working over every stage at once.

The **Assessment** page opens on the one two-row Overview: an artefact
selector and a "Show only the disagreements" filter, then the figures. It
has a search over the artefact or the judge's own reasoning, and a checkbox
per kind deciding what the queue verbs act on; with no kind ticked it draws no
verbs — see [The Assessment Phase](The-Assessment-Phase).

**Nothing on a page can reach another page's stage.**

The queue's unit is not always the row: chunking replaces **all** of a
document's passages at once, and extraction reads a passage and writes all of
its facts together. So a row picked on those pages is run through the thing
its stage actually queues over — and the page says so where it offers the
control.

## Every page is the same shape

On the six stage pages that list something (Upload draws its figures and
the upload form, with `Configuration` under it):

```
the few figures worth seeing on arrival
the stage's controls, then one row of folds: `Analysis`, how the stage
  works, and `Configuration`
the search box, the filters and the pager, in one panel
the table
— only once a row is picked —
everything held about that row, as one table of every field it has
```

The folds share one row while closed; an opened fold stacks them at full
width. At 1440×900 a listing page shows its table before any scrolling — see
[`DESIGN.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/DESIGN.md#the-fold).

The search box holds at most 200 characters, the bound every listing route
holds a search to, so a pasted sentence is cut there rather than refused
with `Failed to load: 422` (since v0.4.5). A row that leaves the listing
after it was picked, because a colleague, the gates or a release moved it,
is named, *Row 8036 is no longer in this list; anything pressed for it was
not done.*, a topic by its language and number (*Row de #0*), and nothing
pressed for it is applied.

Text the pages did not write, a filename, an artefact's own text or a
stage's reason, is drawn as written: a panel heading escapes HTML, and a
filename in a message or the spinner, and the text in the *How this was
produced* fold, escape Markdown, so `$4.99 ... $20` is not math and
`*Entwurf*` not italics (since v0.4.5).

### Why configuration sits beside the controls

**The remedy for changing a setting is directly above it.** A setting that
stales what the stage already produced is rebuilt by the Redo button in the
same panel.

Redo on Passages, Facts and Assessment **asks first**, in the same two clicks
a deletion takes, and says what goes: a re-chunk or a re-extraction deletes
the questions resting on that work, and a re-judge blanks the stored
verdicts. A picked **bridge** fact offers no Redo and names
`make extract-bridge` instead.

A `fixed` setting is shown and cannot be changed from the page.

The controls are drawn from what the API says each setting is, so the page
holds **no list of settings** — adding one to `settings/catalog.py` adds it to
the page.

### What can be deleted

Two pages carry a delete box, because two things can be deleted:

- a **document**, with or without what was derived from it
- the **topics**, all at once

Since v0.2.2 `make delete` and `make delete-derived` run a dedup replay after
the deletion. Deleting a document here does not, so run `make extract-dedup`
afterwards: a fact another document repeats was refused as a duplicate of
this one's, and only that replay gives it back.

A passage, a fact and a question have no delete. A passage belongs to its
document, and **a rejected question is kept because the share that was thrown
away is the evidence behind the coverage report.**

## Running a stage

Each stage can be run over everything it owns or over the one row picked.

**No verb does the work.** They move rows between statuses, and a worker picks
up what became claimable.

A stage's controls and counts **redraw every few seconds** for as long as the
page is open, and while the stage has anything queued or in hand its panel
carries a spinner. The page stays usable throughout, and **Stop stays live**.

> Closing the tab does not stop the worker. The spinner is polling `/status`,
> not doing the work.

## Page by page

### Upload

Pick files, submit. This is the one stage a person waits on. A refusal says
which check failed: too large, unsupported type, or already held.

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

A picked bridge fact offers no Redo: extracting a passage again leaves the
bridges resting on it alone, and `make extract-bridge` is what rebuilds them.

### Topics

Runs **topic modelling**, and it is the whole service in one screen:

1. **Overview** — four figures, each with a tooltip saying what it counts
2. **Topic modelling** — three corpus-wide controls, **Fit all**, Stop and
   Retry. **Fit all arms first**: the first press says that a fit replaces
   the topics and what carries over, and a second, "Yes, fit", queues it.
   Then the folds: **Analysis** holds the model health, one row per thing
   that has to hold, reading `OK` or `Attention` with what to do — stale
   models, unplaced passages, passages with no language and a failed fit all
   surface here — and the **topic map**, the pyLDAvis figure for the language
   picked; then how topic modelling works, and Configuration
3. **Search and filters** — a search in the label, the terms or both, the
   language and whether a topic counts towards coverage. The terms are
   searched joined by commas, as the table shows them, and *Label and terms*
   looks in each alone, so terms copied from the table find their topic
   (since v0.4.5)
4. **Every topic in the model** — terms, size, the passages it dominates,
   documents, facts per passage, coverage
5. **One topic** — its figures, its terms, and the two controls that change
   it, a label and the coverage checkbox, saved together. Save is disabled
   while a fit is queued or running. The label box takes the 120 characters
   `PATCH /topics` takes, and the label is sent only when it was edited, so
   saving only the coverage never cuts a longer stored name (since v0.4.5)
6. **Delete** — behind a confirmation, warning that labels go with the topics

### Questions

Since v0.3.34 the page keeps **Type** for what a question asks for (factoid, reason, ...) and **Kind** for what it was written as (single, needs_both, compound), with a help line per kind; a compound question's prompt shows as `type (compound)`.

Runs **question generation**. Filter by state, kind, cognitive level, answer
shape, difficulty, whether it follows another, and **Released** — the set the
last balanced draw chose. The API takes every other classification as a
filter too; the page offers these.

A picked question carries **Accept** and **Reject**, and each tooltip says what
the verdict does to the release: Accept lets the next release draw it, Reject
takes it out of the release and keeps the row.

Below the table, **Build a workbook** writes the questions the filters select
to an `.xlsx` — four sheets, and a Released column on the questions — and
offers it for download.

The Analysis fold carries which gate stopped what, the coverage, the
cognitive-level spread, and the share where the planned band matched the
derived one. Since v0.4.3 it also gives the share of questions written as
each kind and each `categorization=category`, a question counting once in
each of its categories, and a picked question's details name its
Categories.

Every gate is listed whether or not anything failed it. That list is pinned
against the schema by `tests/static/test_frontend_vocabularies.py`, so a gate
the checker can reject under cannot go missing from the page.

### A picked question links out to what produced it

Two things the row carries that nothing else on a page does:

| | From | Opens |
|---|---|---|
| The calls | `questions.span_id` and `questions.trace_id` | Phoenix. **Two links**, because they answer different questions: the span is the gate decision, the trace is the whole topic — the writer call with its prompt, the verifier's, and the phrasing judgements |
| The prompt | `questions.prompt_version` and `question_type`, through `GET /prompts` | The prompt **as it was sent**, inline — both halves, system then user |

Both degrade rather than break. A question written before the columns
existed says so; a deployment with no `PHOENIX_BASE_URL` on the
`streamlit` service shows the ids as text, because an unreachable link is
worse than none.

One row the prompt fold cannot tell apart: a question stored single on a
spanning slot. A `needs_both` slot written single was sent the spanning
prompt shown, but a compound slot short of its second passage is stored
single too and was sent the plain prompt of its type, and the row does not
record which it was. The fold says so under the prompt (since v0.4.5).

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
the model, the encoders, the tokenizer and the language pipelines. Most of
them are `fixed`, shown and not changeable here.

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
| `BACKEND_URL` | compose, from `BACKEND_CONTAINER_URL` in `configs/env/deployment.env`; the Makefile derives the host's | The one address it calls |
| `PAGE_SIZE` | `configs/env/deployment.env` | Rows per page in the listings |
| `PHOENIX_BASE_URL` | compose and the Makefile, from `PHOENIX_PORT` | Where a **browser** reaches Phoenix, for the trace and span links on a picked question. Optional: unset shows the ids as text. Taken as it stands rather than set over to a container name |
| `LOG_LEVEL` | `configs/env/deployment.env` | The frontend logs through the same telemetry configuration as everything else |

The values are in
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env).
Both of the first two are **required**. Being in an env file alone is **not
enough** — the variable also has to be listed in the `streamlit` service's
`environment` in `compose.yaml`. A missing `PAGE_SIZE` raises an error that
says so; a missing `BACKEND_URL` raises a bare `KeyError`.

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
| `lib/catalog.py` | The one panel holding the search box, the filters and the pager |
| `lib/configure.py` | The configuration panel |
| `lib/pipeline.py` | The Pipeline panel on Documents |
| `lib/lineage.py` | The "How this was produced" fold on a picked row |
| `lib/backend/` | The API clients, one module per group of calls |
| `styles.css` | The custom styling |

## Known edges

- **A variable that is not in the `streamlit` service's `environment` in
  `compose.yaml` does not reach the frontend.** For `PAGE_SIZE` the error
  says so by name, because it has caught people.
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
