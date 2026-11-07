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

[`backend/nlp/windows.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/windows.py) holds each encoder to its own window: `EMBEDDING_MAX_TOKENS` for
the embedder and `ENCODER_MAX_TOKENS` for the other two. Each encoder is also held
to the window its tokenizer declares as `model_max_length`. Entailment
therefore reads at most 512 tokens with the shipped `bge-m3-zeroshot-v2.0`,
and `ENCODER_MAX_TOKENS` applies to it only when set below 512.

### One call, one judgement

`entailment.py` judges premise and hypothesis pairs, several per forward pass
(`judge_all`). It accepts a three-way NLI head or a two-way zero-shot head (the
shipped model) and reads each score off the label the model put beside it,
never off a position. A checkpoint whose labels are not an NLI model's is
refused. Weights load in full precision, since half precision is many times
slower on a CPU.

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

The splitter's cuts are also corrected where a statement would not end:

- Inside a word joined by a slash or a dash, and before a clause opened by a
  comma.
- After an abbreviation that never ends a sentence (`incl. VAT`,
  `gem. Ziff. 3`) on its line.
- After one that may (`etc.`, `Art.`, `Mo.–Fr.`) when a lower-case word
  follows, or a figure on its line (`max. 3 days`, `Sect. 4.`; not `etc.`
  before a line opening `2.`).
- Before a figure that ends a sentence on its line (`EUR 5.`, `Ziffer 3.`).
- After an amount or other figure with no full stop, when its currency or a
  lower-case word follows on its line (`1.000,18 EUR`, `56.455,35 EUR an`,
  `gem. Ziff. 3 eine Gebühr`), and before a full stop standing alone. An
  item's number or a table cell before a capitalised word keeps its cut.
- Between an item's number and the item. Only a number opening its line
  numbers an item.

A slash or a dash after a sentence end and a space opens the next sentence, so
`inkl. / zzgl. Versand` stays whole.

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
| Lemmas with no letter, or of one character, and words with no letter | A lemmatiser given a word from another language returns the placeholder `--`. Any letter suffices, so `KI-Verordnung` is kept. A figure the lemmatiser gives a letter (`3.948.006,39r`, a range `3667–5224r`) is no word, so a range key agrees with its ends written apart |
| Lower-case nouns in a `NLP_CAPITALISED_NOUNS` language | The German pipeline tags the English `the`, `and` and `of` as proper nouns, and they would reach the top terms. A capital after the first letter (`eGovernment`) marks a name and is kept. A text with no capital after its first word, such as a lower-case query, keeps its nouns |

Chunking also drops a heading-trail segment that is a single conjunction (a
stray *or*), unless written in capitals.

### Language detection

The language is detected on the passage, not inherited from the document.
See [Measurements](Measurements) for how many passages differ from their
document. The detector may answer only with a language `NLP_MODELS` names. Web
addresses are stripped before detection.

A passage too short to judge, and a table, keep the document's language. A
passage surely in another language reads `None`: it is kept, no topic is
fitted over it, extraction never reads it (chunking stores it as already
extracted and logs how many), and the pipeline of `NLP_DEFAULT_LANGUAGE`
segments it. It is read line by line over every language, at the document
gate's confidence (0.7). A line counts for the language it reads as. A table
row, a line of names or titles (most words start with a capital) and a line
too short to tell count for none. The passage is outside when more of its
characters read as another language than as a configured one.
`NLP_DEFAULT_LANGUAGE` is also the pipeline for a text whose language is
unknown or not in `NLP_MODELS`.

A second detector reads the document once at parse (`document_language`). A
document in a language `NLP_MODELS` does not name is refused, naming its
language. A body of figures, units and abbreviations that no language holds
at 0.7 confidence is not refused.

### List markers

[`backend/nlp/markers.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/markers.py) is the one pattern for what opens a line of a list: a dash or a
bullet, or a number, a letter or a roman numeral closed by a full stop or a
bracket (`3.`, `a)`, `(ii)`, `α)`). Every reader of a list builds on it: the
sentence splitter, the quote check in [`backend/nlp/text.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/text.py), and extraction's
`PassageToExtract.items` and cited list lines. It holds no word of any
language, so a newly configured language supplies nothing. It sits apart so
that the API, which counts a passage's items, loads no pipeline.

### Mending a broken word

[`backend/nlp/text.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/text.py) rejoins a word a converter broke across two lines at a hyphen. The
hyphen stays only where the document prints the word whole elsewhere:
`third- party` becomes `third-party` in a document that prints `third-party`,
and `thirdparty` in one that never does.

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
values. A proper noun is lemmatised, so an inflection is not an addition. One
holding no letter keeps its text, as a number does, because the German
lemmatiser suffixes a range it calls a name (`3965–4092-`), so such a range
agrees with its ends written apart.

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

## Adding a language

German and English are configured. Most readings are Universal Dependencies
features; a handful are word lists.

### 1. Configure it

On a chunked corpus, run `make chunk-revocabulary` after the change, then
`make extract-start`.

| Where | What |
|---|---|
| `NLP_MODELS` | `xx:xx_core_news_md`. Names the pipeline for a language and the languages the detector may answer with |
| `NLP_CAPITALISED_NOUNS` | Add the code only if the language writes every noun with a capital |
| `TOPIC_LANGUAGE_NAMES` | `xx:Name`. What the topic-naming prompt calls the language |
| `EMBEDDING_MODEL` | Check that the model covers the new language |

Use medium (`_md`) or large (`_lg`) pipelines. `de_core_news_sm` does not tag a
German modal as a finite verb, which changes what `not_atomic` means. A
pipeline named `_sm` or without word vectors loads with a warning.

### 2. Add the language to the word lists

A language missing from a list means that gate silently never fires for it.
[`test_language_tables.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/tests/static/test_language_tables.py) holds
the tables keyed by language code to `NLP_MODELS`. It cannot see `_AGENTS`,
`_HOW_MANY` and `_ASKING`, which hold every language's words in one set or
pattern.

| List | Where | What goes in it | Example |
|---|---|---|---|
| `_DIVISIONS` | [`question_generation/gates.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/gates.py) | Words naming a division of a document's layout | `Abschnitt`, `section` |
| `_NORMATIVE` | same | Words naming a unit of what a document lays down | `Artikel`, `clause` |
| `_DOCUMENTS` | same | Words naming a document type, never a subject | `Richtlinie`, `guideline` |
| `_ATTRIBUTIONS` | same | Words that attribute what follows to a source | `laut`, `according` |
| `_AUTHORS` | same | The entity labels of your pipeline for a person and an organisation, which make a proper noun beside a year an author | `PER`, `PERSON` |
| `_QUESTION_MARKS` | same | The mark a question ends with. A language missing here is held to no mark | `?` |
| `_AGENTS` | same | Interrogatives that ask after a party, not a thing | `wer`, `who` |
| `_HOW_MANY` | same | The opening of a question asking for a count | `wie viele`, `how many` |
| `_COUNTS` | same | Counts written out, read off `CARDINALS` in [`analysis.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/analysis.py) | `zwei`, `two` |
| `_ASKED_FOR` | same | Question openings and the kinds each asks for, the primary first | `warum`, `why` |
| `_ASKS_HOW_MANY` | same | How a question asks for a count anywhere in it | `wie vielen`, `how many` |
| `_ASKING_ADVERBS` | same | Question words the tagger reads as something else | `worauf` |
| `_RELATES` | same | Lemmas by which a question claims a relation. A compound question that says one is refused | `unterscheiden`, `differ` |
| `_POLARITY` | same | Words answering a yes-or-no question by polarity | `nein`, `not` |
| `_PURPOSE` | same | How the material says why: what a `reason` slot is dealt | `damit`, `so that` |
| `_INTERROGATIVES` | [`analysis.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/analysis.py) | The fine tags your pipeline gives a question word, where its morphology does not say `PronType=Int` | `WP`, `PWS` |
| `_ANAPHORIC` | [`analysis.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/analysis.py) | Adjectives pointing back at something already said, read by the question side and, as the head of the phrase a fact opens with (`The latter costs 5 EUR`), by the fact check | `besagt`, `aforementioned`, `latter` |
| `_OTHER` | same | The word for the rest of a set, as a lemma. As a subject with no noun of its own opening a statement (`The others are free`) it stands for a set named before. A language with no row reads none | `anderer`, `other` |
| `_ASKING` | same | Words a tagger reads as demonstrative that ask rather than point | `wessen`, `whose` |
| `_SPELLING` | same | How the language writes a cardinal: nought to nineteen, the tens, hundred, thousand, and how they join. `CARDINALS` is built from it | `fünf`, `twenty` |
| `CARDINALS` | same | Every cardinal `_SPELLING` spells, each as its value. The fact dedup gate and the question gates read it | `zwei`, `one` |
| `DECIMAL_MARK` | same | The decimal mark. One such mark before three digits is a fraction, not thousands | `,`, `.` |
| `AMOUNT_WORDS` | same | Currency codes and names beside which a space-grouped number is one figure (`5 000 Euro`). One group only: `1 000 000 EUR` stays three figures | `EUR`, `Euro`, `pound` |
| `CALENDAR_NAMES` | [`analysis.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/analysis.py) | The month and weekday names, plurals and adverbs included, each folded to one base form (`montags` to `montag`, `Tuesdays` to `tuesday`), which the fact check reads as dates whatever the tagger calls them. A language without a row reads them by tag | `Januar`, `montags` |
| `WEEKDAYS` | [`analysis.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/analysis.py) | Which of those base forms are weekdays, as against months, by language: the dedup gate reads the two classes apart | `montag`, `tuesday` |
| `_CALENDAR_TAGS` | same | The tags a month or weekday carries, so a verb spelled like a month (`may`) is none | `NOUN`, `PROPN` |
| `CALENDAR_ABBREVIATIONS` | [`analysis.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/analysis.py) | The abbreviations of the same names (`Mo.`, `Dez.`, `Mon`, and the stem `Sonn-`), read of the cited text only and only as the text writes one: capitalised, dotted or in a range. The cited text's compounds and ranges (`Samstagvormittag`, `Montag-Freitag`) are read for the names they open with. All of it can only add support | `Mo`, `Dec` |
| `REFERENCE_LABELS` | same | Words that label a reference by a number: no amount follows (`Section 3 100 customers`) | `Abschnitt`, `Section` |
| `_NUMBER_WORDS` | same | `CARDINALS` and the ordinals, each as its digits. The dedup gate compares numbers by it | `zwei`, `second` |
| `_ORDINALS` | same | The ordinals `_NUMBER_WORDS` holds. An English hyphenated ordinal (`twenty-first`) is read as its last word | `zweite`, `second` |
| `_ORDINAL_FORMS` | same | How the ordinals from thirteenth on are composed from a cardinal and its value, each form a written one takes. A language with no row composes none | `dreizehnte`, `thirteenth` |
| `ORDINAL_SUFFIX` | same | What follows the digits of an ordinal figure: `3rd`, a German `3.` | `st`, `nd`, `rd`, `th`, `.` |
| `COMPARISON_TAG` | same | The tag the language's tagger gives the particle a comparison turns on, so a noun it governs counts as a phrase of a comparison answer. An empty tag reads none; English reads `than` as an ordinary preposition | `KOKOM` |
| `_CORRELATES` | same | Pronouns standing for an object or clause, not a noun | `es` |
| `_PLACEHOLDER_GENDER` | same | The gender the placeholder pronoun before a clause carries, `None` where the pipeline marks none on it. A language with no row has no placeholder read: French `il` is masculine | `Neut` |
| `_COMPLEMENTIZERS` | same | The conjunctions, as lemmas, that open the clause a placeholder pronoun stands for, against the one that opens a condition. A language with no row accepts only an infinitive | `dass`, `ob` |
| `_EXPLETIVE_RUNS` | same | Word runs whose pronoun is part of a fixed phrase and stands for nothing | `es sei denn` |
| `_GENITIVE_DEMONSTRATIVES` | same | Demonstratives standing as the genitive of a noun (`die Bank und deren Lieferanten`). A language with no row reads none as resolved | `dessen`, `deren` |
| `_CLAUSE_DEMONSTRATIVES` | same | Demonstratives that carry a clause or participle of their own (`except those related to the price cap`) | `those` |
| `_IDENTITY` | same | Words that say "the same" rather than point back | `derselbe` |
| `_ANAPHORIC_MODIFIERS` | same | Modifiers making their noun one the passage named before, written apart (`oben genannt`) or hyphenated (`above-mentioned`). A statement opening on one is refused. No bare `genannt` | `solcher`, `such` |
| `_CATAPHORIC_MODIFIERS` | same | Modifiers making a plural noun a list given after the statement. On a singular noun or one a figure counts, they mean the next one (`the following 12 months`) | `folgend`, `following` |
| `_ADJECTIVE_ENDINGS` | same | Endings an adjective takes, so a modifier above still matches (`Besagter Kunde`) | `-er`, `-en` |
| `_POLITE` | same | Forms of polite address, read with their capital, since the tagger calls `Sie` third person plural | `Sie`, `Ihre` |
| `_POLITE_NUMBER` | same | The number a polite form takes with its verb: an opening `Sie` with a singular verb is the feminine third person. Empty where the language has no polite form | `Plur` |
| `_SINGULAR_THEY` | same | Pronouns standing for one person as well as several | `their` |
| `_EXCEPTIVE` | same | Word runs opening an exception or condition with no subordinator in the parse. List the language's full closed class of proviso conjunctions | `es sei denn`, `provided` |
| `_DISJUNCTIVE` | same | Coordinators that offer alternatives, with the first half of a correlative pair. A conjunct one joins is no claim | `oder`, `entweder`, `or`, `either` |
| `_FINITE_TAGS` | same | Fine tags of a finite verb | `VVFIN`, `VBZ` |
| `_ABBREVIATIONS` | same | Abbreviations ending in a full stop that end no sentence on their line | `inkl.`, `incl.` |
| `_CLOSING_ABBREVIATIONS` | same | Abbreviations ending in a full stop that may end a sentence, but end none before a lower-case word or a figure | `usw.`, `Art.`, `Mon.` |
| `JOINING` | [`text.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/text.py) | Words that complete a hanging hyphen. Read in every configured language at once | `und`, `and` |
| `UNFINISHED` | same | Articles, prepositions and conjunctions that cannot end a table label | `und`, `at` |
| `_CONJUNCTIONS` | [`preprocessing/chunking/furniture.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/preprocessing/chunking/furniture.py) | Conjunctions that, printed alone, are no heading | `oder`, `or` |
| `_NAMED` | [`models.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/models.py) | What to call the language in a prompt | `de: German` |
| `_SPEAKING` | [`generation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/generation.py) | First- and second-person pronouns and possessive determiners, in lower case. A premise with none is asked again for the asker's own situation | `meine`, `my` |
| `_ENQUIRING` | same | Verbs of wanting, trying, checking and understanding, as lemmas. A premise with only these is asked again, as above | `prüfen`, `understand` |
| `_STEP_LABEL` | [`gates.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/gates.py) | The word a procedure's steps are numbered with | `Schritt`, `Step` |
| `_INFLECTIONS` | [`extraction/validation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/validation.py) | Endings a label word takes ("Sections 7") | `Abschnitte`, `Sections` |
| `_SHARE_WORDS` | [`extraction/validation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/validation.py) | Words that name a share. A language missing here compares a share by the word as written | `Prozent`, `percent` |
| `_TIME_UNITS` | [`extraction/validation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/validation.py) | Lemmas of the seven units a period is counted in, second to year. A language missing here compares by the unit as written | `Stunde`, `week` |
| `_YEAR_WORDS` | [`extraction/validation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/validation.py) | The words put before a year and before no amount (`seit`, `since`: not `ab` or `from`, which set limits), so a four-digit figure after one is a year and a bare one is not. A language missing here reads a year only after a month name | `seit`, `since` |
| `_MEASURES` | [`extraction/validation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/validation.py) | The SI symbols of mass, length and volume, read as units beside a figure (`4 g` is not `4 kg`). A standard, not a language's words: no row to supply | `kg`, `cm` |
| `_MINOR_UNITS` | [`extraction/validation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/validation.py) | A currency's minor units, read as the currency's kind (`50 cents` against `EUR 2`). A language missing here reads them as ordinary nouns | `Cent`, `pence` |
| `_SHARE_PHRASES` | [`extraction/validation.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/extraction/validation.py) | Shares written with more than one word, as lemmas in order. A language missing here reads only `_SHARE_WORDS` | `per cent` |

No list is matched as a substring: `Risikobericht` is a thing a corpus is
about, and `Bericht` is a thing a corpus is. Each list is matched as follows.

- By lemma: `_DIVISIONS`, `_NORMATIVE`, `_DOCUMENTS`, `_ANAPHORIC`, `_OTHER`,
  `_ASKING`.
- By lemma or the word as written, `_ATTRIBUTIONS` only as an adposition:
  `_ATTRIBUTIONS` and the two modifier tables (also with an
  `_ADJECTIVE_ENDINGS` ending).
- By the character: `_QUESTION_MARKS`. By the exact fine tag: `_INTERROGATIVES`.
- By the word as written: `_AGENTS`, `_NUMBER_WORDS`, `_CORRELATES`,
  `_EXCEPTIVE`, `_POLITE`, `_GENITIVE_DEMONSTRATIVES`,
  `_CLAUSE_DEMONSTRATIVES` and the two abbreviation tables.
- Against a whole heading's letters: `_CONJUNCTIONS`.
- Question openings at the start of the question, and `_COUNTS` against an
  answer's first word.

`_broken_word`, beside `JOINING` in [`text.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/text.py), rejoins a word
broken at a line's end only when the letter before the hyphen is one of A–Z,
the German umlauts or ß and the letter after it is a lower-case one of those.
A language that writes other letters needs them added there: `cré- dit` is not
rejoined.

Five sets in [`analysis.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/analysis.py) name languages by a grammatical
trait: `_PLURAL_GENDERLESS`, `_SYNCRETIC_FEMININE`,
`_NOUN_ANAPHORIC_DEMONSTRATIVES`, `_INFINITIVE_IS_PLURAL` and
`_VERB_FINAL_SUBORDINATE` (subordinate clauses end on the finite verb). A
language missing from one lacks the trait.

`_NAMED` falls back to the ISO code for a missing language. Every prompt that
writes text names its language from it, except the topic-naming prompt, which
reads `TOPIC_LANGUAGE_NAMES`. A model told to write in the language of the
excerpt infers one language for a lopsided corpus, and the drift reaches
question generation as a question in the wrong language, rejected as
`malformed`. `_AGENTS` cannot be a feature: no tagset marks animacy on an
interrogative.

### 3. Check what the language supports

A language that fails one of these needs code.

| | Needed by | Without it |
|---|---|---|
| `noun_chunks` | `phrases()`, and so `subject`, `enumerates`, `compares` | Raises `NotImplementedError` for a language without `spacy/lang/<code>/syntax_iterators.py`: Polish, Czech, Romanian, Croatian, Slovenian, Lithuanian, Korean, Russian, Ukrainian and Chinese have none (Korean untested: its blank pipeline needs mecab), and `phrases()` then returns nothing so the gates abstain. Japanese needs SudachiPy |
| An NER component with `PER` or `PERSON` | `names_parties`, the credits-page reading | Density is always 0, so the reading never fires and nothing says so |
| `like_num` on spelled-out numerals | `claim().units` | Uneven: `de_core_news_md` tags `zwei` `like_num` false where `en_core_web_md` gives `two` both |

### 4. One Gregorian pattern

`_DATED` in [`question_generation/gates.py`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/question_generation/gates.py)
reads a period off a four-digit year in 1800–2099 or a `DD.MM`-style pair. It
misses an era year, a Hijri year, Arabic-Indic digits and `FY24`. Only
`temporal` questions read it, and `QUESTIONS_TYPE_MIX` decides whether any are
written.

### What needs no edit

| Reading | Feature |
|---|---|
| Question words, for `compound` | `PronType=Int`, or a tag prefix as a fallback |
| Content words and lemmas | `NOUN`, `PROPN`, `ADJ` |
| A number, for the circularity exemption | `NUM` |
| Pointing outward | `PronType=Dem`, and a noun with both a definite article and a quantifier |
| A pronoun its own statement resolves, for `unresolved_reference` | `PronType=Prs`, with `Gender` and `Number` on it and on an earlier noun outside its own clause. A subject or object label where neither carries them |
| Everything measured on an embedding | `EMBEDDING_MODEL`, which is multilingual |
| Every length, share and citation reading | no language at all |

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

`EMBEDDING_MAX_TOKENS` is the embedder's ceiling: chunking cuts a passage to
it less the tokens the embedder adds. It must be at least 64, and a settings
change below that is refused. `NLI_MODEL` absent asks the verifier instead.
`QA_MODEL` is the extractive reader asked for a span before the verifier is.
Changing `NLP_MODELS` changes what a fact is, as changing the prompt does. A
model named in `NLP_MODELS` must be in the backend image.

## Tests

```sh
poetry run pytest tests/unit/nlp -m nlp
```

The tests are in `tests/unit/nlp`. Those marked `nlp` (`test_sentences`,
`test_claims`, `test_pointing`, `test_numbers`, `test_entailment`,
`test_parses_are_remembered` and the model tests in `test_embedding`) are
excluded by `make test-fast`. Only `test_embedding` loads encoder weights, and
only when they are cached.

## Tools

spaCy gives sentence boundaries, the parse the finite-verb count reads and the
lemmas. lingua answers from a closed set of languages and is confident on
short text. sentence-transformers reads the checkpoint's own `1_Pooling`
config. transformers returns label names, so no verdict is read off an index.

## Known edges

- The small spaCy models change what a fact is.
- The configured detector cannot answer with a language `NLP_MODELS` does not
  name. A French passage in a German corpus reads `None` because the
  all-language reading finds it out first. A passage of a few words, or of
  figures, still takes the document's language.
- Sentence numbering is stored, not recomputed. After `NLP_MODELS` changes on a
  chunked corpus, `make chunk-revocabulary` re-reads language and lemmas, and
  the sentence offsets need `chunk-rerun`. A passage stored as read for want
  of a pipeline (language `None`, status `extracted`, nothing found) goes back
  to `new` when either step gives it a language, unless a fact already cites
  it; `make extract-start` then reads it.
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
