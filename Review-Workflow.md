# Review Workflow

Human review of what the models decided, through
[Argilla](http://localhost:6900).

**Three things in this pipeline are a model's judgement, and each has
somewhere for a person to disagree.**

| Dataset | The decision | Lands in |
|---|---|---|
| `facts` | Does the statement follow from the evidence, and stand on its own? | `facts.reviewed_verdict` |
| `topic-labels` | Is this a good name for these terms, and is it a subject worth asking about? | `topics.label`, `topics.include_in_coverage` |
| `questions` | Would somebody ask this, and is the answer right? | `questions.status` |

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
make review-push-facts       # a sample, spread over the verdicts
make review-pull-facts       # write the submitted verdicts back
make review-push-topics
make review-pull-topics
make review-push-questions   # a sample, spread over the gates
make review-pull-questions
make review-status           # how much has been looked at

make review                  # push all three samples in one go
make review-all              # every row of every kind, not a sample
make pull                    # pull all three back
```

### A sample, or the corpus

`REVIEW_SAMPLE_SIZE` rows spread over the verdicts is the default, and it
is what `make review` sends. `make review-all` sends **every row of every
kind** instead, one dataset per kind either way, so Argilla holds the
corpus and the reviewer filters there rather than taking what a draw
offered.

The sample is the right shape when the question is "how are we doing". The
corpus is the right shape when somebody is working through it.

**Push → review in the UI → pull.**

Underneath, one command line:

```bash
python -m review.run --push facts
python -m review.run --pull questions
python -m review.run --status
```

The three are mutually exclusive and one is required.

## Why the samples are stratified

**Over the verdicts, not in id order.**

> A review answers *"is the checker right"*, and a sample of only what it
> accepted cannot answer that.

Nor can a sample in id order, which for a corpus is a sample of **whichever
document was extracted first**.

**At least one from each group**, because a rejection code that fired twice in
a whole corpus is the interesting one — and a proportional sample would never
show it.

`REVIEW_SAMPLE_SIZE` (200) is split across the groups.

## Where each verdict lands

Two of the three write through **routes that already existed**: a verdict
given here and one given on the Questions or Topics page are the **same
write**, which is what keeps `labelled_by` honest about who named a topic.

### Facts needed a column of their own

`validated` and `rejection_code` are the checker's, and
`make extract-revalidate` **rewrites both from scratch**.

So a human decision recorded there would last until the next re-judgement and
then be gone **with nothing saying it had been**.

`reviewed_verdict` is its own column — the same split questions already have
between `status` and `rejected_reason`.

## A pull takes only submitted answers

Argilla saves a **draft** the moment a record is touched.

Writing one back would record **an opinion nobody has finished having**.

## Configuration

Tuning, from `configs/env/review.env`, in git:

| Setting | Default | What it does |
|---|---|---|
| `REVIEW_SAMPLE_SIZE` | 200 | Records per push, split across the groups |
| `REVIEW_REVIEWER` | unset | What to call the reviewer in a row's provenance. **Its absence means something**: a deployment with one annotator does not need to say who each time |

Where Argilla is, from `.env`, **not** in git:

| Setting | Default | What it does |
|---|---|---|
| `ARGILLA_API_URL` | `http://localhost:6900` | **The host's address** |
| `ARGILLA_API_KEY` | — | Argilla shows it under "My settings". **Not `ARGILLA_PASSWORD`** |
| `ARGILLA_WORKSPACE` | `qa_generator` | One per deployment, so two people reviewing two corpora do not annotate each other's rows |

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

Neither reaches a network.

## Known edges

- **`ARGILLA_API_KEY` is not `ARGILLA_PASSWORD`.** The key is under "My
  settings" in the UI. This has caught everybody once.
- **A draft is not pulled.** Only a submitted answer comes home.
- **A push replaces what a previous push left.** The Argilla dataset is a
  disposable copy, not an accumulating record.
- **`extract-revalidate` does not touch `reviewed_verdict`.** That is why it
  is a separate column.
- **This never runs in a container.** No image carries the Argilla client.

## Next

- [Evaluation Harness](Evaluation-Harness) — the other half of quality
- [What Is A Fact](What-Is-A-Fact)

---

*Authoritative source:
[`review/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/review/README.md)*
