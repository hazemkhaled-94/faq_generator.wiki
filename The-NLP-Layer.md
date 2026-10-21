# The NLP Layer

Sentence splitting, claim analysis, vocabulary, language detection and
three encoders — the linguistic surface every other stage reads off text.

> **No model is SERVED from here.** Everything in this package is local:
> spaCy, a language detector, and three encoders that run in the worker's
> own process.

That is what lets the fact checks run without a served model, and it is why
`make extract-revalidate` costs **seconds rather than hours**.

## The division of labour

| | Job |
|---|---|
| **The LLM** | Decides *what* to extract — the reading |
| **spaCy** | Judges *what was extracted* — the verdict |
| **The encoders** | Answer one narrow question each, where a rule cannot and a served model is too slow to ask once per candidate |

Keeping those apart is what makes a re-judgement possible without a model
call. **spaCy is never used to decide what to extract.**

## The encoders

Three files load weights, and nothing outside a worker may import them.
`tests/static/test_api_stays_light.py` pins that the API process loads none
of them.

| File | Loads | Asked |
|---|---|---|
| `embedding.py` | `EMBEDDING_MODEL` | one text's vector, for every column that holds one |
| `entailment.py` | `NLI_MODEL` | whether one premise entails one hypothesis |
| `qa.py` | `QA_MODEL` | where in a passage the answer is, or that there is none |

### One call, one judgement

`entailment.py` answers **one** question about each premise and hypothesis
pair: `judge_all` takes several pairs in one forward pass and returns one
verdict for each, judged on its own. What it replaces is a prompt that asked
a served model for four judgements at once and confused them.

Two kinds of head are accepted and **each score is read off the label the
model put beside it, never off a position**: a three-way NLI model naming
entailment/neutral/contradiction, and a two-way zero-shot head naming
entailment/not_entailment. Assuming an order silently inverts every verdict
on half the models anybody would configure — mDeBERTa-xnli and bart-mnli
are ordered opposite ways round.

Two-way heads are read beside three-way ones, and the shipped
`bge-m3-zeroshot-v2.0` is two-way. Entailment reads at most its tokenizer's
**`model_max_length`** — 512 for that model, as for `mDeBERTa-v3-base-xnli` —
so `ENCODER_MAX_TOKENS` does not apply to it unless set below that. A premise
here is a passage already sized to `EMBEDDING_MAX_TOKENS`. What a two-way head
cannot do is tell "says something different" from "does not address it", and
both are refusals here, so it costs this caller nothing.

What an encoder returns is a **probability**, which is the other reason to
prefer it to a served model answering true or false: a boolean carries no
confidence, so a deployment could not decide how sure it wants a gate to
be. `NLI_ENTAILMENT_THRESHOLD` and `QA_ANSWER_CONFIDENCE` are those
decisions.

### The extractive reader pre-filters; it does not replace

`qa.py` is SQuAD 2.0 exactly: given a question and a context, return the
answer span or say there is none. A model trained on that task has a
**no-answer head**, so "the passage does not answer this" is an answer it
was taught to give rather than a refusal it has to be talked into.

But the verifier is allowed to compose an answer the passages spread over
two sentences, and an extractive model cannot — every answer it gives is
one contiguous span. So a confident span is taken and the served model is
not called; everything else falls through to it.

The span decode is written out rather than left to
`pipeline("question-answering")`, which **transformers 5 removed**.

### Two settings, three windows

`EMBEDDING_MAX_TOKENS` is the ceiling a deployment asks for the embedder, and
`ENCODER_MAX_TOKENS` the one it asks for the other two. Each is a **ceiling**,
not a length handed to a model: each encoder is held to the window its
tokenizer declares as `model_max_length`. Entailment therefore reads at most
512 tokens with the shipped `bge-m3-zeroshot-v2.0`, and `ENCODER_MAX_TOKENS`
does not apply to it unless set below that; `xlm-roberta-large-squad2`
declares 512 as well.

## What it produces

### Sentence numbering

Chunking splits every passage into numbered sentences and **stores them**.

A fact **cites one of those numbers** rather than quoting text, so its source
span is exact by construction. A citation is either a sentence the passage
has, or one it does not.

Everything downstream rests on this numbering being **stable**. It is computed
once, by chunking, and stored — not recomputed by each reader.

A **trained** pipeline rather than the rule-based splitter, because the
rule-based one breaks German legal text on `Abs.`, `Nr.` and `z. B.`.

Its cuts are corrected after abbreviations by two per-language tables (v0.4.4).
`_ABBREVIATIONS` holds those that end no sentence on their line whatever
follows (`incl.`, `cf.`, `inkl.`, `zzgl.`, `gem.`, `Ziff.`, `Abschn.`), so
`incl. VAT` is one sentence; `_CLOSING_ABBREVIATIONS` holds those that may
end one and end none before a lower-case word or a figure (`etc.`, `No.`,
`Art.`, `max.`, `mtl.`, the weekdays). A range or a hyphenated compound is
read by its last part, so `Mo.–Fr. 8–18 Uhr` is one sentence and
`Ihre Kunden-Nr. Die Bank prüft ...` is two. A stored passage takes this only
through `make chunk-rerun`.

### The finite-verb count

Stored as `predicates` on each numbered unit, and it counts the independent
ones only: a finite verb inside a relative or other subordinate clause is not
counted, while two main clauses joined by *und* are two claims. It does two
jobs:

- It tells a sentence that **asserts** something from a heading or a caption
  — which is how extraction decides a passage is not worth a model call at
  all.
- It is what `not_atomic` counts to decide a statement carries exactly one
  claim.

**Why counting verbs replaced a similarity threshold:** counting finite verbs
is what "one claim" actually means. Measuring how many words a statement
shares with its source rejected genuine narrowings — a statement that drops a
qualifier and keeps the subject's wording scored as a reword — and let a
paraphrase through for swapping a noun.

### Content lemmas

Nouns, proper nouns and adjectives, lemmatised. Written by chunking so one
segmentation serves both stages and a topic fit **reads a column instead of
re-tokenising the corpus**.

Three deliberate exclusions sit inside that:

| Excluded | Why |
|---|---|
| **Web addresses** | Markdown renders a link as `[text](url)` and the tokenizer offers every path segment as a word. One repeated link put `publikationen`, `fokus`, `im` and `en` among the most widespread terms in a corpus |
| **Lemmas with no letter, or of one character** | A lemmatiser handed a word from another language returns the placeholder `--`. Any letter rather than every one, so a hyphenated compound such as `KI-Verordnung` is kept |
| **Lower-case nouns in a `NLP_CAPITALISED_NOUNS` language** | The German pipeline tags the English `the`, `and` and `of` as proper nouns, **and they otherwise reach the top terms of a German topic**. A capital after the first letter, as in `eGovernment`, marks a name and is kept. Since v0.4.3 a text that writes no word after its first with a capital, such as a keyword query typed all in lower case, keeps its nouns: its case says nothing |

### Lone conjunctions in the heading trail

Since v0.2.2 chunking also asks the document language's pipeline about each
segment of a passage's heading trail: one that is a single conjunction, such
as a stray *or*, is dropped from the trail, unless it is written in capitals.
A language with no pipeline drops only a segment with no letter or digit.

### Language detection

Detected on the **passage**, not inherited from its document.

Passages of one language sit inside documents labelled the other
([Measurements](Measurements) has the count), and a document-wide label read
every one of them with the wrong pipeline.

The detector may **only answer with a language `NLP_MODELS` names**, because
an answer with no pipeline behind it is a passage nothing can read. Web
addresses are stripped before detection, and the length floor is measured on
what is left.

A passage too short to judge — under 40 characters of prose — keeps its
document's language, and so does a table. It is `NULL` only when its document
has no language either. `NLP_DEFAULT_LANGUAGE` is the pipeline a text is read
with when its language is unknown or not one `NLP_MODELS` names.

## What the checks read

The fact checks are **structural**, read off a dependency parse:

| Read | Used for |
|---|---|
| Finite verbs | `not_atomic`, `asserts_nothing`, `wrong_form` |
| POS tags | Finding numbers and proper nouns for `unsupported_addition`, and the numbers the `duplicate` refusal compares |
| Morphology | Telling a referring pronoun from a reflexive or an expletive, and whether a noun before it agrees with it, for `unresolved_reference` |
| Dependency labels | Where a pronoun's own clause starts, and whether a German `es` is a correlate, for `unresolved_reference` |
| Interrogatives | `compound` — **a further question word a conjunction introduces is a second question** |
| Lemmas | The overlap behind `off_topic`, which ships off, and the `answerable_elsewhere` probe on a corpus with no vectors |

**No fact check reads a similarity.** The one similarity threshold in
extraction is the `duplicate` refusal, which compares vectors, not a parse.
Since v0.2.2 it reads one thing off the parse first: the numbers each side
names.

### When a pronoun resolves itself

Changed in v0.2.2. `unresolved_reference` used to refuse every third-person
pronoun, including one whose noun sits earlier in the same statement. Now a
**personal** pronoun is resolved, and not recorded at all, when:

- **a noun before it, outside its own clause, agrees with it.** Gender and
  number are compared where both carry them, so English *it* agrees with any
  singular noun and German *er* with a masculine singular one. Where they
  share neither, the noun has to be a subject or an object. A clause starts
  at a subordinator (`mark`, `cp`) or at a verb attached as an adverbial or
  relative clause (`advcl`, `relcl`, `acl`, `rc`) whose verb, or an
  auxiliary or copula under it, is finite; a parser naming none of them
  reads the statement as one clause, which is the safe side. A to-infinitive
  or a participle has no subject of its own, so a pronoun inside one is read
  in the clause it hangs in: *it* in *The customer has the right to return
  it* is in the customer's clause, and stays flagged;
- **it is a correlate**: a German `es` with an object or clause beside it,
  under a verb that disagrees with it in number. Where that verb agrees, the
  `es` is its subject and stands for a noun the passage named;
- **it is a possessive determiner and a noun before it agrees with it**, in
  its own clause or not, as in *The bank replaces its cards*. A German
  possessive, *ihre Karten*, needs no such rule: `de_core_news_md` tags it a
  determiner, and only a pronoun is read at all.

A noun of its own clause never resolves any other personal pronoun, because
that clause would take a reflexive: *it* in *The customer must return it* is
something the passage named before, and so is a standalone *hers*. A
demonstrative, and a pronoun with no noun before it, stay flagged.

Since v0.4.4 three more readings feed `unresolved_reference`, all on the fact
side only, through `claim()`'s references, which no question gate reads:

- **Polite *Sie* is read against its passage.** An opening *Sie* names the
  reader where the statement holds another polite form after it, or where a
  passage it was drawn from holds one inside a sentence (*Bitte geben Sie Ihre
  IBAN an*) and opens no sentence on *Sie* after a plural subject it could
  stand for (*Händler werben Kunden. Sie erhalten ...*). The fact check passes
  the passages; the question gates pass none.
- **A modifier can point outside.** A statement opening on a noun modified by
  `_ANAPHORIC_MODIFIERS` (*such a card*, *eine solche Karte*, *the
  aforementioned card*) or, on a plural noun, by `_CATAPHORIC_MODIFIERS`
  (*the following fees*) is refused as an opening demonstrative is. A figure
  counting the noun (*the following 12 months*) or the items listed after a
  colon spare it, and a singular *following* means the next one.
- **A German *dies* after a free relative stands for its clause.** *Wer die
  Karte verliert, muss dies sofort melden*: the *wer* clause, its verb hung on
  the main verb as subject or object, is a clause *dies* may stand for, as a
  *wenn* clause is.

The correlate list is German only. A language missing from it flags its
correlates as it always has.

### The numbers a statement names

The `duplicate` refusal compares the numbers two statements name before it
reads their cosine, and two statements naming different numbers are never
twins. It reads them as a multiset, so a value named twice is not a value
named once:

- **a digit keeps its surface form**, read off the token, so a figure glued
  to its unit (`45m`) or written as a time (`08:00`) still counts;
- **a number word reads as the digits it names**, German and English from
  nought to twelve and their ordinals, and only where the tagger reads it as
  a numeral: a verb or a name spelled like a number names no value. The
  cardinals, nought to twelve, are one table, `CARDINALS`, which the
  question gates read too, without the ordinals;
- **a numeral past that table reads as the word it is**, so *zwanzig
  Minuten* and *dreißig Minuten* name two numbers rather than none, though
  the German pipeline marks neither as `like_num`.

A language with no number words listed compares its digits and, where they
are tagged as numerals, whatever words `like_num` reads as numbers, as
written.

### Amounts and ordinals, since v0.4.3

An amount grouped by spaces is one figure where a currency code, symbol or
name of its language stands beside it (`5 000 Euro`, `EUR 100 000`,
`1 299,99 EUR`; the table is `AMOUNT_WORDS`) and no word labelling a
reference by its number stands before it (`Section 3 100 customers`;
`REFERENCE_LABELS`). Anywhere else the groups stay separate, as in a table
row or a phone number. So one amount written two ways agrees, and a right
total is no longer refused. Two limits remain: one group only, so
`1 000 000 EUR` stays three figures, and a two-cell table row whose second
cell is an amount (`Kontoführung 5 120 Euro`) is read as 5120.

An ordinal figure is the ordinal its word is. What a language writes after
the digits (`ORDINAL_SUFFIX`: `st`, `nd`, `rd`, `th`, and a German `.`)
makes `3rd` and *ab der 3. Mahnung* the ordinal that *third* and *dritte*
are, never the count 3, where the question gates compare a key with what
came back.

And one predicate, `is_number`, decides what a number is for the type
relabelling, the numbered-source check and a range's unit, so the pronoun
*one* in a key (*the one on file*) is no second number.

In v0.4.3 ordinals past twelve are composed from `CARDINALS` (English *th*
or *ieth*, German *t* under twenty and *st* from twenty, in every ending).
An English hyphenated ordinal (*twenty-first*) is still read as its last
word. The merged space-grouped amount is still no number to `is_number`, so
the explanation check does not see it: one figure for every reader was tried
and withdrawn, because the claim side and the passage side fold the amount
with two readers.

### What `unsupported_addition` compares, and why it is narrow

**Numbers and proper nouns only.** Both are things a writer *reports* rather
than chooses, so one appearing in a statement and nowhere in its source was
invented.

| Excluded | Why |
|---|---|
| Common nouns | A statement is supposed to name its subject in its own words |
| Verbs | The statement is written rather than quoted, so its predicate is the model's to choose |
| Named entities | The tagger's entity decision moves with the surrounding words, so the two sides never agree |

A **number keeps its surface form**, because `12,5` and `12.5` are different
values. A **proper noun is lemmatised**, so an inflection is not an addition.

## Medium models, not small

> `de_core_news_sm` does not tag a German modal as a finite verb, so
> `Ein Risikobericht muss erstellt werden` reads as **no claim at all**.

The small models silently change what a fact is. Use the medium pipelines.

## Changing `NLP_MODELS` changes what a fact is

In the same way changing the prompt does. Both are recorded on every fact —
`spacy_model`, `spacy_version`, `extraction_model`, `prompt_version` — so two
generations of the dataset can be told apart.

`spacy.__version__` is on every fact because **the parser decides the
verdicts, and two parsers are two datasets.**

### Applying a change

| Changing | Reaches the corpus by |
|---|---|
| How vocabulary or language is read | `make chunk-revocabulary` — **no re-chunk** |
| A fact check | `make extract-revalidate` — **no model call** |
| How sentences are **split** | only `make chunk-rerun`, **which takes the facts with it** |

Sentence offsets are deliberately left alone by `revocabulary`: a fact cites
one by index, so moving them would point every citation in the corpus at
different text.

## Where it is loaded

One of only three packages that load something expensive — the others are
[`database/`](Database-Schema) and [`blob_store/`](Object-Storage). A caller
asks for a sentence split; **it never loads a pipeline.**

The embedder sits here rather than beside one stage because three columns
now hold its output — `passages.embedding`, `facts.embedding` and
`questions.embedding` — and **a service may not import another service to
reach a model.** Loading one is this package's job, as building an engine
is `database/`'s.

One pipeline per language, loaded once per process. Both models are **baked
into the backend image**, because the runtime has no network. `make install`
downloads them for the host too.

Topic modelling **never imports spaCy** — it reads the lemmas chunking stored.
See
[Stage: Topic Modelling](Stage-Topic-Modelling#why-spacy-is-not-in-this-service).

## Configuration

| Setting | What it does |
|---|---|
| `NLP_MODELS` | The spaCy pipeline per language, **and** the languages the detector may answer with. One list, so the two cannot disagree |
| `NLP_DEFAULT_LANGUAGE` | The pipeline a text is read with when its language is unknown or not one `NLP_MODELS` names. Must be one of the languages `NLP_MODELS` names |
| `NLP_CAPITALISED_NOUNS` | Languages where capitalisation is not evidence of a proper noun, and a lower-case noun is foreign in a text that writes some word after its first with a capital. Empty is valid |

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).
All three are **fixed**: served read-only from the deployment and never
stored, so changing one needs a restart.

Only those three are read here. The encoder settings are the caller's — the
stage that wants one loads it and passes the name in — and they are
catalogued under `platform`, because one model serves every stage:
`EMBEDDING_MODEL`, `EMBEDDING_MAX_TOKENS`, `NLI_MODEL`,
`NLI_ENTAILMENT_THRESHOLD`, `QA_MODEL`, `QA_ANSWER_CONFIDENCE` and
`ENCODER_MAX_TOKENS`. See
[Configuration Reference](Configuration-Reference#platform--the-encoders).

## Tools

| Tool | Why this one |
|---|---|
| **spaCy** | Sentence boundaries, the morphology and dependency parse the finite-verb count reads, and the lemmas |
| **lingua** | Answers from a closed set of languages and is confident on short text, which a passage often is |
| **sentence-transformers** | Reads the checkpoint's own `1_Pooling` config rather than assuming the mean — a model trained to be read off its CLS token was being averaged |
| **transformers** | Its text-classification pipeline hands back label names, so no NLI verdict is read off an index. The QA task was removed in transformers 5, so that span decode is written out here |

spaCy and lingua are baked into the backend image, because the runtime has
no network. **The encoder weights are not** — they are fetched on first use
into the `models` volume, which is why a worker's first start is slow and
looks like nothing happening.

## Known edges

- **The small spaCy models change what a fact is.**
- **The detector cannot answer with a language `NLP_MODELS` does not name.** A
  French passage in a German corpus is read as German or English, whichever it
  scores higher as. Adding French means adding its pipeline.
- **Sentence numbering is stored, not recomputed.** Changing `NLP_MODELS`
  after a corpus is chunked leaves every stored citation resolving against the
  old split.
- **A spelled-out number in a bridge counts as a unit.** Since v0.3.0
  `unsupported_addition` reads a number word as its figure for a fact drawn
  from one passage, as the `duplicate` refusal does, so `two parties` drawn
  from a source writing `2 parties` is supported. A bridge's check does not:
  `like_num` is true of *two*, so the same statement written as a bridge is
  still refused.
- **Correlates are listed for German only, and number words for German and
  English.** A language missing from those lists keeps flagging its
  correlates as dangling, and compares its number words as written.
- **A language added to `NLP_MODELS` needs its word-table rows.** Since
  v0.2.2 `tests/static/test_language_tables.py` holds every table keyed by
  language, the correlates and the prompt names excepted, to the languages
  `NLP_MODELS` names, so a language added without its count, polarity,
  purpose and number rows fails that test, naming each table, rather than
  leaving those rules silently off.
- **One capital switches the case rule back on.** A query typed all in lower
  case keeps its nouns, but one capitalised word in it, a brand as in
  `girokonto kündigungsfrist Sparkasse`, makes the text read as written with
  capitals, and in a language named in `NLP_CAPITALISED_NOUNS` its
  lower-case nouns are dropped as foreign again.
- **Title-cased foreign text defeats the capitalisation rule**, which is how
  English function words reached the German topic vocabulary. See
  [What Is A Topic](What-Is-A-Topic#known-limits-of-the-output).
- **A German *dies* after a clause stands for that clause, even where it
  names a thing.** After a *wenn* clause or a free relative (*Wer ein Konto
  eröffnet, erhält dies per Post.*) the reference is read as resolved.
- **A list said to follow is taken as given wherever a figure or a colon
  stands**: *The following fees apply: see the price list.* validates.
- **A verb-first condition still leaves its pronoun unresolved.** *Wird eine
  Karte gestohlen, muss sie sofort gesperrt werden* is refused, as is an
  English *this* standing for an *if* clause: the readings that free them
  also resolve sentences a reader cannot.

## Next

- [What Is A Fact](What-Is-A-Fact) — what the checks decide
- [The LLM Layer](The-LLM-Layer) — the reading, as opposed to the judging

---

*Authoritative source:
[`backend/nlp/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md)*
