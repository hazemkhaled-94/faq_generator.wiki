# Prompts And Versions

**Two prompts are two datasets.** That is what `PROMPT_VERSION` is for, and
this page is how a version stops being a number nobody can resolve.

---

## The problem

`facts.prompt_version` and `questions.prompt_version` name a version, and
until the `prompts` table nothing in the deployment resolved one.

A row lives for ever — `questions` is append-only and never hard-deleted —
and **the span carrying the prompt does not**: a Phoenix project has a
retention of its own. So a question written under version 5
pointed at a prompt that existed only in a git commit, and a dataset
exported six months later could not say what wrote it without the
repository beside it.

---

## Recorded by the stage that sends it

Each stage writes its **own** prompts and no other stage's, because no
backend service imports another. What is shared is the shape of a
declaration and the write itself, in `backend/stages/prompts.py`.

It happens **once, before the first claim** — after the model has been
proved and before anything is drained, so a deployment that cannot work
leaves no record of prompts it never sent — and again whenever a watching
worker rebuilds itself for a changed setting. It never fails a start.

| Stage | Prompts | Versioned |
|---|---|---|
| [Extraction](Stage-Extraction) | `atomic`, `digest`, `bridge` | per module — three decisions, bumped separately |
| [Topic modelling](Stage-Topic-Modelling) | `label`, recorded only where a naming model is configured | one module |
| [Question generation](Stage-Question-Generation) | a prompt per question type, `perturb` and, since v0.5.0, one `perturb` variant per unanswerable kind, `follow`, the phrasing judgements, the verifier's six | per module, three of them |
| Assessment | one per kind and metric the judge is asked, and since v0.4.2 `question: rubric`, one prompt returning six metrics | one version over all of them, and over which metrics a kind is judged on |

A version is **per module, not per stage**: extraction's digest extractor
and question generation's phrasing judgements are both at version 4 and are
unrelated, which is why the service is part of the key.

### The versions as of v0.3.0

| Service | Module | Prompts | Version | Changed in v0.3.0 |
|---|---|---|---|---|
| `extraction` | atomic | `atomic` | **12**, recorded as `12+cap<n>` | The fact unit is the smallest statement true read alone; a rule keeps its conditions, its exception and the set an *only* closes; the heading trail is named as the situation a rule holds in; a list's lead-in is restated in each item and cited, unless it closes the list (*the only exceptions are*), which is then one fact; *should* stays *should*; claims about the document itself are left out |
| `extraction` | digest | `digest` | **5** | The summary states what the excerpt establishes and opens on its subject, never on "the excerpt"; it keeps the strength of what the excerpt says, so *should* stays *should* and *may* stays *may* |
| `extraction` | repair | `repair` | **repair-1** (v0.3.10) | New: the statements the checker refused as carrying more than one claim go back once per passage, to be written one claim each, repeating the shared subject and condition |
| `extraction` | bridge | `bridge` | **6** (v0.3.16; was 5) | The right example is a claim one excerpt changes by defining what the other's rule applies to; two facts side by side ("both A and B", "stated separately") is the wrong one |
| `topics` | label | `label` | **3** (v0.4.4; was 2) | All of a language's topics are named in one call, with distinct names that leave out the domain they share and spell every word as the excerpts do. Under 3 the model flags a topic with no subject in a `no_subject` field instead of answering `Mixed`, so a refusal in any language is stored as no name |
| `questions` | writers | one per type, a `(spans)` variant where it differs, `perturb`, since v0.5.0 `perturb (out-of-corpus)`, `perturb (false-presupposition)`, `perturb (underspecified)` and `perturb (nonsensical)`, `follow` | **32** (v0.5.2; was 29) | 17 tells an answerable slot the categories it was dealt, 18 adds the asker block and 19 the search-query line, below; a slot told no category is sent what 16 sent. 20 to 28 are v0.4.3's, below: the count rule, people and stories, the premise and the search queries. 29 tells the unanswerable writer its kind, below; only `perturb`'s digest moved, and the four kinds' variants are new. 32 tells every writer the reader never sees the passage, and an answerable writer to put the case that makes its key the only answer into the question, below |
| `questions` | phrasing | `phrasing: source`, `phrasing: names something`, `phrasing: self-contained` | **5** (v0.5.2; was 4) | `source` is shown that a clause or a procedure a question asks about is its subject. Under 5 `self-contained` is shown that a set the domain fixes (*the two*) and a repeated noun point at nothing outside the question |
| `questions` | verifier | `verifier: recover`, `verifier: supported`, `verifier: computes`, `verifier: follows`, `verifier: settles`, `verifier: same answer` | **15** (v0.5.2; was 12) | `settles`' role no longer says the question was written to have no answer; it writes the reply a chatbot could give before its verdict, and is shown an answer in another form than asked and a categorical rule ruling out the question's premise (6). Under 12 `recover` also says whether the passages give a reason beyond the rule a why asks about, and answers only where they answer the question as it is asked; only `recover`'s digest moved. Under 15 `settles` reads a why-question over a passage that states only the rule as silent, below |
| `questions` | verifier | `verifier: stated` | **1** (v0.3.35) | new: lists the parts of the answer and quotes every cited passage that states each; the code locates the quotes and decides which passages a `needs_both` question needs |
| `assessment` | templates | one per kind and metric, and `question: rubric` | **4** (v0.4.2; was 2) | `question: rubric`, new in 3 and below, is added; 4 deletes `question: relevance`, which it replaced. The other templates' digests are unchanged |

A bump moves **every** prompt in its module, so a version says which module
changed, not which prompt in it. Questions moved three times in this
release (13, 14 and 15) and verifier twice (4 and 5); only the last of each
was ever run, and the earlier ones are recorded under the pins of the
commits that made them.

Under verifier 5, `same answer` asks whether two released questions, each
with its key, want one answer; `make questions-balance` asks it of each
released question and its nearest released neighbour. See
[Stage: Question Generation](Stage-Question-Generation).

Under assessment template version 3, `question: rubric` is the DataMorgana
paper's judge (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track, Appendix D): its prompt in its own words and with
its own examples, laid out under the six section headings every prompt here
carries, asked of a question that opens its thread. Version 4 deletes
`question: relevance`, which the paper's judge replaced. A question judged
under version 2 holds none of its six scores until `make assess-rerun`
judges it again. See
[The Assessment Phase](The-Assessment-Phase#the-papers-judge).

Under writer prompt version 17 the user message carries a `{{profile}}` slot
between the passages and the request. A slot dealt the paper's categories
fills it with the block
[Stage: Question Generation](Stage-Question-Generation#categories) shows; a
slot told none leaves it empty, so it is sent exactly what version 16 sent.
The block is filled in at call time and is not a recorded prompt of its
own: a unit test pins its exact rendering, and what a question was told is
on its row, in `questions.categories`. Every writer entry moves to 17; those
whose user message gained the slot change digest, the rest keep theirs.

Under version 18 a categorization of role `user` fills the same slot with
an asker block before the question block. No recorded template and no
digest changes, only the version, because a question written with an asker
is another dataset.

Under version 19 the question block of a slot dealt a category of form
`query` carries one more line, saying the question-mark rule does not apply
to it. Again no recorded template or digest changes, only the version.

v0.4.3 moved the writer from 19 to 28. A question written under one of
these versions is another dataset from one written under the next:

- 20: the aggregation prompt says a count is of the figures or items the
  facts state, never of the facts themselves.
- 21: a person or a story in the material illustrates a rule, so the writer
  asks about the rule and never about the person, and never about a page's
  contact box, legend or list of changes.
- 22 let a heading or a title name the thing a question asks about, never
  where the answer is. 28 takes that back, with the title rule it was to ship
  with (see [Limitations And Roadmap](Limitations-And-Roadmap#tried-in-v043-and-withdrawn)),
  so the writer is told about titles what 19 told it: never to quote or name
  a heading or a title out of the passages.
- 23 to 25 and 27: the premise. 23 rewords the default with-premise
  description, which the release words as a fact of the asker's own situation
  (see [Configuration Reference](Configuration-Reference#a-json-value)); 24
  makes a premise a category form of its own, never told beside a category
  capping the question's words or beside a search query; 25 writes a first
  draft whose premise names no asker once more, with a note; 27 reads the
  asker off a per-language table of pronouns and possessives, and a premise
  joined to its question by a dash as a premise.
- 26: a search query is not told on a slot spanning two passages or on a
  type whose question word is the ask.

Under verifier version 12, `verifier: recover` returns one more field,
`reason_given`: for a question asking why or what for, whether the passages
give a reason beyond the rule asked about. A key restating the rule is no
reason, and a question for which the passages give none is refused
`not_recoverable`.
The same read answers only where the passages answer the question as it is
asked, not a narrower one. Both ride on the call every answerable question
already gets. An `asks_one` field, tried on the same read as versions 10 and
11, failed its bars and was taken out (see
[Measurements](Measurements#the-read-fields-on-300-labelled-rows)). Because
the version is the verifier module's, the first `make questions-rejudge` on an
upgraded database asks every stored accepted unanswerable question's
`settles` reading again.

v0.5.0 moved the writer from 28 to 29, for the unanswerable writer alone. A
slot dealt one of the kinds of UAEval4RAG (Peng et al., [*Unanswerability
Evaluation for Retrieval Augmented Generation*](https://aclanthology.org/2025.acl-long.415/),
ACL 2025) is told its kind's description in a `WHAT MAKES IT A TEST` block
under the passages. The block wins where a rule under FORMAT conflicts with
it, so a nonsensical question is not held to being plausible, but two rules
still hold: never name a source, and never ask about an unrelated subject.
The system prompt gets the action, the step that checks the draft, the
worked examples and the rule that the kind's `settles` verdict names:
out-of-corpus's for `silent`, false-presupposition's for `refutes` and
underspecified's for `answers`. Nonsensical shares out-of-corpus's verdict
and is given its own action, check, fact line and worked examples. A kind of
another name is written as the shipped kind of its verdict. The catalogue
records the unanswerable writer once told no kind, as `perturb`, and once
per shipped kind, as `perturb (out-of-corpus)` to `perturb (nonsensical)`,
each with its block filled with its own description. A slot told no kind is
still asked to move one detail of its fact just out of reach, as under 28.
Its digest moved because the role now fits every kind (the chatbot
"handles a question it should not simply answer"), the rule against an
absurd question moved into that step, and its user message carries the
`{{profile}}` slot a kind's block fills, left empty for it. Every other writer prompt keeps its
digest under 29. The notes a refused draft is written again with, a kind's
included, are pinned under the writer's version too, since no catalogue
entry holds them. Since v0.5.0 the default tells every unanswerable slot
`out-of-corpus` (see
[Configuration Reference](Configuration-Reference#the-unanswerable-kinds)),
so a default run writes with `perturb (out-of-corpus)`.

After link U, three of the four variants were fixed under the same version
29, and none was re-calibrated, so link U's figures describe the prompts
before the fixes and the three kinds stay opt-in. The writer stays at 29, so
the version does not tell the two texts apart: link U's rows of these kinds
were written with the earlier one, and the pins hold the fixed one. The
fixes:

- `perturb (nonsensical)` gets its own action and check: the question asks
  of a thing the material names something that cannot be so of that kind of
  thing, and the writer first checks whether it could be so. Its examples
  show a question swapping who does what and a count that fits as wrong, and
  a reason no answer fits as right. Its retry note, when the passages
  answer a draft, keeps the question senseless.
- `perturb (false-presupposition)` also checks the other way: no sentence of
  the fact, its passage or the passages beside may say that what the
  question takes for granted is so in a case they name.
- `perturb (underspecified)` asks for a value the passage gives differently
  by case, and its response may set `declined` where no sentence gives one;
  the slot is then skipped rather than written as another kind.

`perturb` and `perturb (out-of-corpus)`, which the default writes with, are
the text link U measured.

The verifier stays at 12. A draft written to a kind is read by the same
`settles` prompt every unanswerable draft already gets, so
`make questions-rejudge` asks nothing new of a row already read under 12.

v0.5.2 moved three modules. The writer went from 29 to 32: every writer is
told the reader never sees the passage, so the question names the rule,
product or procedure in its own words and never "the article" or "the
regulation", and an answerable writer is told to put the case, party or
condition that makes its key the only right answer into the question. The
verifier went from 12 to 15 for `settles`: a why-question over a passage that
states only the rule reads as silent, with a shop return and a bank standing
order as its examples. Phrasing went from 4 to 5 for `self-contained`, shown
that a definite set the domain fixes and a repeated noun point at nothing
outside. Writer 30 and 31 and verifier 13 and 14 carried a fence around the
document's text, withdrawn before release because fenced extraction narrowed
10 of 60 facts against 7: they were never released. Every other module, the
extraction's, the bridge's, `verifier: stated`'s, the assessment's and topic
naming's, keeps its released version, since its text is the released text
again. The shipping versions were measured blind beside a baseline: keys
correct 0.883 to 0.917 on the football rulebooks and 0.817 to 0.800 on the
shop corpus, keys complete 0.800 to 0.817 and 0.746 to 0.712, invalid rows 1
to 0 and 1 to 1 per 60, all within the bar; usable fell by 0.050 on each,
which the bar reports and does not decide on. Because the verifier's version
moved, the first `make questions-rejudge` after the upgrade asks again about
every stored accepted unanswerable question.

The pins show which prompts moved: the digests of the unchanged ones are the
same under the new version.

Rows written before the upgrade keep the version they were written under,
and that version still resolves to the prompt it named: a question written
under 11 and one written under 12 are two datasets, and the table says how
they differ.

### Stored as composed, not as the pieces

A type's system prompt is the shared rules plus its own directive and
worked examples, assembled at call time. The pieces are in the source; the
thing the model was **actually given** is in the table.

The atomic prompt is recorded with the cap paragraph
`EXTRACTION_MIN_OTHER_SHARE` works out to, under its version with that cap
appended (`<version>+cap<n>`), because a record of the uncapped text would be
a record of something the model was never given.

Since version 10 (v0.2.2) a passage is never capped below its own sentences
and list items, and the cap paragraph a passage is sent states that passage's
own room. Version 9 stated the cap to every passage alike. So the row under
`12+cap4` holds the text sent to a passage stating four sentences and list
items or fewer; a passage stating more is sent the same text with its own
count, under the same version. The cap in the version names the floor that a
longer passage's own count replaces.

Each row carries all three halves of a call — the system prompt, the user
message as its template, and the JSON schema the answer must come back in —
and names the model it is sent to where the stage names one of its own:
extraction's reader and condenser, and the verifier for the phrasing
judgements when no phrasing model is named.

### Written by the code, read by everything else

A row is a record of what a version *meant*, not a place to change one.
Editing it changes nothing about what any process sends.

There is **no `settings_version` on it.** What a prompt says does not move
when a setting does — that is the whole reason `prompt_version` is not
covered by the column beside it on `questions`.

---

## Reading one back

### From the API

```bash
curl -s 'localhost:8000/prompts?service=questions&version=8&name=factoid'
```

All three filters are optional and combine, and the rows list newest
version first, by number, so 10 comes before 9. Naming all three is how the
Questions page resolves one question: its service, the `prompt_version` on
its row, and its `question_type`.

The text comes with the listing rather than behind a second call — a prompt
is a few kilobytes, and a listing that made you ask twice for the only
interesting column would be two round trips to read one thing.

It is **read-only**, and serves the table rather than asking the code: the
modules that compose these prompts import the model client, and the api
[loads no inference library](API-Reference).

### On the page

Pick a question on the **Questions** page and the prompt that wrote it is
shown inline, as it was sent. That used to be a git checkout.

### In Phoenix

A stage publishes what it records, as it records it: what it *wrote*, so a
start-up that changed nothing publishes nothing.

```bash
make prompts-publish    # the full republish, for a Phoenix wiped while the rows stayed
```

A span already carries the prompt it sent, filled in with that call's
passages. What it cannot show is the **template**, and
`llm.prompt_template.version` on the span named a version with nothing in
Phoenix under it. This closes that: each recorded prompt becomes a Phoenix
prompt, so a span's version opens beside the trace and the
[playground](Observability#replaying-a-call-in-the-playground) can select
one rather than have it pasted in.

The republish reads from the **database**, not the code — which is what makes
it work for a version the source has moved past, and what keeps a publisher
from loading litellm to read a string.

> **The source is the code.** Phoenix's UI allows an edit and an edit there
> reaches nothing: the pipeline composes from the source, the row records
> what it sent, and the next publish writes over whatever the UI did.

---

## Pinned, not just versioned

[`tests/static/test_prompts_pinned.py`](Testing#a-prompt-is-pinned-not-just-versioned)
pins every prompt a stage records by **digest** under the version its module
declares, the digest taken over all three halves: system prompt, user
template and response schema. A prompt added to a catalogue with no pin
fails it too.

Nothing checked the version before: a rule could be added, every question
written after it would differ from every question written before, and both
would carry version 8. Changing a prompt now fails that file, and the only
way to make it pass is to bump the version and write the new digest down —
which is the decision the version exists to record.

The digest is the first sixteen hex characters of a SHA-256. The stored
row's `digest` is over the system text alone, so a pin and a row are not the
same number.

At run time a start-up compares what it sends with the row under the same
version. Any of the three halves changed is drift: it is warned about,
stored anyway, and moves the row's `updated_at`. A changed model alone
rewrites the row without a warning and leaves `updated_at` where it was.

---

## Known edges

- **Editing a row changes nothing** about what is sent. Nor does editing the
  prompt in Phoenix, which the next publish writes over.
- **A version is per module.** Two services at version 3 are unrelated.
- **A row written before this existed resolves to nothing.** The page and
  the route both say so rather than guessing.
- **The recording never fails a start.** A prompt nobody can read back is
  worse than a run that did not happen only if the run happened.

---

## Next

- [Database Schema](Database-Schema) — the table
- [API Reference](API-Reference) — the route
- [Evaluation Harness](Evaluation-Harness) — publishing them
- [Testing](Testing) — the pin

---

*Authoritative sources:
[`backend/stages/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/stages/README.md)
and
[`backend/database/qa_generator/prompts.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/database/qa_generator/prompts.py)*
