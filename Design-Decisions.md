# Design decisions

Each entry gives the decision, the main reason and the consequence. Run
figures are on [Measurements](Measurements) only.

## A citation is an index, not a quote

Every sentence of a passage is numbered. A fact cites "sentence 4", and the
span is resolved afterwards. A citation cannot be approximately right, so no
similarity threshold decides whether it holds. `EXTRACTION_DUPLICATE_COSINE`
only decides whether a fact repeats another.

## Failed rows are stored

A fact that fails a check and a question that fails a gate are stored with
the reason, because the failure rate measures the models. `GET /facts/quality`
and `GET /questions/quality` report it. Read the yield for a release, not the
share of rows accepted.

## Counting finite verbs checks one claim

`not_atomic` counts finite verbs, which is what "one claim" means. A count of
words shared with the source rejected real narrowings and accepted a
paraphrase that swapped one noun.

## `unsupported_addition` compares numbers and proper nouns only

A writer reports numbers and proper nouns rather than choosing them, so one
missing from the source was invented. Common nouns and verbs are the
writer's own words. Named entities are excluded because the tagger's
decision moves with the surrounding words, so the two sides never agree.

## The checks are structural

The checks read a spaCy dependency parse, never an LLM judge. A change to
them reaches a corpus without a model call: `make extract-revalidate` takes
seconds where `extract-rerun` takes hours and returns the same statements.

## The atomic cap

Without a cap, a passage yields one atomic fact per sentence and the digests
are lost. `EXTRACTION_MIN_OTHER_SHARE` floors the non-atomic share, which
caps the atomic ones. Facts asserting a number, a date or a name are kept
first. The cap is never below a passage's sentences and list items together.

## NMF, not LDA

LDA is defined over counts, and a tf-idf weighted input contradicts its
likelihood. Weighting also stops one vocabulary from dominating every topic.

## One topic model per language

A joint model spends its topics telling languages apart: "delivery" and
"Lieferung" share no characters. Topic numbers mean something only within a
language.

## A passage is the topic document

A sentence has too few content tokens to express a mixture of topics. A
passage has enough, and it is the unit a fact cites.

## The topic count follows the corpus

`TOPIC_PASSAGES_PER_TOPIC` sets the count, and `TOPIC_NUM_TOPICS` is a
ceiling, because a fixed count gives the smaller language slivers that yield
almost no questions. Coherence alone prefers fewer topics, so read it beside
the largest topic's share of its language and topic overlap.

## `TOPIC_NO_ABOVE` does not fix noise

Lowering it removes widespread real terms first, which promotes noise into
the top terms, and far enough, passages fall out of every topic. Raising it
changes nothing where no term reaches the share.

## A fit is the whole corpus

NMF estimates every component jointly, so a new document makes every topic
stale. Gensim's `update()` is unused: it drops novel terms and makes the
result depend on ingestion order.

## `answer_form` is a column

One prompt demanded a short noun phrase with no verb, so every question was
a lookup. The verb rule applies to a `value` only, an `explanation` is
refused for carrying no verb, and each form has its own bounds.

## Difficulty is derived

Five things count one point each: 0 to 1 is easy, 2 medium, 3 or more hard.
There are three scopes, because `cross_document` implies `multi_passage`.
Nothing is weighted: a weighting is an opinion. The band grades
retrieval spread, not hardness.

## `cognitive_level` is a second axis

Difficulty says how hard an answer is to find. A question spanning two
documents can still be a bare lookup, and a set that is all `recall` is a
lookup benchmark. `implication` and `application` make the column a
measurement: the conclusion is not in the material.

## The fact sample cap does not flush whole passages

A sample must not be a flushed group plus the next passage added whole.
Where the median passage held more validated facts than the cap, every
sample was one passage and the multi-topic scope was unreachable.

## A same-document pair is the most similar passage

A topic in one document has no cross-document question, so a wide sample
pairs a second passage of the same document: the one most like the first,
with reading order breaking ties. `QUESTIONS_MEETS_FLOOR` ships off.

## The writer's citation decides the label

Facts paired only because they came from different documents have nothing to
do with each other, and the writer answers one. A draft that cites fewer
passages than planned stands, and its band is read off what it cited. Only a
refused draft is written again.

## The verifier is a different model

A model marking its own work recovers what it just wrote, so the gate passes
everything. When the verifier is the writer, the entailment pass is off and
the worker warns on every start. The opinion gates are off when the phrasing
model (`QUESTIONS_PHRASING_MODEL`, or the verifier when unset) is the
verifier. Recoverability stays on.

## An unanswerable question is one the passages do not settle

"Not stated" is not "no answer": a passage that refutes a premise, closes a
list or states a covering rule answers the question. The verifier returns
`answers`, `refutes`, `rule` or `silent` over the cited passages and then a
corpus probe, which also reads the passages beside each cited one. The
verdict is an opinion with no margin, so it moves no confidence. `off_topic`
ships off: it refused questions about the material and found none about
anything else.

## The model-judged `wrong_type` was removed

The verifier accepted a bare counting question written into a `reason` slot,
and a yes-or-no judgement from a model this size is worth nothing. A kind
declares an answer form, and `wrong_form` reads the answer against it. The
rule-based `wrong_type` stays where a rule can say so. `compound` flags a
further question word that a conjunction introduces.

## No gate for a question that rearranges its fact

Two formulations were tried on real rows and both refused good questions
such as "Wie hoch war die Arbeitslosenquote im August 2025?". For one atomic
fact, a good question is the fact minus its answer.

## Short answers are valid

A length floor on a `value` answer refuses `70%`, `2025` and single proper
nouns. `QUESTIONS_ANSWER_CHARS` gives `value` the lowest floor, and the shape
is checked instead.

## A twin is judged by what the two cite

A cosine over question text cannot tell a twin from a neighbour. The bar
depends on citations: a shared fact takes the lowest, a shared passage a
higher one, nothing shared only a near-identical pair. A different question
word lifts any pair to the highest. The check skips pairs across languages
and answerable against unanswerable. It misses twins that share only a
passage or differ in question word.

## The release is drawn after the run

Gates leave a set skewed, so the run overgenerates and the release is drawn
afterwards. The draw balances four marginals: answerability, band, kind and
language. An even spread of kinds within each band is unreachable, because a
short `factoid` value cannot earn a `hard` question's length point. The draw
goes in md5 order of the id and keeps one question per twin group. It does not
rank quality, because the stored signals are too weak.

## The API never does the work

A conversion inside the process that serves JSON holds the request for
minutes. No route runs a stage: the API reads and writes queues, and workers
do the work. `POST /pipeline/run` asks Dagster to launch its corpus job and
returns at once.

## Nothing starts by itself

A row arrives `new`, which no worker looks at, and a stage never starts
another. Dagster's schedule and `arrivals` sensor ship stopped. The
`progress` sensor ships running and only watches.

## The stages stay out of Dagster

The watch loop, the lease sweep and `FOR UPDATE SKIP LOCKED` work. Moving the
stages into ops would discard them to put a long model call inside an op. The
orchestrator runs in its own image and holds no credential for the
application database or the object store.

## A lease is a heartbeat

The worker refreshes its claim every 30 seconds, and a claim unrefreshed for
five minutes is swept as abandoned, the same for every stage. A lease per
stage had to cover the worst case, which for a whole topic is days. The next
run fails a dead worker's row, and `retry` returns it.

## One name for the tokenizer and the embedder

`EMBEDDING_MODEL` sizes a passage and embeds a question. Two names would let
a passage be silently truncated at embed time and misreport coverage.

## The embedding model stays local

The duplicate gate embeds every candidate question, tens of thousands of
vectors, and a hosted API would bill for each. The cost is memory in every
`extract-worker` and `question-worker`.

## `enforce_same_font` is off in Docling

On, a text cell is cut wherever the font changes, including at an
f-ligature: hundreds of spurious splits in one document, none with it off.

## Language is detected per passage

A file labelled in one language holds passages in the other, such as a
summary or an appendix. A document-wide label reads them with the wrong
pipeline.

## Medium spaCy models

`de_core_news_sm` does not tag a German modal as a finite verb, so "Ein
Risikobericht muss erstellt werden" reads as no claim.

## No character floor or ceiling in chunking

A character count is a different unit from the token budget. A ceiling fired
before the budget and discarded whole tables within it.

## A `row_header` cell is not a header row

Reading it as a header leaves most cells with no row label. It marks the stub
in the first column of an ordinary data row.

## Logs and tables are separate dashboards

Logs say what happened once, and the tables say what is true now. A row a
worker died holding logged nothing and is still counted in dashboard 1.

## `make spend` reads the logs

Cost is a property of what already happened, and the log line carries the
tokens and the price. A second counter would need to be kept in step.

## Next

- [Limitations And Roadmap](Limitations-And-Roadmap)
- [Architecture](Architecture)
- [FAQ](FAQ)
