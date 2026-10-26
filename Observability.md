# Observability

Logs, traces and dashboards. One configuration, called by **every process
before it does anything else** — the API, the six workers, the frontend, the
orchestrator and the host commands alike.

```
api, 6 workers, streamlit, dagster  ──▶  logs volume  ─┐
                                                       ├─▶  filebeat  ──▶  elasticsearch  ──▶  grafana
a make target, dagster dev, by hand  ──▶  ./logs  ─────┘

a stage's run, in a worker or on the host  ──▶  spans  ─────────────────────────────▶  phoenix
```

## Logs

Each record is rendered **twice**:

| Rendering | Goes to | Read with |
|---|---|---|
| A line of text | stdout | `make logs` |
| One JSON object per line | a file on the `logs` volume | Filebeat → Elasticsearch → Grafana |

**Same record, same fields.** The JSON carries the ones a text line has no
room for.

Nothing is aggregated and nothing is dropped on the way. Every level from
`LOG_LEVEL` upwards is shipped, `DEBUG` included when it is set that low.

An exception is written **whole**: `error.type`, `error.message` and the
entire traceback in `error.stack_trace`, so a failure is readable in Grafana
**without going back to the container**.

> Every stage that records a failure against a row also logs it with its
> traceback. The row's error column is one line for a person reading the
> Documents page, **not the whole story**.

### Field names are ECS

`log.level`, `service.name`, `log.logger` and `error.type` are names
Elasticsearch's own template already maps as **keywords**, so Grafana can
group on them out of the box.

`trace.id` is on every line too, which is what ties a log line to its span in
Phoenix.

### What a line says it was working on

A line carries what the pipeline was **doing** when it was written, not just
what happened. Each stage binds its unit of work where it claims it, and
**every line beneath carries it — including the ones a library logs**:

```python
with working(span, "extract", {"stage": self.name, "passage.id": passage.id}):
    log.info(
        "passage %d: %d fact(s)", passage.id, stored, extra={"facts.stored": stored}
    )
```

**One call, because the span and the log line are one fact said twice.** A
stage annotating its trace with `document.sha256` and its lines with something
spelled differently is a trace that cannot be joined to the logs explaining
it, and two calls drift into exactly that.

So these are **fields**, not prose inside `message`:

`stage` · `document.sha256` · `passage.id` · `topic.id` · `llm.duration_ms` ·
`facts.stored` · and the rest

That is what makes *"how many passages failed extraction today"* and *"show me
everything about this document"* answerable at all — a document crosses five
processes over hours, and without the binding **nothing in Elasticsearch says
two lines are about the same one.**

These are not ECS, so they are declared in `setup.template.append_fields` in
`configs/filebeat/filebeat.yml`. Left to dynamic mapping a string arrives as
`text`, which is analysed and has no doc values, and **a panel grouping by
`stage` finds nothing to group on.**

### The file, and why it is per process

Each process writes `{service}-{host}-{pid}.log` on a shared volume rather
than one file per stage, because **a scaled stage runs several containers
over one volume and two processes rotating one file take each other's lines
with them.**

Files rotate at 50 MB, three kept.

`LOG_DIR` is what turns the file on, and it is set **on both sides**: it
names `./logs` on the host and compose sets `/var/log/qa` over it per
container. Filebeat reads both directories into the same data stream, so
`make extract` on your laptop lands in Grafana beside `extract-worker`, on
the same trace. `host.name` is what tells a machine from a container id.
Unset means stdout only.

## Traces

OpenTelemetry, to Phoenix at <http://localhost:6006>. A span per unit of work,
annotated with **the same names the log fields use**.

**Only a run exports.** A stage and the ingestion host commands pass their
run id to `telemetry.configure`; the API, the frontend, the orchestrator and
every other host command pass none, so they build no exporter. The API and
the frontend hold no Phoenix secret at all. **Only the logic is
instrumented** — litellm and the spans the stages open. No HTTP, no S3 call,
and SQL only behind `TRACE_DATABASE`.

`trace.id` on every log line is what joins the two: a slow extraction is a
span in Phoenix **and** a set of lines in Grafana, found from either end.

Each stage annotates its span with `stage.name` and `stage.outcome`, so **one
trace query finds everything that failed whichever stage failed it.**

### One project per stage, and one per named run

The project is the **stage**, numbered by its place in the pipeline, as
`<position>-<stage>`. A run gets a project of its own only when somebody
names it with `RUN_ID`:

```bash
make questions                      # 6-question_generation
make questions RUN_ID=a-gpt-4.1     # 6-question_generation-a-gpt-4.1
```

Two runs sharing a project are still separable: `run.id` is on every span,
the same id the logs and the rows carry.

```bash
make phoenix-projects                  # what Phoenix holds
make phoenix-prune                     # take back the ones in which no work happened
make phoenix-purge CONFIRM=<database>  # every project, and every dataset
```

Neither `phoenix-prune` nor `phoenix-purge` takes `default`.

### A question and its trace can each find the other

`questions.trace_id` and `questions.span_id` are written where the gates
run, so a row resolves to the calls that produced it:

| Column | Opens |
|---|---|
| `span_id` | `<phoenix>/redirects/spans/<id>` — **the gate decision itself**, and the span the verdict annotations hang off |
| `trace_id` | `<phoenix>/redirects/traces/<id>` — the whole topic: the writer call with its prompt, the verifier's, the phrasing judgements |

Phoenix resolves either from the bare id, so nothing has to know its
internal ids. The **Questions** page offers both as links.

The span cannot carry the question id instead — the question has none yet
when the gates run, which is why the join is stored this way round.

Gate verdicts go to Phoenix's Evaluations view as **one annotation per
gate that read the question**, so the view is a column per gate rather
than one verdict per row.

### Replaying a call in the playground

Open any `completion` span in Phoenix and replay it: the prompt as it was
sent, against a model you pick. That is "what would another model have said
about this question" **one click from the trace**.

**Against Ollama, and only Ollama.** Every other provider Phoenix offers
wants an API key; Ollama wants none. A deployment whose hosted model
authenticates through an interactive login leaves a token a container
cannot read — the same wall a worker hits, and the reason
[`LLM_CONTAINER_MODEL`](The-LLM-Layer#the-host-and-the-containers-run-different-models)
exists.

Wired by two lines on the `phoenix` service: `OLLAMA_BASE_URL` set to
`OLLAMA_CONTAINER_URL`, the container's view of the host, and an
`extra_hosts` entry so `host.docker.internal` resolves there at all. With
`OLLAMA_CONTAINER_URL` unset, Phoenix falls back to `localhost:11434`,
which inside that container is Phoenix.

`make prompts-publish` is what makes a prompt **selectable** there rather
than pasted in — see [Prompts And Versions](Prompts-And-Versions).

## Dashboards

Four, provisioned into Grafana from `configs/grafana/`, over three
datasources. Nothing is clicked into existence — **a dashboard edited in the
UI keeps the edit until its JSON changes, which overwrites it.** Write a kept
edit back to the JSON.

| Dashboard | Reads | Shows |
|---|---|---|
| **1 · Where the corpus is now** | `Pipeline` | Queue depth per stage, failures with reasons, fact acceptance by rejection code, question acceptance by gate, topics and their coverage |
| **2 · What each stage is doing** | `Logs` | Units finished per interval, model latency at p50/p95/p99, facts and questions accepted against refused, which queue verb was asked for over HTTP |
| **3 · One run, end to end** | all three | **One run on one page**: what it produced, what it cost, where the questions went, what the calls were for, its Phoenix projects and the gate verdicts recorded there (for a run named with `RUN_ID`), and every line it wrote |
| **4 · Every line every process wrote** | `Logs` | Lines per level, what failed and where, every line |

| Datasource | Points at |
|---|---|
| `Pipeline` | The application database |
| `Logs` | Elasticsearch, the `qa-logs` data stream |
| `Phoenix` | Phoenix's own database — the same PostgreSQL server as `Pipeline`, a different database, the same read-only role |

### The split is the point

**Logs say what happened once; the tables say what is true now.**

A row a worker died holding **logged nothing** and is still counted in
dashboard 1. That is the difference that matters when a stage has gone
quiet.

**Dashboard 3 crosses that split deliberately**, and it is why `Phoenix`
exists as a datasource. A run is `questions.run_id` on the application side
and, for a run named with `RUN_ID`, a project named
`<position>-<stage>-<RUN_ID>` on the other; the gate counts are rows and the
calls, tokens, latency and spend are in the spans. An unnamed run's spans sit
in its stage's shared project, and the Phoenix panels show nothing for it.

`grafana_reader` is granted on both databases. On Phoenix's it reads only the
five tables the run dashboard queries — `projects`, `traces`, `spans`,
`span_costs` and `span_annotations` — granted by `make up` and `make dev` once
Phoenix has made them. `make grafana-grants` grants them alone.

`tests/static/test_dashboards.py` checks each panel against the datasource and
the fields that serve it, so a renamed column fails a pull request rather than
emptying a panel nobody is looking at.

### The panel worth watching

**Model latency p99.** A call that runs past `LLM_TIMEOUT_SECONDS` is tried
again, up to `LLM_MAX_ATTEMPTS` times, and then fails its row, so a p99
climbing towards the timeout is **a stage about to fail rows**.

## Cost

Every model call is logged with its duration, its token counts and, where the
provider prices it, what it cost.

```bash
make spend LOG=run.log                    # calls, tokens and cost
make spend LOG=run.log SINCE=2026-09-19   # one day of it
make spend-by-shape LOG=run.log           # split by model and judgement
```

**`LOG` is required.** There is no default: the shipped files are JSON
inside a container, and the pattern these read is the text one a terminal
saw — `make questions | tee run.log`.

For a run that is happening **now**, neither of these. Grafana's **2 · What
each stage is doing** dashboard sums `llm.cost_usd` off Elasticsearch, and Phoenix
holds the same figures per span. What these two have is a finished run, on
a machine with no stack up.

`spend-by-shape` splits the same numbers by the model that answered and the
**shape** it was asked for — the Pydantic class the call had to return.
`_Facts` and `_Digest` read a passage, `_Answered` writes a question,
`_Recovered` gets its answer back out, `_NamesItsSource` and
`_SelfContained` judge the wording. That is what each judgement costs, which
the total cannot say, and it is the number to read after moving one of them
to another model.

## Retention

```bash
make logs-retention                # 30 days in Elasticsearch
make logs-retention LOGS_RETENTION_DAYS=90
make logs-prune                    # 30 days of files on the volume
make logs-prune LOGS_KEEP_DAYS=7
make logs-wipe CONFIRM=<database>  # this database's lines; ALL_DATABASES=1 every stream and file
```

**Retention has two halves and these are both of them.** `logs-retention`
ages what **Elasticsearch** holds and deletes no file; `logs-prune` ages the
**files** the shipper read them out of, in both directories. Each process
writes `{service}-{host}-{pid}.log`, so a recreated container and a host
command each leave a file behind for ever — until `make logs-wipe
ALL_DATABASES=1` deletes every `qa-logs` data stream and every file. Since
v0.5.2 every line carries a `db` field, and `make logs-wipe`, which `make wipe`
runs, deletes only this database's lines and leaves the shared files.

`logs-retention` is **run once**, against a running stack, after the shipper
has written something. **Until it has run nothing is deleted**, which is the
state the stack ships in.

The retention belongs to the **data stream**, not to an ILM policy. Filebeat
writes to a data stream, which rolls its own backing indices by age and size —
so the index is `qa-logs` and **not** `qa-logs-<date>`: a date in the name
creates a second data stream every midnight, each of which then has to be
found and aged separately.

Naming an ILM policy in `filebeat.yml` does not work either, because Filebeat
strips `index.lifecycle` out of the template it installs when
`setup.ilm.enabled` is false.

> `setup.template.overwrite: true` is what makes an edit to `filebeat.yml`
> take effect **at all**. Without it Filebeat sees a template of that name and
> leaves it alone, and a changed pattern silently stops matching the index
> being written — which drops the whole thing to dynamic mapping, where
> `stage` arrives as `text` and the panels grouping on it go quiet.

## What is shipped, and what is not

**Only this project's processes — but all of them, wherever they ran.** A
container writes to the `logs` volume and a host command to `./logs`, and
filebeat reads both.

Every other container — Postgres, SeaweedFS, Redis, Elasticsearch itself,
Phoenix, Argilla, Grafana, Adminer and Filebeat — keeps the `json-file`
driver and is read with `make logs`.

Collecting those too would mean reading the engine's own log store, which is
in a different place under Docker and Podman and, on macOS, **inside a virtual
machine a bind mount cannot see**. One more input in `filebeat.yml` is all it
takes once that path is known for a given machine.

```bash
make logs-shipper    # why nothing is arriving, when nothing is arriving
```

## Elasticsearch is shared with Argilla

A deliberate reuse rather than a second node — and **a shared heap**.
`ES_JAVA_OPTS` in `configs/env/elasticsearch.env` is where to raise it if a
long run makes either slow.

## Configuration

| Setting | Where | What it does |
|---|---|---|
| `LOG_LEVEL` | `configs/env/deployment.env` | Every service, the frontend included |
| `LOG_DIR` | `configs/env/deployment.env` | Where the JSON file goes. The host's directory; compose sets `/var/log/qa` over it per container, and filebeat reads **both**. Unset means stdout only |
| `OTEL_CONTAINER_ENDPOINT` | `configs/env/deployment.env` | Trace collector, as the containers reach it |
| `LOGS_RETENTION_DAYS` | `make` | How long the log **index** is kept. Applied by `make logs-retention` |
| `LOGS_KEEP_DAYS` | `make` | How long a log **file** is kept. Applied by `make logs-prune` |

The values are in
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env)
and the `Makefile`.

`service.name` is **not** a setting — each process passes its own name to
`telemetry.configure(...)`, so a process cannot be misconfigured into logging
under another's identity.

## Known edges

- **Nothing is deleted until `make logs-retention` has run once.**
- **A `make` target's lines reach Grafana too.** `LOG_DIR` names `./logs` on
  the host, which filebeat reads alongside the volume, so a host drain lands
  beside a worker's on the same trace. `host.name` is what separates them.
- **`make spend` takes no live reading.** `LOG=` is required and names a
  captured text log.
- **`make logs-retention` does not delete a file.** `make logs-prune` is the
  volume's half.
- **Editing `filebeat.yml` without `setup.template.overwrite` changes
  nothing.**
- **A new bound field needs adding to `append_fields`**, or it arrives as
  `text` and nothing can group on it.
- **A Grafana dashboard edited in the UI keeps the edit until its JSON
  changes**, which overwrites it. Write a kept edit back to the JSON.
- **The API, the frontend and the orchestrator produce no span.** What they
  did is in the logs.

## Next

- [Troubleshooting](Troubleshooting)
- [Operations](Operations)
- [Services And Ports](Services-And-Ports)

---

*Authoritative source:
[`telemetry/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/telemetry/README.md)*
