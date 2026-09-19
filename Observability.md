# Observability

Logs, traces and dashboards. One configuration, called by **every process
before it does anything else** — the API, the five workers, the frontend, the
orchestrator and the host commands alike.

```
api, 5 workers, streamlit ─▶ logs volume ─▶ filebeat ─▶ elasticsearch ─▶ grafana
                          └─▶ spans ──────────────────────────────────▶ phoenix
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

### The file, and why it is per container

A worker writes to `{stage}-{container}.log` on a shared volume rather than
one file per stage, because **a scaled stage runs several containers over one
volume and two processes rotating one file take each other's lines with
them.**

Files rotate at 50 MB, three kept.

`LOG_DIR` is what turns the file on. It is set for the containers and **unset
for every `make` target**, so a host command logs to the terminal and nowhere
else.

## Traces

OpenTelemetry, to Phoenix at <http://localhost:6006>. A span per unit of work,
annotated with **the same names the log fields use**.

The API attaches tracing to the app instance **after it exists**, so a
caller's trace continues there rather than a new one beginning. The
orchestrator installs the same configuration, so its spans join the trace the
API continues.

`trace.id` on every log line is what joins the two: a slow extraction is a
span in Phoenix **and** a set of lines in Grafana, found from either end.

Each stage annotates its span with `stage.name` and `stage.outcome`, so **one
trace query finds everything that failed whichever stage failed it.**

## Dashboards

Three, provisioned into Grafana from `configs/grafana/`, over two datasources.
Nothing is clicked into existence — **a dashboard edited in the UI is lost on
the next restart.**

| Dashboard | Reads | Shows |
|---|---|---|
| **Pipeline state** | PostgreSQL | Queue depth per stage, failures with reasons, fact acceptance by rejection code, question acceptance by gate, topics and their coverage |
| **Pipeline throughput** | Elasticsearch | Units finished per interval, model latency at p50/p95/p99, facts and questions accepted against refused, which queue verb was asked for over HTTP |
| **Pipeline logs** | Elasticsearch | Lines per level, what failed and where, every line |

### The split is the point

**Logs say what happened once; the tables say what is true now.**

A row a worker died holding **logged nothing** and is still counted in
Pipeline state. That is the difference that matters when a stage has gone
quiet.

`tests/static/test_dashboards.py` checks each panel against the datasource and
the fields that serve it, so a renamed column fails a pull request rather than
emptying a panel nobody is looking at.

### The panel worth watching

**Model latency p99.** The extraction lease is derived from
`LLM_TIMEOUT_SECONDS` and `LLM_MAX_ATTEMPTS`, so a p99 climbing towards the
timeout is **healthy workers about to start looking abandoned**.

## Cost

Every model call is logged with its duration, its token counts and, where the
provider prices it, what it cost.

```bash
make spend                    # calls, tokens and cost
make spend SINCE=2026-09-19
make spend LOG=/path/to.log
```

Reads `/var/log/qa/*.log` unless `LOG` says otherwise, so run it where the
logs volume is mounted.

## Retention

```bash
make logs-retention                        # 30 days
make logs-retention LOGS_RETENTION_DAYS=90
```

**Run once**, against a running stack, after the shipper has written
something. **Until it has run nothing is deleted**, which is the state the
stack ships in.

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

**Only this project's processes.** Postgres, SeaweedFS, Redis and
Elasticsearch itself keep the `json-file` driver and are read with
`make logs`.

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

| Setting | Where | Default | What it does |
|---|---|---|---|
| `LOG_LEVEL` | `.env` | `INFO` | Every service, the frontend included |
| `LOG_DIR` | `compose.yaml` | unset on the host | Where the JSON file goes. **Unset means stdout only** |
| `OTEL_CONTAINER_ENDPOINT` | `.env` | `http://phoenix:4317` | Trace collector, as the containers reach it |
| `LOGS_RETENTION_DAYS` | `make` | 30 | Applied by `make logs-retention` |

`service.name` is **not** a setting — each process passes its own name to
`telemetry.configure(...)`, so a process cannot be misconfigured into logging
under another's identity.

## Known edges

- **Nothing is deleted until `make logs-retention` has run once.**
- **A `make` target logs to the terminal and nowhere else.**
- **Editing `filebeat.yml` without `setup.template.overwrite` changes
  nothing.**
- **A new bound field needs adding to `append_fields`**, or it arrives as
  `text` and nothing can group on it.
- **A Grafana dashboard edited in the UI is lost on restart.** Edit the JSON.

## Next

- [Troubleshooting](Troubleshooting)
- [Operations](Operations)
- [Services And Ports](Services-And-Ports)

---

*Authoritative source:
[`telemetry/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/telemetry/README.md)*
