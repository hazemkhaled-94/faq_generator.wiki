# Configuration Reference

Every setting has two places it can come from. The **files** supply all of
them, and a deployment can override one through the UI, the API or the command
line **without restarting anything**.

## The model

```
configs/env/*.env, .env   ──▶  the default, and required
        service_settings  ──▶  the override, if a row exists
```

**The files stay required.** A variable missing from both of them stops the
service at start-up **naming itself**. There are no defaults in code, and
there is no stored copy of a default — the file is the copy, and deleting the
override row is what returns a setting to it.

## Precedence

Highest first:

1. A variable given on a `make` command line
2. A row in `service_settings`
3. `.env`
4. `configs/env/*.env`

```bash
make topics-discover TOPIC_PASSES=20
```

The Makefile re-applies command-line overrides **after** sourcing the files,
because sourcing would otherwise overwrite them — which is why
`make topics TOPIC_PASSES=20` once ran with the file's value and said nothing.

## The files

Split by **what the value is**, not by which service reads it.

| File | In git | Holds |
|---|---|---|
| `configs/env/backend.env` | yes | How the pipeline behaves: the parsing, chunking, extraction, topic, question and assessment settings the API and the six workers read |
| `configs/env/elasticsearch.env` | yes | The node's certificate paths, security flags and heap. One node serves both Argilla and the logs |
| `configs/env/seaweedfs-filer.env` | yes | Which metadata store the filer uses |
| `configs/env/orchestration.env` | yes | How patiently Dagster watches a stage it started |
| `configs/env/review.env` | yes | How a review sample is drawn |
| `configs/env/evaluation.env` | yes | What a golden-set run is called in Phoenix |
| `configs/env/provider.env` | **no** | Whatever env vars the model provider needs, credentials included. Optional, absent for a plain Ollama |
| `.env` | **no** | Credentials, ports, and the addresses a host reaches a service at |

`backend.env` is the **long form**: each setting carries the paragraphs
explaining what it does and how its default was arrived at.
`backend/settings/catalog.py` carries the one-line version the UI draws its
controls from.

## Changing a setting

Three surfaces, **all going through the same validation** — the stage's own
`Settings.load`, so what you are refused with is the message the worker would
have failed at start-up with.

```bash
# On the page that runs the service, under Configuration in its panel.

# Or the API, one service per request:
curl -s localhost:8000/settings/topics
curl -s -X PATCH localhost:8000/settings/topics \
  -H 'content-type: application/json' \
  -d '{"values": {"TOPIC_PASSES": "20"}}'

# Or a terminal:
make settings SERVICE=topics
make settings-set SERVICE=topics SET="TOPIC_PASSES=20"
make settings-unset SERVICE=topics UNSET="TOPIC_PASSES"
```

A `null` value returns one setting to what the files say. **The whole request
is refused if any one value is**, so a PATCH never lands half applied.

### When it takes effect

A worker picks a change up **on the row it claims next**. The check sits
between drains, where nothing is claimed, so a change is never applied halfway
through an item.

**Nothing is requeued.** If the change means what a stage already produced was
made under the old value, whichever surface you used **says so and names the
stage**, and that stage's own `-rerun` is what rebuilds it.

Every fact, topic and question records the configuration it was produced
under, so a corpus built across a change can still be read.

## The eight services

Each configures its own settings and no others.

| Service | Page | Holds |
|---|---|---|
| `ingestion` | Upload | The version stamp, the size limit, the allowlist |
| `parsing` | Documents | The converter's thresholds and modes |
| `chunking` | Passages | How a passage is cut, and what counts its tokens |
| `extraction` | Facts | What a fact may be, and the caps on each kind |
| `topics` | Topics | The fit: how many topics, how many passes, the vocabulary bounds |
| `questions` | Questions | The plan, the deal, the gates, the release |
| `assessment` | Assessment | Whether the judge runs, who judges, which artefacts and how many |
| `platform` | System health | The model, the tokenizer and the language pipelines the rest share |

## The full reference

### Platform — the model

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `LLM_MODEL` | `.env` | `ollama_chat/gemma4:31b` | LiteLLM model id; **the prefix picks the provider** |
| `LLM_BASE_URL` | `.env` | `http://localhost:11434` | Where that model is served |
| `LLM_CONTAINER_MODEL` | `.env` | — | **Required by compose.** The model the *containers* call, which is not always the host's. A container holds no interactive cloud credential, and one that inherits a hosted `LLM_MODEL` restarts on every authentication failure. Set it to the same value if one model serves both |
| `QUESTIONS_VERIFIER_CONTAINER_MODEL` | `.env` | unset | The verifier as the containers reach it. It follows the line above, because a verifier the containers cannot reach is a run of **ungated** questions |
| `OLLAMA_CONTAINER_URL` | `.env` | `http://host.docker.internal:11434` | Ollama's address as a container sees it. **Required by compose** and not overridable per stage — there is nowhere else a container may send a prompt. It also reaches Phoenix as `OLLAMA_BASE_URL`, which is what gives the playground a model it can use without an API key |
| `LLM_TIMEOUT_SECONDS` | `backend.env` | 300 | How long one call may take. **The extraction lease is derived from it.** Size it against the slowest call in [Measurements](Measurements); a locally served model needs far more than a hosted one. **Everything below is derived from it** |
| `LLM_MAX_ATTEMPTS` | `backend.env` | 3 | Attempts per call. The lease is derived from this too |
| `LLM_TEMPERATURE` | `backend.env` | 0 | Zero, so a re-run is comparable to the last one |
| `LLM_STRUCTURED_MODE` | `backend.env` | `JSON_SCHEMA` | How a typed answer is asked for |
| `LLM_NUM_CTX` | `backend.env` | unset | The context window to ask the runtime for |
| `LLM_REASONING_EFFORT` | `backend.env` | unset | For a model that has the knob |
| `OLLAMA_BASE_URL` | `.env` | `http://localhost:11434` | Where a **self-hosted** model is served, for the case where one stage names `ollama_chat/…` while the shared model is somewhere else. **The address follows the provider**: a stage overriding only the model would otherwise send an Ollama request to Azure |
| `EXTRACTION_MODEL`, `QUESTIONS_MODEL` | `backend.env` | unset | One stage calling a different model. **The model only** — a stage that could set its own timeout would be a stage whose lease nobody could derive |
| `TOPIC_MODEL` | `backend.env` | `ollama_chat/muse-glimmer:30b-mlx` | The same, for topic naming — a short prompt over a term list, which does not need the writer's model |
| `EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` | `backend.env` | `ollama_chat/muse-glimmer:30b-mlx` | One **judgement** on a smaller model rather than one stage. Neither reads a passage the way the stage's own model does. `make spend-by-shape` is what each costs |
| `QUESTIONS_VERIFIER_MODEL` | `.env` | unset | The second model. **Naming the writer's own, or none, turns off the gates only an independent model may apply** |

### Platform — the encoders

Three models that run **in the worker's own process**, not served. They are
why the fact checks and half the question gates cost no model call. See
[The NLP Layer](The-NLP-Layer#the-encoders).

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `EMBEDDING_MODEL` | `backend.env` | `intfloat/multilingual-e5-large` | The one embedding model, **and the tokenizer chunking sizes a passage by**. Changing it is a migration |
| `EMBEDDING_MAX_TOKENS` | `backend.env` | 512 | That model's window, and so the longest passage |
| `NLI_MODEL` | `backend.env` | `MoritzLaurer/bge-m3-zeroshot-v2.0` | The entailment encoder, asked whether the cited passages entail an answer recall did not find. Absent asks the verifier instead |
| `NLI_ENTAILMENT_THRESHOLD` | `backend.env` | 0.7 | How sure it must be before it rescues one |
| `QA_MODEL` | `backend.env` | unset | An extractive reader asked for the answer span before the verifier is. Absent asks the verifier for every question |
| `QA_ANSWER_CONFIDENCE` | `backend.env` | 0.9 | How sure that reader must be before its span is taken and no model is called |
| `ENCODER_MAX_TOKENS` | `backend.env` | 8192 | The longest pair either encoder reads. A **ceiling** a deployment asks for: a checkpoint that cannot read that far is held to its own window |

### Platform — the rest

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `NLP_MODELS` | `backend.env` | `de:de_core_news_md,en:en_core_web_md` | The spaCy pipeline per language, **and** the languages the detector may answer with. **Medium, not small** |
| `NLP_DEFAULT_LANGUAGE` | `backend.env` | `en` | What a passage too short to judge is read as |
| `NLP_CAPITALISED_NOUNS` | `backend.env` | `de` | Languages where capitalisation is not evidence of a proper noun |
| `WORKER_POLL_SECONDS` | `backend.env` | 5 | How long a watching worker sleeps between drains |
| `DATABASE_POOL_SIZE` / `_OVERFLOW` | `backend.env` | 5 / 5 | **Per process.** Fixed: a restart |
| `SERVICE_URLS` | `compose.yaml` | built from the ports | Where a person opens each container, as `name=url` pairs, for the System health page and `make services`. Built by compose because a browser needs the **published** port — grafana serves 3000 and is published on 3001 |

### Ingestion

| Variable | Default | Purpose |
|---|---|---|
| `MAX_FILE_SIZE_MB` | 100 | Largest upload accepted. **Keep in step with `server.maxUploadSize`** in `frontend/.streamlit/config.toml` |
| `ALLOWED_MIME_TYPES` | `application/pdf` | Types with a parser behind them |

### Parsing

| Variable | Purpose |
|---|---|
| `PARSING_OCR_CHAR_THRESHOLD` | Characters per page below which a document counts as scanned and is refused |
| `PARSING_MIN_CONFIDENCE` | Lowest lower-bound confidence kept. Measured lower bounds run 0.72–0.94 |
| `PARSING_TABLE_MODE` | `fast` or `accurate` |
| `PARSING_HEADING_HIERARCHY` | Whether the converter rebuilds the heading tree |
| `PARSING_TIMEOUT_SECONDS` | Longest one conversion may run. **The lease is four times this** |
| `DOCLING_ARTIFACTS_PATH` | Where Docling's weights are. Must be a real path **or absent** |

### Chunking

| Variable | Purpose |
|---|---|
| `CHUNKING_MERGE_PEERS` | Whether undersized neighbours sharing a heading are combined |

Plus `EMBEDDING_MODEL` and `EMBEDDING_MAX_TOKENS`.

### Extraction

| Variable | Purpose |
|---|---|
| Variable | Default | Purpose |
|---|---|---|
| `EXTRACTION_KINDS` | `atomic,summary,outline,bridge` | Which kinds a run writes. `atomic` is mandatory |
| `EXTRACTION_DIGEST_MAX_SHARE` | 0.75 | Longest a digest may be, as a share of its passage |
| `EXTRACTION_DIGEST_MIN_CHARS` | 800 | Floor below which a passage is not digested |
| `EXTRACTION_MIN_OTHER_SHARE` | 0.33 | Floor on the non-atomic share — **which works out to the atomic cap**. `make extract-recap` re-applies it with no model call |
| `EXTRACTION_DUPLICATE_COSINE` | 0.95 | How alike two facts may be, cosine over `EMBEDDING_MODEL` |
| `EXTRACTION_BRIDGES_PER_TOPIC` | 12 | Groups per topic. × topic count = model calls a bridge run makes |
| `EXTRACTION_BRIDGE_PASSAGES` | 2 | Passages per group. **Must be at least 2** |
| `EXTRACTION_MODEL` | unset | A different reader from the rest. Unset means `LLM_MODEL` |
| `EXTRACTION_DIGEST_MODEL` | `ollama_chat/muse-glimmer:30b-mlx` | The model the digest call goes to |

### Topics

| Variable | Default | Purpose |
|---|---|---|
| `TOPIC_PASSAGES_PER_TOPIC` | 40 | **How many passages one topic is worth.** Above 0 this turns `TOPIC_NUM_TOPICS` into a ceiling and fits `passages / this` instead, floored at 2. `0` turns it off |
| `TOPIC_NUM_TOPICS` | 40 | Topics per language, and the ceiling the line above works under. At least 2 |
| `TOPIC_PASSES` | 10 | Times the factorisation walks the corpus |
| `TOPIC_RANDOM_STATE` | 42 | Seed. Fixed on purpose |
| `TOPIC_TOP_TERMS` | 12 | A topic's signature — **and what a label is matched on across a refit** |
| `TOPIC_MIN_WEIGHT` | 0.05 | Smallest membership stored, exclusive |
| `TOPIC_NO_BELOW` | 3 | Drop a term in fewer than this many passages |
| `TOPIC_NO_ABOVE` | 0.5 | Drop a term in more than this share |
| `TOPIC_LABEL_MIN_FACT_SHARE` | 0.15 | Below this share of the corpus's validated facts, a topic keeps its terms and is never sent to a model to be named |
| `TOPIC_LANGUAGE_NAMES` | `de:German,en:English` | For the naming prompt |

**The topic count follows the corpus.** One fit runs per language and two
languages are rarely the same size: 1434 passages in one and 51 in the
other gave twelve subjects on one side and twelve slivers of four passages
on the other, and those slivers produced thirteen questions between them.
A topic is also the unit question generation claims, so
`TOPIC_PASSAGES_PER_TOPIC` and `QUESTIONS_PER_TOPIC` multiply out to how
many questions a run can write.

### Questions

The full table is on
[Stage: Question Generation](Stage-Question-Generation#configuration). The
ones that decide what a run costs:

| Variable | Default | Purpose |
|---|---|---|
| `QUESTIONS_PER_TOPIC` | 120 | **This × the topic count is what a run costs, twice over** |
| `QUESTIONS_FACT_SAMPLE` | 2 | Facts offered per call, divided between the passages the sample holds |
| `QUESTIONS_TYPE_MIX` | thirteen kinds named, eleven at weight 1 | Which kinds, in what proportion. `entity` and `temporal` ship at 0 |
| `QUESTIONS_DIFFICULTY_MIX` | `easy:2,medium:3,hard:3` | Which bands the plan aims for |
| `QUESTIONS_UNANSWERABLE_SHARE` | 0.30 | What share are **attempted** with no answer. Three to four times the share a release should hold, because that is roughly how many survive their own gates. `QUESTIONS_RELEASE_UNANSWERABLE` is the ceiling on the release itself |
| `QUESTIONS_FOLLOWUP_SHARE` | 0.5 | What share of the accepted, answerable **roots** get a thread |
| `QUESTIONS_ENTAILMENT_OVERLAP` | 0.3 | How much of what a question asks about must occur in its passages before the entailment encoder may rescue its answer |
| `QUESTIONS_RETRIES` | 1 | Further attempts per refused candidate |

### The assessment phase

Off by default. It judges and decides nothing — see
[The Assessment Phase](The-Assessment-Phase).

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `ASSESSMENT_ENABLED` | `.env` | `false` | Whether the phase runs at all |
| `ASSESSMENT_JUDGE_MODEL` | `.env` | — | Who judges. **Not `LLM_MODEL`**: a model asked whether its own facts follow from its own evidence says yes, and the worker warns on every start when it is unset |
| `ASSESSMENT_KINDS` | `backend.env` | `fact,topic,question` | Which artefacts are judged. `question` alone buys the most — it is the deliverable, and its `qa_correctness` judgement has no counterpart upstream |
| `ASSESSMENT_SAMPLE` | `backend.env` | 200 | How many of each kind one `start` enrols, newest first. `0` is all of them, which on a large corpus is tens of thousands of model calls |

### Observability, review, orchestration

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `LOG_LEVEL` | `.env` | `INFO` | Every service, the frontend included |
| `OTEL_CONTAINER_ENDPOINT` | `.env` | `http://phoenix:4317` | Trace collector, as the containers reach it |
| `PHOENIX_BASE_URL` | `.env` | `http://localhost:6006` | Phoenix's HTTP API. **The same service the line above sends spans to, read the other way** |
| `PHOENIX_ADMIN_SECRET` | `.env` | — | **At least 32 characters, including a digit and a lower-case letter** |
| `GRAFANA_DB_USER` | `.env` | `grafana_reader` | `SELECT` and nothing else |
| `ARGILLA_API_URL` | `.env` | `http://localhost:6900` | **The host's address** — review is a `make` target, not a container |
| `ARGILLA_API_KEY` | `.env` | — | Argilla shows it under "My settings". **Not `ARGILLA_PASSWORD`** |
| `ARGILLA_WORKSPACE` | `.env` | `qa_generator` | One per deployment |
| `REVIEW_SAMPLE_SIZE` | `review.env` | 200 | Records per push, split across the verdicts |
| `REVIEW_REVIEWER` | `review.env` | unset | What to call the reviewer in provenance |
| `EVAL_RUN_NAME` | `evaluation.env` | unset | **Unset names the run after the model** |
| `ORCHESTRATION_DRAIN_TIMEOUT_SECONDS` | `orchestration.env` | 28800 | How long an asset waits. **Giving up is not failing the rows** |
| `ORCHESTRATION_POLL_SECONDS` | `orchestration.env` | 15 | How often it asks |
| `DAGSTER_URL` | `.env` | `http://dagster-webserver:3000` in compose | Where the **API** reaches the orchestrator, for `POST /pipeline/run` and the Run button. The one address on that surface pointing outside the backend. Unset degrades rather than fails: the reads answer `available: false`, `run` is refused 503, and the queue verbs go on working |
| `LOGS_RETENTION_DAYS` | `make` | 30 | How long the log **index** is kept. Applied by `make logs-retention` |
| `LOGS_KEEP_DAYS` | `make` | 30 | How long a log **file** on the volume is kept. Applied by `make logs-prune`. The other half: retention deletes nothing from disk |

### Frontend

| Variable | Default | Purpose |
|---|---|---|
| `BACKEND_URL` | `http://api:8000` | The one address it holds |
| `PAGE_SIZE` | 50 | Rows per page |

Both must **also** be listed in the `streamlit` service's `environment` in
`compose.yaml` — being in `.env` alone is not enough, and the error says so.

## What is not configurable, on purpose

**The pool sizes and the addresses.** They are read before a service could ask
a database for anything, so they are served read-only and marked `fixed`.

**The pipeline version.** It is read from `version` in `pyproject.toml`, which
is the **one exception to how every other setting is loaded** — because a
version describes the **build**, not the deployment. Two deployments of one
image produce the same thing and should say so, and a deployment given the
ability to name its own version can only use it to lie. It was an environment
variable, and an environment variable is a second copy of a number that
already exists.

**The constants in topic modelling** — the Jaccard threshold for carrying a
label (0.4), the excerpt count (4) and length (400 characters), the figure's
bar count (30), the streaming batch size (500). Each is named and commented
where it is defined. None is a decision a deployment has been asked to make.

**`include_in_coverage`** — a per-topic human decision with no rule behind it.

**Any similarity threshold in chunking or extraction.** There are none. A
citation is an index.

## Two settings with traps

`PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` is applied **only** when Phoenix
first creates its admin user — changing it afterwards means dropping the
`phoenix` database.

`EMBEDDING_MODEL` **cannot be changed without a migration.**
`questions.embedding` is `vector(1024)` and the worker refuses a model of
another width at start-up.

## What is declared where is enforced

Two static tests:

| Test | Checks |
|---|---|
| `test_settings_documented.py` | Every setting the code reads is **named in a file that declares it** |
| `test_settings_catalogued.py` | Every setting the code reads is **described in the catalogue**, and every description is read by something |

A setting the code reads and the catalogue does not describe **cannot be
configured at all**; one the catalogue describes and nothing reads is **a
control that does nothing**. Neither is allowed to merge.

## Next

- [The LLM Layer](The-LLM-Layer)
- [The NLP Layer](The-NLP-Layer)
- [Operations](Operations)

---

*Authoritative source:
[`docs/configuration.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/configuration.md)
and
[`backend/settings/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/settings/README.md)*
