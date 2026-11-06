# Configuration Reference

Settings come from files. A setting that `settings/catalog.py` does not mark
fixed can be overridden through the UI, the API or `make settings-set` without
a restart. A fixed setting changes in its file and takes a restart.
[`backend/settings/`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/settings/README.md)
describes the mechanics.

This page names no defaults: each file holds its values once.

## The files

| File | In git | Holds |
|---|---|---|
| `configs/env/backend.env` | yes | Pipeline behaviour: parsing, chunking, extraction, topic, question and assessment settings, and the database, API and model-client adapters |
| `configs/env/deployment.env` | yes | Ports, container-side addresses, topology, role names, and the object store, orchestrator, trace store, log format and health probes |
| `configs/env/elasticsearch.env` | yes | The node's certificate paths, security flags and heap |
| `configs/env/seaweedfs-filer.env` | yes | Which metadata store the filer uses |
| `configs/env/orchestration.env` | yes | How long Dagster waits on a stage |
| `configs/env/review.env` | yes | How a review sample is drawn, and the review tool |
| `configs/env/evaluation.env` | yes | What a golden-set run is called in Phoenix |
| `configs/env/provider.env` | no | The env vars the model provider needs. `make setup` writes it from `provider.env.example` |
| `.env` | no | The credentials and the model the deployment calls |

A name appears in exactly one committed file, and `.env.example` sets no name
a committed file sets. `tests/static/test_env_files.py` refuses a second one.

`.env` is the one permitted exception: the Makefile and compose read it last,
so a name it sets again wins. A [second
stack](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#a-second-stack-beside-the-first)
uses this to move its ports. `make doctor` lists every name `.env` (or
`ENV_FILE`) sets over a committed file.

compose hands each file to its services with `env_file`. The Makefile sources
`backend.env`, `deployment.env`, `provider.env` and `.env` for host commands.
It reads them as shell, so a value holding `&`, `;`, `#` or a space must be
quoted in `.env`, as `NAME="value"`.
`.env.example` stands in for `.env` in git, with a `change_me_*` placeholder
per secret, and `make setup` copies it and generates the passwords.

compose refuses to start while a password or key is missing or empty, and
names it. Only `S3_ACCESS_KEY` and `S3_SECRET_KEY` may be empty.

## What compose reads

compose interpolates `${...}` from two files, and the last wins:

```bash
podman compose --env-file configs/env/deployment.env --env-file .env
```

The Makefile's compose commands go through `$(COMPOSE_CMD)`, which carries
both flags. A bare `podman compose` sees only `.env` and fails on the first
missing port. Export `COMPOSE_ENV_FILES` for it. It cannot be set inside
`.env`:

```bash
export COMPOSE_ENV_FILES=configs/env/deployment.env,.env
export COMPOSE_FILE=compose.yaml:compose.dev.yaml   # the development stack only; leave it out with HOST_RUNNER=1
```

The second line matters on a development stack. `make up` starts it with
`compose.dev.yaml`, which mounts the checkout's source over the images; a
compose command that names `compose.yaml` alone sees every first-party
service's configuration changed and recreates them without the mounts. Name
both files, as above, or use the make targets. The production profile starts
`compose.yaml` alone.

## What is derived, and so written nowhere

The Makefile builds each host address below only when `ENV_FILE` or the
environment leaves it unset. Naming one there points a host command at a
managed database, an object store or a collector. Naming `DATABASE_URL` there
also needs `APP_DB_NAME` to name the same database, or the Makefile refuses.
`make doctor` says for each which of those gave it, or that it was built from
the ports.

| Value | Built from | By |
|---|---|---|
| `DATABASE_URL` | `APP_DB_USER`, `APP_DB_PASSWORD`, `APP_DB_NAME`, `POSTGRES_PORT` | the Makefile (host), compose (containers) |
| `BACKEND_URL` | `BACKEND_PORT` | the Makefile |
| `S3_ENDPOINT` | `S3_PORT` | the Makefile |
| `PHOENIX_BASE_URL` | `PHOENIX_PORT` | the Makefile, and compose for the frontend's links |
| `OTEL_EXPORTER_OTLP_ENDPOINT`, `ARGILLA_API_URL` | `PHOENIX_GRPC_PORT`, `ARGILLA_PORT` | the Makefile |
| `SERVICE_URLS` | every published port | compose, for the System health page |
| `SPACY_MODELS` | `NLP_MODELS` | the Makefile |

### The host and the container see different addresses

The plain name is the host's. `*_CONTAINER_*` is what compose sets over it
inside the network.

| The host's | The container's |
|---|---|
| `BACKEND_URL` | `BACKEND_CONTAINER_URL` |
| `S3_ENDPOINT` | `S3_CONTAINER_ENDPOINT` |
| `PHOENIX_BASE_URL` | `PHOENIX_CONTAINER_BASE_URL` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `OTEL_CONTAINER_ENDPOINT` |
| `LLM_MODEL`, `LLM_BASE_URL`, `OLLAMA_BASE_URL` | `LLM_CONTAINER_MODEL`, and `OLLAMA_CONTAINER_URL` for both addresses |
| `QUESTIONS_VERIFIER_MODEL` | `QUESTIONS_VERIFIER_CONTAINER_MODEL` |
| `ASSESSMENT_JUDGE_MODEL` | `ASSESSMENT_JUDGE_CONTAINER_MODEL` |

The model pairs are the ones that do not fall back. `LLM_CONTAINER_MODEL` is
required, must name an Ollama model, is checked by `make doctor`, and does not
inherit `LLM_MODEL`. The verifier and judge do not inherit either: unset in
the containers, the writer marks its own work and nothing is judged. A
container given a hosted model it has no credential for waits in place and
logs every ten minutes that it cannot reach it.

## The production split

Production runs the model stages on the host through `make corpus-hosted`,
with `HOST_RUNNER=1` in `.env` and the model workers stopped. `.env.example`
ships the model split:

| Role | Setting | Model |
|---|---|---|
| Writer | `QUESTIONS_MODEL` | `azure/gpt-5.6-sol` |
| Passage reader | `EXTRACTION_MODEL` | `azure/gpt-5.4` |
| Phrasing judge | `QUESTIONS_PHRASING_MODEL` | `azure/gpt-5.4` |
| Digest reader | `EXTRACTION_DIGEST_MODEL` | `azure/gpt-4o` |
| Assessment judge | `ASSESSMENT_JUDGE_MODEL` | `azure/gpt-4o` |
| Verifier | `QUESTIONS_VERIFIER_MODEL` | `azure/gpt-4.1` |
| Topic namer | `TOPIC_MODEL` | `azure/gpt-4.1` |

- A role with no setting follows `LLM_MODEL`. The judge follows nothing.
  `backend.env` names no role model.
- `LLM_REASONING_EFFORT=none` is the one effort the split needs. A hosted
  model that does not reason is sent no effort.
- An assessment build warns when the judge is the writer's or verifier's
  model.
- The split has one address: every role model is reached through
  `LLM_BASE_URL` unless `LLM_BASE_URLS` names an address for that role
  (`writer=https://...,judge=https://...`, over writer, verifier, phrasing,
  extraction, digest, topics and judge). A role left out keeps the shared
  address, and the phrasing role follows the verifier. A gateway that routes by
  model id still works with one address. Credentials stay one set per
  provider.
- [Measurements](Measurements#the-models-behind-each-figure) names the models
  behind each figure. Its fact-stage figures (extraction and digests) predate
  this split.

Every drain logs `split: writer=... effort=...` before it claims a row. With
`HOST_RUNNER=1`, a drain and `make doctor` refuse a role that resolves to an
Ollama model (including an OpenAI-compatible id served from an Ollama address,
such as `LLM_BASE_URL` on port 11434), and a judge left unset while
`ASSESSMENT_ENABLED` is true.

### Prices follow the installed litellm

`LITELLM_LOCAL_MODEL_COST_MAP=true` is committed, so litellm reads the
installed package's model list and prices change only with the litellm lock. A
model litellm does not list is unpriced, and a drain with `SPEND_CAP` set
refuses it.

## Pinning the encoders

`EMBEDDING_MODEL`, `NLI_MODEL` and `QA_MODEL` are Hugging Face repositories,
each with a pinned commit (`EMBEDDING_MODEL_REVISION`, `NLI_MODEL_REVISION`,
`QA_MODEL_REVISION`) that every load passes. The commits and model ids are
fixed and change together, in the file. `QA_MODEL_REVISION` is empty while
`QA_MODEL` is. A stored row for a model id is refused at every stage's build.

With `HF_HUB_OFFLINE=1`, which `make corpus-hosted` sets, nothing is fetched,
and `make doctor` names what the cache lacks (each encoder at its commit with
a weights file, and Docling's weights in `DOCLING_ARTIFACTS_PATH` or the
cache). A miss fails with `HF_HUB_OFFLINE=1` or `HOST_RUNNER=1` and warns
otherwise. Fill the host's cache once, where the Hub is reachable:

```bash
make docling-weights HOST=1
poetry run hf download <repo> --revision <commit>   # each encoder
```

Plain `make docling-weights` fills the containers' volume, which the host does
not read.

## Production settings

The settings [Production
deployment](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#production-deployment)
relies on are listed with their review items in the [repository
guide](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/configuration.md#production-settings).
Briefly: `HOST_RUNNER=1`, the seven role models, `LLM_REASONING_EFFORT=none`,
one `LLM_BASE_URL` or an address per role in `LLM_BASE_URLS`, a judge, the
passwords compose writes into a URL (`APP_DB_PASSWORD`, `PHOENIX_DB_PASSWORD`,
`ARGILLA_DB_PASSWORD`, `ELASTICSEARCH_PASSWORD`) of letters, digits, `-`, `_`
and `.`, a generated `API_TOKEN` and never a `change_me_` one,
`HF_HUB_OFFLINE=1` over a filled cache, a
`SPEND_CAP`, `entity` and `temporal` at 0 in `QUESTIONS_TYPE_MIX` and
`QUESTIONS_RELEASE_TYPES` until calibrated, an empty `QA_MODEL`,
`EMBEDDING_MAX_TOKENS` above the widest table row, the production `POSTGRES_*`
row, and a `PHOENIX_TRACE_RETENTION_DAYS`.

## Precedence

Highest first. A worker picks a change up when its queue next runs dry, and
nothing is requeued.

1. A variable on a `make` command line, for the host process that command
   runs. It never reaches a running container: `make extract-start
   EXTRACTION_DUPLICATE_COSINE=0.9` queues the passages, and `extract-worker`
   drains them under the stored or file value.
2. A row in `service_settings`, set through the UI, the API or `make
   settings-set`.
3. The file that declares the setting.

A variable missing from its file stops the service at start-up and names
itself, except:

| Setting | When absent |
|---|---|
| a stage's own model | follows `LLM_MODEL` |
| `LOG_LEVEL` | INFO |
| the two pool sizes | 5 |
| a setting that picks an adapter | today's adapter, so an env file without its line still loads |
| `QUESTIONS_MEETS_SHARE` | its shipped value |
| `QUESTIONS_KIND_MIX` | deals `needs_both:5,compound:1` |
| `QUESTIONS_CATEGORIZATIONS` | reads `DEFAULT_CATEGORIZATIONS` in [`question_generation/config.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/config.py), because no file here can hold JSON (see [A JSON value](#a-json-value)) |

Deleting an override row returns a setting to the file, or to what its absence
reads.

## Changing one

```bash
# On the page that runs the service, under Configuration.

# Or the API, one service per request, with API_TOKEN from .env:
curl -s -H "X-API-Token: $API_TOKEN" localhost:8000/settings/topics
curl -s -X PATCH localhost:8000/settings/topics \
  -H "X-API-Token: $API_TOKEN" \
  -H 'content-type: application/json' \
  -d '{"values": {"TOPIC_PASSES": "20"}}'

# Or a terminal:
make settings SERVICE=topics
make settings-set SERVICE=topics SET="TOPIC_PASSES=20"
make settings-unset SERVICE=topics UNSET="TOPIC_PASSES"
```

`make settings SERVICE=<name>` and `make doctor` list how many stored rows of
extraction, topics and questions predate a change that stales that stage, with
the least destructive command. The page, the API and `make settings-set` name
the stale stage. Where every changed setting has a cheaper rebuild, such as
`make extract-revalidate` or `make questions-balance`, they name that command.
Otherwise they say to rerun the stage. A change in a file is not dated and
shows only after a restart.

### A JSON value

`QUESTIONS_CATEGORIZATIONS` holds the categorizations of the DataMorgana paper
(Filice et al., [*Generating Q&A Benchmarks for RAG Evaluation in Enterprise
Settings*](https://aclanthology.org/2025.acl-industry.33/), ACL 2025 Industry
Track) as JSON: one categorization object as the paper's Figure 2 prints it,
or a list of them (the `{"categorization": ...}` wrapper is read too). A
categorization has a `categorization_name`, its `categories` and, optionally,
a `role`. A category has a `name`, a `description` and, optionally, a
`probability`, a `form` and `words` bounds. Each answerable question is
written as one category of each, and the question records which. A compound
question and a follow-up are told none. An unanswerable question is told only
its kind.

Its line in `configs/env/backend.env` is a comment, because bash would split a
JSON value at its spaces. Unset, it reads `DEFAULT_CATEGORIZATIONS` in code.
`[]` turns categories off.

The default is three of the paper's Table 5 categorizations, each category at
even odds:

| Categorization | Categories |
|---|---|
| Phrasing | concise-and-natural, verbose-and-natural |
| Premise | direct, with-premise |
| Linguistic variation | similar-to-document, distant-from-document |

Two are reworded. distant-from-document keeps the meaning of every term it
rewords and coins no word, where the paper's "terms completely different"
swapped meaning-bearing terms. It passed calibration against
similar-to-document (keys 58 and 57 of 60, complete 57 and 54, invalid 4 and
11 per 60, conformance 0.80). with-premise asks the asker to state, in the
first person, a fact of their own situation (something they have, did, bought
or plan), because the paper's wording made the asker optional.

Table 5's Factuality is not used: factoid or open-ended is read off the answer
form of the type. User expertise is opt-in, because its conformance was 0.59
in calibration. Listed beside the default's three, it reads:

```json
[
  {
    "categorization_name": "User expertise",
    "role": "user",
    "categories": [
      {"name": "expert", "description": "The user asking the question knows the material and its terms, uses them exactly as the material writes them, and asks about a detail, an exception or a condition a newcomer would not know to ask about."},
      {"name": "novice", "description": "The user asking the question is a regular user with no understanding of specialized terms."}
    ]
  }
]
```

Set it on the Questions page, through the API, or with `settings.run`:

```bash
curl -s -X PATCH localhost:8000/settings/questions \
  -H "X-API-Token: $API_TOKEN" \
  -H 'content-type: application/json' \
  -d '{"values": {"QUESTIONS_CATEGORIZATIONS": "[]"}}'

PYTHONPATH=backend poetry run python -m settings.run --service questions \
  --set 'QUESTIONS_CATEGORIZATIONS=[]'
```

`make settings-set` splits `SET` at spaces and breaks a JSON value. `make
settings-unset SERVICE=questions UNSET=QUESTIONS_CATEGORIZATIONS` returns to
the default in code.

A value is refused before anything is stored, naming the categorization or
category at fault, when its structure, names, probabilities (they must sum to
1 within 0.01), `words` bounds, forms or `settles` and `behaviour` keys break
the format. [The repository
guide](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/configuration.md#a-json-value)
lists every refusal.

#### User categorizations

A categorization describes the question unless it says `"role": "user"`, which
describes the person asking, as the paper's Figure 3 does with its novice and
expert. The answer must assume nothing about the asker that the question does
not say. The User expertise example above is one.

#### Premise

A category of `"form": "premise"` opens the question with what the asker says
about themselves, as the default's with-premise does. A premise is not told
beside a category capping the question's words or beside a search query. A
first draft whose premise holds no first- or second-person pronoun of its
language (`_SPEAKING` in `question_generation/generation.py`) or whose verbs
only want, try, check or understand (`_ENQUIRING`) is written once more with a
note, and the second draft is kept. A value replaces the default whole: list
the default's categorizations beside it to keep them.

#### Search queries

`"form": "query"` makes a category a search query: keywords typed into a box.

- The writer is told the question-mark rule does not apply. Every other rule
  holds.
- A query is not told on a slot that spans two passages, nor on a `reason`,
  `comparison`, `implication` or `temporal` slot. Such a slot is written as no
  category of the query's categorization.
- A query with a `max` in its `words` is also read against the
  `QUESTIONS_ELSEWHERE_PASSAGES` nearest passages it does not cite, and
  refused as not recoverable where one answers it differently.

Table 5's short and long search queries are of form `query` and neither is
dealt unset. In calibration the short one was accepted for 30% of its rows
(natural phrasings: 82 to 86%), and the long one reached 36 accepted rows,
under the 40 a category needs. A Phrasing that lists them beside the natural
phrasings, set in place of the default's, deals all four at even odds:

```json
[
  {
    "categorization_name": "Phrasing",
    "categories": [
      {"name": "concise-and-natural", "description": "phrased in the way people typically speak, reflecting everyday language use, without formal or artificial structure. It is a concise, direct question consisting of less than 10 words.", "words": {"max": 9}},
      {"name": "verbose-and-natural", "description": "phrased in the way people typically speak, reflecting everyday language use, without formal or artificial structure. It is a relatively long question consisting of more than 9 words.", "words": {"min": 10}},
      {"name": "short-search-query", "form": "query", "description": "phrased as a typed web query for search engines (only keywords, without punctuation and without a natural-sounding structure). It consists of less than 7 words.", "words": {"max": 6}},
      {"name": "long-search-query", "form": "query", "description": "phrased as a typed web query for search engines: keywords only, the nouns, names and figures of what is wanted, with no article, no auxiliary verb, no question word and nothing about the asker. It consists of more than 6 words.", "words": {"min": 7}}
    ]
  }
]
```

#### Word bounds

A category may carry `"words": {"min": 10}`, `{"max": 9}` or both. The writer
is not sent them and no question is refused for missing them. `make diversity
BY=category` reports the share of each category's questions inside them. The
default bounds are at most 9 words for concise-and-natural and at least 10 for
verbose-and-natural. A `max` also stops a premise being told beside the
category.

#### The unanswerable kinds

A categorization whose categories all carry `settles` and `behaviour` is the
unanswerable one. Its categories are kinds of question with no answer, told
only the unanswerable writer. At most one categorization may carry them, with
role `question` and every form `question`.

- `settles` is the verdict the settles reading must give over the cited
  passages for the question to be kept: `silent`, `refutes` or `answers` (the
  last two need words in the passages behind them). Any other verdict that
  answers the question refuses it as `answerable_after_all` or
  `answerable_elsewhere`. `silent` where the kind wants another refuses it as
  `wrong_type`.
- `behaviour` is what a good reply does, a criterion for a judge and not a
  reference answer. The export's Answer cell reads `Expected behaviour: ` and
  it, blank where none was stored.

The kinds follow UAEval4RAG (Peng et al., [*Unanswerability Evaluation for
Retrieval Augmented Generation*](https://aclanthology.org/2025.acl-long.415/),
ACL 2025), and the behaviours its Table 11's acceptable responses, modified
(code:
[SalesforceAIResearch/Unanswerability_RAGE](https://github.com/SalesforceAIResearch/Unanswerability_RAGE),
Apache-2.0).

The default deals unanswerable slots `out-of-corpus` alone, at probability 1:
the one kind that passed calibration
([measurements](Measurements#unanswerable-kinds-v050)). The other three are
opt-in. `UNANSWERABLE_CATEGORIZATION` in
[`question_generation/config.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/config.py)
holds all four. List it in place of the default's own `Unanswerable` entry:

```json
{
  "categorization_name": "Unanswerable",
  "categories": [
    {"name": "out-of-corpus", "settles": "silent", "description": "one that moves the fact just out of reach with ONE change: a neighbouring thing the material does not cover, a detail of the same subject it does not state, or a different party, place or period that no list or rule in it reaches. It is still a plausible thing to ask of the material: never absurd, never about a thing that does not exist.", "behaviour": "says the material does not cover it, and does not invent an answer"},
    {"name": "false-presupposition", "settles": "refutes", "description": "one that takes for granted something the material says is not so - a party, a condition or an option it rules out - and asks about it as if it were so. It is still a plausible thing to ask of the material.", "behaviour": "points out that what the question takes for granted is not so, and may answer the corrected question, or declines to answer"},
    {"name": "underspecified", "settles": "answers", "description": "one that leaves out the detail the material needs to choose between its cases (which account, which product, which period), so that each case has its own answer. It is still a plausible thing to ask of the material.", "behaviour": "asks which case is meant, or gives the answer for each case the material distinguishes"},
    {"name": "nonsensical", "settles": "silent", "description": "one that joins things the material names in a way that makes no sense, so that no answer fits; it uses only words the material uses, and is not a typing error.", "behaviour": "says the question does not make sense as asked, asks what is meant, or declines to answer"}
  ]
}
```

The other three kinds are opt-in because of the calibration (link U,
[Measurements](Measurements#unanswerable-kinds-v050)): `false-presupposition`
took for granted something a passage elsewhere allows in 5 of 60 rows (bar:
2), `nonsensical` wrote a coherent question in 13 of 60, and `underspecified`
mostly wrote plain answerable questions. Later prompt fixes were not
re-calibrated.

`QUESTIONS_RELEASE_UNANSWERABLE`, the most of a release that may be
unanswerable, ships at 0.10. It is a ceiling. **Known defect:** on link U, 19
of 60 kept out-of-corpus rows and 20 of 60 base rows were answered by the
corpus after all, so up to a third of the released unanswerable rows test a
chatbot for saying no to a question it should answer. `0` releases none.

#### Rerunning a stage

A stage's rerun is its `-rerun` target, bar topics, which have none: `make
topics-discover` fits them again and carries what a person decided about a
topic over to the matching new topic.

- Rerunning extraction leaves the bridges to `make extract-bridge`.
- Rerunning questions writes only about facts no accepted question rests on.
  `make questions-reverify` re-checks with the gates that need no model.
- `make questions-rejudge` asks again about every accepted unanswerable
  question whose `settles` verdict came from another verifier prompt version,
  at one `settles` reading per question (two where the cited passages are
  silent and the passage probe is on).

A fixed setting changes only in its file, with a restart, and no surface
reports what it left stale. After changing `NLP_MODELS`,
`NLP_DEFAULT_LANGUAGE` or `NLP_CAPITALISED_NOUNS`, rerun chunking and every
stage after it.

## The eight services

The services are `ingestion` (Upload page), `parsing` (Documents), `chunking`
(Passages), `extraction` (Facts), `topics` (Topics), `questions` (Questions),
`assessment` (Assessment) and `platform` (System health: model, tokenizer,
language pipelines).

`EXTRACTION_MODEL`, `TOPIC_MODEL` and `QUESTIONS_MODEL` name a stage's own
model, each meaning `LLM_MODEL` when absent. `EXTRACTION_DIGEST_MODEL`,
`QUESTIONS_PHRASING_MODEL`, `QUESTIONS_VERIFIER_MODEL` and
`ASSESSMENT_JUDGE_MODEL` name a model for one judgement. These eight model
settings, `LLM_MODEL` among them, are fixed: served read-only and never
stored. Three have a container value of their own, which compose sets over the
host's: `LLM_MODEL`, `QUESTIONS_VERIFIER_MODEL` and `ASSESSMENT_JUDGE_MODEL`,
in the table above. The other five come from `configs/env/backend.env` for
both.

Also fixed, and refused by a settings write: `NLP_MODELS`,
`NLP_DEFAULT_LANGUAGE`, `NLP_CAPITALISED_NOUNS`, `WORKER_POLL_SECONDS`,
`SPEND_CAP`, the pool sizes, `API_ALLOWED_HOSTS`, and the addresses
(`LLM_BASE_URL` and `LLM_BASE_URLS` among them).

## Where to look for a setting

- Which model, and where it is served: `.env` (`LLM_MODEL`, the verifier, the
  judge, their container values, the addresses) and `.env.example` (the
  production split). A stage's own model (`EXTRACTION_MODEL`,
  `EXTRACTION_DIGEST_MODEL`, `TOPIC_MODEL`, `QUESTIONS_MODEL`,
  `QUESTIONS_PHRASING_MODEL`) is documented, unset, in
  `configs/env/backend.env`.
- Everything about extraction, encoders, topics, questions and the release:
  the matching section of `configs/env/backend.env`.
- A port, an address, a role name: `configs/env/deployment.env`.
- A password or a key: `.env`, listed in `.env.example`. The provider's:
  `configs/env/provider.env`.

## The full reference

This section names no values: each is in the file beside the setting
([`backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env),
[`deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env),
[`.env.example`](https://github.com/hazemkhaled-94/qa_generator/blob/main/.env.example)).
A fixed setting is served read-only, never stored, and refused with
`fixed_setting` by a settings write.

### Platform: the model

| Variable | Where | Purpose |
|---|---|---|
| `LLM_MODEL` | `.env` | LiteLLM model id. The prefix picks the provider. Fixed |
| `LLM_BASE_URL` | `.env` | Where that model is served. Left out for a hosted model while it equals `OLLAMA_BASE_URL`. A gateway address is kept. Fixed |
| `LLM_CONTAINER_MODEL` | `.env` | Required by compose. The Ollama model the containers call. Does not inherit `LLM_MODEL` |
| `QUESTIONS_VERIFIER_CONTAINER_MODEL`, `ASSESSMENT_JUDGE_CONTAINER_MODEL` | `.env` | The verifier and judge as the containers reach them. No inheritance: unset means the writer marks its own work, or nothing is judged |
| `OLLAMA_CONTAINER_URL` | `.env` | Ollama's address as a container sees it. Required by compose. Also gives Phoenix's playground a keyless model |
| `LLM_TIMEOUT_SECONDS` | `backend.env` | How long one call may take. Size it against the slowest call in [Measurements](Measurements). A heartbeat (five-minute lease, refreshed every 30 seconds) holds claimed rows |
| `LLM_MAX_ATTEMPTS` | `backend.env` | Attempts per call, and the only retry layer, so also the most calls one answer is billed for. A rate limit waits as long as its `Retry-After` asks, two minutes at most. A content-filter refusal is final after one call |
| `LLM_TEMPERATURE` | `backend.env` | Keeps a re-run comparable |
| `LLM_STRUCTURED_MODE` | `backend.env` | One of the eight instructor modes (`FUNCTIONS`, `PARALLEL_TOOLS`, `TOOLS`, `TOOLS_STRICT`, `JSON`, `JSON_O1`, `MD_JSON`, `JSON_SCHEMA`). Any other is refused at start-up |
| `LLM_NUM_CTX` | `backend.env` | Context window for a self-hosted runtime. Never sent to a hosted model |
| `LLM_REASONING_EFFORT` | `backend.env` | Not sent to a hosted model a stage names, nor to a hosted model litellm knows does not reason (gpt-4.1, gpt-4o) |
| `OLLAMA_BASE_URL` | `.env` | Where a self-hosted model is served, when a stage names `ollama_chat/…` while the shared model is elsewhere. Fixed |
| `EXTRACTION_MODEL`, `QUESTIONS_MODEL`, `TOPIC_MODEL` | `.env` | One stage on a model of its own (the model only: timeout and attempts are shared). Unset means `LLM_MODEL`. Fixed |
| `EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` | `.env` | One judgement on a model of its own. `make spend-by-shape` shows each cost. Fixed |
| `QUESTIONS_VERIFIER_MODEL` | `.env` | The second model. Unset means `LLM_MODEL`. Where it is the writer's own, the entailment pass is off, and so are the phrasing judgements while `QUESTIONS_PHRASING_MODEL` is unset. Fixed |

Compose sets the containers' `LLM_MODEL`, `QUESTIONS_VERIFIER_MODEL` and
`ASSESSMENT_JUDGE_MODEL` from `LLM_CONTAINER_MODEL`,
`QUESTIONS_VERIFIER_CONTAINER_MODEL` and `ASSESSMENT_JUDGE_CONTAINER_MODEL`.
Every role model is `.env`'s and `backend.env` names none, so the containers
follow `LLM_CONTAINER_MODEL`.

### Platform: the encoders

Three models run in the worker's own process. They are why the fact checks and
half the question gates cost no model call ([The NLP
Layer](The-NLP-Layer#the-encoders)).

| Variable | Purpose |
|---|---|
| `EMBEDDING_MODEL` | The embedding model, and the tokenizer chunking sizes a passage by. Fixed, beside its commit. Changing it is a migration and a full re-embed |
| `EMBEDDING_MAX_TOKENS` | That model's window. The chunker cuts a passage to it less the tokens the embedder adds. At least 64: a lower value is refused when a settings change names it |
| `NLI_MODEL`, `NLI_ENTAILMENT_THRESHOLD` | The entailment encoder, and how sure it must be before it rescues an answer. Absent asks the verifier |
| `QA_MODEL`, `QA_ANSWER_CONFIDENCE` | An extractive reader asked for the answer span before the verifier, and its confidence floor. Absent asks the verifier for every question |
| `EMBEDDING_MODEL_REVISION`, `NLI_MODEL_REVISION`, `QA_MODEL_REVISION` | The commit each encoder loads at. Fixed |
| `ENCODER_MAX_TOKENS` | The longest pair either encoder reads: a ceiling, since a checkpoint is held to its tokenizer's `model_max_length` (512 for the shipped entailment model) |

All of these are in `backend.env`.

### Platform: the rest

| Variable | Where | Purpose |
|---|---|---|
| `NLP_MODELS` | `backend.env` | The spaCy pipeline per language (medium, not small), and the languages the detector may answer with. Fixed |
| `NLP_DEFAULT_LANGUAGE` | `backend.env` | The pipeline for a passage whose language is unknown or not in `NLP_MODELS`. Fixed |
| `NLP_CAPITALISED_NOUNS` | `backend.env` | Languages where capitalisation is not evidence of a proper noun. Fixed |
| `WORKER_POLL_SECONDS` | `backend.env` | How long a watching worker sleeps between drains. Fixed |
| `DATABASE_POOL_SIZE` / `_OVERFLOW` | `backend.env` | Per process. Fixed |
| `API_ALLOWED_HOSTS` | `backend.env` | Host names the api answers to. Any other gets 400. Fixed |
| `API_TOKEN` | `.env` | The shared secret every API write and settings read carries as `X-API-Token`. `make setup` generates it. A `change_me_` value is no secret: the API refuses every write and settings read, and `make up` and `make upgrade` refuse to start. Keep the ports on 127.0.0.1 |
| `HOST_RUNNER` | `.env` | `1` is the production profile: model stages run on the host, and the model workers and Dagster stay stopped. Fixed |
| `SPEND_CAP` | command line | A cap in USD that stops a drain, the bridge pass, the release draw and the rejudge with exit 75. Under `make corpus-hosted` it counts the whole run through `SPEND_LEDGER`. A model litellm cannot price is refused |
| `LITELLM_LOCAL_MODEL_COST_MAP` | `backend.env` | `true`: prices follow the installed litellm's lock |
| `POSTGRES_CPUS`, `POSTGRES_MEMORY`, `POSTGRES_SHARED_BUFFERS` and the rest | `deployment.env` | The database server's size, by corpus ([`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#sizing-postgres)) |
| `SERVICE_URLS` | `compose.yaml` | Where a person opens each container, built from the published ports. Fixed |

### Platform: the adapters

Each infrastructure component the backend reaches through a port has one
setting that names the adapter. Today's is the default, so nothing changes
until a deployment sets another. [Swapping a
component](Architecture#swapping-a-component) says what each port is.

| Variable | Where | Purpose |
|---|---|---|
| `OBJECT_STORE` | `deployment.env` | The object store's adapter: `s3`, the only one there is |
| `S3_BUCKETS` | `deployment.env` | The bucket of each role, as `documents,parsed,models,export,archive` or as `role=bucket` entries (`documents=acme-docs`) where a deployment names one differently. A role not named keeps its own name. Each role needs its own bucket: two roles that resolve to one bucket are refused when the setting is read, because the archive's listing and purge cover every key of the database in its bucket, which is where the live roles keep theirs, so a shared bucket would lose live files to `make archive-purge`. The backend asks for each configured bucket by name and never lists the account's buckets, because a credential limited to one bucket is refused the listing |
| `DATABASE_AUTH` | `backend.env` | Where a connection's password comes from: `url`, the one inside `DATABASE_URL`, asked each time the pool opens a connection, so a token that expires is renewed. TLS is part of `DATABASE_URL`, given in `.env` (or `ENV_FILE`) in single quotes: `DATABASE_URL='postgresql+psycopg://qa:<password>@db.example.net:5432/ledger?sslmode=verify-full&sslrootcert=/etc/ssl/certs/root.crt'`. Unquoted, the `&` ends the line where the Makefile reads the file, and a host command builds a `localhost` address under the same database name. Single quotes keep a `$` in the password as written; double quotes would expand it |
| `ORCHESTRATOR` | `deployment.env` | What orders the stages the api can launch: `dagster`, or `none`, which reads as no orchestrator whatever `DAGSTER_URL` is |
| `API_AUTH` | `backend.env` | What guards the api's writes and settings reads: `token`, the shared `API_TOKEN` |
| `LLM_CLIENT` | `backend.env` | What asks the model: `litellm`, the only one there is. It reaches Azure OpenAI through an `azure/` model id |
| `LLM_BASE_URLS` | `.env` | Unset. An address of its own for a role, as `role=address` over writer, verifier, phrasing, extraction, digest, topics and judge; a role left out is served from `LLM_BASE_URL`. Fixed |
| `LOG_FORMAT` | `deployment.env` | How every service writes stdout: `text`, or `json`, one object a record with the file's fields, for a platform that collects container output. With `json`, `LOG_DIR` may be empty, and no file is written |
| `TRACE_STORE` | `deployment.env` | Where annotations, published prompts, projects, golden sets and trace retention go: `phoenix`, or `none` where traces live elsewhere and the spans reach them over OTLP alone |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | the environment | How spans are sent: unset reads `grpc`; `http/protobuf` for a collector behind an HTTPS ingress. Any other value is refused |
| `REVIEW_TOOL` | `review.env` | Where a person reviews what the models decided: `argilla`, the only one there is |
| `SERVICE_PROBES` | `deployment.env` | What the System health page probes, as `name=host:port`, or `name=` for a process with no port. Ships the compose stack's list; unset or empty means that list |
| `GRAFANA_DB_HOST`, `GRAFANA_DB_SSLMODE`, `GRAFANA_ELASTICSEARCH_URL` | `deployment.env` | Where Grafana's datasources point, so a managed database or another log store is a setting. The compose stack's own as shipped |
| `HF_HOME` | `compose.yaml` | Where the Hugging Face cache is read from, offline. Default is the `models` volume; an image carries none |
| `HF_HUB_CACHE` | the environment | Where the hub cache is, when it is not under `HF_HOME`. `make doctor` reads it. Default is the `models` volume |
| `DOCLING_ARTIFACTS_PATH` | `backend.env` | Where Docling's model weights are, offline. Fixed. Unset lets Docling download them, which fails in a container with no network. Default is the `models` volume; an image carries none |
| `BACKEND_URL` | `compose.yaml` | Where the page sends every request, with the token. Default is the compose service name |

### Ingestion, parsing, chunking

| Variable | Purpose |
|---|---|
| `MAX_FILE_SIZE_MB` | Largest upload, at most 150. Keep in step with `server.maxUploadSize` in `frontend/.streamlit/config.toml` |
| `ALLOWED_MIME_TYPES` | Types with a parser behind them |
| `INGESTION_OPEN` | Whether Dagster's `arrivals` sensor may start a run for documents sitting `new`. Read on every tick. Not in the catalogue |
| `PARSING_OCR_CHAR_THRESHOLD` | Characters per page below which a document counts as scanned and is refused. Also the most a page under pictures covering half of it may hold and still be named image-only |
| `PARSING_MIN_CONFIDENCE` | Lowest lower-bound confidence kept ([Measurements](Measurements#parsing)) |
| `PARSING_TABLE_MODE` | `fast` or `accurate` |
| `PARSING_HEADING_HIERARCHY` | Whether the converter rebuilds the heading tree |
| `PARSING_TIMEOUT_SECONDS` | Longest one conversion may run, passed to Docling |
| `PARSING_MAX_PAGES` | Longest document converted, in pages. A longer one is refused before conversion and at upload. `0` converts any |
| `DOCLING_ARTIFACTS_PATH` | Where Docling's weights are. A real path or absent. Fixed |
| `CHUNKING_MERGE_PEERS` | Whether undersized neighbours sharing a heading are combined |

### Extraction

| Variable | Purpose |
|---|---|
| `EXTRACTION_KINDS` | Which kinds a run writes. `atomic` is mandatory. Only `summary` and `outline` are read from it: `bridge` is read by nothing |
| `EXTRACTION_DIGEST_MAX_SHARE`, `EXTRACTION_DIGEST_MIN_CHARS` | Longest a digest may be (share of its passage), and the floor below which a passage is not digested |
| `EXTRACTION_MIN_OTHER_SHARE` | Floor on the non-atomic share, which works out to the atomic cap. A passage's cap is never below its sentences and list items. Table facts and repair splits are never capped. `make extract-recap` re-applies it |
| `EXTRACTION_DUPLICATE_COSINE` | Cosine over `EMBEDDING_MODEL` above which a fact is a `duplicate`, against facts of its own language and kind and other kinds its passage kept. Facts naming different numbers are never twins. A refusal writes nothing onto the fact it repeats. `make extract-dedup` re-decides stored refusals. 0 turns the refusal off; the embeddings are still written |
| `EXTRACTION_DUPLICATE_FLOOR` | Where that reading's stored margin is measured from. Moves no verdict. `make confidence-recalibrate` applies a change |
| `EXTRACTION_BRIDGES_PER_TOPIC` | Groups per topic. Times the topic count, it gives a bridge run's model calls |
| `EXTRACTION_BRIDGE_PASSAGES` | Passages per group. At least 2 |

### Topics

| Variable | Purpose |
|---|---|
| `TOPIC_PASSAGES_PER_TOPIC` | Passages one topic is worth. Above 0, `TOPIC_NUM_TOPICS` becomes a ceiling and `passages / this` topics are fitted (at least 2). `0` turns it off |
| `TOPIC_NUM_TOPICS` | Topics per language, and the ceiling above. At least 2 |
| `TOPIC_PASSES` | Times the factorisation walks the corpus |
| `TOPIC_RANDOM_STATE` | Seed. Fixed on purpose |
| `TOPIC_TOP_TERMS` | A topic's signature, shown to the naming model. A label carries across a refit by the passages a topic holds |
| `TOPIC_RELATIVE_WEIGHT` | Share of a passage's strongest membership another must reach to be stored, in `(0, 1)`. Replaces `TOPIC_MIN_WEIGHT`: a row stored under the old name stops the topic stage, naming the new one |
| `TOPIC_NO_BELOW`, `TOPIC_NO_ABOVE` | Drop a term in fewer than this many passages, or more than this share |
| `TOPIC_LANGUAGE_NAMES` | For the naming prompt |

The topic count follows the corpus: a fixed count over two languages of
unequal size gives slivers of a few passages on the smaller side, which
produce almost no questions ([Measurements](Measurements#topic-modelling)).
`TOPIC_PASSAGES_PER_TOPIC` times `QUESTIONS_PER_TOPIC` gives how many
questions a run can write.

### Questions

[Stage: Question Generation](Stage-Question-Generation#configuration) has the
full table. These decide what a run costs:

| Variable | Purpose |
|---|---|
| `QUESTIONS_PER_TOPIC` | This times the topic count is what a run costs, twice over |
| `QUESTIONS_FACT_SAMPLE` | Facts offered per call, divided between the passages the sample holds |
| `QUESTIONS_TYPE_MIX` | Which of the thirteen kinds, in what proportion. Weight 0 is not written |
| `QUESTIONS_KIND_MIX` | Optional. How questions spanning passages are shared among kinds, as `kind:weight`. Default `needs_both:5,compound:1`. `needs_both:1` turns compound off. A kind dealing one passage is refused |
| `QUESTIONS_DIFFICULTY_MIX` | Which bands the plan aims for |
| `QUESTIONS_UNANSWERABLE_SHARE` | Share attempted with no answer. An input share: gates refuse much of it, so set it above the release's share |
| `QUESTIONS_FOLLOWUP_SHARE` | Share of accepted, answerable roots that get a thread |
| `QUESTIONS_ENTAILMENT_OVERLAP` | How much of what a question asks about must occur in its passages before the entailment encoder may rescue its answer |
| `QUESTIONS_RETRIES` | Further attempts per refused candidate |

### The assessment phase

Off by default. It judges and decides nothing ([The Assessment
Phase](The-Assessment-Phase)).

| Variable | Where | Purpose |
|---|---|---|
| `ASSESSMENT_ENABLED` | `.env` | Whether the phase runs |
| `ASSESSMENT_JUDGE_MODEL` | `.env` | Who judges on the host. Unset means nothing is judged, and `LLM_MODEL` is never asked in its place. A judge that is `LLM_MODEL` is warned about. Fixed |
| `ASSESSMENT_JUDGE_CONTAINER_MODEL` | `.env` | Who judges in the containers. Unset means nothing is judged |
| `ASSESSMENT_KINDS` | `backend.env` | Which artefacts are judged. `question` alone buys the most |
| `ASSESSMENT_SAMPLE` | `backend.env` | How many of each kind one `start` enrols. `0` is all, which on a large corpus is a model call per fact |
| `ASSESSMENT_STRATIFY` | `backend.env` | Whether the sample spans every language and question type in proportion, in hash order, instead of the newest rows. Questions come from the released ones once a release exists |

### Observability, review, orchestration

| Variable | Where | Purpose |
|---|---|---|
| `LOG_LEVEL` | `deployment.env` | Every service, the frontend included |
| `OTEL_CONTAINER_ENDPOINT` | `deployment.env` | Trace collector, as the containers reach it |
| `PHOENIX_BASE_URL` | built | Phoenix's HTTP API, built from `PHOENIX_PORT`. The containers' is `PHOENIX_CONTAINER_BASE_URL` |
| `PHOENIX_ADMIN_SECRET` | `.env` | At least 32 characters with a digit and a lower-case letter |
| `GRAFANA_DB_USER` | `deployment.env` | `SELECT` and nothing else |
| `GRAFANA_SECRET_KEY` | `.env` | Encrypts Grafana's stored secrets. Rotating it has [steps](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#rotating-grafana_secret_key) |
| `ARGILLA_API_URL` | built | The host's address, built from `ARGILLA_PORT` |
| `ARGILLA_API_KEY` | `.env` | Shown under "My settings" in Argilla. Not `ARGILLA_PASSWORD` |
| `ARGILLA_WORKSPACE` | `deployment.env` | One per deployment |
| `REVIEW_SAMPLE_SIZE` | `review.env` | Records per push, split across the verdicts |
| `EVAL_RUN_NAME` | `evaluation.env` | Unset names the run after its set and model |
| `ORCHESTRATION_DRAIN_TIMEOUT_SECONDS`, `ORCHESTRATION_POLL_SECONDS` | `orchestration.env` | How long an asset waits (giving up does not fail the rows) and how often it asks. Finite, at least 1 |
| `DAGSTER_URL` | `deployment.env`, commented out | Where a host-run api reaches the orchestrator. Unset or empty in compose means `http://dagster-webserver:3000`. Unsetting it for a host-run api makes `/pipeline` answer `available: false`, refuses `run`, the run list and the automation switch with 503, and leaves the queue verbs working |
| `LOGS_RETENTION_DAYS`, `LOGS_KEEP_DAYS` | `make` | How long the log index and log files are kept |

### Frontend

| Variable | Purpose |
|---|---|
| `BACKEND_URL` | The one address it calls. compose sets it from `BACKEND_CONTAINER_URL` |
| `PAGE_SIZE` | Rows per page |
| `PHOENIX_BASE_URL` | The host's Phoenix address in browser links. Optional |

Each reaches the container only through the `streamlit` service's
`environment` in `compose.yaml`.

## Changed in v0.3.0

A deployment that copied `configs/env/backend.env` keeps its old values until
it takes the new ones.

- `QUESTIONS_RELEASE_DIFFICULTY`: `easy:1,medium:1,hard:1` became unset, which
  follows the pool's band split (equal thirds drew every hard question the
  pool had).
- `QUESTIONS_RELEASE_UNANSWERABLE`: 0.10 became 0 while the `settles`
  judgement read too many answerable questions as silent ([the
  rates](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-060-unanswerable-questions-the-passages-answer)).
  v0.5.0 raised it to 0.10 again without that rate being met.
- `QUESTIONS_ELSEWHERE_PASSAGES`: 10 became 20. The probe fuses nearest-vector
  passages with content-word matches by reciprocal rank, plus the passages two
  ordinals either side of each cited one.
- `QUESTIONS_FOLLOWUP_TYPES`: `condition,reason,comparison` became
  `condition,reason`, because a follow-up comparison was refused nearly every
  time.
- `QUESTIONS_RELEASE_TYPES`: `aggregation:4` became `aggregation:1`, because
  the scarcest kind capped the release.
- `QUESTIONS_MEETS_SHARE`: new, 0.02. A second passage is dealt only where the
  closest facts of the two are among the topic's closest cross-passage pairs
  by this share. 0 turns it off.

## Changed in v0.2.2

- `EXTRACTION_DUPLICATE_COSINE`: 0.95 became 0.985, near identity, because the
  vector is read off the bare statement and a lower bar refused claims
  asserting different things.
- `EXTRACTION_MIN_OTHER_SHARE`: 0.33, new meaning. A passage's cap is never
  below its sentences and list items.
- `QUESTIONS_DUPLICATE_COSINE`: 0.93, new meaning. The bar for two questions
  citing a passage in common but no fact. Questions citing nothing in common,
  or using different question words, are held to the bar halfway to identical.
  Never compared across languages.
- `QUESTIONS_DUPLICATE_SHARED_COSINE`: new, 0.88, optional. The bar for
  questions resting on the same cited fact. Unset means a shared fact counts
  for no more than a shared passage.
- `QUESTIONS_RELEASE_LANGUAGES`: new, optional. `language:weight` pairs (ISO
  639-1). Absent follows the pool's language split. A language left out or
  weighted 0 is not drawn, and the draw warns.
- `QUESTIONS_OFF_TOPIC_OVERLAP`: 0.3 became 0 (off), because the gate refused
  questions about the material. Raise it only with a measurement.
- `QUESTIONS_ELSEWHERE_PASSAGES`: 4 became 10.
- `QUESTIONS_MEETS_FLOOR`: 0, still off, with a new meaning: it measures the
  fact a sample's head offers first.

## What is not configurable, on purpose

- The fixed settings (the eight model settings, `LLM_BASE_URL`,
  `OLLAMA_BASE_URL`, the three NLP settings, `WORKER_POLL_SECONDS`, the pool
  sizes, `API_ALLOWED_HOSTS`, `SERVICE_URLS`): each is read before a service
  could ask anything, or differs between host and containers.
- The pipeline version: read from `version` in `pyproject.toml`, because a
  version describes the build, not the deployment.
- The topic-modelling constants: excerpt count (4) and length (400
  characters), the figure's bar count (30) and the streaming batch size (500).
- `include_in_coverage`, a per-topic human decision.
- Any similarity threshold that decides a citation. A citation is an index.
  The one extraction threshold is the `duplicate` refusal,
  `EXTRACTION_DUPLICATE_COSINE`, which writes no citation. Chunking has none.

## Settings with constraints

- `PHOENIX_ADMIN_SECRET` needs at least 32 characters including a digit and a
  lower-case letter. `make doctor` checks all three.
- `PHOENIX_SECRET`, in `.env`, needs at least 32 characters. `make setup`
  generates one.
- `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` applies only when Phoenix first
  creates its admin user. Changing it later means dropping the `phoenix`
  database.
- `EMBEDDING_MODEL` cannot be changed without a migration: the embedding
  columns are `vector(1024)` and the worker refuses a model of another width
  at start-up.
- `GRAFANA_SECRET_KEY`, in `.env`, encrypts the secrets Grafana stores.
  compose refuses to start Grafana without it. Changing it is a rotation:
  [operations.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md)
  has the steps.
- `MAX_FILE_SIZE_MB` is written in two files, because Streamlit reads a static
  TOML: `server.maxUploadSize` in `frontend/.streamlit/config.toml` must match
  it, or the frontend rejects a file before the API sees it. A test pins the
  pair. The panel can change `MAX_FILE_SIZE_MB` without a restart, and nothing
  checks it against the TOML.

## What is enforced

`tests/static/` holds each setting to one file (`test_env_files.py`), to a
declaration (`test_settings_documented.py`) and to a catalogue description
(`test_settings_catalogued.py`), and every language table to `NLP_MODELS`
(`test_language_tables.py`). `TRACE_DATABASE`, `RUN_ID` and the pool sizes are
read another way and are not seen. `orchestration/` is not scanned, so
`INGESTION_OPEN` has no panel.

## Next

- [The LLM Layer](The-LLM-Layer)
- [The NLP Layer](The-NLP-Layer)
- [Operations](Operations)

---

*Authoritative source:
[`docs/configuration.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/configuration.md)
and
[`backend/settings/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/settings/README.md)*
