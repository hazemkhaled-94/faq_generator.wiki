# Limitations And Roadmap

The known, recorded and deliberate limits of the FAQ Generator. Most are
properties of the approach rather than defects. Defects in what a run
produced are in [`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md)
while they stay open, each accepted with its reason and cost, and in
[`docs/changelog.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/changelog.md)
once fixed or closed.

## Closed releases

Each release closed the defects of one review.
[`docs/changelog.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/changelog.md)
lists every fix, and [Measurements](Measurements) holds the figures.

| Release | What it closed |
|---|---|
| v0.5.2 | The 19 blockers of the final review: data safety on deletes and restores, backups, a hosted-model path for production, drains that stop and say why, scale limits, parsing, facts, questions, API security |
| v0.4.5 | API, settings, frontend, review and the stack. Pinned expected failures remain: a wrong amount written with spaces passes the explanation check (QA-questions-1), an amount beside a marked currency word is read as two figures (QA-questions-4), models load with no revision (QA-security-3). Open: an internal storage network (FIX-R110) |
| v0.4.4 | Reading documents: format characters, wrapped table labels, scanned pages, page numbers, sentence cuts, running heads, topics, the archive ([bars](Measurements#the-v044-bars)) |
| v0.4.3 | Planning, readings, gates, the read and writer, categories, review and export, the release draw ([calibration](Measurements#the-v043-calibration)) |
| v0.3.13 to v0.4.0 | Two reviews of the v0.3.12 build and a bug hunt, one group per release ([replays](Measurements#the-v0313-to-v040-cycle-replays-and-calibrations)) |
| v0.3.0 | Struck letters, clipped text, lead-ins, translations read as furniture, rule-with-exception facts, topics, the release and the verifier twin check |
| v0.2.2 | Struck-through text, running heads and feet, list items kept as claims, dedup bars, the language share of the release, `settles` for unanswerable questions, the gates |

Stored rows improve only through the re-runs
[Operations](Operations#upgrading-to-v022) lists.

### Tried in v0.4.3 and withdrawn

Each was held to a bar written before it was measured and taken out where it
failed. The figures are in `docs/bugs.md`: a topic's finished threads kept on
an outage; a spelled count validated anywhere in the passage; clause-heading
verbs only in a key; a table of pronoun numerals; a key naming part of a list
read as incomplete; a table of the writer's labels; a space-grouped amount
read by every figure reader; `asks_one` on the round trip's read; a title
naming its page's subject left to the phrasing judge; expert and the two
search queries in the default.

### Tried in v0.4.4 and withdrawn

A sentence cut dropped before a lower-case word; a verbless definition under
its heading; extraction prompts 13 and 14 (extraction stays at prompt 12); a
U+00AD hyphen read per document; a lead-in set as a heading read as a
paragraph.

### Still open after v0.4.4

- A pronoun pointing into a German verb-first condition, or an English *this*
  standing for an *if* clause, is refused. It needs coreference over competing
  antecedents.
- Text nested inside a picture reaches no passage.
- The audit accepts filelock 3.32.7's 13 advisories until 2026-12-31
  (`configs/audit-accepted.txt`): every fix is filelock 4, and litellm's
  latest release still requires filelock below 4.
- Two-column pages and titles that re-level chapters need parser passes no
  real document can measure. No stored signal separates usable rows
  (confidence AUC 0.55 on 298 labelled rows).

## Not implemented

### OCR

Scanned documents are refused, and a scanned page inside a digital document is
named, not read.

- A document whose characters per page fall below `PARSING_OCR_CHAR_THRESHOLD`
  is refused at parse, with the reason.
- A partly scanned PDF is parsed for its text pages. Each image-only page
  (pictures covering at least half of it and no more than
  `PARSING_OCR_CHAR_THRESHOLD` characters) is named in a warning, in the
  stored parse's `image-only-pages` metadata and in the document's parsing
  error. Its content is lost.
- The documents page (Parsing error row), the API and `make parse-status` show
  the page numbers. A re-parse clears the note.

A placeholder exists in `backend/preprocessing/parsing/pipelines/pdf.py`.
`PARSING_OCR_CHAR_THRESHOLD` is the switch OCR will read.

### Any format other than PDF

`ALLOWED_MIME_TYPES` may only name types this build can detect from leading
bytes. Naming one without a pipeline stops the service at start-up. Adding a
format means adding a pipeline module. `tests/static/test_intake_pinned.py`
checks there is one per format.

### Figures and key-value form regions

Figures become no passage of their own, because using them needs a vision
model. They are not lost: the converter's complete output is in the `parsed`
bucket and reachable through `passages.doc_item_refs`. Key-value form regions
are not modelled, because no document in the reference corpus has any.

### Questions that need three passages

No question cites three passages. A question is single- or two-passage, and a
bridge rests on two. A three-passage question would be a chain, an
intersection of conditions, or a comparison or total across three cases, and
is worth its label only if no two of its passages answer it.

That test exists for two passages (the needs_both check of v0.3.35: it keeps
30 of 31 honest two-passage questions and relabels 33 of 45 padded ones on the
v0.3.12 build, for about USD 0.45 to 0.5 a build; see
[Measurements](Measurements#the-v0313-to-v040-cycle-replays-and-calibrations)).
The same call could test three passages. It has not been run on three.

A question that cites a bridge keeps both of the bridge's passages, because
`question_facts` has no passage column. 56 of 71 (v0.3.12 pool) and 21 of 37
(v0.3.0 pool) padded questions still citing two passages cite a bridge.
Refusing them would fail the tightening rule (padded rows are about 81%
usable). The first shape to build is a comparison or total across three
sections under one parent heading. The *Laws of the Game* hold 36 (German) and
37 (English) such parents, but only 12 and 15 directed chains of references.

### A bridge test at extraction

Deferred. Testing each bridge for needing both passages would close the
bridge-cited padding at its source. The first version refused 5 of 16 correct
bridges (bar 15%) because the probe question was often answered whole by one
passage. Bridge prompt 8 did no better than prompt 6 (22% of correct parallel
and contrast bridges refused as spread, bar 15%; 12 of 16 drift controls
repeated, bar 13). The next attempt needs probes written per relation that a
blind reader confirms.

### Compound questions, two writer features and false premise

- Compound questions are dealt by default from v0.3.26. They were calibrated
  on pairs (75% usable against 80%, keys right 68% against 75%), never through
  the real deal. Their two halves are not stored, so a re-check cannot re-run
  the per-half checks.
- Writer features for two-passage questions (key as parts tagged by passage,
  and two earlier writer branches) are dropped. The needs_both check already
  is a per-part test, and what it leaves no writer reaches.
- A question built on a plausible misreading of one passage is not written.
  The redesign accepted 4 of 20 passages against a bar of 10.
  `QuestionKind.FALSE_PREMISE` stays named in the schema for a later design.

## Language limits

- German and English only, named in `NLP_MODELS`. The detector answers only
  with a listed language. A French passage in a German corpus is read as
  German or English. Adding French is the short list of edits in
  [`backend/nlp/`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md#adding-a-language).
- Title-cased foreign text reaches the German vocabulary. German is in
  `NLP_CAPITALISED_NOUNS`, so a lower-case noun is treated as foreign and
  dropped, but a title-cased English heading defeats that. A strict `xfail`
  reproduces it. It needs a signal other than case.
- German compounds fragment the vocabulary (`Unternehmenskredite` is one term
  where English writes `corporate credit`), so English topics separate more
  cleanly. A decompounder in the chunking pipeline would fix it.

## Chunking and extraction limits

The entries are in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md);
the points to act on:

- Another document's running foot printed over a page stays as passage text.
- Diagram labels printed in view stay as passage text
  ([details](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-284-diagram-labels-printed-in-view-are-passage-text)).
  Text a converter nests in a picture reaches no passage: writing it changed
  171 passages and about 90% of the added lines were diagram labels. A
  footnote attached to a picture is written beneath its caption.
- A fact may drop its sentence's scope. Validation does not check it
  ([details](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-015-a-fact-may-drop-its-sentences-scope)).
- The numbers a statement names read a sign only where the tagger tags it a
  numeral, so where neither sign is tagged one, *≥ 5 °C* and *≤ 5 °C* count
  alike, as some Polish and Greek parses show. German does not read the ASCII
  *+/-*, which its tokenizer splits, so *Die Abweichung darf +/- 0,5 mm
  betragen.* counts alike with the same sentence without it, as English does.
  Two amounts that differ only by their currency sign (*25 €*, *25 £*) count
  alike in the duplicate gate, as two currency codes do (*25 EUR*, *25 GBP*).
- The duplicate gate keeps two statements twins where one reads a value with a
  unit and the other as a currency or a share (`2 kg`, `2 Euro`), and where a
  value stated twice has one reading in common (*2 % für 2 Jahre* and *2 % für
  2 Monate*).
- Fact dedup can refuse a statement that differs from a stored one by a
  condition or a party. A guard that kept near statements apart was built and
  reverted.
- A spelled-out number reads as its figure for facts from one passage (German
  and English, to 99, German to 999). A bridge's check reads no number word as
  a figure. A German spelled count read as a unit is deferred: the tightening
  would refuse 5 more German facts, 4 of them correct.
- A figure before a lower-case word on its line ends no sentence, so a
  heading that lost its line break joins the sentence after it: *Stand 2024
  die Bank informiert.* is one sentence. A figure the parser left at the start
  of a line after a finished sentence (*(2) 3*) joins the next line's clause,
  and an all-capitals heading whose next word is also a currency code joins
  its sentence: *SECTION 12 ALL SALES ARE FINAL.*
- The re-pair check on times and dates has three gaps. A date converted
  between conventions with day and month both up to 12 (`01/04/2026` for a
  cited `04/01/2026`, *April 1*) is refused as a re-pair. A date re-paired
  across two cited dates is validated when its day is over 12 (`13/02/2026`
  from a cited `01/02/2026` and `13/01/2026`). A time made of a cited bare hour
  and a cited colon time's minutes (`8:30` from *8* and *12:30*) is validated.
- A fact that restates a cited numeric date in another form of its language
  (*1. März 2026* for *01.03.2026*, *1 March 2026* for *2026-03-01*, and the
  reverse) is refused `unsupported_addition`, because a numeric date is one
  token whose day, month and year support nothing. A switch between two named
  forms is fine. It fails on the safe side: no wrong date is validated.
- A German rule naming a numeric date is misread in three ways: a year with
  its full stop tagged a finite verb (`not_atomic`), a *dem* before a dotted
  date read as a reference nothing resolves (`unresolved_reference`), and a
  cut before *dem* that lets a fact re-pairing the date and citing only the
  first half pass. About 1% of such German rules are hit, mostly on the safe
  side.
- A bridge cannot aggregate: a total, a difference or an average appears in no
  passage, so it is refused. The `aggregation` type is served by the writer
  reasoning over several atomic facts.
- An outline is checked on its shape, not its content. The bridge pass writes
  nothing, and says so in the log, when there is no topic fit.

## Topic modelling limits

- Some topics are document apparatus (table headers, captions, front matter).
  `include_in_coverage` exists for them, and the Topics page shows the table
  share and facts per passage beside the checkbox. A refit needs a few minutes
  of review. The fit reads only passages with a validated fact.
- A fit is all-or-nothing: NMF estimates every component jointly, so a new
  document makes every topic stale.
- Label carry-over is greedy (marked `ponytail:`): a label can land on the
  second-best topic. It carries only a person's decisions. The upgrade is an
  assignment problem.
- Topic numbers mean nothing across languages. `de #3` and `en #3` are
  unrelated.

## Question generation limits

- No gate refuses "the question is its own fact rearranged". Two formulations
  refused questions as good as a benchmark question gets.
- `unanchored` and `leaks_source` are judgements asked of
  `QUESTIONS_PHRASING_MODEL`. When that is the writer's own model (it and
  `QUESTIONS_VERIFIER_MODEL` unset), they are turned off, and not asked at
  all. The rule half of `leaks_source` still fires. Recoverability stays on.
- `cognitive_level` is NULL on older rows. It is not backfilled from
  `question_type`, because a column filled in afterwards would say a row was
  judged when nothing had judged it.
- Near-twin questions that share only a passage and sit below
  `QUESTIONS_DUPLICATE_COSINE` pass. They are pinned as strict expected
  failures in `tests/regression/test_question_verdicts.py`. The release asks
  the verifier about each released question's nearest neighbour; the pool
  keeps both.
- A comparison whose axis only the question names is refused (pinned as
  expected failures). A list answer's item count is not checked against its
  passage.
- The difficulty band grades retrieval spread, not hardness. Which it should
  grade is a product decision. `make questions-rescore` removes the spread
  that fold citations added.
- The entailment rescue scores the bare key. No alternative rescued more sound
  rows than it admitted bad ones in both languages.
- The round trip pairs a figure with the unit written right after it, and
  some readings stay loose or strict. A unit that goes on after a slash still
  agrees with the unit alone (`5 km` with `5 km/h`, `10 kg` with `10 kg/m²`),
  and so does a figure the sentence denies (`80 cm` with *nicht 80 cm,
  sondern 90 cm*). In the `list` and `explanation` forms a key is compared by
  the share of its words that comes back (`QUESTIONS_ANSWER_OVERLAP`, 0.6), so
  a unit missing from a whole sentence can pass where it is missing from a
  short key: *Der Versand kostet 5 EUR je 10 kg.* agrees with *Der Versand
  kostet 5 EUR je 10 g.*, in German and English alike, while *5 EUR je 10 kg*
  is refused against *5 EUR je 10 g*. A German figure with one dot reads both as thousands
  and as a decimal, so `1.500 kg` agrees with `1,5 kg`, as the English `1,500
  kg` agrees with `1.5 kg`. On the strict side, v0.5.5 newly refuses a
  recovery that spells the unit out (*90 Meter* for `90 m`, *5 metres* for `5
  m`), in every form for a key as short as these, and one the German tokenizer
  joins to the next word (*Das 5 m-Kabel* for `5 m`) in the value form. v0.5.4
  agreed with all of them; *10 Kilogramm* for `10 kg` was refused before too.
  The entailment rescue can still keep such a row
  ([details](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-017-the-round-trip-refuses-sound-keys)).
- A key that gives a range's two ends apart (*zwischen 100 und 110 Euro*)
  never agrees with a recovery that writes the range whole (`100–110`), though
  the reverse pair agrees. It fails on the safe side: a sound key is refused
  `not_recoverable`.
- The arithmetic check reads `2000,- EUR` as a year, because the price dash
  stands between the figure and its currency.
- The arithmetic check refuses a sum as years only where every figure in it
  is a year, so a total that adds a year to an amount in the year band
  passes: *3,950 EUR* from a fee of *1,950 EUR* and the *2000* of *since
  2000*.
- The release reads no quality signal. It drains any bucket short of its
  quota, so a scarce kind is released whole. The stored confidence is too weak
  to order by.
- Heading levels read off numbering out of sequence (a quoted `5.3` heading
  parents the section it is quoted in), and a two-column page can come out
  interleaved. Both need a better layout or heading model.

### About a third of the kept unanswerable questions are answered by the corpus

The `settles` judgement that keeps a question written to have no answer reads
too many answerable ones as silent. A second model narrowed that but did not
close it ([the
rates](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#c-060-unanswerable-questions-the-passages-answer)).
An unanswerable slot is written only as a factoid, entity or reason question
(v0.3.17) and dealt only facts resting on one passage (v0.3.30). A writer fix
did not work, and a new settles prompt flagged 4 of 20 answered drafts.

From v0.3.0 to v0.4.5 `QUESTIONS_RELEASE_UNANSWERABLE` shipped at 0, waiting
for a rate of 0.15 or less in every release language. v0.5.0 ships 0.10
although the rate is not met: on link U, 19 of 60 kept out-of-corpus rows and
20 of 60 base rows were answered by the corpus
([Measurements](Measurements#unanswerable-kinds-v050)). Up to about a third of
released unanswerable rows are this defect. `0` releases none.

Two decisions stay open and belong to the project owner: release only
unanswerable questions a person confirmed, or write unanswerable slots as
reason questions only.

## Platform and operational limits

- `EMBEDDING_MODEL` cannot change without a migration. The embedding columns
  on `passages`, `facts`, `questions` and `topics` are `vector(1024)`, and the
  worker refuses a model of another width at start-up. Changing it means
  altering those columns, re-embedding every stored passage, fact and
  question, and re-chunking if its window differs.
- The model is the bottleneck. Question generation takes most of a run's wall
  clock and spend ([Measurements](Measurements)). A locally served model is
  one to two orders slower per call. Scaling workers without scaling the model
  serving achieves nothing.
- Nothing backs itself up. PostgreSQL and the `documents` bucket cannot be
  regenerated. See [Operations](Operations#backups).
- The small spaCy models change what a fact is: `de_core_news_sm` does not tag
  a German modal as a finite verb. The medium pipelines are required.
- Retention is off until `make logs-retention` has run once. It ages what
  Elasticsearch holds. The log files are `make logs-prune`'s.
- `configs/postgres/init.sh` runs only on the first boot of an empty volume.
  Re-run changes to it by hand on an existing stack.
- A Grafana dashboard edited in the UI is lost when its provisioned JSON
  changes. Write a kept edit back to the JSON.

## Known upgrade paths

Each shortcut is marked `ponytail:` in the code, naming the ceiling and the
upgrade.

| Shortcut | Ceiling | Upgrade |
|---|---|---|
| Worker poll loop | One cheap query per worker per interval | `LISTEN`/`NOTIFY` on the status column |
| Label carry-over | Greedy; a label can land on the second-best topic | Solve as an assignment problem |
| `pyLDAvis.js_PCoA` | `np.linalg.eig` on a symmetric matrix returns complex values | `eigh` |
| Relevance log-of-zero | Every divide-by-zero inside `pyLDAvis.prepare` is silenced | Floor the topic-term matrix at an epsilon before the call |

## The next cycle

1. A full build on this code. Nothing since v0.3.12 has been built end to end.
   It would measure the needs_both check's effect on the two-passage share and
   weld rate, compound questions through the real deal, and the release size.
2. Padded questions that cite a bridge: a passage column on `question_facts`,
   or a bridge written to state what only each of its passages holds.
3. A bridge prompt written per relation with probes a blind reader confirms,
   then the bridge test at extraction.
4. Questions that need three passages, starting with a comparison or total
   across three sections.
5. Unanswerable questions: the two open decisions above.
6. A reading of the passage's own count for German spelled counts, and a
   picture-text filter.
7. The review's 38 open low findings (NUL bytes in request bodies, unescaped
   text in page tables, a few abbreviation cuts).

## Not planned

- Splitting the services further. They share one PostgreSQL schema, one
  `Status` enum and one container image, and two stages own different columns
  of the same `documents` row.
- Moving the stages into Dagster. The watch loop, the lease sweep and `FOR
  UPDATE SKIP LOCKED` are the execution model.
- A quality threshold on the topics or the model's answers. Those are
  measurements, and a threshold would fail on another corpus rather than on a
  regression.

## Next

- [Design Decisions](Design-Decisions)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Assembled from the "Limits" sections of the service READMEs and of
[`README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md#limitations).*
