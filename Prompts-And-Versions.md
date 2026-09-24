# Prompts And Versions

**Two prompts are two datasets.** That is what `PROMPT_VERSION` is for, and
this page is how a version stops being a number nobody can resolve.

---

## The problem

`facts.prompt_version` and `questions.prompt_version` name a version, and
until the `prompts` table nothing in the deployment resolved one.

A row lives for ever — `questions` is append-only and never hard-deleted —
and **the span carrying the prompt does not**: a Phoenix project is one run
and has a retention of its own. So a question written under version 5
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
leaves no record of prompts it never sent. It never fails a start.

| Stage | Prompts | Versioned |
|---|---|---|
| [Extraction](Stage-Extraction) | `atomic`, `digest`, `bridge` | per module — three decisions, bumped separately |
| [Question generation](Stage-Question-Generation) | a prompt per question type, `perturb`, the phrasing judgements, the verifier's four | per module, three of them |

A version is **per module, not per stage**: extraction's digest extractor
and question generation's verifier are both at version 1 and are unrelated,
which is why the service is part of the key.

### Stored as composed, not as the pieces

A type's system prompt is the shared rules plus its own directive and
worked examples, assembled at call time. The pieces are in the source; the
thing the model was **actually given** is in the table.

The atomic prompt is recorded with the cap paragraph
`EXTRACTION_MIN_OTHER_SHARE` works out to, because a record of the uncapped
text would be a record of something the model was never given.

### Written by the code, read by everything else

A row is a record of what a version *meant*, not a place to change one.
Editing it changes nothing about what any process sends, and the next
start-up writes the source's text back over it.

There is **no `settings_version` on it.** What a prompt says does not move
when a setting does — that is the whole reason `prompt_version` is not
covered by the column beside it on `questions`.

---

## Reading one back

### From the API

```bash
curl -s 'localhost:8000/prompts?service=questions&version=8&name=factoid'
```

All three filters are optional and combine. Naming all three is how the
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

```bash
make prompts-publish
```

A span already carries the prompt it sent, filled in with that call's
passages. What it cannot show is the **template**, and
`llm.prompt_template.version` on the span named a version with nothing in
Phoenix under it. This closes that: each recorded prompt becomes a Phoenix
prompt, so a span's version opens beside the trace and the
[playground](Observability#replaying-a-call-in-the-playground) can select
one rather than have it pasted in.

It reads from the **database**, not the code — which is what makes it work
for a version the source has moved past, and what keeps a publisher from
loading litellm to read a string.

> **The source is the code.** Phoenix's UI allows an edit and an edit there
> reaches nothing: the pipeline composes from the source, the row records
> what it sent, and the next publish writes over whatever the UI did.

---

## Pinned, not just versioned

[`tests/static/test_prompts_pinned.py`](Testing#a-prompt-is-pinned-not-just-versioned)
pins every prompt by **digest** under the version its module declares.

Nothing checked the version before: a rule could be added, every question
written after it would differ from every question written before, and both
would carry version 8. Changing a prompt now fails that file, and the only
way to make it pass is to bump the version and write the new digest down —
which is the decision the version exists to record.

The digest is the first sixteen hex characters of the text's SHA-256,
spelled the same way in the test and in the stored row, so a pin and a row
compare without converting either.

---

## Known edges

- **Editing a row changes nothing.** The next start-up writes the source's
  text back over it. So does editing the prompt in Phoenix.
- **A version is per module.** Two services at version 1 are unrelated.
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
