# Configuration Reference

Every setting has two places it can come from. The **files** supply all of
them, and a deployment can override one through the UI, the API or the command
line **without restarting anything**.

## The model

```
configs/env/*.env, .env   ──▶  the default, and required
        service_settings  ──▶  the override, if a row exists
```

**The files stay required.** A variable missing from its file stops the
service at start-up **naming itself**. There are no defaults in code bar six
exceptions: a setting whose absence means something is read as optional, an
absent `QUESTIONS_MEETS_SHARE` reads its shipped 0.02 (since v0.3.1), an
absent `QUESTIONS_KIND_MIX` deals `needs_both:5,compound:1`, an
absent `QUESTIONS_CATEGORIZATIONS` reads `DEFAULT_CATEGORIZATIONS` in code
(since v0.4.2; see [A JSON value](#a-json-value)),
`LOG_LEVEL` falls back to `INFO`, and `DATABASE_POOL_SIZE` and
`DATABASE_POOL_OVERFLOW` fall back to 5. There is no stored copy of a default
— the file is the copy, and deleting the override row is what returns a
setting to it.

## Precedence

Highest first:

1. A variable given on a `make` command line
2. A row in `service_settings`
3. The file that declares it — a name appears in exactly one, bar a name `.env` sets again over a committed file, which `.env` wins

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
| `configs/env/deployment.env` | yes | Where this deployment put things: the ports, the container-side addresses, the topology, the role names |
| `configs/env/elasticsearch.env` | yes | The node's certificate paths, security flags and heap. One node serves both Argilla and the logs |
| `configs/env/seaweedfs-filer.env` | yes | Which metadata store the filer uses |
| `configs/env/orchestration.env` | yes | How patiently Dagster watches a stage it started |
| `configs/env/review.env` | yes | How a review sample is drawn |
| `configs/env/evaluation.env` | yes | What a golden-set run is called in Phoenix |
| `configs/env/provider.env` | **no** | Whatever env vars the model provider needs, credentials included. Optional, absent for a plain Ollama |
| `.env` | **no** | The credentials, and which model this deployment calls. `.env.example` stands in for it in git, every secret a `change_me_*` placeholder |

**As shipped, a name appears in exactly one of them.** No committed file
overrides another, and `tests/static/test_env_files.py` refuses a second copy,
reading `.env.example` in place of `.env`. `.env` is the exception a
deployment may make: it is read last, by the Makefile and by compose, so a
name it sets again wins over `backend.env` or `deployment.env`, which is how a
second stack moves its ports. Since v0.5.2 `make doctor` lists every name
`.env` (or `ENV_FILE`) sets over a committed file, with the file it wins over. The host's addresses —
`DATABASE_URL`, `BACKEND_URL`, `S3_ENDPOINT`, `PHOENIX_BASE_URL`,
`OTEL_EXPORTER_OTLP_ENDPOINT`, `ARGILLA_API_URL` — are written in none of
them: the Makefile builds each out of a port, and compose builds the
containers' own.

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

A `null` value returns one setting to what the files say. **The whole request
is refused if any one value is**, so a PATCH never lands half applied.

### When it takes effect

A worker picks a change up **once its queue next runs dry**: it reads its
settings again between drains, where nothing is claimed, not per row. So a
change is never applied halfway through an item, and a long drain finishes
under the settings it began with.

**Nothing is requeued.** If the change means what a stage already produced was
made under the old value, whichever surface you used **says so and names the
stage**. Where every setting changed that stales something has a cheaper
rebuild in its catalogue entry — `make questions-balance` for the release
shares, `make questions-reverify`, `make extract-revalidate`, `make
confidence-recalibrate` — the page and the API name that command, and
otherwise say to rerun the stage: its own `-rerun`, or `make topics-discover`
for topics, which have none. `make settings-set` and `make settings-unset`
print the same and add, either way, that rerunning the stage rebuilds it.

Every fact, topic and question records the configuration it was produced
under, so a corpus built across a change can still be read.

### A JSON value

`QUESTIONS_CATEGORIZATIONS`, new in v0.4.2, holds the categorizations of the
DataMorgana paper (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track) as JSON: one categorization object as the paper's
Figure 2 prints it, or a list of them, the `{"categorization": ...}`
wrapper read too. A categorization has a `categorization_name`, its
`categories` and, optionally, a `role`; a category has a `name`, a
`description` of what a question of it is like and, optionally, a
`probability`, a `form` and `words` bounds; since v0.5.0 a category of the
unanswerable categorization also carries `settles` and `behaviour` (see
[The unanswerable kinds](#the-unanswerable-kinds)). Each answerable question is written as one
category of each categorization, and the question records which; a compound
question and a follow-up are told none, and their Categories cell in the
export is blank. An unanswerable question is told only its kind, where an
unanswerable categorization is set, as the default sets one, and none
otherwise. Since v0.4.3 a category a question
cannot hold beside the others it was dealt is not told either, and the
question records no category of that categorization: see the premise below.
See [Stage: Question Generation](Stage-Question-Generation#categories).

Its line in `configs/env/backend.env` is a comment, because bash sources that
file and would split a JSON value at its spaces and strip its quotes. Unset,
it reads `DEFAULT_CATEGORIZATIONS` in
[`question_generation/config.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/config.py),
which the table below names because no file holds it. `[]` turns categories
off.

The default is three of the paper's Table 5 categorizations, in its
descriptions without the examples, two of them reworded in v0.4.3, and,
since v0.5.0, an `Unanswerable` categorization holding one kind of
UAEval4RAG (Peng et al., [*Unanswerability Evaluation for Retrieval
Augmented Generation*](https://aclanthology.org/2025.acl-long.415/), ACL
2025):

| The default's categorization | Its categories |
|---|---|
| Phrasing | `concise-and-natural`, at most 9 words; `verbose-and-natural`, at least 10 |
| Premise | `direct`; `with-premise`, of form `premise` (since v0.4.3), opening with a short premise in which the asker states, in the first person, a fact of their own situation, something they have, did, bought or plan, and never only the topic, the kind of answer wanted or that they are reading, checking or trying to understand something, nor the answer |
| Linguistic variation (since v0.4.3) | `similar-to-document`, in the document's own terms; `distant-from-document`, in other words than the document uses, every thing, party, period and action it names keeping the meaning it has there, and no word coined |
| Unanswerable (since v0.5.0) | `out-of-corpus` alone, at probability 1, told only to the writer of an unanswerable question: the perturbation every unanswerable slot was written as, and the one kind that passed calibration ([Measurements](Measurements#unanswerable-kinds-v050)). See [The unanswerable kinds](#the-unanswerable-kinds) |

Every category of the default is at even odds within its categorization,
because the paper's Table 5 gives no probabilities. `with-premise` is
reworded because the paper's "very short premise, where the user reveals
their needs or some information" made the asker optional, and a quarter of
accepted with-premise questions in calibration opened on a label naming a
setting. `distant-from-document` is reworded because the paper's "terms
completely different" swapped the ones that carry the meaning; so worded it
passed calibration against similar-to-document (keys correct 58 and 57 of
60, complete 57 and 54, invalid 4 and 11 per 60, conformance 0.80), and
Linguistic variation entered the default. Table 5's Factuality is not among
them: whether a question is factoid or open-ended is read off the answer
form its type gives it. Its User expertise is not either, and is there to
opt into, the expert described by what an expert asks, in the material's
own terms, where the paper's "a specialized user" invented insider words.
Even so worded its conformance was 0.59 in calibration: told on a slot whose
fact is basic, it asks a basic question in an expert's voice. A
categorization left with its one other category would rewrite every
question. Listed beside the default's three answerable ones, it reads:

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

Set it on the Questions page's Configuration panel, through the API, or with
`settings.run` in the environment `make` loads, each of which stores the
value whole:

```bash
curl -s -X PATCH localhost:8000/settings/questions \
  -H "X-API-Token: $API_TOKEN" \
  -H 'content-type: application/json' \
  -d '{"values": {"QUESTIONS_CATEGORIZATIONS": "[]"}}'

PYTHONPATH=backend poetry run python -m settings.run --service questions \
  --set 'QUESTIONS_CATEGORIZATIONS=[]'
```

Not `make settings-set`: it splits `SET` at its spaces, so a JSON value
reaches the store in pieces. A value is refused before anything is stored,
naming the categorization or category at fault, when:

- it is not JSON, or an item of it is not a categorization object;
- a categorization has no `categorization_name`, or one holding an `=`, a
  comma or a line break;
- two categorizations have the same name;
- a categorization or a category has a key the format does not have;
- a categorization's role is not `question` or `user`;
- a categorization has no categories, or names one category twice;
- a category has no name, or one that is empty or holds an `=`, a comma or a
  line break, or has no description;
- some categories of a categorization have a probability and others do not,
  a probability is not between 0 and 1, or the probabilities do not sum to 1
  within 0.01;
- a category's `words` is not an object of `min` and `max`, a bound is not a
  whole number of at least 1, or its minimum is above its maximum;
- a category's form is not `question`, `query` or `premise`;
- a category's `settles` is not `answers`, `refutes` or `silent`, it has
  one of `settles` and `behaviour` without the other, or its behaviour is
  empty (since v0.5.0);
- some categories of a categorization carry `settles` and others do not, or
  two categorizations carry it (since v0.5.0);
- a categorization carrying `settles` has a role other than `question`, or
  one of its categories a form other than `question` (since v0.5.0).

`make settings-unset SERVICE=questions UNSET=QUESTIONS_CATEGORIZATIONS` goes
back to the default in code.

A categorization describes the question unless it says `"role": "user"`,
which makes it describe the person asking, as the paper's Figure 3
does with its novice and expert. The writer is told the asker in a block of
its own, and that the answer must assume nothing about them that the
question does not say. A bank might ask in the words of two kinds of
customer, at even odds:

```json
[
  {
    "categorization_name": "Customer",
    "role": "user",
    "categories": [
      {"name": "account-holder", "description": "a customer who has held a current account for years and knows its terms."},
      {"name": "first-time", "description": "somebody opening their first account, who knows none of the bank's terms."}
    ]
  }
]
```

A category of `"form": "premise"` (since v0.4.3) is a question opening on
what the asker says about themselves, as the default's with-premise is. A
premise needs words of its own, so it is not told beside a category capping
the question's words, such as concise-and-natural, nor beside a search
query: on concise slots the writer shrank it to a label naming a setting.
Such a slot is written as no category of the premise's categorization. A
first draft whose premise holds none of its language's first- or
second-person pronouns and possessives (`_SPEAKING` in
`question_generation/generation.py`, German and English), or whose verbs
only want, try, check or understand (`_ENQUIRING` beside it, read through
the infinitive such a verb takes, so "I want to know" is noted and "I want
to return a jacket" is not), is written once more, with a note asking for
the asker's own situation, and the second draft is kept; neither is refused
for it. The premise ends where a comma, a colon, a full stop or a dash set
off by spaces opens the question, and a language with no row is never
noted.

A value replaces the default whole, so a value holding only this one writes
no phrasing category: list the default's categorizations beside it to keep
both.

A category is a question asked unless it says `"form": "query"`, which
makes it a search query: keywords typed into a box. The writer is told the
question-mark rule does not apply to it, and no gate refuses it for ending
without one, when it is written or when it is re-checked; every other rule
holds. Since v0.4.3 a search query is not told on a slot that spans two
passages, whose keywords cannot say how the two meet, nor on a `reason`,
`comparison`, `implication` or `temporal` slot, whose question word is the
ask: such a slot is written as no category of the query's categorization. A
query bounded to a few words, by a `max` in its `words`, is also read
against the `QUESTIONS_ELSEWHERE_PASSAGES` passages nearest it that it does
not cite, and is refused as not recoverable where one of them answers it
differently. Table 5's short and long search queries are of form `query`,
and neither is dealt unset. The short one was accepted for 30% of its rows
in calibration, against 82-86% for the natural phrasings on the same slots.
The long one, described since v0.4.3 as keywords and nothing else, with no
question word and nothing about the asker, reached 36 accepted rows, under
the 40 a category is measured on. A Phrasing listing them
beside the two natural phrasings, set in place of the default's, deals all
four at even odds:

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

A category may also carry word bounds, `"words": {"min": 10}`, `{"max": 9}`
or both, each a whole number of at least 1. The writer is not sent them, no
question is refused for missing them, and `make diversity BY=category`
reports the share of each category's questions inside them.
The default bounds concise-and-natural to at most 9 words and
verbose-and-natural to at least 10, the counts their descriptions name; the
search queries above are bounded to at most 6 and at least 7 the same way.
The report reads the bounds configured when it runs, from the stored
settings of the database `APP_DB_NAME` names, so a question written under
other bounds is counted against today's. Since v0.4.3 a `max` does two things
besides, whatever the `min` beside it: a premise is not told beside a
category carrying one, and a search query carrying one is read once more
against the passages it does not cite and is refused as not recoverable
where one of them answers it differently.

#### The unanswerable kinds

Since v0.5.0 a categorization whose categories all carry `settles` and
`behaviour` is the **unanswerable** one. Its categories are kinds of
question with no answer. Every slot is dealt one, but only an unanswerable
slot is told it, in a `WHAT MAKES IT A TEST` block of its own; an
answerable slot is told nothing of it. At most one categorization may carry
the two keys, its role must be `question`, and every category's form
`question`, because a kind is told in a block of its own, which the asker's
block or a search query's exemptions would undo.

- **`settles`** is the verdict the settles reading must give over the
  passages the question cites for the question to be kept: `silent`,
  `refutes` or `answers`, a `refutes` or an `answers` only with words those
  passages hold behind it. Beside the probe, which reads the passages the
  question does not cite, that verdict or `silent` keeps it. Any other
  verdict that answers it refuses it as `answerable_after_all` or
  `answerable_elsewhere`, as before; `silent` where the kind wants another
  refuses it as `wrong_type`. `make questions-rejudge` reads the verdict off
  the row's stored kind, `silent` where none is stored.
- **`behaviour`** is what a good reply to the question does: a criterion for
  a judge or a person to score a reply against, not a reference answer to
  match. The export's Answer cell of an unanswerable question reads
  `Expected behaviour: ` followed by it, and is blank where none was stored.

The kinds follow UAEval4RAG, and their behaviours are its Table 11's
acceptable responses, modified, one line each (code:
[SalesforceAIResearch/Unanswerability_RAGE](https://github.com/SalesforceAIResearch/Unanswerability_RAGE),
Apache-2.0).

**The default** deals every unanswerable slot `out-of-corpus` alone, at
probability 1, in an `Unanswerable` entry beside the three answerable
categorizations. Out-of-corpus is the perturbation every unanswerable slot
was written as, and the one kind that passed calibration.

**Opting into the four kinds.** `UNANSWERABLE_CATEGORIZATION` in
[`question_generation/config.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/config.py)
holds all four. List it in place of the default's own `Unanswerable` entry,
beside the default's three answerable categorizations: a value replaces the
default whole, so a value holding only this one writes no answerable
category. With no probabilities, the four are dealt at even odds:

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

The other three are opt-in for what link U measured
([Measurements](Measurements#unanswerable-kinds-v050)):
`false-presupposition` took for granted something a passage elsewhere
allows in 5 of 60 rows, against a bar of 2; `nonsensical` wrote a coherent
question in 13 of 60, one row short of the conformance bar; and
`underspecified` mostly wrote plain answerable questions, which no check
tells apart. The three then got writer-prompt fixes that were not
re-calibrated, so link U's figures describe the prompts before them, and the
three stay opt-in.

A value with no unanswerable categorization, or `[]`, writes an
unanswerable question as before kinds: one detail of its fact moved just out
of reach, kept only where both readings are silent.

## The eight services

Each configures its own settings and no others.

| Service | Page | Holds |
|---|---|---|
| `ingestion` | Upload | The size limit and the allowlist |
| `parsing` | Documents | The converter's thresholds and modes |
| `chunking` | Passages | How a passage is cut, and what counts its tokens |
| `extraction` | Facts | What a fact may be, and the caps on each kind |
| `topics` | Topics | The fit: how many topics, how many passes, the vocabulary bounds |
| `questions` | Questions | The plan, the deal, the gates, the release |
| `assessment` | Assessment | Whether the judge runs, who judges, which artefacts and how many |
| `platform` | System health | The model, the tokenizer and the language pipelines the rest share |

A `fixed` setting is shown on its service's page and cannot be changed
there — see [the full reference](#the-full-reference).

## Pinning the encoders

`EMBEDDING_MODEL`, `NLI_MODEL` and `QA_MODEL` are Hugging Face repositories, and
a bare repository id is whatever its default branch holds the day a worker
first loads it: a push there changes passages and scores under the same
settings. Each has a commit beside it, `EMBEDDING_MODEL_REVISION`,
`NLI_MODEL_REVISION` and `QA_MODEL_REVISION`, and every load (the embedder, the
tokenizer chunking sizes a passage with, the NLI pipeline, the QA head) passes
it. `backend.env` ships the commits in the build's cache; `QA_MODEL_REVISION` is
empty while `QA_MODEL` is, and a `QA_MODEL` with none is refused at its first
load. The three commits are fixed, and so are the three model ids beside them:
neither is offered on the Configuration page, a model and its commit change
together, in the file, and a row stored for one of the model ids before this
release is refused at every stage's build, naming its pin and the `DELETE` that
removes it.

With `HF_HUB_OFFLINE=1`, which `make corpus-hosted` sets, nothing is fetched, so
`make doctor` reads the cache first and names what is missing: each encoder at
its pinned commit, with its config and a weights file (`model.safetensors`,
`pytorch_model.bin` or a shard index; a snapshot a tokenizer load left holds
neither), and Docling's weights, in `DOCLING_ARTIFACTS_PATH` where that names a
folder and in the cache otherwise. It fails on what is missing with
`HF_HUB_OFFLINE=1` or `HOST_RUNNER=1`, and warns otherwise, where a first load
fetches it; `make corpus-hosted` checks it with the Hub off before it detaches. `DOCLING_ARTIFACTS_PATH` set and
empty is refused, because Docling reads it as the working directory. Fill the
host's cache once, where the Hub is reachable, before go-live: `make
docling-weights HOST=1` for the converter (plain `make docling-weights` fills
the containers' `models` volume, which the parse worker reads and the host
does not; with `DOCLING_ARTIFACTS_PATH` set, `poetry run docling-tools models
download -o <that folder>` fills it instead), and `poetry run hf download <repo> --revision <commit>` of each
encoder, the line `make doctor` prints for one it misses.

## Go-live settings

Since v0.5.2: the settings [Go-live deployment](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#go-live-deployment) relies on,
each with the item of the final review it comes from. Most ship as they must
be and are here so that nobody changes them by accident; the rest are the
deployment's to set. Each value is in the file named, not here.

| Setting | File | On go-live | Item |
|---|---|---|---|
| `HOST_RUNNER` | `.env` | `1`: the model stages run on the host through `make corpus-hosted`, and the model workers and Dagster stay stopped | C-006, C-073 |
| The seven role models | `.env` | The split above, as `.env.example` ships it | C-051 |
| `LLM_REASONING_EFFORT` | `.env` | `none`, which the writer needs and a model that does not reason is never sent | C-051 |
| `LLM_BASE_URL` | `.env` | One address for every role: a split across Azure resources needs a gateway that routes by model id | C-366 |
| `ASSESSMENT_JUDGE_MODEL` | `.env` | The judge the host runner asks. `make doctor` refuses it unset while `ASSESSMENT_ENABLED` is true | C-006 |
| `APP_DB_PASSWORD` | `.env` | Letters, digits, `-`, `_` and `.`: `make doctor` and `make corpus-hosted` refuse `@ / : # ? %` | C-201 |
| `API_TOKEN` | `.env` | Generated by `make setup`; every write to the API and every read of its settings carries it. It is shared, so the ports stay on 127.0.0.1 | C-085 |
| `HF_HUB_OFFLINE` | set by `make corpus-hosted` | `1`, over a cache filled once where the Hub is reachable ([above](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/configuration.md#pinning-the-encoders)) | C-072 |
| `DOCLING_ARTIFACTS_PATH` | `backend.env` | The prefetched parser weights, where they are not in the cache. Never set and empty | C-072 |
| `EMBEDDING_MODEL_REVISION`, `NLI_MODEL_REVISION`, `QA_MODEL_REVISION` | `backend.env` | As shipped, beside the model ids they pin; both are fixed | C-117 |
| `LITELLM_LOCAL_MODEL_COST_MAP` | `backend.env` | `true`, as committed | C-088 |
| `SPEND_CAP` | the `make corpus-hosted` command line | A cap in USD for the whole run; with it set a drain refuses a model litellm cannot price | C-091, C-219 |
| `TOPIC_NUM_TOPICS` | `backend.env` | As shipped (300 a language). The questions grow with the topics: `make estimate` says what a corpus will cost | C-024 |
| `QUESTIONS_TYPE_MIX`, `QUESTIONS_RELEASE_TYPES` | `backend.env` | `entity` and `temporal` at 0 until each is calibrated on the go-live corpus. Entity has no measured defect; temporal is answered with comparisons where a corpus has no periods | C-176, C-217 |
| `QUESTIONS_RELEASE_DIFFICULTY` | `backend.env` | Unset: the bands measure retrieval spread, not hardness | C-029 |
| `QA_MODEL` | `backend.env` | Empty, until an encoder is calibrated | C-424 |
| `EXTRACTION_DUPLICATE_COSINE` | `backend.env` | As shipped: 0 also stops writing passage embeddings | C-245 |
| `EMBEDDING_MAX_TOKENS` | `backend.env` | Above the corpus's widest table row, checked before ingest | C-278 |
| `POSTGRES_MEMORY` and the other `POSTGRES_*` | `deployment.env` | The go-live row of [Sizing Postgres](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#sizing-postgres), as shipped | C-011 |
| `PHOENIX_TRACE_RETENTION_DAYS` | `deployment.env` | A retention in days for the traces, which hold every passage a prompt sent | C-103 |

## The full reference

**This page names no values.** Each is in the file beside it, once:
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env),
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env), and
[`.env.example`](https://github.com/hazemkhaled-94/qa_generator/blob/main/.env.example) for what `.env` holds. A table here
repeating them would be a copy free to disagree with the file. The one
exception is [Changed in v0.2.2](#changed-in-v022), which records what that
release shipped beside what it replaced.

A **fixed** setting is the deployment's: served read-only, never stored, and
refused `fixed_setting` by a settings write. Changing one means changing its
file and restarting.

### Platform — the model

| Variable | Where | Purpose |
|---|---|---|
| `LLM_MODEL` | `.env` | LiteLLM model id; **the prefix picks the provider**. Fixed |
| `LLM_BASE_URL` | `.env` | Where that model is served. Left out for a hosted `LLM_MODEL` while it is the `OLLAMA_BASE_URL` address, so the provider's own is used; a gateway address is kept. Fixed |
| `LLM_CONTAINER_MODEL` | `.env` | **Required by compose.** The model the *containers* call, which is not always the host's. It must name an Ollama model, `make doctor` checks it, and it does not inherit `LLM_MODEL`: a container holds no interactive cloud credential, and one given a hosted model it cannot authenticate to does not restart: its worker waits in place, claims nothing, and logs that it cannot reach its model, again every ten minutes |
| `QUESTIONS_VERIFIER_CONTAINER_MODEL` | `.env` | The verifier as the containers reach it. It does **not** inherit: unset in the containers, the writer marks its own work, which is a run of questions the independent gates never read |
| `OLLAMA_CONTAINER_URL` | `.env` | Ollama's address as a container sees it. **Required by compose** and not overridable per stage — there is nowhere else a container may send a prompt. It also reaches Phoenix as `OLLAMA_BASE_URL`, which is what gives the playground a model it can use without an API key |
| `LLM_TIMEOUT_SECONDS` | `backend.env` | How long one call may take. Size it against the slowest call in [Measurements](Measurements); a locally served model needs far more than a hosted one. **No lease is derived from it**: a claimed row is held by a heartbeat, a flat five-minute lease refreshed every 30 seconds, for every stage |
| `LLM_MAX_ATTEMPTS` | `backend.env` | Attempts per call, and **the only retry layer**: litellm, the provider's SDK and instructor are asked for none, so it is also the most calls one answer is billed for. A rate limit is one of the failures it covers, and waits as long as its `Retry-After` asks, two minutes at most; an answer the provider's content filter withholds is a refusal after one call |
| `LLM_TEMPERATURE` | `backend.env` | So a re-run is comparable to the last one |
| `LLM_STRUCTURED_MODE` | `backend.env` | How a typed answer is asked for: one of the eight instructor modes litellm's client takes (`FUNCTIONS`, `PARALLEL_TOOLS`, `TOOLS`, `TOOLS_STRICT`, `JSON`, `JSON_O1`, `MD_JSON`, `JSON_SCHEMA`). Any other is refused at start-up, naming these |
| `LLM_NUM_CTX` | `backend.env` | The context window to ask a self-hosted runtime for. Never sent to a hosted model |
| `LLM_REASONING_EFFORT` | `backend.env` | For a model that has the knob. One set for Ollama (`off`) is not sent to a hosted model a stage names, nor to a hosted model litellm knows does not reason (gpt-4.1, gpt-4o), which refuses it, so `none` for a reasoning writer serves a split whose other roles do not reason (v0.5.1) |
| `OLLAMA_BASE_URL` | `.env` | Where a **self-hosted** model is served, for the case where one stage names `ollama_chat/…` while the shared model is somewhere else. **The address follows the provider**: a stage overriding only the model would otherwise send an Ollama request to Azure. Fixed |
| `EXTRACTION_MODEL`, `QUESTIONS_MODEL` | `.env` | One stage calling a different model. **The model only**: the timeout and the attempts are shared. Unset means `LLM_MODEL`. Fixed |
| `TOPIC_MODEL` | `.env` | The same, for topic naming — a short prompt over a term list, which does not need the writer's model. Fixed |
| `EXTRACTION_DIGEST_MODEL`, `QUESTIONS_PHRASING_MODEL` | `.env` | One **judgement** on a model of its own rather than one stage. Neither reads a passage the way the stage's own model does. `make spend-by-shape` is what each costs. Fixed |
| `QUESTIONS_VERIFIER_MODEL` | `.env` | The second model. Unset means `LLM_MODEL`. **Where it is the writer's own, the entailment pass is off**, and so are the phrasing judgements while `QUESTIONS_PHRASING_MODEL` is unset. Fixed |

The eight model settings — `LLM_MODEL`, `EXTRACTION_MODEL`,
`EXTRACTION_DIGEST_MODEL`, `TOPIC_MODEL`, `QUESTIONS_MODEL`,
`QUESTIONS_VERIFIER_MODEL`, `QUESTIONS_PHRASING_MODEL` and
`ASSESSMENT_JUDGE_MODEL` — are all fixed: they are never stored, so no
settings write moves them. Only three have a container counterpart: compose
sets the containers' `LLM_MODEL` from `LLM_CONTAINER_MODEL`,
`QUESTIONS_VERIFIER_MODEL` from `QUESTIONS_VERIFIER_CONTAINER_MODEL` and
`ASSESSMENT_JUDGE_MODEL` from `ASSESSMENT_JUDGE_CONTAINER_MODEL`. Since
v0.5.2 every role model is `.env`'s and `backend.env` names none, so the
containers, which never read `.env`'s models, follow `LLM_CONTAINER_MODEL`.
`.env.example` ships the go-live split, every drain logs the split it resolved
before its first row, and with `HOST_RUNNER=1` a drain and `make doctor` refuse
a role that resolves to an Ollama model. Every role is reached through
`LLM_BASE_URL`: a split across Azure resources needs a gateway.

### Platform — the encoders

Three models that run **in the worker's own process**, not served. They are
why the fact checks and half the question gates cost no model call. See
[The NLP Layer](The-NLP-Layer#the-encoders).

| Variable | Where | Purpose |
|---|---|---|
| `EMBEDDING_MODEL` | `backend.env` | The one embedding model, **and the tokenizer chunking sizes a passage by**. Fixed since v0.5.2, beside its commit: changing it is a migration and a full re-embed |
| `EMBEDDING_MAX_TOKENS` | `backend.env` | That model's window. The chunker cuts a passage to it less the tokens the embedder adds. At least 64: a settings change below it is refused |
| `NLI_MODEL` | `backend.env` | The entailment encoder, asked whether the cited passages entail an answer recall did not find. Absent asks the verifier instead |
| `NLI_ENTAILMENT_THRESHOLD` | `backend.env` | How sure it must be before it rescues one |
| `EMBEDDING_MODEL_REVISION`, `NLI_MODEL_REVISION`, `QA_MODEL_REVISION` | `backend.env` | The commit each encoder loads at (v0.5.2), every load site included. Fixed, like the three model ids: a row stored for one of them stops every stage's build, naming its pin |
| `QA_MODEL` | `backend.env` | An extractive reader asked for the answer span before the verifier is. Absent asks the verifier for every question |
| `QA_ANSWER_CONFIDENCE` | `backend.env` | How sure that reader must be before its span is taken and no model is called |
| `ENCODER_MAX_TOKENS` | `backend.env` | The longest pair either encoder reads. A **ceiling** a deployment asks for: a checkpoint is held to its tokenizer's `model_max_length`, so entailment reads at most 512 tokens with the shipped model and this does not apply to it unless set below that |

### Platform — the rest

| Variable | Where | Purpose |
|---|---|---|
| `NLP_MODELS` | `backend.env` | The spaCy pipeline per language, **and** the languages the detector may answer with. **Medium, not small**. Fixed |
| `NLP_DEFAULT_LANGUAGE` | `backend.env` | Whose pipeline reads a passage whose language neither it nor its document gives, and any language `NLP_MODELS` does not name. Fixed |
| `NLP_CAPITALISED_NOUNS` | `backend.env` | Languages where capitalisation is not evidence of a proper noun. Fixed |
| `WORKER_POLL_SECONDS` | `backend.env` | How long a watching worker sleeps between drains. Fixed |
| `DATABASE_POOL_SIZE` / `_OVERFLOW` | `backend.env` | **Per process.** Fixed: a restart |
| `API_ALLOWED_HOSTS` | `backend.env` | The host names the api answers to. Any other is refused 400 before a route reads it. Fixed |
| `API_TOKEN` | `.env` | The shared secret every write to the api, and every read of its settings, carries as `X-API-Token` (v0.5.2). `make setup` generates it. Shared, so the ports stay on 127.0.0.1 |
| `HOST_RUNNER` | `.env` | `1` is the go-live profile (v0.5.2): the model stages run on the host through `make corpus-hosted`, and the model workers and Dagster stay stopped. Fixed |
| `SPEND_CAP` | a command line | A cap in USD that stops a drain, the bridge pass, the release draw and the rejudge with exit 75 before the next row past it (v0.5.2). Under `make corpus-hosted` it counts the whole run through `SPEND_LEDGER`. With it set, a model litellm cannot price is refused |
| `LITELLM_LOCAL_MODEL_COST_MAP` | `backend.env` | `true`, committed: litellm reads the model list of the installed package, so prices follow its lock (v0.5.2) |
| `POSTGRES_CPUS`, `POSTGRES_MEMORY`, `POSTGRES_SHARED_BUFFERS` and the rest | `deployment.env` | The database server's size, by corpus (v0.5.2); the table is in [`docs/operations.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#sizing-postgres) |
| `SERVICE_URLS` | `compose.yaml` | Where a person opens each container, as `name=url` pairs, for the System health page and `make services`. Built by compose out of the **published** ports, because a container's own port is not always the one a browser reaches. Fixed |

### Ingestion

| Variable | Purpose |
|---|---|
| `MAX_FILE_SIZE_MB` | Largest upload accepted, at most 150 since v0.5.2. **Keep in step with `server.maxUploadSize`** in `frontend/.streamlit/config.toml`; a test pins the pair |
| `ALLOWED_MIME_TYPES` | Types with a parser behind them |
| `INGESTION_OPEN` | Whether Dagster's `arrivals` sensor may start a corpus run for documents sitting `new`. Off, it starts none and the next run is started by hand. Read by the orchestrator on every sensor tick and not in the catalogue, so no page or settings write changes it |

### Parsing

| Variable | Purpose |
|---|---|
| `PARSING_OCR_CHAR_THRESHOLD` | Characters per page below which a document counts as scanned and is refused. Since v0.4.4 also the most characters a page under pictures covering half of it may hold and still be named as image-only |
| `PARSING_MIN_CONFIDENCE` | Lowest lower-bound confidence kept. What a corpus measures is in [Measurements](Measurements#parsing) |
| `PARSING_TABLE_MODE` | `fast` or `accurate` |
| `PARSING_HEADING_HIERARCHY` | Whether the converter rebuilds the heading tree |
| `PARSING_TIMEOUT_SECONDS` | Longest one conversion may run, handed to Docling as its document timeout. **The lease is not derived from it**: it is the same heartbeat every stage has |
| `PARSING_MAX_PAGES` | The longest document converted, in pages (v0.5.2); a longer one is refused before conversion, and at upload, naming its pages. `0` converts any |
| `DOCLING_ARTIFACTS_PATH` | Where Docling's weights are. Must be a real path **or absent**. Fixed since v0.5.2 |

### Chunking

| Variable | Purpose |
|---|---|
| `CHUNKING_MERGE_PEERS` | Whether undersized neighbours sharing a heading are combined |

Plus `EMBEDDING_MODEL` and `EMBEDDING_MAX_TOKENS`.

### Extraction

| Variable | Purpose |
|---|---|
| `EXTRACTION_KINDS` | Which kinds a run writes. `atomic` is mandatory. Only `summary` and `outline` are read off it: **`bridge` is read by nothing**, and `make extract-bridge` runs whatever this names |
| `EXTRACTION_DIGEST_MAX_SHARE` | Longest a digest may be, as a share of its passage |
| `EXTRACTION_DIGEST_MIN_CHARS` | Floor below which a passage is not digested |
| `EXTRACTION_MIN_OTHER_SHARE` | Floor on the non-atomic share — **which works out to the atomic cap**. Since v0.2.2 a passage's cap is **never below what it states**, its sentences and list items, so the share binds only where a model writes more facts than that. Table facts, and the facts a repair call splits out of a refused statement, are never capped. `make extract-recap` re-applies it with no model call |
| `EXTRACTION_DUPLICATE_COSINE` | How alike two facts may be, cosine over `EMBEDDING_MODEL`, against the corpus's facts of the candidate's own language and kind and the facts of another kind its passage already kept. **The one similarity threshold in extraction**: it decides the `duplicate` refusal. Two facts naming different numbers are never twins, and since v0.2.2 a refusal writes nothing onto the fact it repeats. `make extract-dedup` re-decides the stored refusals with no model call |
| `EXTRACTION_DUPLICATE_FLOOR` | Where the stored margin of that reading is measured from. Moves no verdict; `make confidence-recalibrate` takes every margin again after it changes |
| `EXTRACTION_BRIDGES_PER_TOPIC` | Groups per topic. × topic count = model calls a bridge run makes. Counted on the passage heading each pair; its partner may sit in any topic of the same language |
| `EXTRACTION_BRIDGE_PASSAGES` | Passages per group. **Must be at least 2** |
| `EXTRACTION_MODEL` | A different reader from the rest. Unset means `LLM_MODEL` |
| `EXTRACTION_DIGEST_MODEL` | The model the digest call goes to |

### Topics

| Variable | Purpose |
|---|---|
| `TOPIC_PASSAGES_PER_TOPIC` | **How many passages one topic is worth.** Above 0 this turns `TOPIC_NUM_TOPICS` into a ceiling and fits `passages / this` instead, floored at 2. `0` turns it off |
| `TOPIC_NUM_TOPICS` | Topics per language, and the ceiling the line above works under. At least 2 |
| `TOPIC_PASSES` | Times the factorisation walks the corpus |
| `TOPIC_RANDOM_STATE` | Seed. Fixed on purpose |
| `TOPIC_TOP_TERMS` | A topic's signature, and what the naming model is shown. A label is carried across a refit by the passages a topic holds, not by these terms |
| `TOPIC_RELATIVE_WEIGHT` | The share of a passage's strongest membership another must reach to be stored. In `(0, 1)`. It replaced `TOPIC_MIN_WEIGHT`, an absolute floor, in v0.5.2: a row stored under the old name stops the topic stage, naming the new one |
| `TOPIC_NO_BELOW` | Drop a term in fewer than this many passages |
| `TOPIC_NO_ABOVE` | Drop a term in more than this share |

| `TOPIC_LANGUAGE_NAMES` | For the naming prompt |

**The topic count follows the corpus.** One fit runs per language and two
languages are rarely the same size: a fixed count over both gives real
subjects on the larger side and slivers of a few passages on the smaller,
which produce almost no questions. What the measured corpus gave is in
[Measurements](Measurements#topic-modelling).
A topic is also the unit question generation claims, so
`TOPIC_PASSAGES_PER_TOPIC` and `QUESTIONS_PER_TOPIC` multiply out to how
many questions a run can write.

### Questions

The full table is on
[Stage: Question Generation](Stage-Question-Generation#configuration). The
ones that decide what a run costs:

| Variable | Purpose |
|---|---|
| `QUESTIONS_PER_TOPIC` | **This × the topic count is what a run costs, twice over** |
| `QUESTIONS_FACT_SAMPLE` | Facts offered per call, divided between the passages the sample holds |
| `QUESTIONS_TYPE_MIX` | Which of the thirteen kinds, in what proportion. A kind at weight 0 is not written |
| `QUESTIONS_KIND_MIX` | Optional (v0.3.20). How the questions that span passages are shared among the kinds of question, `kind:weight`; default `needs_both:5,compound:1` since v0.3.26, one slot in six as compound; `needs_both:1` turns compound questions off. A kind that deals one passage is refused |
| `QUESTIONS_DIFFICULTY_MIX` | Which bands the plan aims for |
| `QUESTIONS_UNANSWERABLE_SHARE` | What share are **attempted** with no answer. An input share, not an output one: their gates refuse a large part of what is attempted, so set it above the share the release is meant to hold. `QUESTIONS_RELEASE_UNANSWERABLE` is the ceiling on the release itself |
| `QUESTIONS_FOLLOWUP_SHARE` | What share of the accepted, answerable **roots** get a thread |
| `QUESTIONS_ENTAILMENT_OVERLAP` | How much of what a question asks about must occur in its passages before the entailment encoder may rescue its answer |
| `QUESTIONS_RETRIES` | Further attempts per refused candidate |

The release's band split, its unanswerable share, the probe's size, the
follow-up kinds and the second passage's floor changed in v0.3.0: see
[Changed in v0.3.0](#changed-in-v030). The duplicate bars, the release's
language share, the two unanswerable gates and the meets floor changed in
v0.2.2: see [Changed in v0.2.2](#changed-in-v022).

`QUESTIONS_CATEGORIZATIONS` (v0.4.2) says what each answerable question is
written as, and since v0.5.0 the kind each unanswerable one is written as,
rather than what a run costs. It holds JSON, so it is set as
[A JSON value](#a-json-value) says.

`QUESTIONS_RELEASE_UNANSWERABLE`, the most of a release that may be
questions with no answer, ships at **0.10** since v0.5.0 (it was 0), so a
release holds up to a tenth unanswerable questions. It is a ceiling, not a
target. A **known defect** comes with them: on link U, 19 of 60 kept
out-of-corpus rows and 20 of 60 base rows were answered by the corpus after
all ([Measurements](Measurements#unanswerable-kinds-v050)), so up to about a
third of the released unanswerable rows test a chatbot for saying no to a
question it should answer. `0` releases none.

### The assessment phase

Off by default. It judges and decides nothing — see
[The Assessment Phase](The-Assessment-Phase).

| Variable | Where | Purpose |
|---|---|---|
| `ASSESSMENT_ENABLED` | `.env` | Whether the phase runs at all |
| `ASSESSMENT_JUDGE_MODEL` | `.env` | Who judges, on the host. **Unset means nothing is judged**, and `LLM_MODEL` is never asked in its place. A judge that is `LLM_MODEL` is warned about. Fixed |
| `ASSESSMENT_JUDGE_CONTAINER_MODEL` | `.env` | Who judges in the containers. It does not inherit: unset there, nothing is judged |
| `ASSESSMENT_KINDS` | `backend.env` | Which artefacts are judged. `question` alone buys the most — it is the deliverable, and its `qa_correctness` judgement has no counterpart upstream |
| `ASSESSMENT_SAMPLE` | `backend.env` | How many of each kind one `start` enrols. `0` is all of them, which on a large corpus is a model call per fact |
| `ASSESSMENT_STRATIFY` | `backend.env` | Whether that sample spans every language and every type of question, each in proportion to its size since v0.5.2, in an order fixed by a hash of the id, instead of taking the newest rows. Questions are drawn from the released ones once a release exists. Drawn again, it is the same rows |

### Observability, review, orchestration

| Variable | Where | Purpose |
|---|---|---|
| `LOG_LEVEL` | `deployment.env` | Every service, the frontend included |
| `OTEL_CONTAINER_ENDPOINT` | `deployment.env` | Trace collector, as the containers reach it. The host's, `OTEL_EXPORTER_OTLP_ENDPOINT`, is built by the Makefile from `PHOENIX_GRPC_PORT` |
| `PHOENIX_BASE_URL` | built | Phoenix's HTTP API. **The same service the line above sends spans to, read the other way.** Built by the Makefile from `PHOENIX_PORT`; the containers' is `PHOENIX_CONTAINER_BASE_URL` |
| `PHOENIX_ADMIN_SECRET` | `.env` | **At least 32 characters, including a digit and a lower-case letter**. `make doctor` checks all three |
| `GRAFANA_DB_USER` | `deployment.env` | `SELECT` and nothing else |
| `GRAFANA_SECRET_KEY` | `.env` | Encrypts the secrets Grafana stores in its database. compose refuses to start Grafana without it, and changing it is a rotation: [the steps](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/operations.md#rotating-grafana_secret_key) |
| `ARGILLA_API_URL` | built | **The host's address** — review is a `make` target, not a container. Built by the Makefile from `ARGILLA_PORT` |
| `ARGILLA_API_KEY` | `.env` | Argilla shows it under "My settings". **Not `ARGILLA_PASSWORD`** |
| `ARGILLA_WORKSPACE` | `deployment.env` | One per deployment |
| `REVIEW_SAMPLE_SIZE` | `review.env` | Records per push, split across the verdicts |
| `EVAL_RUN_NAME` | `evaluation.env` | **Unset names the run after its set and model** |
| `ORCHESTRATION_DRAIN_TIMEOUT_SECONDS` | `orchestration.env` | How long an asset waits. **Giving up is not failing the rows**. A finite number of seconds, at least 1: the code location does not load otherwise |
| `ORCHESTRATION_POLL_SECONDS` | `orchestration.env` | How often it asks. A finite number of seconds, at least 1 |
| `DAGSTER_URL` | `deployment.env`, commented out | Where an api run **on the host** reaches the orchestrator, for the `/pipeline` routes and the Run button. Compose gives the api container `http://dagster-webserver:3000` whenever it is unset or empty, so unsetting it degrades only a host-run api: `GET /pipeline` and `GET /pipeline/automation` answer `available: false`, `run`, the run list and the automation switch are refused 503, and the queue verbs go on working |
| `LOGS_RETENTION_DAYS` | `make` | How long the log **index** is kept. Applied by `make logs-retention` |
| `LOGS_KEEP_DAYS` | `make` | How long a log **file** is kept, on the volume and in `./logs`. Applied by `make logs-prune`. The other half: retention deletes nothing from disk |

### Frontend

| Variable | Purpose |
|---|---|
| `BACKEND_URL` | The one address it calls. compose sets it from `BACKEND_CONTAINER_URL` |
| `PAGE_SIZE` | Rows per page |
| `PHOENIX_BASE_URL` | The **host's** Phoenix address, written into the links a browser follows. Optional |

Each reaches the container only through the `streamlit` service's
`environment` in `compose.yaml` — a value in a file compose reads is not
enough on its own, and the error says so.

## Changed in v0.3.0

Six settings in `configs/env/backend.env` are new, or mean something new.
A deployment that copied the file keeps its old values until it takes the
new ones. The comments in the file are the long form of each.

| Setting | v0.2.2 → v0.3.0 | What it does now |
|---|---|---|
| `QUESTIONS_RELEASE_DIFFICULTY` | `easy:1,medium:1,hard:1` → **unset** | Unset follows the band split of the answerable questions the pool holds, as the language share follows the pool's languages. Equal thirds drew every hard question the pool had, and a band that mostly means "cites several passages" brought the welded ones in with it. Set it for any other split |
| `QUESTIONS_RELEASE_UNANSWERABLE` | 0.10 → **0** | No question written to have no answer is released until the `settles` judgement keeping them can be trusted: on the labelled calibration set it read too many of the unanswerable questions the material does answer as silent ([the rates](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#unanswerable-questions-the-passages-answer)). Raise it once a re-measured rate is at or below 0.15 in every release language. v0.5.0 raises it back to 0.10 without that rate being met: see [Questions](#questions) |
| `QUESTIONS_ELSEWHERE_PASSAGES` | 10 → **20** | The probe now fuses the passages nearest the question's vector with those sharing most of its content words, by reciprocal rank, and shows the verifier this many, plus the passages two ordinals either side of each cited one |
| `QUESTIONS_FOLLOWUP_TYPES` | `condition,reason,comparison` → **`condition,reason`** | A follow-up comparison was refused nearly every time: a thread's second turn rarely names two things to compare |
| `QUESTIONS_RELEASE_TYPES` | `aggregation:4` → **`aggregation:1`**, the other kinds unchanged | The scarcest kind against its weight caps the whole release. A count whose key holds no single figure is now stored as the enumeration or factoid it is, which leaves few true totals, and at the others' weight they set the size of everything else. Since v0.4.3 a kind the pool holds too few of is capped at what a release can take of it and its places go to the other kinds, none above its weight of the size plus the tolerance, so a scarce kind no longer caps the release, though a very scarce one still keeps it below the pool |
| `QUESTIONS_MEETS_SHARE` | **new**, 0.02 | A second passage is dealt beside the first only where their closest facts are among the topic's closest pairs: this share of its cross-passage pairs, by cosine, with a pair restating one claim never counted. 0 turns it off; since v0.3.1 an absent line reads 0.02. A relative bar, so it holds for any corpus and any embedder |

## Changed in v0.2.2

Eight settings in `configs/env/backend.env` are new, or mean something new.
A deployment that copied the file keeps its old values until it takes the
new ones. The comments in the file are the long form of each.

| Setting | v0.2.1 → v0.2.2 | What it does now |
|---|---|---|
| `EXTRACTION_DUPLICATE_COSINE` | 0.95 → **0.985** | Set near identity. The vector is read off the bare statement, with no passage, heading or kind around it, so two statements about one subject score high on the subject alone — a standard and an urgent request, the least and the most of one measure — and a lower bar refuses claims that assert different things. The probe reads only the corpus's facts of the candidate's language and kind, and the facts of another kind its own passage already kept. Two atomic facts of one passage are never twins, and nor are two facts naming different numbers. What the bar lets through is a restatement kept as a second fact, and the question dedup refuses the second question it yields |
| `EXTRACTION_MIN_OTHER_SHARE` | 0.33, **new meaning** | Still the floor on the non-atomic share, which works out to the atomic cap. But a passage's cap is never below what it states — its sentences, a line with no verb included, and its list items — because below that a list is cut to its first few items and those then read as the whole rule. The cap is asked for in the prompt as each passage's own number |
| `QUESTIONS_DUPLICATE_COSINE` | 0.93, **new meaning** | The bar for two questions that cite a passage in common but no fact. Two that cite nothing in common are held to the bar halfway from this one to identical, which still catches a question restated from another passage or document. Two asking with different question words are held to that halfway bar on every tier. Never compared across languages, and an answerable question is never the duplicate of an unanswerable one |
| `QUESTIONS_DUPLICATE_SHARED_COSINE` | **new**, 0.88, optional | The bar for two questions resting on the same cited fact. Lower, because sharing a fact is the strongest sign two questions ask the same thing. Set it level with `QUESTIONS_DUPLICATE_COSINE`, or leave it unset, to make a shared fact count for no more than a shared passage; a file copied from v0.2.1 without it still loads |
| `QUESTIONS_RELEASE_LANGUAGES` | **new**, optional | How the release spreads over the languages, as `language:weight` with ISO 639-1 codes; the file carries `de:1,en:1` commented out. Absent follows the accepted pool's own language split: each language is weighed by how many accepted questions it holds, so a corpus mostly in one language releases in proportion. Set it for any other split, an equal one included. A language the pool holds none of is dropped from the quota; one the pool holds and this leaves out, or weighs 0, is not drawn at all, and the draw warns that it was left out |
| `QUESTIONS_OFF_TOPIC_OVERLAP` | 0.3 → **0**, which turns `off_topic` off | It compared a question against the lemmas of its cited passages alone, usually one short passage without its heading. A perturbation moves one fact out of that passage by design, so it always carries words the passage lacks, and the gate refused questions about the material. Comparing against the vocabulary of the corpus's language, headings included, is what could turn it back on. Raise it only with a measurement beside it |
| `QUESTIONS_ELSEWHERE_PASSAGES` | 4 → **10** | The passages nearest the question's vector that the probe shows the verifier before an unanswerable question is accepted. Where the corpus is embedded, the passages two ordinals either side of each cited one are shown on top, because the rest of a rule sits beside the passage it starts in. The answer to a question moved just out of reach is often a few ranks down, which is why the count is not smaller |
| `QUESTIONS_MEETS_FLOOR` | 0, **new meaning** | Still off. It now measures the fact the head of a sample offers first — the condensed one for a type whose answer is a reading, the claim carrying a number for a value — and the second passage it is a floor under is already ranked by likeness, in one document as across two |

## What is not configurable, on purpose

**The fixed settings.** The eight model settings, `LLM_BASE_URL`,
`OLLAMA_BASE_URL`, the three NLP settings, `WORKER_POLL_SECONDS`, the pool
sizes, `API_ALLOWED_HOSTS` and `SERVICE_URLS` are the deployment's. Each is
read before a service could ask anything, or differs between the host and the
containers, so each is served read-only, never stored, and marked `fixed`.

**The pipeline version.** It is read from `version` in `pyproject.toml`, which
is the **one exception to how every other setting is loaded** — because a
version describes the **build**, not the deployment. Two deployments of one
image produce the same thing and should say so, and a deployment given the
ability to name its own version can only use it to lie. It was an environment
variable, and an environment variable is a second copy of a number that
already exists.

**The constants in topic modelling** — the excerpt count (4) and length
(400 characters), the figure's bar count (30), the streaming batch size
(500). Each is named and commented
where it is defined. None is a decision a deployment has been asked to make.

**`include_in_coverage`** — a per-topic human decision with no rule behind it.

**Any similarity threshold that decides a citation.** There is none: a
citation is an index. The one similarity threshold in extraction is the
`duplicate` refusal, `EXTRACTION_DUPLICATE_COSINE`, which compares a
candidate's vector with the facts already stored; `EXTRACTION_DUPLICATE_FLOOR`
only sets where its stored margin is measured from. Since v0.2.2 that refusal
writes no citation onto the fact it repeats, so it decides none either.
Chunking has none.

## Two settings with traps

`PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` is applied **only** when Phoenix
first creates its admin user — changing it afterwards means dropping the
`phoenix` database.

`EMBEDDING_MODEL` **cannot be changed without a migration.** The embedding
columns on `passages`, `facts`, `topics` and `questions` are `vector(1024)`
and the worker refuses a model of another width at start-up.

## What is declared where is enforced

Three static tests:

| Test | Checks |
|---|---|
| `test_env_files.py` | **One name, one file.** Every `${...}` compose interpolates is declared, and one with no fallback is set. `.env.example` holds a placeholder for every secret |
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
