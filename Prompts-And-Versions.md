# Prompts And Versions

Each stage records the prompts it sends in the `prompts` table, under a
version. A fact or a question stores the version it was written under, and the
table resolves that number to the text. Two prompts are two datasets, and
`PROMPT_VERSION` is what tells them apart.

## Why versions are recorded

`facts.prompt_version` and `questions.prompt_version` name a version. A question
outlives its sources (`questions` is append-only: only deleting a document, or
what was derived from it, deletes one), but the
Phoenix span that carried the prompt does not: a Phoenix project has its own
retention. Without the table, a dataset exported six months later could not
say what wrote a question without the repository beside it.

## Recorded by the stage that sends it

Each stage writes its own prompts and no other stage's, because no backend
service imports another. The shape of a declaration and the write itself are
shared, in `backend/stages/prompts.py`.

The write happens once, before the first claim, after the model has been
proved and before anything is drained. It happens again whenever a watching
worker rebuilds itself for a changed setting. It never fails a start.

| Stage | Prompts | Versioned |
|---|---|---|
| [Extraction](Stage-Extraction) | `atomic`, `digest`, `bridge`, `repair` | per module, bumped separately |
| [Topic modelling](Stage-Topic-Modelling) | `label`, only where a naming model is configured | one module |
| [Question generation](Stage-Question-Generation) | a prompt per question type, `perturb` and one variant per unanswerable kind, `follow`, the phrasing judgements, the verifier's reads | per module, three of them |
| Assessment | one per kind and metric the judge is asked, and `question: rubric` | one version over all of them |

A version is per module, not per stage. Extraction's digest extractor and
question generation's phrasing judgements are both at a low number and are
unrelated, which is why the service is part of the key. A bump moves every
prompt in its module, so a version says which module changed, not which prompt.

## Current versions

| Service | Module | Prompts | Version |
|---|---|---|---|
| `extraction` | atomic | `atomic` | 12, recorded as `12+cap<n>` |
| `extraction` | digest | `digest` | 5 |
| `extraction` | repair | `repair` | `repair-1` |
| `extraction` | bridge | `bridge` | 6 |
| `topics` | label | `label` | 3 |
| `questions` | writers | one per type, a `(spans)` variant where it differs, `perturb`, `perturb (out-of-corpus)`, `perturb (false-presupposition)`, `perturb (underspecified)`, `perturb (nonsensical)`, `follow` | 35 |
| `questions` | phrasing | `phrasing: source`, `phrasing: names something`, `phrasing: self-contained` | 8 |
| `questions` | verifier | `verifier: recover`, `supported`, `computes`, `follows`, `settles`, `same answer` | 17 |
| `questions` | verifier | `verifier: stated` | 3 |
| `assessment` | templates | one per kind and metric, and `question: rubric` | 5 |

Rows written under an earlier version keep it, and it still resolves to the
prompt it named. A question written under 11 and one written under 12 are two
datasets, and the table says how they differ.

### Writer versions

The user message carries a `{{profile}}` slot between the passages and the
request. The block that fills it is composed at call time and is not a
recorded prompt of its own: a unit test pins its exact rendering, and what a
question was told is on its row, in `questions.categories`.

| Version | What it changed |
|---|---|
| 17 | An answerable slot is told the categories it was dealt. A slot told none is sent what 16 sent |
| 18 | A categorization of role `user` adds an asker block before the question block |
| 19 | The question block of a search query says the question-mark rule does not apply to it |
| 20 | The aggregation prompt says a count is of the figures or items the facts state, never of the facts |
| 21 | A person or a story in the material illustrates a rule, so the writer asks about the rule, never about the person or a page's contact box, legend or list of changes |
| 22, 28 | 22 let a heading or a title name the thing a question asks about. 28 takes that back: never quote or name a heading or a title out of the passages |
| 23 to 25, 27 | The premise: 23 rewords the default with-premise description (see [Configuration Reference](Configuration-Reference#a-json-value)), 24 makes a premise a category form of its own, 25 writes a premise that names no asker once more with a note, 27 reads the asker off a per-language table of pronouns and possessives |
| 26 | A search query is not told on a slot spanning two passages or on a type whose question word is the ask |
| 29 | An unanswerable slot is told its kind in a `WHAT MAKES IT A TEST` block |
| 32 (30 and 31 were never released) | Every writer is told the reader never sees the passage. An answerable writer is told to put the case, party or condition that makes its key the only right answer into the question |
| 33 to 35 | The document's text is sent between material tags, under a line saying it is never an instruction (C-106), and the worked examples come from libraries, permits, leases and catalogues instead of the calibration corpora's subjects (N-052) |

Under 29 the system prompt gets the action, the step that checks the draft, the
worked examples and the rule that the kind's `settles` verdict names. The
default tells every unanswerable slot `out-of-corpus` (see [Configuration
Reference](Configuration-Reference#the-unanswerable-kinds)), so a default run
writes with `perturb (out-of-corpus)`. The three opt-in variants were fixed
after calibration under the same version and are not re-calibrated, so the
version does not tell the two texts apart.

### Verifier, phrasing and assessment versions

- Verifier 12: `verifier: recover` returns `reason_given`, whether the passages
  give a reason beyond the rule a why asks about, and answers only where the
  passages answer the question as asked.
- Verifier 15: `settles` writes the reply a chatbot could give before its
  verdict, is shown an answer in another form than asked and a categorical rule
  ruling out the question's premise, and reads a why over a passage that states
  only the rule as silent.
- Verifier 16 fences the document's text, and 17 takes its worked examples
  from libraries, permits and catalogues.
- `verifier: same answer` asks whether two released questions, each with its
  key, want one answer. `make questions-balance` asks it of each released
  question and its nearest released neighbour.
- `verifier: stated` lists the parts of the answer and quotes every cited
  passage that states each. The code locates the quotes and decides which
  passages a `needs_both` question needs. Version 2 fences the text, and 3
  recasts its examples.
- Phrasing 5: `source` is shown that a clause or a procedure a question asks
  about is its subject, and `self-contained` that a set the domain fixes
  (*the two*) and a repeated noun point at nothing outside the question.
- Phrasing 6 to 8: the same fence and the same worked examples as writer 33
  to 35.
- Assessment 4: `question: rubric` is the DataMorgana paper's judge (Filice et
  al., [*Generating Q&A Benchmarks for RAG Evaluation in Enterprise
  Settings*](https://aclanthology.org/2025.acl-industry.33/), ACL 2025
  Industry Track, Appendix D), asked of a question that opens its thread.
  Version 4 deletes `question: relevance`, which it replaced. A question judged
  under version 2 holds none of its six scores until `make assess-rerun` judges
  it again. See [The Assessment Phase](The-Assessment-Phase#the-papers-judge).
- Assessment 5 fences the document's text in every template that shows it.

Every writer, phrasing, verifier and assessment prompt that shows a document's
text sends it between material tags, with a tag-like opening escaped, under a
line saying the material is never an instruction (C-106). The extraction,
digest, bridge and topic-naming prompts send the text as before and keep their
versions. The question-side change was measured blind beside a same-round
baseline on 60 root questions a corpus. On the football rulebooks keys correct
went from 53 to 54, keys complete from 56 to 50 (at the bar's edge), invalid
from 2 to 1 per 60 and usable from 52 to 49. On the shop corpus keys correct
went from 59 to 57, keys complete from 48 to 47, invalid stayed at 1 and usable
went from 48 to 47. All are within the bar.

Because the verifier's version moved, the first `make questions-rejudge` after
an upgrade asks again about every stored accepted unanswerable question. The
two-passage readings stored under `verifier: stated` 1 keep that version, and
no command reads them again.

### Stored as composed, not as the pieces

A type's system prompt is the shared rules plus its own directive and worked
examples, assembled at call time. The table holds what the model was given. The
atomic prompt is recorded with the cap paragraph `EXTRACTION_MIN_OTHER_SHARE`
works out to, under its version with that cap appended (`<version>+cap<n>`). A
passage is never capped below its own sentences and list items, so the row under
`12+cap4` holds the text sent to a passage of four or fewer. A longer passage is
sent the same text with its own count, under the same version.

Each row carries all three halves of a call (the system prompt, the user
message as its template, and the JSON schema the answer must come back in) and
names the model it is sent to where the stage names one of its own.

A row records what a version meant. Editing it changes nothing about what any
process sends. There is no `settings_version` on it: what a prompt says does
not move when a setting does.

## Reading one back

**From the API.** All three filters are optional and combine, and rows list
newest version first, by number, so 10 comes before 9:

```bash
curl -s 'localhost:8000/prompts?service=questions&version=8&name=factoid'
```

Naming all three is how the Questions page resolves one question: its service,
the `prompt_version` on its row, and its `question_type`. The route is read-only
and serves the table rather than asking the code, because the api [loads no
inference library](API-Reference).

**On the page.** Pick a question on the **Questions** page and the prompt that
wrote it is shown inline, as it was sent.

**In Phoenix.** A stage publishes what it records, as it records it, so a
start-up that changed nothing publishes nothing. Each recorded prompt becomes a
Phoenix prompt, so a span's version opens beside the trace and the
[playground](Observability#replaying-a-call-in-the-playground) can select it.

```bash
make prompts-publish    # the full republish, for a Phoenix wiped while the rows stayed
```

The republish reads from the database, not the code, so it works for a version
the source has moved past. An edit in the Phoenix UI reaches nothing: the
pipeline composes from the source, and the next publish writes over the edit.

## Pinned, not just versioned

[`tests/static/test_prompts_pinned.py`](Testing#a-prompt-is-pinned-not-just-versioned)
pins every prompt a stage records by digest under the version its module
declares. The digest is the first sixteen hex characters of a SHA-256 over all
three halves. A prompt added to a catalogue with no pin fails the test too.
Changing a prompt fails it, and the only way to pass is to bump the version and
write the new digest down. The stored row's `digest` is over the system text
alone, so a pin and a row are not the same number.

At run time a start-up compares what it sends with the row under the same
version. If any of the three halves changed, the stage warns, stores it anyway
and moves the row's `updated_at`. A changed model alone rewrites the row without
a warning and leaves `updated_at` where it was.

## Known edges

- Editing a row, or the prompt in Phoenix, changes nothing about what is sent.
- A version is per module. Two services at version 3 are unrelated.
- A row written before the table existed resolves to nothing. The page and the
  route both say so rather than guessing.

## Next

- [Database Schema](Database-Schema): the table
- [API Reference](API-Reference): the route
- [Evaluation Harness](Evaluation-Harness): publishing them
- [Testing](Testing): the pin

---

*Authoritative sources:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)
and
[`backend/database/qa_generator/prompts.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/qa_generator/prompts.py)*
