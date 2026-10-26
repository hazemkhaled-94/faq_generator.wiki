# The NLP Layer

Sentence splitting, claim analysis, vocabulary, language detection and three
encoders: the linguistic readings every other stage takes from text.

No model is served from here. Everything is local: spaCy, a language
detector, and three encoders that run in the worker's own process. The fact
checks therefore run without a served model, and `make extract-revalidate`
takes seconds.

## The division of labour

The LLM decides what to extract. spaCy judges what was extracted and never
decides what to extract, so a re-judgement needs no model call. The encoders
answer one narrow question each, where a rule cannot and a served model is too
slow to ask once per candidate.

## The encoders

Three files load weights. Only workers may import them, and the API loads none
(`tests/static/test_api_stays_light.py`).

| File | Loads | Asked |
|---|---|---|
| `embedding.py` | `EMBEDDING_MODEL` | one text's vector, for every column that holds one |
| `entailment.py` | `NLI_MODEL` | whether one premise entails one hypothesis |
| `qa.py` | `QA_MODEL` | where in a passage the answer is, or that there is none |

`EMBEDDING_MAX_TOKENS` is the ceiling for the embedder and
`ENCODER_MAX_TOKENS` the ceiling for the other two. Each encoder is also held
to the window its tokenizer declares as `model_max_length`. Entailment
therefore reads at most 512 tokens with the shipped `bge-m3-zeroshot-v2.0`,
and `ENCODER_MAX_TOKENS` applies to it only when set below 512.

### One call, one judgement

`entailment.py` judges premise and hypothesis pairs, several per forward pass
(`judge_all`). It accepts a three-way NLI head or a two-way zero-shot head (the
shipped model) and reads each score off the label the model put beside it,
never off a position. A checkpoint whose labels are not an NLI model's is
refused.

The encoder returns a probability, so a deployment decides how sure a gate
must be: `NLI_ENTAILMENT_THRESHOLD` for entailment, `QA_ANSWER_CONFIDENCE` for
the reader.

### The extractive reader pre-filters

`qa.py` returns the answer span for a question and a context, or says there is
none. The verifier may compose an answer from two sentences, which an
extractive model cannot, so only a confident span is taken and everything else
falls through to the served model. The span decode is written out because
transformers 5 removed the question-answering pipeline.

## What it produces

### Sentence numbering

Chunking splits every passage into numbered sentences and stores them once. A
fact cites a sentence number instead of quoting text, so a citation either
names a sentence the passage has or it does not. A trained spaCy pipeline
splits sentences, because the rule-based splitter breaks German legal text on
`Abs.`, `Nr.` and `z. B.`.

Two per-language tables correct the cuts after abbreviations.
`_ABBREVIATIONS` holds those that end no sentence on their line (`incl.`,
`inkl.`, `gem.`, `Ziff.`), so `incl. VAT` is one sentence.
`_CLOSING_ABBREVIATIONS` holds those that may end one but end none before a
lower-case word or a figure (`etc.`, `No.`, `Art.`, the weekdays). A range or
a hyphenated compound is read by its last part, so `Mo.–Fr. 8–18 Uhr` is one
sentence. A stored passage takes a change only through `make chunk-rerun`.

### The finite-verb count

Each numbered unit stores its count of independent finite verbs as
`predicates`. A finite verb in a relative or other subordinate clause is not
counted, and two main clauses joined by *und* are two claims. The count does
two jobs:

- It tells a sentence that asserts something from a heading or a caption, so
  extraction skips a passage not worth a model call.
- It is what `not_atomic` counts to decide that a statement carries exactly
  one claim.

### Content lemmas

Chunking writes the lemmas of nouns, proper nouns and adjectives, so a topic
fit reads a column instead of re-tokenising the corpus. Three kinds are left
out:

| Excluded | Why |
|---|---|
| Web addresses | The tokenizer offers every path segment of a rendered link as a word |
| Lemmas with no letter, or of one character | A lemmatiser given a word from another language returns the placeholder `--`. Any letter suffices, so `KI-Verordnung` is kept |
| Lower-case nouns in a `NLP_CAPITALISED_NOUNS` language | The German pipeline tags the English `the`, `and` and `of` as proper nouns, and they would reach the top terms. A capital after the first letter (`eGovernment`) marks a name and is kept. A text with no capital after its first word, such as a lower-case query, keeps its nouns |

Chunking also drops a heading-trail segment that is a single conjunction (a
stray *or*), unless written in capitals.

### Language detection

The language is detected on the passage, not inherited from the document.
See [Measurements](Measurements) for how many passages differ from their
document. The detector may answer only with a language `NLP_MODELS` names. Web
addresses are stripped before detection.

A passage under 40 characters of prose, and a table, keep the document's
language. The language is `NULL` only when the document has none either.
`NLP_DEFAULT_LANGUAGE` is the pipeline for a text whose language is unknown or
not in `NLP_MODELS`.

## What the checks read

The fact checks are structural, read off a dependency parse:

| Read | Used for |
|---|---|
| Finite verbs | `not_atomic`, `asserts_nothing`, `wrong_form` |
| POS tags | Numbers and proper nouns for `unsupported_addition`, and the numbers the `duplicate` refusal compares |
| Morphology | Telling a referring pronoun from a reflexive or an expletive, and whether a noun before it agrees, for `unresolved_reference` |
| Dependency labels | Where a pronoun's own clause starts, and whether a German `es` is a correlate |
| Interrogatives | `compound`: a further question word after a conjunction is a second question |
| Lemmas | The overlap behind `off_topic` (ships off) and the `answerable_elsewhere` probe |

No fact check reads a similarity. The one similarity threshold in extraction
is the `duplicate` refusal, which compares vectors after comparing the numbers
each side names.

### When a pronoun resolves itself

`unresolved_reference` refuses a third-person pronoun unless its own statement
resolves it. A personal pronoun is resolved, and not recorded, when:

- A noun before it, outside its own clause, agrees with it in gender and
  number where both carry them. Where they share neither, the noun has to be a
  subject or an object. A clause starts at a subordinator (`mark`, `cp`) or at
  a verb attached as an adverbial or relative clause (`advcl`, `relcl`, `acl`,
  `rc`) whose verb is finite. A pronoun in a to-infinitive or participle is
  read in the clause it hangs in, so *it* in *The holder has the right to
  return it* stays flagged.
- It is a correlate: a German `es` with an object or clause beside it, under a
  verb that disagrees with it in number.
- It is a possessive determiner and a noun before it agrees (*The bank
  replaces its cards*).

A noun of its own clause never resolves any other personal pronoun, because
that clause would take a reflexive. A demonstrative, and a pronoun with no
noun before it, stay flagged.

Three more readings apply to facts only:

- An opening polite *Sie* names the reader where the statement holds another
  polite form after it, or where a source passage holds one inside a sentence
  and no sentence there opens on *Sie* after a plural subject it could stand
  for.
- A statement opening on a noun modified by `_ANAPHORIC_MODIFIERS` (*such a
  card*) or, on a plural noun, by `_CATAPHORIC_MODIFIERS` (*the following
  fees*) is refused as an opening demonstrative is. A figure counting the noun
  (*the following 12 months*) or items listed after a colon spare it.
- A German *dies* after a free relative stands for its clause, as after a
  *wenn* clause.

### The numbers a statement names

The `duplicate` refusal compares the numbers two statements name, as a
multiset, before it reads their cosine. Statements naming different numbers
are never twins.

- A digit keeps its surface form, so `45m` and `08:00` count.
- A number word reads as the digits it names: German and English nought to
  twelve and their ordinals, where the tagger reads it as a numeral. The
  cardinals are one table, `CARDINALS`, which the question gates read too.
- A numeral past that table reads as the word it is, so *zwanzig Minuten* and
  *dreißig Minuten* name two numbers.

An amount grouped by spaces is one figure where a currency code, symbol or
name stands beside it (`5 000 Euro`, `EUR 100 000`; `AMOUNT_WORDS`) and no
reference label stands before it (`Section 3 100 customers`;
`REFERENCE_LABELS`). Limits: one group only, so `1 000 000 EUR` stays three
figures, and `Kontoführung 5 120 Euro` in a two-cell table row is read as
5120.

`ORDINAL_SUFFIX` (`st`, `nd`, `rd`, `th`, a German `.`) makes `3rd` and *ab
der 3. Mahnung* ordinals, never the count 3. An English hyphenated ordinal
(*twenty-first*) is read as its last word. One predicate, `is_number`, decides
what a number is for the type relabelling, the numbered-source check and a
range's unit.

### What `unsupported_addition` compares

Only numbers and proper nouns, both things a writer reports rather than
chooses. One that appears in a statement and nowhere in its source was
invented.

Common nouns and verbs are left out because the writer chooses them. Named
entities are left out because the tagger's entity decision moves with the
surrounding words, so the two sides never agree.

A number keeps its surface form, because `12,5` and `12.5` are different
values. A proper noun is lemmatised, so an inflection is not an addition.

## Medium models, not small

`de_core_news_sm` does not tag a German modal as a finite verb, so `Ein
Risikobericht muss erstellt werden` reads as no claim at all. The small models
silently change what a fact is. Use the medium pipelines.

## Changing `NLP_MODELS` changes what a fact is

Changing the prompt does too. Both are recorded on every fact (`spacy_model`,
`spacy_version`, `extraction_model`, `prompt_version`), because the parser
decides the verdicts and two parsers are two datasets.

| Changing | Reaches the corpus by |
|---|---|
| How vocabulary or language is read | `make chunk-revocabulary`, with no re-chunk |
| A fact check | `make extract-revalidate`, with no model call |
| How sentences are split | `make chunk-rerun` only, which takes the facts with it |

`revocabulary` leaves sentence offsets alone, because facts cite them.

## Where it is loaded

The package is one of three that load something heavy, with
[`database/`](Database-Schema) and [`blob_store/`](Object-Storage). A caller
asks for a sentence split and never loads a pipeline. One pipeline per
language is loaded once per process. spaCy's pipelines and lingua are baked
into the backend image; `make install` downloads them for the host. Topic
modelling never imports spaCy: it reads the lemmas chunking stored. See
[Stage: Topic Modelling](Stage-Topic-Modelling#why-spacy-is-not-in-this-service).

## Configuration

| Setting | What it does |
|---|---|
| `NLP_MODELS` | The spaCy pipeline per language, and the languages the detector may answer with |
| `NLP_DEFAULT_LANGUAGE` | The pipeline for a text whose language is unknown or not in `NLP_MODELS`. Must be one of its languages |
| `NLP_CAPITALISED_NOUNS` | Languages where capitalisation is not evidence of a proper noun. Empty is valid |

The values are in
[`configs/env/backend.env`](https://github.com/hazemkhaled-94/qa_generator/blob/main/configs/env/backend.env).
All three are fixed: served read-only and never stored, so a change needs a
restart.

The encoder settings belong to the callers and are catalogued under
`platform`: `EMBEDDING_MODEL`, `EMBEDDING_MAX_TOKENS`, `NLI_MODEL`,
`NLI_ENTAILMENT_THRESHOLD`, `QA_MODEL`, `QA_ANSWER_CONFIDENCE` and
`ENCODER_MAX_TOKENS`. See
[Configuration Reference](Configuration-Reference#platform-the-encoders).
Encoder weights are fetched on first use into the `models` volume, so a
worker's first start is slow.

## Tools

spaCy gives sentence boundaries, the parse the finite-verb count reads and the
lemmas. lingua answers from a closed set of languages and is confident on
short text. sentence-transformers reads the checkpoint's own `1_Pooling`
config. transformers returns label names, so no verdict is read off an index.

## Known edges

- The small spaCy models change what a fact is.
- The detector cannot answer with a language `NLP_MODELS` does not name. A
  French passage in a German corpus is read as German or English.
- Sentence numbering is stored, not recomputed. After `NLP_MODELS` changes on a
  chunked corpus, stored citations still resolve against the old split.
- A bridge's `unsupported_addition` check does not read a number word as its
  figure, so `two parties` is refused where the source writes `2 parties`.
- Correlates are listed for German only, and number words for German and
  English. A language missing from those lists keeps flagging its correlates
  and compares its number words as written.
- A language added to `NLP_MODELS` needs its word-table rows.
  `tests/static/test_language_tables.py` fails, naming each table, when one
  is missing.
- One capital switches the case rule back on. In `girokonto kündigungsfrist
  Musterbank`, the lower-case nouns are dropped as foreign again in a language
  named in `NLP_CAPITALISED_NOUNS`.
- Title-cased foreign text defeats the capitalisation rule; see
  [What Is A Topic](What-Is-A-Topic#known-limits-of-the-output).
- A German *dies* after a clause stands for that clause, even where it names a
  thing (*Wer ein Konto eröffnet, erhält dies per Post.*).
- A list said to follow is taken as given wherever a figure or a colon stands:
  *The following fees apply: see the price list.* validates.
- A verb-first condition leaves its pronoun unresolved: *Wird eine Karte
  gestohlen, muss sie sofort gesperrt werden* is refused.

## Next

- [What Is A Fact](What-Is-A-Fact)
- [The LLM Layer](The-LLM-Layer)

---

*Authoritative source:
[`backend/nlp/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md)*
