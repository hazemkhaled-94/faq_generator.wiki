# Make Reference

Every target, grouped. `make` is the only entry point a person needs: it
sources the same configuration the containers read, so one value reaches both.

## Finding one

```bash
make help            # or just `make`
make help | grep -i topic
```

`help` reads the Makefile itself: a target's group is the section banner it
sits below and its description is the first sentence of the comment above
it. Nothing is written down twice, so **that list cannot fall behind the
targets — and this page can.** Where they disagree, `make help` wins.

This page is the long form: what a target is *for*, what it costs, and what
is safe to run twice.

## First run

| Target | Does |
|---|---|
| `make setup` | Write `.env` and `configs/env/provider.env`, and generate a password for every placeholder |
| `make install` | The Python dependencies and the spaCy pipelines |
| `make doctor` | Check the tools and the configuration, then **ask the model one question** |
| `make dev` | Certificates, every service, and the schema |

`setup` is safe to run twice: it replaces `change_me_*` placeholders and
nothing else, so a file already edited by hand keeps what it says. It gives
one secret per distinct placeholder and substitutes it everywhere that
placeholder appears, which is what keeps `APP_DB_PASSWORD` and the password
inside `DATABASE_URL` the same string.

`doctor` ends with a real call to the configured model. An unknown model id,
an unreachable address and a rejected or expired credential all fail at the
first call — and without this, that call is the first passage of a real run:

```text
  ok       podman
  ok       poetry
  ok       .env
  ok       no placeholder passwords
  ok       PHOENIX_ADMIN_SECRET
  ok       LLM_BASE_URL is not host-local

Asking azure/gpt-5.4 one question...
```

Every check runs and the failures are counted rather than stopping at the
first, because somebody setting this up wants the whole list.

## The short list

Six targets cover the common paths. Each is several of the ones below in the
order somebody runs them, and none can do anything those cannot.

| Target | Does |
|---|---|
| `make all` | Bring the stack up, then take the corpus end to end |
| `make corpus` | Every stage in order, stopping at the first failure. Incremental: a stage with nothing queued costs one call |
| `make services` | Every container, whether it is listening, and where to open it |
| `make open` | The same, and open the application |
| `make review` | Push a **sample** of facts, topic labels and questions to Argilla in one go |
| `make pull` | Pull every decision made there back into the database |

`make auto` hands the whole thing to Dagster, so an upload starts a run on
its own — see [Orchestration](#orchestration) below.

## How a target reads its configuration

In the order the containers do:

1. `configs/env/backend.env` — the tuning values
2. `.env` — the credentials, the ports and the addresses a host reaches
   services at

**A variable given on the command line beats both:**

```bash
make topics-discover TOPIC_PASSES=20
```

That re-application is deliberate. Sourcing the files would otherwise
overwrite it — which is why `make topics TOPIC_PASSES=20` once ran with the
file's value and said nothing.

A tool with a tuning file of its own gets that too, through `$(call WITH,…)`.

## Docker instead of Podman

```bash
make COMPOSE="docker compose" up
```

Or set `COMPOSE=docker compose` in your environment, or edit the variable at
the top of the Makefile. `CONTAINER` is the engine itself, used by `lock`,
which needs a build and a run compose has no equivalent of.

## Starting and stopping

| Target | Does |
|---|---|
| `make dev` | Generate certificates, start every service, wait for PostgreSQL, create the schema. **The one command a first run needs** |
| `make install` | Install the dependencies and download the spaCy pipelines `NLP_MODELS` names, retrying three times |
| `make up` | Start services |
| `make down` | Stop services, **keep data** |
| `make down-volumes` | Stop services and **delete all data** |
| `make certs` | Generate the TLS certificates Elasticsearch needs |
| `make prune` | Remove dangling container images |

## Logs

| Target | Follows |
|---|---|
| `make logs` | All logs |
| `make logs-api` | The API |
| `make logs-frontend` | The frontend |
| `make logs-orchestration` | The Dagster webserver and daemon |
| `make logs-shipper` | The log shipper, **when Grafana shows nothing** |
| `make logs-retention` | Not a follow: sets how long Elasticsearch keeps them. **Run once**, against a running stack |
| `make logs-prune` | Not a follow: deletes the files on the `logs` volume that no process has written to |

```bash
make logs-retention                        # 30 days in Elasticsearch
make logs-retention LOGS_RETENTION_DAYS=90
make logs-prune                            # 30 days of files on the volume
make logs-prune LOGS_KEEP_DAYS=7
```

**Retention has two halves and these are both of them.** The first ages what
Elasticsearch holds and deletes no file; the second ages the files the
shipper read them out of. Until either has run, nothing is ever deleted.

## The five verbs every stage answers

Each is the same operation as the route beside it. Run any with `--help` for
the flags.

| | Parsing | Chunking | Extraction | Questions |
|---|---|---|---|---|
| queue what was never asked for | `parse-start` | `chunk-start` | `extract-start` | `questions-start` |
| drain here, in the foreground | `parse` | `chunk` | `extract` | `questions` |
| show the queue | `parse-status` | `chunk-status` | `extract-status` | `questions-status` |
| take back what has not begun | `parse-stop` | `chunk-stop` | `extract-stop` | `questions-stop` |
| return failures to the queue | `parse-retry` | `chunk-retry` | `extract-retry` | `questions-retry` |
| queue everything again | `parse-rerun` | `chunk-rerun` | `extract-rerun` | `questions-rerun` |

### Topic modelling is different

No `start` and no `rerun`: a fit is all-or-nothing over one vocabulary, so
there is no single topic to start, stop or refit.

| Target | Does |
|---|---|
| `make topics-discover` | Ask for a fit over the whole corpus, and run it |
| `make topics` | Run any queued fit here, in the foreground |
| `make topics-status` | The topics held, and any queued fit |
| `make topics-stop` | Withdraw a queued fit |
| `make topics-retry` | Return a failed fit to the queue |
| `make topics-visualise` | Write each language's pyLDAvis page to `./topics/` |
| `make topics-delete` | Delete every topic, membership and figure |

### Narrowing to one item

```bash
make parse-start SHA=<sha256>     # queue one document for parsing
make chunk-rerun SHA=<sha256>     # rebuild one document's passages
make extract-start SHA=<sha256>   # queue every passage of one document
make extract-retry PASSAGE=<id>   # return one failed passage to the queue
make extract-status SHA=<sha256>  # that document's passages by extract state
make questions-start TOPIC=<id>   # write the questions for one topic
```

Parsing and chunking narrow to a document, extraction to a document **or** a
passage, question generation to a topic, topic modelling to nothing. **The
first one given wins.**

## Replaying a stage without redoing it

Six operations re-derive what a stage computed, over rows already stored,
**without the expensive part**.

| Target | Does | Model call |
|---|---|---|
| `make extract-revalidate` | Judges every stored fact again. No statement changes — only what the checks read off one | **no** |
| `make extract-recap` | Re-applies the atomic cap `EXTRACTION_MIN_OTHER_SHARE` works out to. A corpus extracted before the cap existed is re-balanced in seconds rather than re-read over hours | **no** |
| `make extract-embed` | Writes the vectors onto passages and facts already stored, at the speed of the embedding model. It does **not** apply the dedup gate: a fact accepted before that gate existed was accepted | **no** |
| `make chunk-revocabulary` | Re-reads every passage's language and vocabulary. Only `language` and `lemmas` change | **no** |
| `make questions-reverify` | Puts every stored question through the gates that need no model | **no** |
| `make extract-bridge` | Reads each topic's passage groups for claims spanning passages | yes |

`chunk-revocabulary` and `extract-revalidate` take `SHA`;
`extract-revalidate`, `extract-recap` and `extract-embed` take `PASSAGE`;
`questions-reverify` takes `TOPIC`.

**Why they exist:** the obvious way to apply a change is the destructive one.
`extract-rerun` calls the model again over the whole corpus — hours — and
returns the same statements when only a check changed. `chunk-rerun` deletes
every passage of a document, and the facts go with it.

## Questions

| Target | Does |
|---|---|
| `make questions-balance` | Draw the balanced release out of what was accepted |
| `make questions-reverify` | Re-check stored questions; no model is called |
| `make questions-runs` | Which runs there are, newest first |
| `make questions-diff` | Two runs side by side, on the gate that stopped each |
| `make questions-reclaim` | Return a topic a dead worker still holds. **Narrow it** |

```bash
make questions RUN_ID=b-gemma4-12b            # name a run
make questions-diff RUNS="a-gpt-4.1 b-gemma4-12b"
```

A run gets a name so two of them can be compared: the spans go to a Phoenix
project of their own, and calls, tokens, latency and spend become
comparable — none of which the rows carry.

`questions-diff` reads the live questions **and** the archived ones, which
is what makes an A/B possible: `questions-rerun` deletes what it replaces,
so producing run B used to destroy run A. A run listed `(deleted)` is being
read out of `archived_rows`. See [The Archive](The-Archive).

```bash
make questions-reclaim TOPIC=473   # one topic, while a worker may be up
make questions-reclaim             # every one the stage holds
```

`reclaim` is the gap between `retry`, which takes the failed, and `rerun`,
which skips what a worker holds. An interrupted topic is `in_progress` and
neither touches it, so until this existed the only thing that moved one was
the lease — **67 days** at 120 questions a topic. **Narrow it while a
worker may be up**; see
[The Queue Model](The-Queue-Model#reclaim-the-sixth-and-why-it-has-no-route).

## Documents

Documents are ingestion's, not a stage's.

| Target | Does |
|---|---|
| `make documents` | List every document with its parse state |
| `make delete SHA=<sha256>` | Delete a document and everything derived from it |
| `make delete-derived SHA=<sha256>` | Delete only its passages and facts |
| `make wipe` | Empty the corpus: every document, then the topics. Waits 5 seconds first |

The first two have a route. `wipe` runs both deletions in order, because
deleting every document leaves the topics standing — a topic has no foreign
key to a document. It also drops the upload history, which a single deletion
deliberately keeps.

**None of these is the last word.** Each is the first of two deletions;
what they leave behind is below.

## The archive

An AFTER DELETE trigger copies every deleted row into `archived_rows`, and
the removal paths move the objects into the `archive` bucket rather than
dropping them.

| Target | Does |
|---|---|
| `make archive` | What is held, by table, with its age and what it costs |
| `make archive-purge` | The second deletion. **This one is final** |

```bash
make archive-purge TABLE=questions   # one table's rows
make archive-purge DAYS=30           # everything archived before then
make archive-purge ALL=1             # the whole thing, objects included
```

`TABLE` is about rows, so it leaves the bucket alone — an archived upload
belongs to no table. `DAYS` and `ALL` take the objects too.

Nothing purges itself, so the archive grows on ordinary runs as well: a
re-extraction and a re-chunk both delete what they replace. See
[The Archive](The-Archive).

## Settings

```bash
make settings SERVICE=topics
make settings-set SERVICE=topics SET="TOPIC_PASSES=20"
make settings-unset SERVICE=topics UNSET="TOPIC_PASSES"
```

Services: `ingestion`, `parsing`, `chunking`, `extraction`, `topics`,
`questions`, `platform`. See
[Configuration Reference](Configuration-Reference).

## Schema

| Target | Does |
|---|---|
| `make migration m="add the dropped counts"` | Write a revision from the models |
| `make schema` | Apply everything outstanding |
| `make schema-status` | Where the database is |
| `make schema-down` | Take the newest revision back off |
| `make schema-reset` | Drop every table and rebuild from the revisions. **Irreversible, and archives nothing** |
| `make schema-stamp` | Adopt a database that already holds the tables |

**Read the generated revision before applying it.** Autogenerate does not see
a trigger, a data backfill, or anything that has to happen in a particular
order.

## Review and evaluation

| Target | Does |
|---|---|
| `make review-push-facts` / `review-pull-facts` | Send a sample of facts to Argilla; bring the verdicts back |
| `make review-push-topics` / `review-pull-topics` | The same, for topic labels |
| `make review-push-questions` / `review-pull-questions` | The same, for questions |
| `make review-status` | How much has been looked at |
| `make review-push-questions IDS=…` | Push exactly those question ids instead of a sample |
| `make review-all` | Every artefact of every kind, each in its own dataset. Argilla then holds the corpus rather than a draw from it — `make review` is the sample |
| `make eval-upload` | Put the golden cases in Phoenix |
| `make eval-score` | Score the served model against them, and record it |
| `make eval-phrasing` | Score the two phrasing judgements, each against its floor |
| `make prompts-publish` | Send the recorded prompts to Phoenix, so a span's version opens against one — see [Prompts And Versions](Prompts-And-Versions) |
| `make second-opinion` | An independent judge over one run, and where it disagrees |

```bash
make eval-score EVAL_RUN_NAME=extraction-prompt-v7
make second-opinion RUN=<run id> LIMIT=50
make review-push-questions IDS=12,34,56       # what it printed
```

`second-opinion` settles nothing — a model's answers move between two runs
at the same temperature. What it produces is a queue for a person.

## Tests and checks

| Target | Runs |
|---|---|
| `make test` | Everything that gates; starts containers of its own |
| `make check` | An alias for `make test` |
| `make test-fast` | Only the fast layers: no spaCy, no pyright, no containers |
| `make test-unit` | Everything but the integration, smoke, eval and perf layers |
| `make test-integration` | The container layers |
| `make test-e2e` | One document through every stage, in this process |
| `make test-smoke` | Build both images and look inside them |
| `make test-eval` | Score the served model against the golden passages. **Never gates** |
| `make test-perf` | Time the ceilings the code names in a comment. **Never gates** — a budget on a shared runner measures the runner |
| `make test-coverage` | The gating layers, with a coverage report |
| `make mutation` | Change a gate and ask whether a test notices. **Hours**, so nightly |
| `make lint` | ruff check and format check |
| `make format` | Apply every fix ruff can make |
| `make typecheck` | pyright, at zero |
| `make audit` | Known advisories against the two locks |
| `make lint-imports` | The two architecture rules, as import-linter contracts |
| `make deps` | A declared dependency nothing imports, and an import nothing declares |
| `make lock` | Rewrite `backend/api/requirements.lock` |

`lint`, `format` and `typecheck` all cover `backend`, `frontend`, `telemetry`,
`orchestration`, `review`, `evaluation` and `tests`.

`test-perf` and `mutation` are the two nightly ones. Line coverage says a
line ran; `mutation` changes it and asks whether anything fails. Which
modules and which layers it covers are `[tool.mutmut]` in `pyproject.toml`.
See [Testing](Testing).

## Cost

```bash
make spend LOG=run.log                    # totals from a captured log
make spend LOG=run.log SINCE=2026-09-19   # one day of it
make spend-by-shape LOG=run.log           # the same, split by model and judgement
```

Reads the priced model calls out of a log and reports the call count, the
token counts and the cost. **`LOG` is required**, and it is the text log a
drain wrote to a terminal — `make questions | tee run.log` — not the shipped
JSON, which is a path inside the containers and a format this does not read.

For a run that is happening *now*, neither of these: Grafana's **Pipeline
throughput** dashboard sums `llm.cost_usd` off Elasticsearch and Phoenix
holds the same figures per span. What these two have is a finished run, on a
machine with no stack up.

`spend-by-shape` splits the same numbers by the model that answered and the
**shape** it was asked for — the Pydantic class the call had to return.
`_Facts` and `_Digest` read a passage, `_Answered` writes a question,
`_Recovered` gets its answer back out, `_NamesItsSource` and `_SelfContained`
judge the wording. That is what each judgement costs, which the total cannot
say, and it is the number to read after moving one of them to another model.

## Orchestration

The asset graph already chains the stages: each waits for the one before it
to drain. What these decide is **when**.

| Target | Does |
|---|---|
| `make runs` | The sensor, the schedule and the last five runs |
| `make pipeline` | Every stage once, as a recorded Dagster run rather than in the foreground |
| `make auto` | Start the `arrivals` sensor: an upload now starts a run on its own |
| `make manual` | Stop it again |
| `make dagster-dev` | Run the code location on the host, against the containerised PostgreSQL and API |

`auto` is the unattended mode. The sensor watches parsing for documents
nobody has asked for, and the graph carries them the rest of the way. It
ships **stopped**, because a pipeline that starts the moment the stack comes
up is one nobody chose.

`pipeline` and `make corpus` do the same work. The difference is where it
runs: `corpus` in this terminal, `pipeline` as a run with a materialisation
and a check per stage, which survives the terminal closing.

## Known edges

- **`make dev` is `install` + `certs` + `up` + `schema`.** A first run pulls
  several images and takes a few minutes.
- **`make down-volumes` and `make wipe` are both irreversible** and delete
  different things: the first takes the volumes, the second takes the rows.
  Only the second is archived.
- **`make lock` needs the container engine, not compose.** Compose has no
  equivalent of `--target`.
- **A `make` target's lines reach Grafana too.** `LOG_DIR` names `./logs` on
  the host, which filebeat reads alongside the volume, so a host drain lands
  beside a worker's on the same trace. `host.name` is what separates them.
- **`make spend` takes no live reading.** `LOG=` is required and names a
  captured text log.
- **`make logs-retention` does not delete a file.** It ages what
  Elasticsearch holds; `make logs-prune` is the volume's half.

## Next

- [CLI Reference](CLI-Reference) — what these wrap
- [Operations](Operations)
- [The Archive](The-Archive)

---

*Authoritative source:
[`docs/make.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/make.md)*
