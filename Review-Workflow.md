# Review Workflow

Human review of what the models decided, through
[Argilla](http://localhost:6900).

**Three things in this pipeline are a model's judgement, and each has
somewhere for a person to disagree.**

| Dataset | The decision | Lands in |
|---|---|---|
| `4-facts` | Does the statement follow from the evidence, and stand on its own? | `facts.reviewed_verdict` |
| `5-topic-labels` | Is this a good name for these terms, and is it a subject worth asking about? | `topics.label`, `topics.include_in_coverage` |
| `6-questions` | Would somebody ask this, and is the answer right? | `questions.status` |

The number is the stage that produced the kind, the same one Phoenix's
projects and Dagster's groups carry. The command line still takes the bare
name: `--push facts`, not `--push 4-facts`.

A `6-questions` record carries in its metadata the kind the question was written as (`single`, `needs_both`, `compound`). A compound question asks two separate things on purpose, each answered by its own passage: the guideline tells a reviewer to judge it one half at a time and to reject it if either half fails (since v0.3.28).

A follow-up's record carries a `thread` field listing the turns it follows, oldest first, and a `turn` metadata term; the guideline says it is judged after those turns and not rejected for leaning on them (since v0.3.34).

A record whose question was dealt categories has a `categories` field listing them as `Categorization=category`, with `(query)` after one written as a search query; the guideline says such a question is judged as a query typed into a search box and not rejected as a malformed question (since v0.4.3).

Every record's metadata carries a `language`: a topic's own, a question's own,
and for a fact the language of the passage at its own citation, `unknown`
where it has none, so a reviewer on a bilingual corpus can be given only the
facts of their language (since v0.4.5). A fact push, like a question push,
leaves out what Argilla already holds an answer to and nobody has pulled.

Argilla is where **a hundred of those decisions get made in a row** instead of
one at a time through a table.

## The database decides

Argilla holds a **copy** of the rows put in front of somebody and the answers
they gave. A pull brings the answers home and **the copy is disposable** —
delete the Argilla dataset and the pipeline has lost nothing.

That is the whole design. **Nothing in the pipeline reads Argilla**, and no
container carries the client: this runs on the host, like `make schema`.

Which is why `ARGILLA_API_URL` is the **host's** address.

## Using it

```bash
make review-push-facts                   # a sample, spread over the verdicts
make review-pull-facts                   # write the submitted verdicts back
make review-push-topics
make review-pull-topics
make review-push-questions               # a sample, spread over the gates
make review-push-questions IDS=12,34,56  # exactly these: the Assessment page's disagreements
make review-pull-questions
make review-status                       # how much has been looked at, and who agreed

make review                              # push both samples and every topic in one go
make review-all                          # every row of every kind still to review, not a sample
make pull                                # pull all three back
make review-delete CONFIRM=<database>    # delete the three review datasets, and no other
```

### A sample, or the corpus

`REVIEW_SAMPLE_SIZE` facts or questions spread over the verdicts is the
default, and it is what `make review` sends; topics are pushed whole every
time. `--all` (`make review-all` over all three kinds) sends **every fact
and every question nobody has reviewed and not already answered in
Argilla** instead, one dataset per kind either way, so Argilla holds the corpus and
the reviewer filters there rather than taking what a draw offered.

The sample is the right shape when the question is "how are we doing". The
corpus is the right shape when somebody is working through it.

**Push → review in the UI → pull.**

Underneath, one command line:

```bash
python -m review.run --push facts
python -m review.run --push facts --all
python -m review.run --pull questions
python -m review.run --status
python -m review.run --delete
```

`--push`, `--pull`, `--status` and `--delete` are mutually exclusive and one
is required. `--all` and `--ids` modify a push.

## Why the samples are stratified

**Over the verdicts, not in id order.**

> A review answers *"is the checker right"*, and a sample of only what it
> accepted cannot answer that.

Nor can a sample in id order, which for a corpus is a sample of **whichever
document was extracted first**.

**At least one from each group**, because a rejection code that fired twice in
a whole corpus is the interesting one — and a proportional sample would never
show it.

`REVIEW_SAMPLE_SIZE` is split across the groups.

## Where each verdict lands

Two of the three write through **routes that already existed**: a verdict
given here and one given on the Questions or Topics page are the **same
write**, which is what keeps `labelled_by` honest about who named a topic.

A person's accept on a question **stands**: a rule gate never overrules it.
Re-verify judges such a question on its facts alone, so only a lost fact
rejects it.

### Facts needed a column of their own

`validated` and `rejection_code` are the checker's, and
`make extract-revalidate` **rewrites both from scratch**.

So a human decision recorded there would last until the next re-judgement and
then be gone **with nothing saying it had been**.

`reviewed_verdict` is its own column — the same split questions already have
between `status` and `rejected_reason`.

A person's `rejected` there **binds**: question generation never writes from
that fact, and re-verify rejects a question resting on it as
`source_changed`. An `accepted` there changes nothing.

## A pull takes only submitted answers

Argilla saves a **draft** the moment a record is touched.

Writing one back would record **an opinion nobody has finished having**.

Of the submitted answers, a pull applies one only when it is **newer than
the row's last decision** — its creation, a verdict, or a change of status
— and skips an answer whose row **no longer reads as its record**. A record
whose reviewers **disagree** is left for a person to settle: neither answer
is applied, and the pull logs its id.

A topic answer without a name keeps the topic's own name and `labelled_by`,
and one without a coverage answer keeps its coverage.

## Configuration

Tuning, from `configs/env/review.env`, in git:

| Setting | What it does |
|---|---|
| `REVIEW_SAMPLE_SIZE` | Records per push, split across the groups |

Where Argilla is, from `configs/env/deployment.env` and `.env`:

| Setting | What it does |
|---|---|
| `ARGILLA_API_URL` | **The host's address**, derived by the Makefile from `ARGILLA_PORT` in `deployment.env` |
| `ARGILLA_API_KEY` | In `.env`, **not** in git. Argilla shows it under "My settings". **Not `ARGILLA_PASSWORD`** |
| `ARGILLA_WORKSPACE` | In `deployment.env`. One per deployment, so two people reviewing two corpora do not annotate each other's rows |

The values are in
[`configs/env/review.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/review.env)
and
[`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env).

## Infrastructure

Argilla's Elasticsearch is **the one the logs already use**. A deliberate
reuse rather than a second node, and **a shared heap** — `ES_JAVA_OPTS` in
`configs/env/elasticsearch.env` is where to raise it if a long run makes
either slow.

Redis backs Argilla's queue.

## Tests

```sh
poetry run pytest tests/unit/review
```

| File | Covers |
|---|---|
| `test_records.py` | How a review sample is drawn, and what a record carries |
| `test_service.py` | Bringing verdicts home |
| `test_review_cli.py` | The command line, and what it refuses |

None of them reaches a network.

## Known edges

- **`ARGILLA_API_KEY` is not `ARGILLA_PASSWORD`.** The key is under "My
  settings" in the UI. This has caught everybody once.
- **A draft is not pulled.** Only a submitted answer comes home.
- **A push adds to a dataset and never empties it.** Every answer stays,
  which is why a pull applies one only when it is newer than the row's
  last decision. `make review-delete` deletes the three review datasets,
  and no other.
- **Reviewers who disagree are not applied.** Both answers stay in Argilla
  for a person to settle.
- **A corrected name over 120 characters is not pulled.** `PATCH /topics`
  and the Topics page take no longer name, so a pull logs the topic ids and
  leaves the answer, coverage included, in Argilla for the reviewer to
  shorten.
- **A facts dataset created before v0.4.5 has no `language` metadata.** A
  push to it drops the term, with a warning naming the steps:
  `make review-pull-facts`, then delete the dataset in Argilla and push
  again.
- **A questions dataset created before v0.4.3 has no `categories` field.** A
  push to it drops the field, with a warning naming the steps, and its
  guideline is the old one: `make review-pull-questions`, then delete the
  dataset in Argilla and push again.
- **`extract-revalidate` does not touch `reviewed_verdict`.** That is why it
  is a separate column.
- **This never runs in a container.** No image carries the Argilla client.

## Next

- [Evaluation Harness](Evaluation-Harness) — the other half of quality
- [What Is A Fact](What-Is-A-Fact)

---

*Authoritative source:
[`review/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/review/README.md)*
