# Stage 5: Topic Modelling

Answers one question about a corpus: **what is it about?**

> For what a topic *is* and why NMF, see
> [What Is A Topic](What-Is-A-Topic). This page is the eleven steps, the
> settings and how each default was measured.

## This stage is different from the other five

| | |
|---|---|
| **No `new` rows** | so no `start`, and no `rerun` |
| **No narrowing** | a fit has no scope to narrow to |
| **Asking creates the work** | a row with a NULL `topic_index` is the request |
| **The table is both queue and result** | `topics` holds both |

A fit that succeeds **replaces every row**. A fit that fails leaves the
working topics in place with the reason beside them.

## The eleven steps

### 1. Claim the request

Takes the oldest row that is **both outstanding and `pending`**, with
`FOR UPDATE SKIP LOCKED`.

Both conditions are load-bearing: selecting on status alone would let a fitted
topic that somehow reached `pending` be claimed as a request, **and running it
would replace the whole table.**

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
  every surviving term is one — reachable with `TOPIC_NO_ABOVE=1`, or on a
  single-passage corpus — the whole weighted matrix is zero, the
  factorisation divides by its norm, and **every topic comes out `NaN`**. The
  fit refuses instead, naming `TOPIC_NO_ABOVE`.

### 5. Fit the model

Each passage becomes a bag of words weighted by **tf-idf**, read off the
dictionary's own document frequencies and applied lazily as the corpus is
walked. `Nmf` factorises that into `TOPIC_NUM_TOPICS` components over
`TOPIC_PASSES` passes, seeded with `TOPIC_RANDOM_STATE`.

**Memory follows the batch and the vocabulary, not the corpus.**

### 6. Read the topics out

`TOPIC_TOP_TERMS` highest-weighted terms per component. These are the topic's
readable identity **and — importantly — the only signature a label is matched
on across a refit**, so a very short list makes two unrelated topics look
alike.

### 7. Score every passage

One more walk. Everything the rest of the service needs comes out of it:

- **Memberships.** Every topic whose weight is strictly above
  `TOPIC_MIN_WEIGHT`, **clamped to 1.0**. The clamp is not cosmetic: gensim
  returns float32, and a distribution's last member can round to 1.0000001,
  which breaches the CHECK on `passage_topics.weight` and rolls back the whole
  batch.
- **Unplaced passages.** Two ways to be one: holding none of the surviving
  vocabulary, or having every weight fall below the floor. Both are reported
  as `passages_without_topics`, which is why the page names both settings.
- **The space.** The term-by-topic matrix, the topic-by-passage matrix, each
  passage's term-occurrence count, the vocabulary and each term's corpus
  frequency — everything the figure needs, which the database does not keep.

### 8. Carry the labels over

A fit deletes every topic, so a name somebody typed survives only by being
re-attached. Matched on shared top terms — **Jaccard overlap of at least
0.4** — each previous label used at most once, on its best match.

A topic whose terms moved too far **loses its name** rather than keeping it
wrongly. `include_in_coverage` travels with the label.

Greedy, marked `ponytail:`: a label can land on the second-best topic when two
compete for it. The upgrade is to solve it as an assignment problem.

### 9. Name the unnamed topics

Only topics holding no label are offered to the model. See
[What Is A Topic](What-Is-A-Topic#naming).

Skipped entirely when no model is configured.

### 10. Replace everything, in one transaction

**One transaction for every language**, because a corpus holding one
language's new topics beside another's old memberships is a corpus whose
weights point at the wrong subjects.

The claimed request row goes with the old topics, which is why the new rows
are written `modelled` outright rather than the stage finishing the row
afterwards. A request queued *behind* this fit is left on the queue.

Topic ids are read back after the insert rather than taken from `RETURNING`,
whose row order for an `executemany` is not guaranteed to match the
parameters — and they are keyed by `(language, topic_index)`, because an index
identifies a topic only within a language.

**A fit replaces every row, so every topic returns to `new` on question
generation's queue.** The questions themselves are not a topic's and survive
it.

### 11. Draw the figure

One HTML page per language into the `export` bucket.

This runs **after** the topics are written, so every failure here is logged
and left: **a model with no picture is still a model.** `pyLDAvis` is imported
inside the function for the same reason, so an image built without the `viz`
group still fits models.

The old figure is taken away before the new one is drawn, so a language whose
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
| `PATCH /topics/{id}` | Records a label and a coverage choice |
| `POST /topics/discover` | Queues a fit. 202 |
| `POST /topics/stop` | Withdraws a queued fit |
| `POST /topics/retry` | Returns a failed fit to the queue |
| `DELETE /topics` | Deletes every topic, membership and figure |

**There is no `POST /topics/start` and no `/topics/rerun`**: asking is what
creates the work, so a refit and a first fit are the same request.

```bash
make topics-discover    # ask for a fit, and run it
make topics             # run any queued fit here, in the foreground
make topics-status
make topics-visualise   # write each language's page to ./topics/
make topics-stop
make topics-retry
make topics-delete
```

## Configuration

Changing any of the first eight **changes what the topics are**, so changing
one without refitting leaves stored topics describing settings no longer in
force. There is no partial refit to reach for.

| Setting | Default | What it does |
|---|---|---|
| `TOPIC_PASSAGES_PER_TOPIC` | 40 | **How many passages one topic is worth.** Above 0 this turns `TOPIC_NUM_TOPICS` into a ceiling and fits `passages / this` instead, floored at 2. `0` turns it off |
| `TOPIC_NUM_TOPICS` | 40 | Topics per language, and the ceiling the line above works under. At least 2 |
| `TOPIC_PASSES` | 10 | Times the factorisation walks the corpus |
| `TOPIC_RANDOM_STATE` | 42 | Seed. Fixed on purpose |
| `TOPIC_TOP_TERMS` | 12 | Terms stored as a topic's signature |
| `TOPIC_MIN_WEIGHT` | 0.05 | Smallest membership weight stored, exclusive. In `(0, 1]` |
| `TOPIC_NO_BELOW` | 3 | Drop a term in fewer than this many passages |
| `TOPIC_NO_ABOVE` | 0.5 | Drop a term in more than this share. In `(0, 1]` |
| `TOPIC_LABEL_MIN_FACT_SHARE` | 0.15 | Below this share of the corpus's validated facts, a topic keeps its terms and is never sent to a model to be named |
| `TOPIC_LANGUAGE_NAMES` | `de:German,en:English` | ISO code to name, for the naming prompt |
| `TOPIC_MODEL` | `ollama_chat/gemma4:12b` | The model that names a topic. Naming is a short prompt over a term list and a handful of excerpts, so it does not need the writer's model. With no model at all, topics are fitted but not named |

### How each default was measured

**`TOPIC_PASSAGES_PER_TOPIC=40`, and why the count is derived.** One fit
runs per language and two languages are rarely the same size. This corpus
carries 1434 passages in one and 51 in the other; twelve topics over each
gave twelve subjects on one side and **twelve slivers of four passages** on
the other, and those slivers produced thirteen questions between them.

What a topic is worth asking about is how much material sits under it, not
how many topics were asked for — so the count follows the corpus and
`TOPIC_NUM_TOPICS` becomes a ceiling. 40 keeps a topic at roughly the size
twelve gave the larger language before, while letting the number of them
rise with the material.

A topic is also the unit question generation claims, so this and
`QUESTIONS_PER_TOPIC` multiply out to how many questions a run can write.

**The measurement the fixed count came from**, over 501 German and 240
English passages, three seeds each — still the reason a topic is sized the
way it is:

| k | de coherence | biggest topic | en coherence | biggest topic |
|---|---|---|---|---|
| 8 | 0.704 | 71% | 0.561 | 44% |
| **12** | 0.656 | 46% | 0.553 | 37% |
| 16 | 0.599 | 40% | 0.591 | 29% |
| 20 | 0.613 | 30% | 0.582 | 26% |

Coherence alone always prefers fewer topics, because broad topics share terms
trivially — at four, one German topic held **71%** of the corpus, which is no
partition at all. Read beside that share and beside inter-topic overlap,
twelve was the best German point on that corpus: the lowest overlap (11%) and
the most stable across seeds. Re-measure if the corpus grows a lot.

**`TOPIC_RANDOM_STATE=42`.** The same corpus and settings must give the same
topics, or a reference dataset's topic weighting moves under its own feet
between releases.

**`TOPIC_MIN_WEIGHT=0.05`.** With no floor, `passage_topics` fills with rows
that are almost all noise.

**`TOPIC_NO_ABOVE=0.5`.** Lowering it **does not clean up a noisy fit**. Swept
from 0.02 to 1.0: below 0.5 the widespread *real* terms go first, which
promotes the noise into the top terms rather than removing it; at 0.02
coherence collapses and 120 passages fall out of every topic. Above 0.5
nothing changes, because no term reaches half the corpus.

### Not configurable, on purpose

The Jaccard threshold for carrying a label (0.4), how many excerpts the
labeller sees (4), how much of each (400 characters), how many terms the
figure's bar chart lists (30), and the streaming batch size (500) are all
constants, each named and commented where it is defined. **None is a decision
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

## Known limits of the output

Read off a real fit, and recorded in
[What Is A Topic](What-Is-A-Topic#known-limits-of-the-output): title-cased
foreign text reaching the German vocabulary, German compound fragmentation,
and three of twelve German topics being document apparatus rather than
subjects.

## Next

- [Stage: Question Generation](Stage-Question-Generation)
- [What Is A Topic](What-Is-A-Topic)

---

*Authoritative source:
[`backend/topic_modelling/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/topic_modelling/README.md)*
