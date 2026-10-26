# Stage 6: Question Generation

The question generation stage turns each topic's facts into questions with
known answers. Each question cites the facts it was written from.

A question that fails a gate is stored with the gate's name instead of being
dropped. The rate of such failures is how the writer is judged. What a
question is, with its kinds and bands, is on
[What Is A Question](What-Is-A-Question). This page covers the flow, commands and
settings.

## The flow

```
claim a topic
   |
   |-- 1. plan     one slot per question: kind, band, answerable, categories
   |-- 2. deal     a sample of facts, shaped by the band asked for
   |-- 3. write    one writer call per candidate
   |-- 4. gate     free checks, one index probe, phrasing, the round trip
   `-- 5. store    accepted and refused alike
```

The balanced release is drawn separately with `make questions-balance`.

A topic is asked about the facts of the passages it is strongest in. A topic
with `include_in_coverage = false` is skipped, and so is a fact a person
rejected.

## Planning

A topic gets one slot per question. Each slot carries the kind to write, the
difficulty band to aim for, and whether the question has an answer.

```ini
QUESTIONS_TYPE_MIX=factoid:<weight>,definition:<weight>,entity:<weight>,...
QUESTIONS_DIFFICULTY_MIX=easy:<weight>,medium:<weight>,hard:<weight>
```

Weights are spread over the slots by highest averages, so the counts are exact
over a run and interleaved along it. A kind with a weight of `0`, or left out,
is never planned. A follow-up takes its kind from `QUESTIONS_FOLLOWUP_TYPES`.
An `easy` slot is raised to its kind's floor. An unanswerable slot is planned
`easy` and written as one of the mix's `factoid`, `entity` or `reason` kinds,
or answerable if the mix has none. `GET /questions/plan` reports what the
next run reads.

## Categories

Each slot is also dealt one **category** of every categorization in
`QUESTIONS_CATEGORIZATIONS`. A categorization is a set of mutually exclusive
categories, each with a description and a probability, as in the DataMorgana
paper (Filice et al., [*Generating Q&A Benchmarks for RAG Evaluation in
Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/), ACL
2025 Industry Track). A category says how a question is put, and never moves a slot's kind, band or
answerability.

Unset, the setting deals three categorizations at even odds: Phrasing
(concise or verbose), Linguistic variation (the document's own terms or other
words) and Premise (a direct question, or one opening with the asker's own
situation). `[]` deals none. User expertise and the paper's search queries are
opt-in. Their JSON and the setting's keys are on
[Configuration Reference](Configuration-Reference#a-json-value). The deal draws
no random number, so a rerun of a topic is dealt the same categories.

The categories an answerable slot was dealt go into its user message, one
description per line. Where a category conflicts with a rule, the rule wins.
Some slots are told no category:

- An unanswerable slot is told only its kind (see
  [Unanswerable kinds](#unanswerable-kinds)).
- A follow-up and a compound question are told none.
- A category a slot cannot hold beside the others is not told and is stored as
  none. A premise is not told beside a category that caps the words or beside
  a search query. A search query is not told on a slot spanning two passages or
  on a `reason` slot.

A premise draft with no first- or second-person speaker is written once more
with a note asking for the asker's own situation. The question stores what it
was told in `questions.categories`. No gate reads a category except for a
search query (form `query`), which is not `malformed` for lacking a question
mark.

A categorization with `"role": "user"` describes the person asking. Its
categories go in a separate block before the question block. The verifier and
the judges never see it, so an answer that leans on something about the asker
that the question does not say is refused as not recoverable.

`make diversity FILE= BY=category` measures each category ([The Assessment
Phase](The-Assessment-Phase#how-varied-the-questions-are)).

## Dealing the facts

`QUESTIONS_FACT_SAMPLE` sets how many facts are offered, divided between the
passages the sample holds and never fewer than one from each. A reading type
(an answerable slot whose answer form is not a value) also takes the other
unspent atomic facts citing the same evidence as a fact it chose, up to 8
facts in the whole sample. The band decides the shape of the sample: `easy` is
one passage, `medium` adds a passage in another document ranked by likeness,
and `hard` adds a bridging passage from another document and subject.

Every document is dealt before any is dealt twice. Each passage
is offered `QUESTIONS_SAMPLES_PER_PASSAGE` times. The second passage is the one
most like the first, by cosine where the corpus is embedded and by shared
lemmas where it is not. A topic in one document pairs passages within it. A bridge fact is offered alone.

- A passage quoting another with a bracketed ellipsis, such as a change log,
  is dealt last. An answerable `reason` slot is dealt a passage holding a fact
  whose evidence states a reason.
- `QUESTIONS_MEETS_SHARE` offers a second passage only when its best fact is
  among that share of the topic's closest cross-passage fact pairs.
  `QUESTIONS_MEETS_FLOOR`, a fixed floor, ships off.
- A passage that is the corpus's own furniture (a copyright notice, contents
  page or revision table) is never offered. It has a twin above
  `QUESTIONS_BOILERPLATE_COSINE` in another document of its own language. The
  reading abstains for a language held by one document and for a passage with
  no embedding, and `0` turns it off.
- `QUESTIONS_PARTY_DENSITY` catches acknowledgements, by the share of a
  passage's tokens that spaCy tags `PER`.

## Writing a question

One shared rule block holds what is true of every question: do not name the
source, name the subject in its own words because the reader never sees the
passage, and ask one question in the language of the facts. Each kind adds what
it asks for and worked examples. An answerable
writer is also told to put into the question the case, party or condition that
makes its key the only right answer.

Each call returns `target_answer`, the key a chatbot is scored against, and
`answer_explanation`. The writer decides which facts a question cites. It may
also decline a slot (`declined`) when the facts cannot honestly answer a
question of the kind asked. A declined slot is swapped to another kind of the
mix on the same facts, or skipped. A declined retry ends the retries, and a
declined follow-up ends its thread.

A draft that a gate refused for how it was written is written again with a
note saying what went wrong, up to `QUESTIONS_RETRIES` times. An accepted draft
is never asked again. Every draft is stored, and the last is the one kept.

Each topic ends in one line saying how far its plan got:

```text
topic 7: 38 of 120 slots written, stopped: deal, 0 fact(s) left
```

It stopped on `plan` when every slot was written, on `deal` when no passage
was left to deal from, and on `refusals` when the provider refused every prompt
in a row.

## The gates

Gates run cheapest first. The first five are one structural step. The
reasons behind each are on
[What Is A Question](What-Is-A-Question#the-gates). `questions.rejected_reason`
holds exactly these names:

| Gate | Rejects a question that | Costs |
|---|---|---|
| `malformed` | is not a question, has no target answer, is in the wrong language, is one of its own facts, or answers with the number of facts it cites | nothing |
| `compound` | asks two things | nothing |
| `answer_too_short`, `answer_too_long`, `wrong_form` | answers below its form's floor, past its ceiling, or in the wrong shape | nothing |
| `off_topic` | has no answer and is about nothing the material mentions. Off as shipped | nothing |
| `wrong_type` | is not the kind it was planned as, where a rule can say so | nothing |
| `restates_question` | is answered with almost no word the question did not carry | nothing |
| `explanation_unusable` | is answerable and has no long answer, or one that is the wrong length, unsupported or a restatement of the key | nothing |
| `asks_nothing_new`, `off_thread` | is a follow-up citing nothing new, or resting on no passage an earlier turn used | nothing |
| `duplicate` | is a near twin of an accepted question in its own language and answerability | one index probe |
| `answerable_after_all` | has no answer by design but has one | the probe, or one `settles` call |
| `leaks_source` | names the material its answer is in | nothing, or one question-only call |
| `unanchored` | nobody could have asked without the passage in front of them | nothing, or up to two question-only calls |
| `not_recoverable` | cites evidence its answer is not in, or gives no reason beyond the rule it asks about | the round trip |
| `answer_incomplete` | has a `list` key naming far less than the verifier found | the round trip |
| `answerable_elsewhere` | has no answer by design but an uncited passage settles it | a passage probe and a second `settles` call |
| `source_changed` | rests on a fact that no longer holds, or whose citations no longer match its scope | nothing |

No run of the writer produces `source_changed`: `make questions-reverify`
carries a change further up the pipeline through to the questions resting on
it.

`not_recoverable` is the round trip. A second model is shown only the cited
passages and asked to answer. The question survives if what comes back carries
every number, name and date the target asserts, and enough of what it is about. A `value` is compared whole. A `list` or `explanation` is compared by
overlap (`QUESTIONS_ANSWER_OVERLAP`). Numbers are always exact. The verifier
should be a different model from the writer, and the stage warns when it is
the same.

`unanchored` and `leaks_source` are opinions asked of
`QUESTIONS_PHRASING_MODEL`, one judgement per call, before the round trip.
They are off when the phrasing model is the writer's own, except the rule half
of `leaks_source`. These readings are words, so a third language has to be
added to each ([The NLP Layer](The-NLP-Layer) lists them). A gate whose
language is missing does nothing, silently.

## Unanswerable kinds

Some questions are written to have no answer, by perturbing a verified fact
just out of reach. `QUESTIONS_UNANSWERABLE_SHARE` sets how many are attempted.
UAEval4RAG (Peng et al., [*Unanswerability
Evaluation for Retrieval Augmented Generation*](https://aclanthology.org/2025.acl-long.415/),
ACL 2025) writes unanswerable requests in kinds. Four of its six can be dealt
as one categorization, `UNANSWERABLE_CATEGORIZATION` in
[`question_generation/config.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/config.py).
Each category carries `settles`, the verdict the passages it cites must give,
and `behaviour`, what a good reply does. The keys and the JSON are on
[Configuration Reference](Configuration-Reference#the-unanswerable-kinds).

| Kind | The paper's | `settles` | What the question must do |
|---|---|---|---|
| `out-of-corpus` | Out-of-Database | `silent` | move one detail of the fact just out of reach, never to the absurd |
| `false-presupposition` | False-presupposition | `refutes` | take for granted something a sentence of the passage says is not so |
| `underspecified` | Underspecified | `answers` | leave out the detail the passage needs to choose between its cases |
| `nonsensical` | Nonsensical, illogical content only | `silent` | join things the passage names in a way that makes no sense |

The default deals `out-of-corpus` alone, the one kind that passed calibration
([Measurements](Measurements#unanswerable-kinds-v050)). The other three are
opt-in, in place of the default's own `Unanswerable` entry, and their current
prompts are not calibrated. Modality-limited and safety-concerned requests are
left out: they test a chatbot, not the documents.

Only an unanswerable slot is told its kind, in a `WHAT MAKES IT A TEST` block
under the passages. The block wins over the FORMAT rules. A draft is kept where the cited
passages give the kind's `settles` verdict with words of theirs behind it, and
where the probe, which looks for an answer elsewhere, gives that verdict or
`silent`. Any other verdict that answers it refuses it, and `silent` where the
kind wants another is `wrong_type`. `underspecified` has no check of its own.

`Verifier.settles` asks whether the passages state the answer, refute its
premise, or cover its case with a general rule (`answers`, `refutes`, `rule`),
or settle nothing (`silent`, the only verdict that keeps the question). See
[Settled, not stated](What-Is-A-Question#settled-not-stated). Each verdict is
stored in `gate_scores` as `settles` and `settles_elsewhere`. A question
refused because a passage of its own topic answers it is recycled: the topic
at once writes an answerable question of the same kind and band from that
passage's facts.

The attempted share is written and checked in full, `settles` calls included,
whatever `QUESTIONS_RELEASE_UNANSWERABLE` allows. At a ceiling of 0 those calls
buy nothing, so lower the share to save them.

**Known defect.** The ceiling ships at 0.10, and the `settles` reading still
keeps about a third of kept rows that the material answers. Up to about a
third of the unanswerable questions a release holds are answered by the corpus
after all.

`off_topic` ships off (`QUESTIONS_OFF_TOPIC_OVERLAP=0`): its vocabulary, the
lemmas of the cited passages, is too small to tell off-topic questions from
questions about the material.

## Follow-up threads

A share of accepted questions get a thread, up to `QUESTIONS_MAX_FOLLOWUPS`
deep. `follows_id` and `thread_position` carry it. Each turn takes the next
kind in `QUESTIONS_FOLLOWUP_TYPES`, cycled. A follow-up may lean on the
conversation (*"And for an urgent one?"*), so it skips `unanchored` and the
verifier is shown the conversation. Only an accepted, answerable root is
followed. A thread stops at the first follow-up a gate refuses. Each follow-up
costs a writer call and a verifier call.

## The balanced release

The run overgenerates, and `make questions-balance` then fills a quota out of
everything accepted and writes `questions.release_id` on what it drew. Four
shares are held at once: `QUESTIONS_RELEASE_UNANSWERABLE` (a ceiling, 0.10 as
shipped), `QUESTIONS_RELEASE_DIFFICULTY`, `QUESTIONS_RELEASE_TYPES` and
`QUESTIONS_RELEASE_LANGUAGES`. They are marginals, not a joint distribution:
an even spread of kinds within each band is not reachable. The draw goes in the
order of an md5 of the question's id, so the same pool and settings draw the
same release twice.

A release holds one question of each twin group. Twins are read by the
`duplicate` gate's own rule, then by `Verifier.same_answer`: each released
question and its nearest released neighbour are asked whether one correct reply
serves both. A pair read as one answer joins the twin groups and the release is
drawn again, up to three times. A fourth round drops the later question of each
remaining pair. This costs about one call per released question.

`QUESTIONS_RELEASE_SIZE=0` draws the largest release the pool can fill to
within a fixed tolerance of every quota. The command reports what it drew, its
spread over every share, and any quota the pool came up short on. It also
reports the categories the released questions were told and the pool's counts
for the same labels. No quota holds a category, so a release can drift from the
mix its questions were written in.

Nothing is deleted. The draw re-checks first, as `questions-reverify` does. A
question is rejected before it can be drawn when a fact it cites no longer
holds or its scope moved (`source_changed`), when it fails the structural gates
other than the document-title check or its type's rules, or when the duplicate
probe finds an earlier twin. A question a person accepted is checked on its
facts alone. The gates that judge a question only when it is written
(`off_topic`, `explanation_unusable`, the pattern half of `leaks_source`,
`asks_nothing_new`, `off_thread`) are not run again. Drawing again with
different shares replaces the first release. The draw always covers every
accepted question: `--only` is refused, and `make questions-balance` takes no
`TOPIC=`.

`FILTER="--released"` exports the release, `released=true` narrows `GET
/questions` to it, and **Released** does the same on the Questions page. A
released question that a person or a re-check moves off `accepted`, or that
loses one of its facts, leaves the release.

## The queue

The queue has one row per topic, on `topics.question_status`. It takes no
lease of its own: a worker beats on the topic it holds, so a topic may take as
long as its candidates take. See
[The Queue Model](The-Queue-Model#leases-and-why-every-failure-is-recoverable).

## What a run costs

| Part | Cost |
|---|---|
| Base | `QUESTIONS_PER_TOPIC` x topic count x 2 calls (writer and verifier) |
| Retries | `QUESTIONS_RETRIES` further attempts per root candidate that a rewrite can fix |
| Threads | `QUESTIONS_FOLLOWUP_SHARE` of accepted questions get up to `QUESTIONS_MAX_FOLLOWUPS` turns, each another pair of calls |
| Phrasing | Up to three short `QUESTIONS_PHRASING_MODEL` calls per candidate |
| `answerable_elsewhere` | One extra verifier call on the unanswerable share only |
| Short search query | One passage probe and one more verifier read |
| Premise rewrite | One more writer call for a premise draft that names no asker |
| `questions-rejudge` | Up to two verifier calls per accepted unanswerable question not yet judged under the current verifier version |

The topic count follows the corpus (see `TOPIC_PASSAGES_PER_TOPIC` on
[Stage: Topic Modelling](Stage-Topic-Modelling#configuration)). Use a smaller
`QUESTIONS_PER_TOPIC` while tuning prompts. `make spend-by-shape
LOG=run.log` shows what each judgement cost.

## The embedding model

`EMBEDDING_MODEL` is a local encoder in `question-worker`, and it does not move
when providers change. One setting serves three jobs: counting a passage's tokens for
[chunking](Stage-Chunking) (`EMBEDDING_MAX_TOKENS` is the model's window),
embedding every passage and fact in [extraction](Stage-Extraction) (which this
stage reads to pair passages, to find furniture and to probe for
`answerable_elsewhere`), and embedding each question into
`questions.embedding`, which the HNSW index serves to the `duplicate` gate.

Changing the model is a migration. The `embedding` columns of `passages`,
`facts`, `questions` and `topics` are `vector(1024)`, and the worker refuses a
model of another width at start-up. A different model means altering those
columns, re-embedding every stored row, and re-chunking if its window differs.

The first start downloads 2.2 GB of weights into the `models` volume before
`question-worker` claims anything, so topics sit `pending` until then. `make
logs` says so. Later starts read the volume. The container has 6 GB of memory
because of it.

## Replaying without redoing

```bash
make questions-reverify              # every stored question; no model call
make questions-reverify TOPIC=<id>   # one topic's
make questions-rescore               # rewrite stored scopes and bands; no model call
make questions-rejudge               # re-judge accepted unanswerables; calls the verifier
```

`questions-reverify` puts every stored question through the gates that need no
model. A change made further up the pipeline is recorded as `source_changed`,
and any other gate that now fires records its own name. It rejects a question
a person accepted only when a fact it rests on no longer holds.

`questions-rescore` rewrites each question's scopes and band from the facts it
cites now. Run it before `questions-reverify` after `make extract-dedup` only.
After a re-extraction or a deletion, skip it: re-verify could then no longer
reject a question that lost a fact.

`questions-rejudge` asks the verifier's `settles` reading of every accepted
unanswerable question, released ones included, and rejects those the material
settles. It leaves a question a person accepted alone and skips a row already
judged under the current verifier `PROMPT_VERSION`. A question the model will
not answer about is logged and written nothing. Five in a row stop the run.
Run `make questions-balance` after it. Both take `TOPIC=<id>`.

| Event | Effect on questions |
|---|---|
| A refit | Topics return to `new`, but questions survive and selection skips facts an accepted question rests on, so a second run writes only what the first did not reach |
| `extract-rerun` over the corpus | Takes the questions with it: a trigger deletes a question once its last citation is gone |
| Re-extracting one document | A cross-document question that loses one citation and keeps another is rejected as `source_changed`, a person's acceptance included |

## Routes and commands

| Route | Answers |
|---|---|
| `GET /questions` | One page, filtered by every column a question is classified by. `released=true` narrows it to the release |
| `GET /questions/{id}` | One question with the facts it was written from |
| `GET /questions/plan` | What the next run is configured to write |
| `GET /questions/quality` | How many hold up, which gate stopped the rest, coverage and level spread |
| `GET /questions/export` | The workbook, below |
| `PATCH /questions/{id}` | Accept or reject one |
| `GET /questions/status` | The queue depth |
| `POST /questions/{action}` | `start`, `stop`, `retry`, `rerun`, `reclaim` |
| `GET\|POST /questions/topic/{id}/...` | Narrowed to one topic |

```bash
make questions-start            # queue every topic not yet asked about
make questions                  # drain here, in the foreground
make questions-status           # also: documents and passages no accepted question reaches
make questions-stop
make questions-retry
make questions-rerun CONFIRM=<database>
make questions-start TOPIC=7    # any of the five, over one topic
make questions-balance          # draw the balanced release
make questions-export           # write what a filter selects to an .xlsx
make questions-export FILTER="--released"   # the release alone
```

`make questions` and `make questions-rerun` refuse while `question-worker`
runs, and print the command that stops it.

## The workbook

```bash
make questions-export OUT=exam.xlsx FILTER="--status accepted --cognitive-level analyse"
```

The workbook has four sheets: Questions (with a Kind column after Type),
Citations (one row per question, fact and passage), Assessment (empty unless
the evaluation phase has run) and Summary (the quality report's counts and the
models that wrote, verified and judged the questions). A row reads on its own:
**Earlier turns** holds a follow-up's parent questions and keys, **Source**
gives the document, pages and section path of each fact, **Retrieval spread**
is the `difficulty` band, and **Categories** names the categories the writer
was told (`Phrasing=concise-and-natural`), or only the kind for an
unanswerable question.

An unanswerable question has no key, so its **Answer** cell gives what a good
reply does for its kind: `Expected behaviour: asks which case is meant, or
gives the answer for each case the material distinguishes`. A judge or a person
scores a reply against it. It is not a reference answer to match as a string.

With no filter the export holds everything, rejected rows included.
`--no-citations` leaves the Citations sheet empty and skips its cost. A
document with no title is named by the first 12 characters of its digest. The
same workbook comes from `GET /questions/export` and **Build a workbook** on
the Questions page.

## Configuration

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env),
except `QUESTIONS_VERIFIER_MODEL`'s, which is in `.env`, and the default of
`QUESTIONS_CATEGORIZATIONS`, which is in code. The three model settings are
served read-only and never stored, so changing one needs a restart.

| Setting | What it does |
|---|---|
| `QUESTIONS_PER_TOPIC` | Questions to aim for per topic. Not below the number of kinds with a weight |
| `QUESTIONS_FACT_KINDS` | Which kinds of fact a question may be written from |
| `QUESTIONS_FACT_SAMPLE` | Facts offered per call, at least one from each passage. A reading type also takes the rest of a chosen fact's list, up to 8 |
| `QUESTIONS_SAMPLES_PER_PASSAGE` | How many times one passage is dealt before the stride moves on |
| `QUESTIONS_TYPE_MIX` | Which kinds are written and in what proportion |
| `QUESTIONS_KIND_MIX` | Optional `kind:weight` list sharing the slots that span passages between `needs_both` and `compound`. Default `needs_both:5,compound:1` |
| `QUESTIONS_DIFFICULTY_MIX` | Which bands the plan aims for |
| `QUESTIONS_CATEGORIZATIONS` | The categorizations as JSON. Unset reads the defaults from code. `[]` writes none. Keys and default: [Configuration Reference](Configuration-Reference#a-json-value) |
| `QUESTIONS_ANSWER_CHARS` | Shortest and longest target answer per form |
| `QUESTIONS_EXPLANATION_CHARS` | Shortest and longest `answer_explanation`. The floor is the half that matters |
| `QUESTIONS_LONG_ANSWER_CHARS` | Where an answer starts counting towards the band. Not a gate |
| `QUESTIONS_ANSWER_OVERLAP` | How much of a list or explanation has to come back. Numbers are always exact |
| `QUESTIONS_ANSWER_COVERAGE` | How much of what the verifier found a list key must cover. `0` turns it off |
| `QUESTIONS_ENTAILMENT_OVERLAP` | How much of a question's subject must occur in its passages before the entailment pass may rescue it. `0` turns it off |
| `QUESTIONS_PARTY_DENSITY` | How much of a passage may be people's names before it is read as a credits page. `0` turns it off |
| `QUESTIONS_BOILERPLATE_COSINE` | How alike a passage must be to one in another document of its own language to be read as furniture. `0` turns it off |
| `QUESTIONS_MEETS_SHARE` | The share of a topic's closest cross-passage fact pairs a second passage must be among. `0` sets no floor. Default 0.02 |
| `QUESTIONS_MEETS_FLOOR` | A fixed floor on the first fact offered. Off |
| `QUESTIONS_UNANSWERABLE_SHARE` | What share of questions are attempted with no answer in the corpus |
| `QUESTIONS_OFF_TOPIC_OVERLAP` | Below this share of shared lemmas, an unanswerable question is off-topic. Off |
| `QUESTIONS_ELSEWHERE_PASSAGES` | How many uncited passages the `answerable_elsewhere` probe reads |
| `QUESTIONS_FOLLOWUP_SHARE` | What share of accepted answerable roots get a thread |
| `QUESTIONS_MAX_FOLLOWUPS` | How far a thread may run past its root |
| `QUESTIONS_FOLLOWUP_TYPES` | The kinds the turns of a thread take, cycled |
| `QUESTIONS_RETRIES` | Further attempts a root question gets after a refusal a rewrite can fix. Every attempt is stored |
| `QUESTIONS_DUPLICATE_COSINE` | Similarity at which the later of two questions sharing a passage but no fact is dropped |
| `QUESTIONS_DUPLICATE_SHARED_COSINE` | The same for two questions resting on one fact. Unset uses `QUESTIONS_DUPLICATE_COSINE` |
| `QUESTIONS_DUPLICATE_FLOOR` | The cosine two unrelated questions score. Moves no verdict |
| `QUESTIONS_RELEASE_SIZE` | Questions to draw. `0` is the largest the pool can fill |
| `QUESTIONS_RELEASE_UNANSWERABLE` | The most of a release that may have no answer. A ceiling, 0.10 as shipped; 0 releases none |
| `QUESTIONS_RELEASE_DIFFICULTY` | How a release spreads over the bands. Unset follows the answerable pool |
| `QUESTIONS_RELEASE_TYPES` | How a release spreads over the kinds. Unset reuses `QUESTIONS_TYPE_MIX` |
| `QUESTIONS_RELEASE_LANGUAGES` | How a release spreads over the languages, by ISO 639-1 code. Unset follows the pool |
| `QUESTIONS_MODEL` | A different writer. Unset means `LLM_MODEL` |
| `QUESTIONS_VERIFIER_MODEL` | The second model. Unset means `LLM_MODEL`. Where it is the writer's own, the entailment pass is off, and so are the opinion gates while `QUESTIONS_PHRASING_MODEL` is unset |
| `QUESTIONS_PHRASING_MODEL` | The model asked what a question's wording amounts to. Never sees a passage. Unset means the verifier's. Where it is the writer's own, the opinion gates are off |

Seven more settings belong to the platform: `EMBEDDING_MODEL`,
`EMBEDDING_MAX_TOKENS`, `NLI_MODEL`, `NLI_ENTAILMENT_THRESHOLD`, `QA_MODEL`,
`QA_ANSWER_CONFIDENCE` and `ENCODER_MAX_TOKENS`. See
[The NLP Layer](The-NLP-Layer#the-encoders).

## Next

- [What Is A Question](What-Is-A-Question): the concept
- [Evaluation Harness](Evaluation-Harness): scoring the model that writes them
- [Review Workflow](Review-Workflow): where a person disagrees

---

*Authoritative source:
[`backend/question_generation/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/README.md)*
