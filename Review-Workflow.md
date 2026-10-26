# Review Workflow

Human review of what the models decided, through
[Argilla](http://localhost:6900).

| Dataset | The decision | Lands in |
|---|---|---|
| `4-facts` | Does the statement follow from the evidence and stand on its own? | `facts.reviewed_verdict` |
| `5-topic-labels` | Is this a good name for these terms, and a subject worth asking about? | `topics.label`, `topics.include_in_coverage` |
| `6-questions` | Would somebody ask this, and is the answer right? | `questions.status` |

The number is the producing stage, as in Phoenix and Dagster. The command
line takes the bare name: `--push facts`. Datasets pushed under old names are
not migrated.

Argilla holds a copy of the rows and the answers. Deleting a dataset loses
nothing from the pipeline.

## Using it

```bash
make review-push-facts                 # a sample, spread over the verdicts
make review-pull-facts                 # write the submitted verdicts back
make review-push-topics
make review-pull-topics
make review-push-questions             # a sample, spread over the gates
make review-push-questions IDS=12,34,56  # exactly those rows
make review-pull-questions
make review-status                     # how much has been looked at, and who agreed

make review                            # push both samples and every topic
make review-all                        # every row still to review, not a sample
make pull                              # pull all three back
make review-delete CONFIRM=<database>  # delete the three review datasets, and no other
```

Push, review in the UI at `ARGILLA_API_URL`, then pull. The Assessment page
lists the questions the gates kept and the judge refused, each with its `IDS=`
command. Underneath, `python -m review.run` takes one of `--push`, `--pull`,
`--status` or `--delete`, and `--all` or `--ids` modify a push.

## What a record carries

Each record carries the judge's decision from [The Assessment
Phase](The-Assessment-Phase): a `judge` field with its reasoning, and
`judge_verdict` and `judge_disagrees` metadata (`not_judged` where the phase
has not run). `judge_disagrees=yes` marks an artefact the pipeline kept and
the judge refused. Neither is an answer key.

Metadata also carries a `language` (for a fact, that of the passage at its own
citation, or `unknown`). A question record adds `kind` (single, needs_both,
compound), a `categories` field and, for a follow-up, a `thread` field and a
`turn` term. The guidelines say how each is judged: a compound question is
rejected if either half fails, and a follow-up is not rejected for leaning on
its thread.

## What a review produces

`review-status` reports, per dataset, the rows with a verdict and how often
the person and the model agreed:

```text
facts: <reviewed> of <total> reviewed (<accepted> accepted, <rejected> rejected); agreed with the model on <agreed> of them, <share>%
questions: 0 of <total> reviewed; nobody has looked, so there is no agreement to report
```

The person's verdict is `reviewed_verdict`, separate from the machine's
(`validated` for a fact, `rejected_reason` for a question). Accepting a
question a gate refused leaves `rejected_reason` in place. A `rejected` fact
binds: question generation never writes from it, and re-verify rejects a
question resting on it as `source_changed`. An `accepted` changes nothing.
A pull takes only submitted answers, not drafts.

## A sample, or the corpus

A push sends `REVIEW_SAMPLE_SIZE` facts or questions, stratified over the
verdicts with at least one row per group, and topics whole. `--all` sends
every unreviewed fact or question. A row with a verdict, or answered in
Argilla and not yet pulled, is not sent again.

## Configuration

From [`configs/env/review.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/review.env), in git:

| Setting | What it does |
| --- | --- |
| `REVIEW_SAMPLE_SIZE` | How many records one push puts in front of a reviewer, split across groups |

From [`configs/env/deployment.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/deployment.env) and `.env`:

| Setting | What it does |
| --- | --- |
| `ARGILLA_API_URL` | The host's address, derived from `ARGILLA_PORT` in `deployment.env` |
| `ARGILLA_API_KEY` | In `.env`. Argilla shows it under "My settings". Not `ARGILLA_PASSWORD` |
| `ARGILLA_WORKSPACE` | In `deployment.env`. One per deployment |

Argilla shares the logs' Elasticsearch, and Redis backs its queue.
`ES_JAVA_OPTS` in
[`configs/env/elasticsearch.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/elasticsearch.env) raises its
heap.

## One workspace, many databases

Dataset names carry the database (`6-questions__qa_generator`), and push,
pull and `make review-delete` touch only this database's datasets. Pull a
dataset under a bare name from an earlier version before upgrading, then push
again.

## Limits

- Reviewers who disagree are not applied. A pull logs the record ids, and both
  answers stay in Argilla.
- A pull applies an answer only where the row still reads as its record and
  the answer is newer than the row's last decision.
- A topic answer without a name keeps the topic's name, and one without
  coverage keeps its coverage. A corrected name over 120 characters is not
  pulled: a pull logs the topic ids and leaves the answer in Argilla.
- A facts dataset created before v0.4.5 has no `language` metadata, and a
  questions dataset created before v0.4.3 has no `categories` field. A push
  drops the term with a warning: pull, delete the dataset in Argilla, push
  again.

## Next

- [Evaluation Harness](Evaluation-Harness)

---

*Authoritative source:
[`review/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/review/README.md)*
