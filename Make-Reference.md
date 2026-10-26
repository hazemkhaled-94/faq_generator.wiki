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
| `make install` | The Python dependencies, the spaCy pipelines and Docling's weights. The weights come through the container engine, so it needs the engine running and the `.env` `make setup` writes; `make install-python` is the host-only half |
| `make doctor` | Check the tools and the configuration, compare the settings the api serves with the checkout's (a warning when the api is down), the model split, the stored settings against the catalogue, and the pinned models and Docling's weights in the cache, failing on one missing or holding no weights with `HF_HUB_OFFLINE=1` or `HOST_RUNNER=1` and warning otherwise, then ask every model one question. Lists every name `ENV_FILE` sets over `backend.env` or `deployment.env`, and the file. Warns when the checkout or `ENV_FILE` sits in a synced folder, and fails on an `APP_DB_PASSWORD` a connection string cannot hold, and print the archive's estimated rows and size (`python -m archive.run --size`) |
| `make dev` | Certificates, every service, the schema and the Grafana grants |

`setup` is safe to run twice: it replaces `change_me_*` placeholders and
nothing else, so a file already edited by hand keeps what it says. It gives
one secret per distinct placeholder and substitutes it everywhere that
placeholder appears. `DATABASE_URL` is in no file: the Makefile builds the
host's out of `APP_DB_PASSWORD`, as compose builds the containers'.

`doctor` ends with a real call to the configured model. An unknown model id,
an unreachable address and a rejected or expired credential all fail at the
first call — and without this, that call is the first passage of a real run:

```text
  ok       podman
  ok       poetry
  ok       configs/env/provider.env
  ok       .env
  ok       configs/env/deployment.env
  -        compose reads both: make passes them, a bare podman compose needs
             export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
  ok       no placeholder passwords
  ok       PHOENIX_ADMIN_SECRET
  ok       containers call <LLM_CONTAINER_MODEL> at <OLLAMA_CONTAINER_URL>

Asking <LLM_MODEL> one question, as the host calls it...
```

Every check runs and the failures are counted rather than stopping at the
first, because somebody setting this up wants the whole list.

## The short list

Seven targets cover the common paths. Each is several of the ones below in the
order somebody runs them, and none can do anything those cannot.

| Target | Does |
|---|---|
| `make all` | Bring the stack up, wait for Dagster to list the corpus job, and launch it. It only queues: the container workers drain every stage but the topic fit |
| `make corpus` | Every stage, drained on the host in order, stopping at the first drain that exits non-zero (3 a failed row, 75 a drain that stopped itself). Names the database first, the one `APP_DB_NAME=` on its command line gives or else the files', and gives every drain that name, `HF_HUB_OFFLINE=1` and one spend ledger, so `SPEND_CAP` holds for the whole run and not for each drain. The topics are fitted between extraction and the bridge pass only when a language holds passages and no topic or its topics no longer fit them, and the run stops if a language still has none; the bridge pass for the topics holding none follows, then the release draw and the judge. A parse or chunk stage whose container worker runs (`parse-worker`, `chunk-worker`) is waited for until that worker has emptied its queue, not drained beside it, which is how the two workers the go-live `make up` starts are met; every model stage refuses beside its worker (`extract-worker`, `topic-worker`, `question-worker`, `assess-worker`), so stop those in development first. `RESUME=1` keeps the ledger and first returns every stage's failed rows to the queue, which is what a run killed mid-row left. Incremental up to the release: a stage already done queues and claims nothing, but the release draw runs again over every accepted question and asks the verifier about each released question and its nearest released neighbour, in up to three rounds that each draw again over the twins found, and a fourth that only drops the twins the last draw still holds, because those verdicts are not stored; it stops before the judge when the verifier does not answer |
| `make pipeline-status` | Where the corpus has got to, every stage in one call |
| `make services` | Every container, whether it is listening, and where to open it |
| `make open` | The same, and open the application |
| `make review` | Push a **sample** of facts and of questions, and every topic label, to Argilla in one go |
| `make pull` | Pull every decision made there back into the database |

`make auto` hands the whole thing to Dagster, so an upload starts a run on
its own — see [Orchestration](#orchestration) below.

## How a target reads its configuration

In the order the containers do:

1. `configs/env/backend.env` — the tuning values
2. `configs/env/deployment.env` — what the deployment owns
3. `configs/env/provider.env`, where it exists — the model provider
4. `.env` — the credentials, and which model this deployment calls and where
   it is served. The ports are in `deployment.env`, and the Makefile builds
   the addresses a host reaches services at out of those ports.

**A variable given on the command line beats them all:**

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
| `make dev` | Generate certificates, start every service, wait for PostgreSQL (at most 60 seconds since v0.4.4, then it says so and stops), create the schema, then the grants `make up` makes. **The one command a first run needs** |
| `make install` | `make install-python`, then `make docling-weights` |
| `make install-python` | Install the dependencies and download the spaCy pipelines `NLP_MODELS` names, trying each up to three times, on the host alone. What CI's setup runs |
| `make docling-weights` | Download Docling's weights into the `models` volume parse-worker reads offline. Needs the container engine; fetches nothing already cached. `HOST=1` fetches them into the host's own Hugging Face cache instead, which `make doctor`, the hosted run's preflight and a host drain read |
| `make up` | Start services, then grant Grafana's reader the five Phoenix tables the run dashboard queries, once Phoenix has made them |
| `make grafana-grants` | Those grants alone. Safe to run again |
| `make down` | Stop services, **keep data**, and remove dangling images |
| `make down-volumes CONFIRM=all-volumes` | Stop services and **delete all data**: every database's volumes on the stack. Refuses without `CONFIRM=all-volumes` on the command line |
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
| `make logs-prune` | Not a follow: deletes the log files nothing has written to for `LOGS_KEEP_DAYS`, on the `logs` volume and in `./logs` |
| `make logs-wipe` | Not a follow: delete this database's log lines (every line carries a `db` field), and leave the shared log files. `ALL_DATABASES=1` deletes every `qa-logs*` data stream and empties every log file, which the running services go on writing. Stops unless Elasticsearch acknowledges the delete or holds no stream. What `make wipe` runs |

```bash
make logs-retention                        # LOGS_RETENTION_DAYS in Elasticsearch
make logs-retention LOGS_RETENTION_DAYS=90
make logs-prune                            # LOGS_KEEP_DAYS of files
make logs-prune LOGS_KEEP_DAYS=7
```

**Retention has two halves and these are both of them.** The first ages what
Elasticsearch holds and deletes no file; the second ages the files the
shipper read them out of. Until either has run, nothing is ever deleted.

## The corpus as one thing

The same three verbs as below, over every stage at once, through the API.
After a model outage the failures are spread over five queues, and visiting
five of them is five chances to miss one.

| Target | Does |
|---|---|
| `make pipeline-status` | Every stage's queue, the run in flight, and what is set to start one |
| `make pipeline-stop` | Take back everything queued, in every stage, and stop the run behind it |
| `make pipeline-retry` | Return every stage's failures to the queue |

There is **no `pipeline-start`**: `make pipeline` is the better one for a
terminal, because it starts each stage *and waits for it to drain* before
the next, which is the whole difficulty. It and the Run button ask Dagster to
hold that wait while the container workers drain; `make corpus` holds it in
the shell and drains on the host. A parse or chunk stage whose container
worker runs is waited for until that worker has emptied its queue instead
(`WAIT=1`, which `make corpus` gives every drain), where the worker serves the
run's database: compose starts it on the files' `APP_DB_NAME`, and a run on
another database refuses with 3, naming both (v0.5.2). A model stage still
refuses beside its worker. See
[API Reference](API-Reference#the-corpus-as-one-thing).

## The five verbs every stage answers

Each is the same operation as the route beside it. Run any with `--help` for
the flags.

| | Parsing | Chunking | Extraction | Questions | Assessment |
|---|---|---|---|---|---|
| queue what was never asked for | `parse-start` | `chunk-start` | `extract-start` | `questions-start` | `assess-start` |
| drain here, in the foreground | `parse` | `chunk` | `extract` | `questions` | `assess` |
| show the queue | `parse-status` | `chunk-status` | `extract-status` | `questions-status` | `assess-status` |
| take back what has not begun | `parse-stop` | `chunk-stop` | `extract-stop` | `questions-stop` | `assess-stop` |
| return failures to the queue | `parse-retry` | `chunk-retry` | `extract-retry` | `questions-retry` | `assess-retry` |
| queue everything again | `parse-rerun` | `chunk-rerun` | `extract-rerun` | `questions-rerun` | `assess-rerun` |

A drain here — the bare target, every `-rerun` and `topics-discover` —
**refuses while that stage's container worker is running**, and prints the
`podman compose … stop <worker>` that stops it. With no container engine
answering, or the stack down, it drains as before. Since v0.2.2
`extract-dedup`, `extract-revalidate` and `extract-recap`, which rewrite
stored verdicts across the corpus, refuse beside `extract-worker` the same
way. **The container workers build the dataset**: a host drain is for
developing a stage. Nothing keeps a host run out of the dataset: a host parse,
chunk or extract drain writes the same tables in the same database as the
workers, and the refusal checks only that the stage's worker is stopped. Do
not build the dataset with one.

The fifth route verb, `reclaim`, has a target for questions and assessment
only: `questions-reclaim` and `assess-reclaim`.

`chunk-start` and `chunk-rerun` queue **only the documents parsing has
finished**, so a start over a corpus half way through parsing does not fail
every row whose parsed form is not there yet.

`assess-start` also **enrols**: nothing upstream creates an assessment, so
it creates the rows and then queues them. See
[The Assessment Phase](The-Assessment-Phase#the-queue-which-nothing-upstream-fills).

### Topic modelling is different

No `start` and no `rerun`: a fit is all-or-nothing over one vocabulary, so
there is no single topic to start, stop or refit.

| Target | Does |
|---|---|
| `make topics-discover` | Ask for a fit over the whole corpus, and run it. The corpus job does not; `make corpus` runs it as `make topics-discover ENSURE=1`, which fits only when a language holds passages and no topic or its topics are stale, and otherwise drains a fit already queued, as the `topics-retry` of `make corpus RESUME=1` leaves one, rather than leave it pending |
| `make topics` | Run any queued fit here, in the foreground |
| `make topics-status` | The topics held, any queued fit, and how many passages are in no topic |
| `make topics-stop` | Withdraw a queued fit |
| `make topics-retry` | Return a failed fit to the queue |
| `make topics-visualise` | Write each language's pyLDAvis page to `./topics/` |
| `make topics-render` | Draw the figure again from the stored factorisation, without refitting. `CODE=de` for one language |
| `make topics-delete` | Delete every topic and membership, any fit queued or running, and the judge's verdicts on the topics. The figures and models go to the archive. Refuses unless `CONFIRM` names the database |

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

Nine operations re-derive what a stage computed, over rows already stored,
**without the expensive part**.

| Target | Does | Model call |
|---|---|---|
| `make extract-revalidate` | Judges every stored fact again. No statement changes — only what the checks read off one | **no** |
| `make extract-recap` | Re-applies the atomic cap `EXTRACTION_MIN_OTHER_SHARE` works out to, never below a passage's own sentences and list items, and also gives back the repair pieces an earlier cap refused. A corpus extracted before the cap existed is re-balanced in seconds rather than re-read over hours | **no** |
| `make extract-dedup` | Re-decides every stored `duplicate` refusal under today's rule, and takes out the citations an earlier version's refusal added to the fact it repeated. A refusal the rule would no longer make — another number, another language or kind, a cosine under `EXTRACTION_DUPLICATE_COSINE` — is given back as it was judged when extracted, and the passages of the ones given back, and no others, are then re-judged and re-capped. New in v0.2.2 | **no** |
| `make extract-embed` | Writes the vectors onto passages and facts already stored, at the speed of the embedding model. It does **not** apply the dedup gate: a fact accepted before that gate existed was accepted | **no** |
| `make chunk-revocabulary` | Re-reads every passage's language and vocabulary. Only `language` and `lemmas` change | **no** |
| `make questions-reverify` | Puts every stored question through the gates that need no model | **no** |
| `make questions-rescore` | Rewrites every stored question's passage, document and topic scope and its difficulty from the facts it cites now, as generation bands a new one. **No verdict moves**. **For after `extract-dedup`, and after a topic refit that changed the topics, once `questions-reverify` has run** (v0.4.4). New in v0.2.2 | **no** |
| `make extract-bridge` | Reads each topic's passage groups for claims spanning passages. Asks the model first and deletes nothing if it does not answer. Refuses while an accepted question cites a bridge it would replace; `FORCE=1` replaces them anyway, and those questions are rejected or deleted with them. `MISSING=1` reads only the topics holding no bridge yet and deletes nothing, which is how `make corpus` runs it | yes |
| `make confidence-recalibrate` | Takes every stored margin again after a change to `QUESTIONS_DUPLICATE_FLOOR` or `EXTRACTION_DUPLICATE_FLOOR`. **No verdict moves** | **no** |

`chunk-revocabulary` and `extract-revalidate` take `SHA`;
`extract-revalidate`, `extract-recap`, `extract-dedup` and `extract-embed`
take `PASSAGE`; `questions-reverify` and `questions-rescore` take `TOPIC`.

**After `extract-dedup`, run `questions-rescore` before
`questions-reverify`.** A fact `extract-dedup` gives back was judged by the
checks of its own extraction and was never counted against the cap, so the
command re-judges and re-caps the passages of the refusals it gave back
itself, as `extract-revalidate` and `extract-recap` would. A citation it
takes out leaves the stored scope of every question asked of that fact
describing evidence the question never rested on, and `questions-reverify`
rejects such a row as `source_changed` until `questions-rescore` has
rewritten it. **Leave the rescore out after any other change to a
citation**, a re-extraction or a deleted document: there the question lost a
fact it rested on, `source_changed` is right, and a rescore would hide it.
**After a topic refit that changed the topics, run `questions-reverify` and
then `questions-rescore`**: re-verify skips the topic scope, which a refit
moves, and run first it still catches a question that lost a citation.

**Why they exist:** the obvious way to apply a change is the destructive one.
`extract-rerun` calls the model again over the whole corpus — hours — and
returns the same statements when only a check changed. `chunk-rerun` deletes
every passage of a document, and the facts go with it. Without `SHA`, or
`PASSAGE` for extraction, both warn and wait 5 seconds first.

## The assessment phase

Off unless `ASSESSMENT_ENABLED` is true, and nothing is judged until
`ASSESSMENT_JUDGE_MODEL` (or `ASSESSMENT_JUDGE_CONTAINER_MODEL` for the
containers) names a model: the writer never judges itself. It judges and
**decides nothing** — see [The Assessment Phase](The-Assessment-Phase).

| Target | Does |
|---|---|
| `make assess-enrol` | Create the rows `new` without queuing any, and say how many there are. **Not a dry run**: the rows are written, and no worker claims them until `assess-start` |
| `make assess-start` | Enrol and queue everything that has no verdict |
| `make assess` | Drain the judging queue here, in the foreground |
| `make assess-status` | The queue, and what the judge has said so far |
| `make assess-stop` | Take back what has not begun |
| `make assess-retry` | Return the artefacts the judge could not be reached for |
| `make assess-rerun` | Judge everything again, under the current templates |
| `make assess-reclaim` | Return an artefact a dead worker holds. **Narrow it** |

```bash
make assess-enrol                              # count the cost first
make assess-start ONLY=--only\ kind=question   # the deliverable only
make assess
```

A root question costs six model calls, one of them returning six scores, a
follow-up five, a fact three and a topic two, so
`assess-enrol` before `assess-start` is the difference between a few hundred
calls and tens of thousands.

### How varied the questions are

| Target | Does |
|---|---|
| `make diversity FILE=<workbook>` | N-gram diversity, self-repetition, the word and part-of-speech compression ratios and the homogenization score of an exported workbook's questions, one row per language, and, since v0.5.0, `held` after them: how much of each question its cited evidence already holds, an easiness reading, never pooled across languages. `CODE=de` measures one language; `SIZE=200` draws that many from each, the same ones on every run, because the metrics move with a set's size. `AGAINST=<workbook>` compares with a second workbook: both drawn fifty times to 80% of the smaller set, each metric's mean and spread, the difference, and Welch's p, starred below 0.05; it takes no `SIZE` and leaves `held` out. `BY=category` measures each category of each language on its own, from the workbook's Categories column, then gives each category the share of its questions inside the word bounds configured today, which reads the stored settings, and the shares whose answer form is factoid and open-ended. `BY=kind` measures each kind (single, needs_both, compound) of each language on its own, from the workbook's Kind column, then, since v0.4.3, gives each kind its factoid and open-ended shares. Where the workbook holds `rubric_` judgements, their mean scores per category or per kind follow. `BY=document` draws the part-of-speech compression ratio of `SIZE` questions (200 unless given) from 5, 10, 15 and more documents, for a corpus of many documents and a workbook exported with its citations. `BY=` measures one workbook and takes no `AGAINST`. `LABELS=<file>` (v0.5.0) takes reviewers' yes/no labels of some of the questions (JSONL, an integer `id` and one field per label) and prints each labelled share corrected by the paper's judge's verdict on all of them, with prediction-powered inference (Angelopoulos et al., [*Prediction-powered inference*](https://doi.org/10.1126/science.adi6000), Science 2023) as ARES (Saad-Falcon et al., [*ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems*](https://aclanthology.org/2024.naacl-long.20/), NAACL 2024) does: per language, per category or kind, and pooled, the corrected share, its 95% interval and the weight the judge was given, tuned as PPI++ (Angelopoulos, Duchi and Zrnic, [*PPI++: Efficient Prediction-Powered Inference*](https://arxiv.org/abs/2311.01453), 2023) tunes it; it takes no `AGAINST` and no `BY=document`. No LLM is asked, and the phase need not be on; the spaCy pipelines and `EMBEDDING_MODEL` load on the host, so it takes about a minute |

```bash
make questions-export OUT=set.xlsx FILTER="--status accepted --answerable --roots-only"
make diversity FILE=set.xlsx SIZE=200
make diversity FILE=new.xlsx AGAINST=old.xlsx
make diversity FILE=set.xlsx BY=category
make diversity FILE=set.xlsx BY=kind
make diversity FILE=pool.xlsx BY=document SIZE=200
make diversity FILE=set.xlsx LABELS=labels.jsonl
```

The metrics are the DataMorgana paper's (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track, Appendix E; `BY=document` draws its Figure 1). What each one is:
[The Assessment Phase](The-Assessment-Phase#how-varied-the-questions-are).
How a corrected share is read, and what it buys with this project's judge:
[The Assessment Phase](The-Assessment-Phase#labelled-shares-corrected-by-the-judge).

## Questions

| Target | Does |
|---|---|
| `make questions-balance` | Draw the balanced release out of what was accepted, with the verifier judging which released questions want one answer — about one call per released question. Always over every topic: `TOPIC=` does not narrow it, and the module refuses `--only` |
| `make questions-reverify` | Re-check stored questions; no model is called |
| `make questions-rescore` | Rewrite stored scopes and difficulty from current citations: after `extract-dedup`, and after a topic refit that changed the topics, once `questions-reverify` has run; no model is called |
| `make questions-rejudge` | Ask the verifier whether the passages settle each accepted unanswerable question, and reject those they do. **Calls the verifier model**; takes `TOPIC` |
| `make questions-runs` | Which runs there are, newest first |
| `make questions-diff` | Two runs side by side, on the gate that stopped each |
| `make questions-reclaim` | Return a topic a dead worker still holds. **Narrow it** |
| `make questions-export` | The questions a filter selects, as an `.xlsx`. No default scope. Since v0.4.3 a `--question-type` or `--answer-form` in `FILTER` that does not exist is refused, where it wrote an empty workbook |

```bash
make questions-export OUT=release.xlsx FILTER="--released"   # what questions-balance drew
make questions-export FILTER="--status accepted --unanswerable"
make questions-export FILTER="--no-citations"      # much faster, questions only
python -m question_generation.export --help        # every filter there is
```

```bash
make questions RUN_ID=b-gemma4-12b            # name a run
make questions-diff RUNS="a-gpt-4.1 b-gemma4-12b"
```

A run gets a name so two of them can be compared: the spans go to a Phoenix
project of their own, and calls, tokens, latency and spend become
comparable — none of which the rows carry.

`questions-diff` reads the live questions **and** the archived ones. A rerun
appends: it skips the facts an accepted question already rests on, and the
earlier runs' questions stay live beside the new ones. The archive is what
keeps the rows a deletion or a re-chunk took since. A run listed `(deleted)`
is being read out of `archived_rows`. See [The Archive](The-Archive).

```bash
make questions-reclaim TOPIC=473   # one topic, while a worker may be up
make questions-reclaim             # every one the stage holds
```

`reclaim` is the gap between `retry`, which takes the failed, and `rerun`,
which skips what a worker holds. An interrupted topic is `in_progress` and
neither touches it. A killed worker now loses its rows to the heartbeat sweep
in five minutes, so this verb is for when five minutes is too long to wait.
**Narrow it while a worker may be up**: nothing can tell a dead claim from a
live one. It has a route as well, which asks for `?confirm=true` over a whole
stage; see
[The Queue Model](The-Queue-Model#reclaim-and-why-it-asks-to-be-narrowed).

```bash
make questions-rejudge TOPIC=473   # one topic
make questions-rejudge             # every accepted unanswerable question
```

`questions-rejudge`, new in v0.2.2, asks the verifier's `settles` judgement
of questions accepted before it existed: whether the passages state the
answer, refute the premise, or cover the case with a list or a general
rule — over what the question cites, then over the corpus probe the checker
reads. It costs **two verifier calls a question at most**, which is why it is
not part of `questions-reverify`. It rejects what the passages settle as
`answerable_after_all` or `answerable_elsewhere`, released questions
included, and leaves a question a person accepted alone, even one accepted
while the run is asking about it. Each verdict is written to the row's
`gate_scores` as an opinion, with no margin and no effect on confidence, and
a row already carrying one is skipped, so a second run costs only what is
new. A question the verifier will not answer about is logged and left for
the next run; five in a row stop the run with the last error. `TOPIC=`
selects the questions, and each is still judged on every passage it cites.
Run `make questions-balance` after it to draw the release again.

## Documents

Documents are ingestion's, not a stage's.

| Target | Does |
|---|---|
| `make documents` | List every document with its parse state |
| `make delete SHA=<sha256> CONFIRM=<database>` | Delete a document and everything derived from it. A question on a fact it removes goes, one written from two documents with either; a fact another document also cites stays, with its question. Refuses, deleting nothing, while `extract-worker` runs, which it does after `make up` or `make dev`: stop it first. Then `extract-dedup` over the whole corpus, which gives back a fact another document repeats and had refused as a duplicate of this one's. If that replay fails, the document is already gone: run `make extract-dedup`. The deletion ends with one line naming how many duplicate refusals lost the fact they repeated; after a deletion through the API or the UI the extraction worker re-decides them once its queue is empty, or `make extract-dedup` where none runs |
| `make delete-derived SHA=<sha256> CONFIRM=<database>` | Delete its passages, and with them their memberships, the facts and questions resting on them alone, follow-ups and assessments. Refuses while `extract-worker` runs, as `make delete` does, then runs the same replay |
| `make wipe` | Every document, the topics, then Phoenix, Argilla, the logs and Dagster, in that order, stopping at the first that fails: run it again once that service answers. Refuses unless `CONFIRM` names the database |
| `make wipe-all` | The same, then the archive. The one command for "leave nothing" |
| `make wipe KEEP=golden,runs CONFIRM=<database>` | Spare the Phoenix datasets and the Dagster run history |

The first two have a route, which does not run the replay: after a
deletion through the API or the UI, run `make extract-dedup`. `wipe` runs
both deletions in order, because
deleting every document leaves the topics standing — a topic has no foreign
key to a document. It also drops the upload history, which a single deletion
deliberately keeps. It then takes, for good, every Phoenix project but
`default`, the Phoenix datasets unless `KEEP=golden`, the three Argilla
review datasets with any answer not yet pulled, the logs, and the Dagster run
history unless `KEEP=runs`. Any other `KEEP` name is refused.

**None of these is the last word.** Each is the first of two deletions;
what they leave behind is below.

## The archive

An AFTER DELETE trigger copies every deleted row into `archived_rows`, and
the removal paths move the objects into the `archive` bucket rather than
dropping them.

| Target | Does |
|---|---|
| `make archive` | What is held, by table, with its age and what it costs |
| `make restore-documents` | Without `SINCE`, the 20 newest deleting transactions, and it exits 2, so make reports an error; an older start is read off `archived_rows`. With `SINCE=<time>`, list the deleting transactions from then on (exact `archived_at` each, tables and rows). With `AT=<archived_at>[,...]`, put back those deletions only; `service_settings` and `prompts` stay out unless `TABLES` names them. Run it before `archive-purge` |
| `make archive-purge` | The second deletion. **This one is final** |

```bash
make archive-purge TABLE=questions CONFIRM=<database>  # one table's rows
make archive-purge DAYS=30 CONFIRM=<database>          # everything archived before then
make archive-purge ALL=1 CONFIRM=<database>            # the whole thing, objects included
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
`questions`, `assessment`, `platform`. A `fixed` setting is refused. See
[Configuration Reference](Configuration-Reference).

## Schema

| Target | Does |
|---|---|
| `make migration m="add the dropped counts"` | Write a revision from the models |
| `make schema` | Apply everything outstanding |
| `make schema-status` | Where the database is |
| `make schema-down` | Take the newest revision back off. From the first revision that drops every table, `archived_rows` included. Waits 5 seconds first |
| `make schema-reset` | Drop every table and rebuild from the revisions. **Irreversible, and archives nothing** |
| `make schema-stamp` | Adopt a database that already holds the tables |

**Read the generated revision before applying it.** Autogenerate does not see
a trigger, a data backfill, or anything that has to happen in a particular
order.

## Review and evaluation

| Target | Does |
|---|---|
| `make review-push-facts` / `review-pull-facts` | Send a sample of facts to Argilla; bring the verdicts back |
| `make review-push-topics` / `review-pull-topics` | The same, for every topic label |
| `make review-push-questions` / `review-pull-questions` | The same, for questions |
| `make review-status` | How much has been looked at |
| `make review-delete` | Delete this database's three review datasets: facts, topic labels and questions, each named with the database. A dataset under another name, another database's included, is left. **Irreversible** - pull first. What `make wipe` runs |
| `make review-push-questions IDS=…` | Push exactly those question ids instead of a sample |
| `make review-all` | Every row of every kind still to review, each in its own dataset. Argilla then holds the corpus rather than a draw from it — `make review` is the sample |
| `make eval-upload` | Put the golden cases in Phoenix |
| `make eval-score` | Score the served model against them, and record it |
| `make eval-phrasing` | Score the two phrasing judgements, each against its floor |
| `make prompts-publish` | Republish every recorded prompt to Phoenix. A stage publishes what it records when it starts, so this is for a Phoenix wiped while the rows stayed — see [Prompts And Versions](Prompts-And-Versions) |

```bash
make eval-score EVAL_RUN_NAME=extraction-prompt-v7
make review-push-questions IDS=12,34,56
```

`IDS` is how the disagreements the Assessment page marks reach a reviewer —
see [The Assessment Phase](The-Assessment-Phase).

## Phoenix's projects

| Target | Does |
|---|---|
| `make phoenix-projects` | What Phoenix holds, changing nothing |
| `make phoenix-prune` | Delete the projects in which no work happened. **Irreversible**, and asks nothing first: it names at most 25 of the projects it takes, then deletes them |
| `make phoenix-purge` | Delete **every** project of this database (names end in `__<database>`; `ALL_DATABASES=1` takes every database's and those filed before) but `default`, whatever it holds, and every dataset of this database. What `make wipe` runs, and what `prune` will not do |
| `make phoenix-purge KEEP=golden CONFIRM=<database>` | The same, but leave the datasets and their experiments |
| `make dagster-wipe` | The runs this database launched (the corpus job tags each with it), and the event log under each; untagged history stays. `ALL_DATABASES=1` takes every run Dagster remembers |

A Phoenix project is created by whatever sends the first span to it and
removed by nothing. While a project meant a run somebody asked for that was
fine — but `run_id` mints a uuid **per process**, a `--watch` worker is a
process per restart, and a credential that has expired restarts it every
minute — one project per restart, each holding the single span its preflight
filed before giving up.

Two changes stop it growing — an unnamed run appends to its stage's own
project, and the exporter is not installed until the preflight passes — and
`prune` takes back what the old arrangement left.

`prune` takes a project only when **every span in it is a model call and it
could read every span**, and never `default`. A project too big to read in
one page is left alone, because the first fifty spans of a real run are model
calls too.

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
| `make audit` | Known advisories, read from OSV, against both image locks and the host `poetry.lock`, torch and torchvision left out. Fails on one, after reading all three, except an advisory listed in `configs/audit-accepted.txt` for that lock (`AUDIT_ACCEPTED=` names another file): each entry carries a reason and a review-by date, and a date that has come fails the audit before any lock is read. An accepted id that no lock it covers reports any more fails it too, named as no longer needed, so the list holds only what it hides. Its scratch files live in a temporary directory. Linux only, as the nightly job runs it: on a Mac the `poetry.lock` leg fails on CUDA wheels with no macOS build |
| `make lint-imports` | The two architecture rules, as import-linter contracts |
| `make deps` | A declared dependency nothing imports, and an import nothing declares |
| `make lock` | Rewrite `backend/api/requirements.lock` and `frontend/requirements.lock`, resolved under the pins of `poetry.lock` in a throwaway container |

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

For a run that is happening *now*, neither of these: Grafana's **2 · What
each stage is doing** dashboard sums `llm.cost_usd` off Elasticsearch and Phoenix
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
| `make pipeline` | Every stage but the topic fit once, as a recorded Dagster run rather than in the foreground |
| `make auto` | Start the `arrivals` sensor: an upload now starts a run on its own |
| `make manual` | Stop it again |
| `make dagster-dev` | Run the code location on the host, against the containerised PostgreSQL and API |

`auto` is the unattended mode. The sensor watches parsing for documents
nobody has asked for, and the graph carries them the rest of the way. It
ships **stopped**, because a pipeline that starts the moment the stack comes
up is one nobody chose.

`pipeline` does the work of `make corpus` without the release draw. The
difference is where it runs: `corpus` drains on the host in this terminal,
`pipeline` in the container workers as a run with a materialisation and a
check per stage, which survives the terminal closing.

## New in v0.5.2

| Target | What it does |
|---|---|
| `make corpus-hosted` | `make corpus` on the host, detached and supervised: `scripts/corpus-hosted.sh` runs it in a process group of its own, recorded with its database in `state/corpus-hosted.pid`, its log in `logs/corpus-hosted.log`; a second start is refused while a member of that group lives, and a start after a run that ended other than finished (a stop at `SPEND_CAP`, a signal, failed rows, a crash) resumes it on the database it records, keeping its spend; `RESET=1` starts a fresh run instead. The go-live profile's runner, and it needs `HOST_RUNNER=1`: it refuses without it, and a drain refuses a model role that is unset or resolves to Ollama. `make corpus-hosted SPEND_CAP=50` stops the whole run at USD 50. See [Go-live host](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#go-live-host) |
| `make corpus-preflight` | What a hosted run proves before it starts, the detached one and a supervisor's alike: `HOST_RUNNER=1`, no model worker or Dagster container up (naming the `compose stop` that stops it), and the preflight of the split, the database password and the Hugging Face cache with the Hub off |
| `make corpus-database` | Print the database a corpus run acts on, as `make corpus` resolves it: `APP_DB_NAME` given or exported, else the files' |
| `make corpus-hosted-stop` | Stop the hosted run: TERM to its whole process group, so the drain in hand finishes its row or gives it back and exits 75, then KILL to what is left after 300 seconds, a model stage's grace and its give-back. The spend ledger and the pid file are kept, so the next `make corpus-hosted` resumes it |
| `make upgrade` | Take a deployment to this checkout's code: check the engine has `UPGRADE_FREE_GB` free (20), build, prune the images the build orphaned, stop the workers, `make schema`, `make up`; stops at the first step that fails |
| `make backup DIR=<dir>` | Dump the application, SeaweedFS, Phoenix and Dagster databases and copy every object with a manifest; Argilla's database only with `ARGILLA=1` |
| `make restore-backup DIR=<dir> CONFIRM=<database>` | Put one database back: `pg_restore` of the application database and its own objects (under its prefix), checked against the manifest. Leaves the shared stores (filer, Phoenix, Dagster, Argilla) and other databases' objects alone. Refuses while a worker runs and unless `CONFIRM` names the database. **Replaces the data** |
| `make restore-backup-stack DIR=<dir> CONFIRM=stack` | Put the whole stack back: the five databases and every database's objects. Rolls back every other database too, so it refuses while more than one application database exists unless `ALL_DATABASES=1`. **Replaces the data of the stack** |
| `make s3-prefix` | Copy the objects a store holds from before keys carried the database's name under this database's prefix. Once per database that used the store. Copies only the objects this database's rows name, never over an object it already holds, never moves |
| `make wipe-preflight` | Read only: authenticates to Phoenix, Argilla and Elasticsearch and asks the Dagster webserver, each only while its service runs (a store that is down is named, and `make wipe` skips its step with the same note), and names every store that refuses with the setting to check. What `make wipe` runs after the `CONFIRM` check and before it deletes anything |
| `make extract-digests` | Give a summary and an outline to the passages that finished without them because the digest model failed or its provider refused them, and to those above `EXTRACTION_DIGEST_MIN_CHARS` that hold none, which is how a lowered floor reaches stored passages. Calls the digest model once per such passage and writes nothing else; a passage that fails again keeps its note. `make corpus` runs it after `extract` |
| `make topics-name` | Name the topics a fit left unnamed, off the stored fit and without re-fitting. A topic with a name is left as it is |
| `make estimate` | Time, model calls and spend of the rows still to do, stage by stage; `DRAINS=questions=2,extract=2` divides the time |
| `make ingest DIR=<dir>` | Load every PDF of a folder from the host, one line a file; the Upload page refuses more than 20 files or 200 MB |
| `make test-golden` | Real PDFs, two of the shop corpus and one made in the test, through the real converter and chunker, against the snapshots in `tests/golden/snapshots`: text, heading trail, pages and table size. Slow, offline from the weight cache, and fails rather than skips where a weight is missing. `make test` leaves it out |
| `make docling-weights HOST=1` | Fetch Docling's weights into the host's own Hugging Face cache, which `make doctor`, the hosted run's preflight and a host drain read; without `HOST=1`, into the containers' `models` volume as before |
| `make phoenix-retention` | Set Phoenix's default trace retention policy to `PHOENIX_TRACE_RETENTION_DAYS` days (30 where unset), so a prompt, which is a passage of a customer's document, is not kept for ever. Run by `make up` and `make dev` |

Every target that destroys data in a database refuses unless
`CONFIRM=<database>` on the command line names the database it resolves to,
one exported in the shell counting for nothing; `make down-volumes` wants
`CONFIRM=all-volumes` and `make restore-backup-stack` `CONFIRM=stack`. An
`APP_DB_NAME` exported in the shell is honoured over `deployment.env`.
`make corpus` waits only for the parse and chunk workers, refuses beside a
model worker or a hosted run of its database, and keeps a spend ledger per
database; `make corpus-hosted RESET=1` starts a stopped run afresh, and
`RESET=0` or none resumes it.

## Known edges

- **`make dev` is `install` + `certs` + `compose up` + `schema` +
  `grafana-grants`.** A first run pulls several images and takes a few
  minutes.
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
