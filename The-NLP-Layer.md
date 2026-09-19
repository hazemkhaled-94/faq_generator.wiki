# The NLP Layer

Sentence splitting, claim analysis, vocabulary and language detection — the
linguistic surface every other stage reads off text.

> **No model is called here.** Everything in this package is spaCy and a
> language detector, both local and both deterministic.

That is what lets the fact checks run without a served model, and it is why
`make extract-revalidate` costs **seconds rather than hours**.

## The division of labour

| | Job |
|---|---|
| **The LLM** | Decides *what* to extract — the reading |
| **spaCy** | Judges *what was extracted* — the verdict |

Keeping those apart is what makes a re-judgement possible without a model
call. **spaCy is never used to decide what to extract.**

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

### The finite-verb count

Stored as `predicates` on each numbered unit. It does two jobs:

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
| **Non-alphabetic or single-character lemmas** | A lemmatiser handed a word from another language returns the placeholder `--` |
| **Lower-case nouns in a `NLP_CAPITALISED_NOUNS` language** | The German pipeline tags the English `the`, `and` and `of` as proper nouns, **and they reached the top terms of two of the twelve German topics** |

### Language detection

Detected on the **passage**, not inherited from its document.

45 of one corpus's passages are German inside an English-labelled file, and a
document-wide label read every one of them with the wrong pipeline.

The detector may **only answer with a language `NLP_MODELS` names**, because
an answer with no pipeline behind it is a passage nothing can read. Web
addresses are stripped before detection, and the length floor is measured on
what is left.

A passage too short to judge — under 40 characters of prose — gets `NULL`,
which puts it outside every topic model and outside question generation.
`NLP_DEFAULT_LANGUAGE` is the document-level fallback.

## What the checks read

The fact checks are **structural**, read off a dependency parse:

| Read | Used for |
|---|---|
| Finite verbs | `not_atomic`, `asserts_nothing`, `wrong_form` |
| POS tags | Finding numbers and proper nouns for `unsupported_addition` |
| Morphology | Telling a referring pronoun from a reflexive or an expletive, for `unresolved_reference` |
| Interrogatives | `compound` — **more than one interrogative word is two questions** |
| Lemmas | The overlap measures behind `off_topic` and `answerable_elsewhere` |

**There are no similarity thresholds anywhere.**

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

One pipeline per language, loaded once per process. Both models are **baked
into the backend image**, because the runtime has no network. `make install`
downloads them for the host too.

Topic modelling **never imports spaCy** — it reads the lemmas chunking stored.
See
[Stage: Topic Modelling](Stage-Topic-Modelling#why-spacy-is-not-in-this-service).

## Configuration

| Setting | Default | What it does |
|---|---|---|
| `NLP_MODELS` | `de:de_core_news_md,en:en_core_web_md` | The spaCy pipeline per language, **and** the languages the detector may answer with. One list, so the two cannot disagree |
| `NLP_DEFAULT_LANGUAGE` | `en` | What a passage too short to judge is read as. Must be one of the languages `NLP_MODELS` names |
| `NLP_CAPITALISED_NOUNS` | `de` | Languages where capitalisation is not evidence of a proper noun. Empty is valid |

## Tools

| Tool | Why this one |
|---|---|
| **spaCy** | Sentence boundaries, the POS tags the finite-verb count reads, and the lemmas |
| **lingua** | Answers from a closed set of languages and is confident on short text, which a passage often is |

## Known edges

- **The small spaCy models change what a fact is.**
- **The detector cannot answer with a language `NLP_MODELS` does not name.** A
  French passage in a German corpus is read as German or English, whichever it
  scores higher as. Adding French means adding its pipeline.
- **Sentence numbering is stored, not recomputed.** Changing `NLP_MODELS`
  after a corpus is chunked leaves every stored citation resolving against the
  old split.
- **A spelled-out number counts as a unit.** spaCy's `like_num` is true of
  *one*, *two*, *both* and *dozen*, so `two parties` drawn from a source
  writing `2 parties` is refused as an unsupported addition.
- **Title-cased foreign text defeats the capitalisation rule**, which is how
  English function words reached the German topic vocabulary. See
  [What Is A Topic](What-Is-A-Topic#known-limits-of-the-output).

## Next

- [What Is A Fact](What-Is-A-Fact) — what the checks decide
- [The LLM Layer](The-LLM-Layer) — the reading, as opposed to the judging

---

*Authoritative source:
[`backend/nlp/README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md)*
