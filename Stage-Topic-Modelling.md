# Stage 5: Topic Modelling

Answers one question about a corpus: **what is it about?**

> For what a topic *is* and why NMF, see
> [What Is A Topic](What-Is-A-Topic). This page is the eleven steps, the
> settings and how each default was measured.

## Changed in v0.4.4

What v0.4.4 changed. Each defect and what the fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#fixed-in-v044-topics).
It reaches stored topics through the next `make topics-discover`, which an
upgraded database needs anyway: the model and the figure have new keys.

| Where | What changed |
|---|---|
| Scoring | The projection is reseeded for each passage, so a passage's weights depend on its own vector alone and two identical passages get identical memberships. On the two calibration bases 5 of 1,150 passages change their main topic |
| A language too small to split | A language whose passages are one text, however many copies, gets one topic holding them, its most frequent lemmas as terms, and so does one whose passages the filter or tf-idf cannot tell apart while it is too small for a second topic by `TOPIC_PASSAGES_PER_TOPIC`, so its facts reach a question unit instead of the fit failing |
| Naming (prompt 3) | A topic is named only where it is some passage's strongest; `TOPIC_LABEL_MIN_FACT_SHARE` is gone, since it could never fire on a real fit. The model flags a topic with no subject in a `no_subject` field, in any language, instead of answering `Mixed`. A shared ending is taken off the names only when it is a prepositional phrase (`im Fussball`, `in banking`), read from the language's parse |
| Keys | The model and the figure are stored under `topics/<database>/<language>`, the database read from the path of `DATABASE_URL`, so a second database on the same store no longer overwrites or archives this one's. The old key is not read |
| A language that went | A refit after a language's last document went archives its figure and model with its topics |
| The figure | Its data is written with `<`, `>` and `&` as JSON escapes, so a lemma holding a tag closes nothing |
| After a refit | Run `make questions-reverify` and then `make questions-rescore`, so stored questions take the new topic scope and band |

## Changed in v0.3.0

What v0.3.0 changed. Each defect and what the fix measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
It reaches stored topics through the next `make topics-discover`.

| Where | What changed |
|---|---|
| The corpus fitted | Only the passages that carry a validated fact, so headings, page numbers and contents pages no longer pad or name topics; a language with no fact yet is fitted whole |
| Unplaced passages | A passage the fit places in no topic joins its language's topic whose centroid is nearest, held as weakly as the fit holds any passage |
| Excerpts named off | The passages a topic is strongest in that carry a validated fact, ranked by weight times lemma count |
| Naming (prompt 2) | All of a language's topics in one call, asked for distinct names that leave out the domain they share and spell every word as the excerpts do. Each name is then held to the excerpts' spelling, and two or more trailing words that more than half of three or more names share are taken off |

## This stage is different from the other five

| | |
|---|---|
| **No `new` rows** | so no `start`, and no `rerun` |
| **No narrowing** | a fit has no scope to narrow to |
| **Asking creates the work** | a row with a NULL `topic_index` is the request |
| **The table is both queue and result** | `topics` holds both |

A fit that succeeds **replaces the rows of each language it fits**; a
language it skips keeps its own. A fit that fails leaves the working topics
in place with the reason beside them.

## The eleven steps

### 1. Claim the request

Takes the oldest row that is **both outstanding and `pending`**, with
`FOR UPDATE SKIP LOCKED`.

Both conditions are load-bearing: selecting on status alone would let a fitted
topic that somehow reached `pending` be claimed as a request, **and a fit
would run for a row that asked for none.**

`topic-worker` can be scaled, but there is no point: a fit is one row and only
one worker can hold it.

### 2. List the languages

From `passages.language`, commonest first.

A passage with **no language is in no model**. `GET /topics/fit` reports how
many there are, and the Topics page flags it.

If no passage carries a language at all, the fit fails with a message saying
to chunk the corpus first — because chunking is what detects it.

### 3. Build the vocabulary

From `passages.lemmas` for one language, streamed by id **in batches of 500**.

The lemmas are **read, not computed**: chunking stored them. That matters for
reproducibility — the same corpus gives the same vocabulary without reloading
spaCy — and it keeps grammar out. There is no stopword list and no minimum
token length here, because the vocabulary is already only nouns, proper nouns
and adjectives.

The corpus is **streamed, not held**. What the fitter takes is a **callable
returning a fresh walk** — not an iterable. A fit reads the corpus once to
build the vocabulary, once per pass to fit, and once more to score, so a spent
generator would fit a model over nothing **and report success**. The fitter
checks for exactly that and refuses a corpus it cannot walk twice.

Ordering by id is what makes a seeded fit reproducible.

### 4. Filter the vocabulary

`filter_extremes` drops any term in fewer than `TOPIC_NO_BELOW` passages and
any term in more than `TOPIC_NO_ABOVE` of them.

The low end removes typos, one-off product names and OCR debris that would
each get a topic to themselves. The high end catches the boilerplate no word
list could know about: a heading repeated in every document, a source note
under every table.

**Two failures are raised here rather than fitted through:**

- **Nothing left.** The message says how many terms were found, over how many
  passages, and what both bounds were — so a reader knows which to move.
- **Nothing to separate.** A term in *every* passage has an idf of zero. If
  every surviving term is one — reachable with `TOPIC_NO_ABOVE=1` — the
  whole weighted matrix is zero, the factorisation divides by its norm, and
  **every topic comes out `NaN`**. The fit refuses instead, naming
  `TOPIC_NO_ABOVE`.

Since v0.4.4 neither failure is raised for a language too small to split. A
language whose passages are all one text, one passage or copies of it, gets
one topic holding them, its most frequent lemmas as terms, without a fit; so
does one where the filter or tf-idf leaves nothing to tell its passages apart
while it has too few of them for a second topic by `TOPIC_PASSAGES_PER_TOPIC`.
Its facts reach a question unit, and the refit no longer fails for it.

### 5. Fit the model

Each passage becomes a bag of words weighted by **tf-idf**, read off the
dictionary's own document frequencies and applied lazily as the corpus is
walked. `Nmf` factorises that into as many components as `TOPIC_NUM_TOPICS`
and `TOPIC_PASSAGES_PER_TOPIC` allow — the first is a ceiling — over
`TOPIC_PASSES` passes, eight times, seeded from `TOPIC_RANDOM_STATE` on (v0.3.11). The draw kept is the one whose topics' members are most alike, as the mean cosine of their tf-idf vectors.

**Memory follows the batch and the vocabulary, not the corpus.**

### 6. Read the topics out

`TOPIC_TOP_TERMS` highest-weighted terms per component. These are the topic's
readable identity and what the naming model is shown. A label is not matched
on them across a refit: it is carried by the passages a topic holds (step 8).

### 7. Score every passage

One more walk. Everything the rest of the service needs comes out of it:

- **Memberships.** Every topic whose weight is at least
  `TOPIC_RELATIVE_WEIGHT` times the passage's strongest, which is always
  kept, **clamped to 1.0**. Until v0.5.2 the floor was an absolute weight,
  `TOPIC_MIN_WEIGHT`, which kept weak memberships that bound unrelated
  passages: 3.7 topics a passage on the reviewed build. Since v0.4.4 the projection is
  reseeded for each passage, so its weights depend on its own vector alone,
  not on how many passages were scored before it. The clamp is not cosmetic: gensim
  returns float32, and a distribution's last member can round to 1.0000001,
  which breaches the CHECK on `passage_topics.weight` and rolls back the whole
  batch.
- **Unplaced passages.** Two ways to be one: holding none of the surviving
  vocabulary, or having every weight fall below the floor. Both are reported
  as `passages_without_topics`, which is why the page names both settings.
- **The space.** The term-by-topic matrix, the topic-by-passage matrix, each
  passage's term-occurrence count, the vocabulary and each term's corpus
  frequency — everything the figure needs, which the database does not keep
  and the `models` bucket does (step 11).

### 8. Carry the labels over

A fit deletes every topic of each language it fits, so a decision somebody
made survives only by being re-attached. Since v0.3.7 it moves from an old
topic to a new one only where **each holds a strict majority of the other's
dominant passages**, counted over the passages both fits hold, and only where
those shared passages are a majority of everything the old topic held. Two
topics cannot both hold more than half, so the match is unique and needs no
threshold. Only a name a **person** gave is carried; a model's name is
written afresh.

A decision that finds no such topic **is dropped**, logged as a warning and
counted on the run's span as `topic.decisions_dropped`, rather than landing
on a topic that merely shares some top terms. `include_in_coverage` and
`decided_at` travel with the name. A decision a person makes while the fit
runs is carried as well, under a lock on the rows the fit replaces; an undo
made during a fit, and a review-pull answer dated before the fit was asked
for, are not.

Greedy, marked `ponytail:`: a label can land on the second-best topic when two
compete for it. The upgrade is to solve it as an assignment problem.

### 9. Name the unnamed topics

Only topics holding no label are offered to the model, and since v0.4.4 only
those that are some passage's strongest: a topic no passage holds most
strongly has no excerpt to be named by and stays unnamed. See
[What Is A Topic](What-Is-A-Topic#naming).

Skipped entirely when no model is configured.

### 10. Replace the fitted languages, in one transaction

**One transaction for every language it fitted**, because a corpus holding
one language's new topics beside another's old memberships is a corpus whose
weights point at the wrong subjects. A language the fit skipped, or fitted to
no topic, keeps its topics and memberships. A language no passage carries any
more, its last document removed, loses its topics, and since v0.4.4 its figure
and model go to the `archive` bucket with them, so the figure route no longer
serves topics that are gone.

If the request was withdrawn, or swept and claimed again, after this fit
claimed it, the fit **writes nothing**, keeps no model and draws no figure.

The claimed request row goes with the old topics, which is why the new rows
are written `modelled` outright rather than the stage finishing the row
afterwards. A request queued *behind* this fit is left on the queue.

Topic ids are read back after the insert rather than taken from `RETURNING`,
whose row order for an `executemany` is not guaranteed to match the
parameters — and they are keyed by `(language, topic_index)`, because an index
identifies a topic only within a language.

**A fit replaces every row of the languages it fits, so every topic of those
languages returns to `new` on question generation's queue.** The questions
themselves are not a topic's and survive it.

### 11. Draw the figure

Each fitted language's factorisation is kept first, as
`topics/<database>/<language>.npz` in the `models` bucket, so
`make topics-render` can redraw a figure without a refit. Then one HTML page
per language into the `export` bucket, as `topics/<database>/<language>.html`.
`<database>` is the path of `DATABASE_URL` (v0.4.4), so a second database on
the same store keeps its own; a `DATABASE_URL` naming no database is refused.
The key of earlier releases, `topics/<language>.*`, is not read, so a database
upgraded from one runs `make topics-discover` again. The page writes its data
with `<`, `>` and `&` as JSON escapes, so a lemma holding a tag closes no
script. The previous
fit's model and figure go to the `archive` bucket before this fit's replace
them.

This runs **after** the topics are written, so every failure here is logged
and left: **a model with no picture is still a model.** `pyLDAvis` is imported
inside the function for the same reason, so an image built without the `viz`
group still fits models.

The old figure is archived before the new one is drawn, so a language whose
figure fails to render has **none rather than a stale one**; the route answers
404.

Two shims are marked `ponytail:`. `js_PCoA` eigendecomposes a symmetric matrix
with `np.linalg.eig`, which returns complex values `json.dumps` then refuses,
so the imaginary part is dropped — the upgrade is `eigh`. And the relevance
ranking takes a log of a term weight the factorisation leaves at exactly zero,
so that divide is silenced.

## On failure

Anything raised is recorded on the request row. **The previous topics stay
exactly as they were**, readable beside the reason. `POST /topics/retry`
returns the request to the queue.

One language the fitter refuses is logged and left out; **the run fails only
if no language produced a model.**

## Routes and commands

| Route | Answers |
|---|---|
| `GET /topics/status` | Queue depth by status. `modelled` counts topics; the rest describe a fit |
| `GET /topics` | Every topic with how much of the corpus it holds |
| `GET /topics/fit` | The model's state: one entry per language, live counts beside fitted ones |
| `GET /topics/visualisation/{language}` | One language's figure. 400 `invalid_language`, 404 `no_visualisation` |
| `PATCH /topics/{id}` | Records a label and a coverage choice, and when they were made |
| `POST /topics/discover` | Queues a fit. 202 |
| `POST /topics/stop` | Withdraws a queued fit |
| `POST /topics/retry` | Returns a failed fit to the queue |
| `DELETE /topics` | Deletes every topic and membership, and moves each language's stored model and figure into the `archive` bucket |

**There is no `POST /topics/start` and no `/topics/rerun`**: asking is what
creates the work, so a refit and a first fit are the same request.

**Nothing refits on its own.** Neither `make corpus` nor the Dagster corpus
job asks for a fit. The refit is `make topics-discover` on the host, or
**Fit all** on the Topics page or `POST /topics/discover`, which
`topic-worker` drains.

```bash
make topics-discover    # ask for a fit, and run it here
make topics             # run any queued fit here, in the foreground
make topics-status      # the queue, and how many passages are in no topic
make topics-visualise   # write each language's page to ./topics/
make topics-render      # redraw each language's page from its stored model
make topics-stop
make topics-retry
make topics-delete CONFIRM=<database>
```

`make topics-discover` and `make topics` refuse while `topic-worker` runs, and
print the command that stops it.

## Configuration

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env),
and `LLM_MODEL`'s in `.env`. `TOPIC_MODEL` and `LLM_MODEL` are fixed: served
read-only and never stored, so changing one needs a restart.

Changing any of the first eight **changes what the topics are**, so changing
one without refitting leaves stored topics describing settings no longer in
force. There is no partial refit to reach for.

| Setting | What it does |
|---|---|
| `TOPIC_PASSAGES_PER_TOPIC` | **How many passages one topic is worth.** Above 0 this turns `TOPIC_NUM_TOPICS` into a ceiling and fits `passages / this` instead, floored at 2. `0` turns it off |
| `TOPIC_NUM_TOPICS` | Topics per language, and the ceiling the line above works under. At least 2 |
| `TOPIC_PASSES` | Times the factorisation walks the corpus |
| `TOPIC_RANDOM_STATE` | Seed of the first of the fit's eight draws. Fixed on purpose |
| `TOPIC_TOP_TERMS` | Terms stored as a topic's signature |
| `TOPIC_RELATIVE_WEIGHT` | The share of a passage's strongest membership weight another must reach to be stored. In `(0, 1)`. It replaced `TOPIC_MIN_WEIGHT` in v0.5.2; a row stored under the old name stops the topic stage, naming the new one, and a refit (`make topics-discover`) applies it to stored memberships |
| `TOPIC_NO_BELOW` | Drop a term in fewer than this many passages |
| `TOPIC_NO_ABOVE` | Drop a term in more than this share. In `(0, 1]` |

| `TOPIC_LANGUAGE_NAMES` | ISO code to name, for the naming prompt |
| `TOPIC_MODEL` | The model that names a topic. Naming is a short prompt over a term list and a handful of excerpts, so it does not need the writer's model. Read only when `LLM_MODEL` is set, and `LLM_MODEL` is what it falls back to. Without `LLM_MODEL`, topics are fitted but not named |

### Where each default comes from

**`TOPIC_PASSAGES_PER_TOPIC`, and why the count is derived.** One fit runs
per language and two languages are rarely the same size. A fixed count over
both gives real subjects on the larger side and **slivers of a few passages**
on the smaller, and slivers produce almost no questions.

What a topic is worth asking about is how much material sits under it, not
how many topics were asked for — so the count follows the corpus and
`TOPIC_NUM_TOPICS` becomes a ceiling.

A topic is also the unit question generation claims, so this and
`QUESTIONS_PER_TOPIC` multiply out to how many questions a run can write.
What the last run fitted is in [Measurements](Measurements).

**Tune the count against two readings, not one.** Coherence alone always
prefers fewer topics, because broad topics share terms trivially and a handful
of them can put most of a corpus in one, which is no partition at all. Read it
beside the largest topic's share of its language and beside inter-topic
overlap.

**`TOPIC_RANDOM_STATE`.** The same corpus and settings must give the same
topics, or a reference dataset's topic weighting moves under its own feet
between releases.

**`TOPIC_RELATIVE_WEIGHT`.** With no floor, `passage_topics` fills with rows
that are almost all noise, and an absolute floor keeps the weak memberships
that bind unrelated passages. A share of the passage's strongest raised the
agreement of passages with their topic's centroid from 0.258 to 0.486
(German) and from 0.273 to 0.553 (English) on the reviewed build, and held at
0.4 and 0.6 and on the shop corpus.

**`TOPIC_NO_ABOVE`.** Lowering it **does not clean up a noisy fit**. Swept
across its range: below about half the corpus the widespread *real* terms go
first, which promotes the noise into the top terms rather than removing it,
and low enough the coherence collapses and passages fall out of every topic.
Above half nothing changed, because no term reached half the corpus.

### Not configurable, on purpose

How many excerpts the labeller sees (4), how much of each (400 characters),
how many terms the figure's bar chart lists (30), and the streaming batch
size (500) are all constants, each named and commented where it is defined. **None is a decision
a deployment has been asked to make.**

`include_in_coverage` is deliberately a per-topic human decision with no rule
behind it.

## Why spaCy is not in this service

It looks like an omission. It is a division of labour:

- **spaCy's job** is deciding what counts as a term — its POS tagger separates
  subjects from grammar, its lemmatiser folds the inflections German spreads
  one term across, so `Institut`, `Instituts` and `Institute` are one term the
  frequency filter can count. Document frequency alone cannot do either.
- **gensim's job** is deciding which terms belong together, over the terms
  spaCy already chose.

Doing that work here would mean loading two language models in the topic
worker and **re-tagging the whole corpus on every fit**, to arrive at the
lemmas already sitting in `passages.lemmas`. It also means the vocabulary is
stable: two fits of the same corpus cannot disagree because a spaCy version
changed between them.

## The database, in detail

`topics` carries two queues at once — `status` is this stage's,
`question_status` is question generation's. A `CHECK` named
`topics_modelled_is_a_topic` enforces that a `modelled` row has an index, a
language and at least one term, **so the queue and the result cannot be
confused**. `(language, topic_index)` is unique; NULLs do not collide, so any
number of requests can coexist.

`topics` has **no foreign key to anything**: a topic spans passages in many
documents. `passage_topics` cascades from both sides, so re-chunking a
document takes the memberships with it — which is what leaves a model *stale*,
and what `GET /topics/fit` exists to make visible.

`topics.embedding` is the mean of the vectors of the passages a topic holds,
normalised to length 1, written in SQL by every fit. The fit reads it to place
a passage it put in no topic, and writes it again once those are in.

`topics.decided_at` is when a person last named a topic or set its coverage,
on the Topics page or through a review pull. It travels with the label across
a refit, and a review answer older than it is not applied: the later decision
wins.

## Known limits of the output

Read off a real fit, and recorded in
[What Is A Topic](What-Is-A-Topic#known-limits-of-the-output): title-cased
foreign text reaching the German vocabulary, German compound fragmentation,
and some German topics being document apparatus rather than subjects. The
figures of the measured fit are on [Measurements](Measurements#topic-modelling).

## Next

- [Stage: Question Generation](Stage-Question-Generation)
- [What Is A Topic](What-Is-A-Topic)

---

*Authoritative source:
[`backend/topic_modelling/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/topic_modelling/README.md)*
