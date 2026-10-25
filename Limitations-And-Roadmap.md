# Limitations And Roadmap

Everything here is **known, recorded and deliberate**. Most are properties of
the approach rather than defects. Defects in what a run produced are in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).

## Closed in v0.4.5

The last of the three releases the finalize review cut: the API, the
settings, the frontend and review, and what the whole-project QA pass and a
run from a fresh clone found there and in the stack. It changes no question
code and no prompt. What each defect was and what the fix does is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#fixed-in-v045-api-and-settings).
In short:

- **The API** refuses a NUL byte or a lone surrogate at the edge, holds
  `EMBEDDING_MAX_TOKENS` to at least 64, stops every unfinished run, bounds
  the run list and answers `orchestrator_refused` on a Dagster error; the
  `arrivals` sensor retries a failed run once; the orchestrator's timings
  must be at least a second; `REVIEW_REVIEWER` is gone.
- **The pages** hold a search to the API's 200 characters, search a topic's
  terms as its table shows them, send a topic's name only when it was
  edited, draw filenames and stored text as written, name a dropped press's
  row, and say where a question's prompt cannot be told.
- **Review** leaves out facts already answered in Argilla, sends a fact's
  language, and leaves a corrected topic name over 120 characters in Argilla.
- **The stack**: a hosted model is not sent the Ollama address, `make doctor`
  asks every model a stage calls, images and the smoke layer follow the
  compose project, `seaweedfs-ui` is gone, and the README and the operations
  guide give a hosted-only path, the Podman machine size, a smaller stack, a
  second stack and a `curl` upload.
- **The QA pass's tests** land as property, unit, guard and real-API page
  tests. Three rows stay pinned as strict expected failures: an explanation
  stating a wrong amount written with spaces passes (QA-questions-1), an
  amount beside a marked currency word (`100 000 Euro/Kunde`) is read as two
  figures (QA-questions-4), and the Hugging Face models load with no
  revision (QA-security-3, deferred with the freeze on what the gates call).
- **The API Reference** here lists the docs pages and refusals the API
  serves: no `/redoc`, and the 409 `assessment_cannot_run`.
- **Still open**: an internal storage network (FIX-R110), which the fresh
  clone's run could not test end to end; `--dist loadscope` was timed and
  kept off (FIX-R93: 24.0 s against 23.6 s).

## Closed in v0.4.4

The second of the three releases the finalize review cut: reading documents.
It changes no question code. What each defect was, what the fix does and what
it measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#fixed-in-v044-parsing-and-chunking);
the bars are in [Measurements](Measurements#the-v044-bars). In short:

- **Parsing** drops every format character and reads a C1 control as its
  cp1252 character, joins a table label wrapped over three lines, and names a
  scanned page that carries one stamped line.
- **Chunking** reads a lone integer as a page number only where page numbers
  stand, joins a sentence cut before a capital where the tagger says it goes
  on, keeps a contact line that opens with the running foot's name, matches a
  chapter's heading to its running head on letters and digits, lets a list
  item ending on a colon head its list, writes a heading holding ` > ` as
  ` › `, writes a picture's footnote and cuts a bilingual list.
- **Fact validation** ends sentences where they end after abbreviations, reads
  polite *Sie* against its passage, refuses a fact opening on *such a card* or
  *the following fees*, and lets *dies* stand for a free relative clause.
- **The link pass and bridges**: a bridge records the passage that headed its
  link, so a narrowed pass keeps what it cannot rewrite; a hold moves no other
  link; a section named in a list and a quoted possessive heading are read.
- **Topics**: identical passages get identical memberships, a one-text
  language gets one topic, a topic is named only where it is some passage's
  strongest and flags a missing subject in any language, names keep no
  dangling preposition, and figures and models are keyed by the database.
- **The archive** keeps a restored follow-up released only under a turn still
  released, and **operations** hold the image locks to `poetry.lock`'s pins
  (Docling 2.137.0 in the API image), audit `poetry.lock` too, pin CI's
  runner and poetry, and bound `make dev`'s wait.

- **Found by the QA pass and fixed in the same release:** running heads parted
  by a dash, a dot or a bullet; a sub-heading that a chapter's head holds
  opening the chapter early; a sentence cut before a figure at a page break;
  iPhone and eBay read as opening in lower case; tidying once per page
  number; ligatures and zero-width joiners; a figure ending a German or
  English sentence moved into the next; abbreviations such as *cf.*, *incl.*
  and *p.a.*; capitalised German pointing words (*Nachstehende*, *Besagter*)
  and *above*, *said*, *vorstehend*; a fee table of currency codes skipped
  whole; `Section 7(2)` naming no section; a make variable holding `&` or
  brackets; `make spend` on an unreadable log.

### Tried in v0.4.4 and withdrawn

- **A sentence cut dropped before a lower-case word after no full stop:** the
  fact replay validated a narrowed fact through it, and it moved the cuts of
  21 of 820 passages, mostly at semicolons.
- **A verbless definition under its heading extracted:** one design admitted
  index lines, the other dropped every definition holding a figure.
- **Extraction prompts 13 and 14:** prompt 13 dropped the heading's scope
  (correct share 0.917 to 0.793), and prompt 14 still wrote 105 facts setting
  the heading as a situation against a limit of 59.5. Extraction stays at
  prompt 12.
- **A U+00AD hyphen read per document:** it turned hyphenation points into
  hyphens.
- **A lead-in set as a heading read as a paragraph:** it reached sibling
  sections it does not introduce.

### Still open after v0.4.4

- A pronoun pointing into a German verb-first condition, or an English
  *this* standing for an *if* clause, is still refused: it needs coreference
  that weighs competing antecedents.
- Text nested inside a picture still reaches no passage.
- Pillow was held at 12.3.0 with its advisories accepted, until v0.5.2
  shipped Pillow 13.0.0 with Docling 2.142.1, which fixes them. What the
  audit still accepts, filelock 3.32.7's three advisories until 2026-11-30,
  is in `configs/audit-accepted.txt`.
- The rest, each with its reason, is in the *Deferred* table of
  `docs/bugs.md`.

## Closed in v0.4.3

A third review took the 269 items open at v0.4.2: 177 were confirmed, 66
already fixed, 8 refuted and 8 wrongly stated, and 10 were transferred to the
work on the features of the DataMorgana paper (Filice et al.,
[*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/),
ACL 2025 Industry Track). The confirmed ones were cut into three
releases: v0.4.3 for everything that decides which questions are planned,
written, accepted and released, v0.4.4 for reading documents, and v0.4.5 for
the API, the frontend and what a whole-project QA pass finds. What each
defect was, what the fix does and what it measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#found-by-the-finalize-review-of-2026-10-21);
the figures are in [Measurements](Measurements#the-v043-calibration). In
short:

- **Planning** keeps a compound slot at the medium band, stores a follow-up
  `needs_both` only on a `needs_both` root, offers a compound partner its own
  facts and no word-for-word copy, keeps a two-passage reading to eight
  facts, and types a question behind a premise by the question word that
  asks.
- **Readings** read an amount grouped by spaces beside a currency as one
  figure, an ordinal in a word and in a figure as one ordinal, and a number
  by one `is_number` everywhere, and ordinals past twelve are read in both
  languages. A space-grouped amount read as one figure by every reader of a
  figure was tried and withdrawn after three reviews: a claim's figures and a
  passage's are read by two readers that fold the amount differently.
- **Gates** keep the nouns of a lower-case German keyword query, store a
  count of one fact's list as a factoid, refuse an answerable question with
  no explanation, and, narrowing a citation of three passages, keep one for
  each part the others leave uncovered.
- **The read and the writer** refuse a reason key that restates its rule and
  a question reworded away from its passage, and tell the writer how to
  count and to ask about a rule, not about a person in a case study or a
  page's contact box. Writer prompt 28, verifier prompt 12.
- **Categories**: Linguistic variation joins the default; with-premise asks
  for a fact of the asker's own situation and is a form of its own; a search
  query is not told where keywords cannot ask, and a short one is read
  against the passages it does not cite; the opt-in descriptions of expert
  and long-search-query are rewritten.
- **Review and export**: kind and categories are counted in the quality
  report and reach Argilla and the Questions page; `BY=kind` prints the
  factoid and open-ended shares; the workbook drops control characters,
  names an untitled document one way on every sheet and reads one snapshot,
  and the export command line refuses an unknown type or form.
- **The release draw** caps a scarce kind at its supply instead of letting it
  cap the release, ends a thread at a full bucket and reads the final draw
  for twins.
- **Test runs** no longer load the checkout's `.env`:
  `LITELLM_MODE=PRODUCTION` is set when the model client is imported.

### Tried in v0.4.3 and withdrawn

Each was held to a bar written before it was measured, and taken out where
it failed. The figures that withdrew each are in `docs/bugs.md`.

- **A topic's finished threads kept on an outage:** the retry writes the
  topic's full plan again and duplicates questions; it needs a slot index on
  the stored question.
- **A spelled count validated anywhere in the passage, and German count
  words read as units:** the first validated wrong counts, and the second
  refused correct facts (2 of the 3 newly refused were correct).
- **Only clause-heading verbs allowed in a key:** a bare noun phrase and an
  imperative parse alike.
- **A table of pronoun numerals:** it dropped real counts (*at most one*).
- **A key naming part of a list read as incomplete:** it newly refused 3
  German rows, 2 of them usable.
- **A table of the writer prompt's own labels, and a check for a person the
  passages lack:** the table newly refused 3 accepted rows, 2 usable, and
  the check refused an asker who names themselves in a premise.
- **A space-grouped amount read as one figure by every reader of a figure:**
  three reviews each found a case read worse than in v0.4.2 (a glued price
  dash, *3 500-Euro-Scheine*, a passage writing the amount with a no-break
  space), because a claim's figures and a passage's are read by two readers.
- **`asks_one` on the round trip's read:** it caught 2, then 8, of 35
  labelled welds, with half of its refusals usable. Welds need the writer
  not to weld, or a reading of their own.
- **A title naming its page's subject left to the phrasing judge**, with the
  writer line that allowed naming it: it cut the free title rule's wrong
  refusals from 79 to 1, but the admitted rows that also pass the later
  gates held 6 invalid in 31 (11.6 per 60, against a bar of 2). The free
  title rule is v0.4.2's.
- **Expert and the two search queries in the default:** expert's
  conformance was 0.59, the short query is accepted on 29 to 31% of its
  slots, and the long one has too few rows to measure. All three stay
  opt-in.

### Still open after v0.4.3

- Two-column pages and titles that re-level chapters need parser passes no
  real document in hand can measure.
- A follow-up gate through `adds_to` has too few follow-up rows to measure
  (about 10 in a 60-row arm).
- No stored signal separates usable rows (the confidence's AUC is 0.55 on
  298 labelled rows).
- The unanswerable and false-premise questions are redesigned in v0.5.0,
  with the other items transferred to the work on the DataMorgana paper's
  features.
- The rest, each with its reason, is in the *Deferred* table of
  `docs/bugs.md`.

## Closed from v0.3.13 to v0.4.0

Two reviews of the v0.3.12 build, and a hunt for bugs on the top of the stack
that followed them, were fixed one group to a release. What each defect was,
what the fix does and what it measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md);
the figures are in [Measurements](Measurements#the-v0313-to-v040-cycle-replays-and-calibrations).
No rebuild of the Laws of the Game corpus was made on this code: the figures are
offline replays and calibrations of single model readings. In short:

- **Parsing and chunking** keep a hyphen a font draws as U+00AD, a table's
  group row and a wrapped label, a table's footnote and its lead-in, split a
  chunk where its prose changes language, start a chapter at its own heading,
  and name an image-only page instead of losing it.
- **Extraction** no longer lets a repair piece compete for the per-passage cap,
  pairs bridges by the documents' own links across topics, stores a bridge's
  relation, keeps a narrowed bridge pass from deleting what it cannot rewrite,
  and reads polite Sie, exceptive clauses, German dies, one value written two
  ways and counts written out past twelve.
- **Question generation** gives every question a kind, writes compound
  questions in about one spanning slot in six, never lets a compound or
  unanswerable sample rest on a bridge, and keeps a question two-passage only
  when each passage holds a part of its answer the other does not.
- **The release** scans sizes down instead of bisecting, counts only the rows a
  draw can take, and takes a question's follow-ups out with it.
- **Topics, review, frontend and API**: labels keep a subject, a small language
  keeps topics, the review record carries kind and thread, the listings keep
  the picked row, and a rerun of the assessment refuses to wipe verdicts it
  cannot redo.

## Closed in v0.3.0

v0.3.0 fixed the defects a hand review of the v0.2.2 rebuild traced to their
causes. What each was, what the fix does and what it measured is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
In short:

- **Parsing** removes only the struck letters of a word, drops text the page
  clips out of view, joins a raised ordinal suffix to its number, and joins
  a table broken at a page or inside a wrapped cell.
- **Chunking** names a one-page chapter from its own foot, respaces a
  letter-spaced label, carries a lead-in across a sub-heading, joins a
  sentence a page break cut, turns a paragraph repeating a heading into one,
  reads index letters from headings too, and nests an indented list.
- **Extraction** keeps a rule whole with its exception and its conditions,
  states what an excerpt establishes in its summary, and stops refusing
  sound facts for a pronoun, a verb form, a sentence cut or a heading's word.
- **Topics** are fitted on the passages that carry facts, named in one call
  per language off their fact-bearing passages, and place a passage the fit
  dropped at the nearest centroid.
- **Question generation** deals a second passage only beside a close fact,
  offers a list whole, keeps a change log's quotations for last, skips one
  slot rather than the whole topic when the provider refuses a prompt, lets
  the writer decline a slot, types a question by its opening, turns an
  unanswerable question its topic answers into an answerable one, and asks
  the verifier which released questions want one answer.
- **A passage beside its own translation** is no longer read as furniture:
  repetition is read within one language. A corpus holding one document per
  language therefore has no repetition filter.
- **`explanation_unusable`** reads an explanation's figures, not its names.
- **A refusal used as a key**: the writer declines the slot instead.
- **`asks_nothing_new`** lets a turn citing only its root's summary or
  outline move on when its key says something new to the thread.

## Closed in v0.2.2

v0.2.2 fixed the defects a hand review of one run traced to their causes in
the code. What each was, and what the fix does, is in
[`docs/bugs.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md).
In short:

- **Parsing** removes a word struck through with a drawn line.
- **Chunking** keeps a list with its lead-in, reads each page's chapter off
  the document's own running heads and feet, and drops running feet read as
  body text, index letters, and heading segments that are a lone conjunction
  or no word at all.
- **Extraction** keeps two items of one list as two claims, and never caps a
  passage below its own sentences and list items. A `duplicate` refusal
  never pairs two facts naming different numbers, reads only the candidate's
  own language and kind, and writes nothing onto the fact it repeats. A
  pronoun an earlier noun of its statement resolves is no longer dangling.
- **The release** holds a share of each language, in proportion to the pool
  unless set, draws in hash order rather than creation order, and keeps one
  question of each twin group.
- **The duplicate gate** sets its bar by what two questions cite, and never
  refuses an answerable question as the duplicate of an unanswerable one.
- **Unanswerable questions** face a verifier judgement, `settles`, that reads
  a refuted premise, a closed list and a general rule as answers, over a
  wider probe.
- **Generation** no longer replaces an accepted draft with a widened retry. It
  pairs passages by likeness rather than reading order, deals `application`
  one passage, deals a `reason` slot facts whose evidence states a purpose,
  and tells the perturbation prompt what "answered" means.
- **The gates**: the count rule, the comparison seams, the two-item list,
  `restates`, the round trip and `compound` were each corrected, and
  `off_topic` is off.

Stored rows improve only through the re-runs
[Operations](Operations#upgrading-to-v022) lists. What v0.2.2 left open is
below, under its stage, marked **Open after v0.2.2**.

## Not implemented

### OCR

**Scanned documents are refused rather than parsed, and a scanned page inside
a digital document is named, not read.** A document whose
characters-per-page falls below `PARSING_OCR_CHAR_THRESHOLD` is refused
*where the reason is still known*, rather than as "no extractable body text"
three steps later. Since v0.4.0 a partly scanned PDF is parsed for
its text pages, and each image-only page (pictures covering at least half of
the page, and since v0.4.4 no more text than `PARSING_OCR_CHAR_THRESHOLD`
characters, so a stamped `Seite 2 von 3` no longer hides it) is named in a warning, in the stored parse's
`image-only-pages` metadata and in the document's parsing error; its content is still lost. The page numbers are also written to the document's parsing error when the parse completes, so the documents page (its Parsing error row), the API and `make parse-status` show them; a re-parse clears the note.

There is a placeholder in
`backend/preprocessing/parsing/pipelines/pdf.py`, and
`PARSING_OCR_CHAR_THRESHOLD` is the switch OCR will read when it is added.

### Any format other than PDF

`ALLOWED_MIME_TYPES` may only name types this build can detect from leading
bytes. Naming one without a pipeline behind it **stops the service at
start-up** rather than reading as support that does not exist.

Adding a format means adding a pipeline module;
`tests/static/test_intake_pinned.py` checks there is one per format.

### Figures

**Figures become no passage of their own.** Doing anything with them needs a
vision model to be worth having.

They are not lost — the converter's complete output is in the `parsed` bucket
and reachable through `passages.doc_item_refs`.

### Key-value form regions

Not modelled, because no document in the reference corpus has any.

### Questions that need three passages

**No question cites three passages, and none is made to need three.** A
question is single- or two-passage, and a bridge rests on two passages. A
three-passage question would take one of three shapes: a chain, where one
passage defines the subject of a second whose rule depends on a third; an
intersection, where a case meets conditions from three passages; or a
comparison or total across three cases. It is only worth its label if a test
shows that no two of its passages answer it.

**That test now exists for two passages.** v0.3.35 shipped the needs_both
check: one verifier call lists the parts of a question's answer and quotes
every cited passage that states each, code finds the quotes, and a passage is
needed only if it holds a part no other cited passage holds. On labelled rows
it keeps 30 of 31 honest two-passage questions and relabels 33 of 45 padded
ones on the v0.3.12 build, and 23 of 23 and 25 of 30 on the v0.3.0 build,
for about USD 0.45 to 0.5 a build ([Measurements](Measurements#the-v0313-to-v040-cycle-replays-and-calibrations)).
Nothing in the reading is limited to two passages (it already lists every
passage it is shown), so the first shape below can be tested with the same
call over three passages, where the older plan was three leave-one-out reads
at USD 0.54 to 0.97 a build. It has not been run on three.

What it leaves, and so what stands between the check and a three-passage
question, is the bridge: a question that cites a bridge fact keeps both of the
bridge's passages, because the fact rests on two and `question_facts` has no
passage column to say which passage a question used. Of the padded questions
still citing two passages after the check, 56 of 71 (v0.3.12 pool) and 21 of 37
(v0.3.0 pool) cite a bridge. Refusing them would fail the tightening rule (padded
rows are about 81% usable); relabelling them needs a column the data model does
not hold.

The first shape to build is a comparison or a total across three sections under
one parent heading, made at the question stage. A total can be checked without a
model call: each cited passage must hold one of its numbers. The Laws of the Game
hold 36 (German) and 37 (English) parent headings with three or more such
sections. They hold only 12 and 15 directed chains of references, nearly all of
them through a passage that only lists headings, and whose middle passage a
chatbot does not need.

### A bridge test at extraction

**Deferred in this cycle.** Testing every bridge when it is written for needing
both passages would close the bridge-cited padding above at its source. The
reading of the needs_both check can be reused for it, but session A's version
refused 5 of 16 correct bridges (the bar was at most 15%) and kept only 11.5
correct bridges per 100 calls: in three of the five the probe question was
answered whole by one passage, so the probe's form, not the test, was wrong.
Bridge prompt 8, which writes a probe form for each relation, was built and
calibrated on 80 pairs and did no better than the shipped prompt 6 on the same
pairs (50% correct against 53%; 22% of correct parallel and contrast bridges
refused as spread against a bar of 15%; 12 of 16 drift controls repeated against
13). The next attempt needs probes written per relation that a blind reader
confirms before any bridge is tested against them.

### Compound questions are calibrated on pairs, not through the deal

Compound questions are dealt by default from v0.3.26. Their quality bars were
missed on the pairs they were calibrated on (75% usable against 80%, keys right
68% against 75%) and their path through the real deal was never calibrated; a
compound question's two halves are not stored, so a re-check cannot re-run the
per-half checks. The first full build on this code measures them.

### Two writer features for two-passage questions were dropped

A writer that returns the key as parts tagged by passage (design a) and the
two writer-side features of session A (`fix/two-passage-writer` and its second
version) were each analysed offline against the needs_both check, which
relabels after writing. None is built: the check already is a per-part test, design (a) would
cost about USD 0.9 to 1.0 a build against 0.45 to 0.5 for no better accuracy,
and what the check leaves (bridge-cited rows) no writer reaches.

### Questions on a false premise

**A question that rests on a plausible misreading of one passage, keyed with the
correction the passage states, is not written.** Session A's version failed its bars. The redesign builds the premise from one passage's plausible misreading (a dropped condition, a misremembered number, a scope stretched too far) and accepts a question only when the settles reading refutes the premise with a quote the passage holds. On 20 passages of the v0.3.12 corpus it accepted 4 (German 1 of 10, English 3 of 10) against a bar of 10 and 4 per language: 7 premises the passage did not refute, 5 malformed drafts, 3 the passage answered as asked and 1 that named its source. It is not merged; `QuestionKind.FALSE_PREMISE` stays named in the schema for a later design, which has to make the writer pick premises its passage plainly contradicts.

## Language limits

### Two languages

German and English, named in `NLP_MODELS`. **The detector may only answer with
a language that list names**, because an answer with no pipeline behind it is
a passage nothing can read.

A French passage in a German corpus is read as German or English, whichever it
scores higher as. Adding French is the short list of edits in
[`backend/nlp/`](https://github.com/hazemkhaled-94/qa_generator/blob/main/backend/nlp/README.md#adding-a-language).

### Title-cased foreign text reaches the German vocabulary

German is in `NLP_CAPITALISED_NOUNS`, so a lower-case noun is treated as
foreign and dropped — but **a title-cased English heading defeats that**,
because every word is capitalised.

A strict `xfail` reproduces it. **Fixing it needs a signal other than case**,
because every German noun is capitalised. It is not fixable in topic
modelling.

### German compounds fragment the vocabulary

`Gewerbeimmobilienmärkte`, `Terrorismusfinanzierung` and `Unternehmenskredite`
are each **one term**, where English writes `commercial real estate`,
`terrorist financing` and `corporate credit` as words the factorisation can
share across topics.

This is why the English topics separate more cleanly than the German ones on
the same corpus. **A decompounder in the chunking pipeline would be the fix**,
and it would be a substantial change in another service.

## Chunking limits

### Another document's running foot printed over a page stays as text

**Open after v0.2.2.** A running foot the converter read as body text is
dropped only when it repeats one the document prints as its own furniture. A
foot from another document — another language's edition, say — printed over
one of its pages repeats none of the document's own, so it is kept as text
in that passage.

### Diagram labels become passage text

**Narrowed in v0.3.0 and v0.3.6, open.** The parser drops text the page clips
out of view. Since v0.3.6 a clipped character counts as shown only where the
visible page has the same character in the same place, so a label hidden over
a visible line or inside a large letter's box goes too. A label printed in
view is still body text, and the chunker keeps all body text. See
[docs/bugs.md](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#signal-diagram-labels-become-passage-text).

### Text inside a picture reaches no passage

**Deferred in v0.3.32.** Text a converter nests in a picture is not written
into any passage. Writing it was built and measured on the 30 football PDFs: it
changed 171 passages, and about 90% of the added lines were diagram labels,
about 8% page numbers and only about 14 passages held a real sentence, so it was
dropped. Banner text needs a filter that tells it from labels and furniture
before it can be kept. Since v0.4.4 a footnote the converter attaches to a
picture, an offer's conditions under a banner, is written beneath its caption.

## Extraction limits

### A fact may drop its sentence's scope

**Narrowed in v0.3.0, open.** The atomic prompt now keeps a rule whole with
its conditions, its exception and the set an *only* closes. Validation still
never checks that a statement keeps its sentence's scope, so a fact that drops a restrictive clause, a negation,
"only", one condition of two or most of a list still validates. A
deterministic check was built and measured, and missed the precision bar:
a marker in another clause or another list line looks the same to it. An
entailment version did worse. **A check that aligns clause by clause**, each
list line its own unit, is the next step.

### A near statement of another rule is refused as a duplicate

**Open after v0.3.0.** Fact dedup refuses a statement close enough to a
stored one as its twin, whatever words the two differ by, so a rule that
differs from a stored one by a condition or a party can be lost. A guard
that kept two statements apart when every word one lacks is in the other's
passage was built for v0.3.0 and reverted: on the rebuilt facts it kept
far more restatements of one rule apart than distinct rules it saved
([the counts](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#extraction)).

### A spelled-out number counts as a unit

**Narrowed in v0.3.0 and v0.3.33, open for German counts and for bridges.** A
fact drawn from one passage reads a number word as its figure wherever the
language's number-word table names it: German and English, composed to 99
(German to 999 and the thousands), ordinals included, so `two parties` or
`thirty days` drawn from a source writing `2 parties` or `30 days` validates.
A bridge's check reads its cited sentences alone and no number word as a
figure, so the same claim written as a bridge is still refused as an
unsupported addition. Outside the table a number word is read as written.

**A German spelled count read as a unit is deferred (llm-nlp-12).** A fact
whose count the cited sentence lacks but the passage states would be refused
by that tightening: on the scoreboard it refuses 5 more German facts, 4 of which
readers judged correct, and orphans 13 questions. It needs a reading of the
passage's own count, not the bare spelled word. The English `one of the same
price`, which the tagger tags as a number, stays refused for the same reason.

### A bridge cannot aggregate

A total, a difference or an average is a value that **appears in no passage**,
so it is refused.

Bridges **relate** what is written; they do not compute over it. Deliberate —
nothing here can verify arithmetic — but it means the `aggregation` question
type is served by the writer reasoning over several atomic facts, not by a
bridge.

### An outline is checked on its shape, not its content

Two lines of labels with nothing invented will pass. **The parser cannot read
a fragment**, so there is nothing stricter available that does not refuse good
outlines.

### The bridge pass depends on topic modelling

With no fit it finds no groups and writes nothing. It says so in the log
rather than failing.

## Topic modelling limits

### Some topics are document apparatus, not subjects

Some topics come out made of table headers, figure captions and front-matter
scaffolding — real repeated text that is not subject matter.

**Anticipated rather than surprising.** It is what `include_in_coverage` is
for, and the Topics page puts the table share and facts-per-passage beside the
checkbox to spot them by.

**It does mean a refit needs a few minutes of review.** Since v0.3.0 the fit
reads only the passages that carry a validated fact, which keeps headings,
page numbers and contents pages out of it.

### A fit is all-or-nothing

No partial refit exists, and none can: NMF estimates every component jointly.
A new document does not make one topic stale — it makes all of them stale.

### Label carry-over is greedy

Marked `ponytail:` in the code. A label can land on the **second-best** topic
when two compete for it. **The upgrade is to solve it as an assignment
problem.**

It carries only a person's decisions: a name or coverage choice goes to the
new topic holding most of the passages it was made for, and a model's name is
given again by the next fit.

### Topic numbers mean nothing across languages

`de #3` and `en #3` are unrelated, and a topic present in both languages is
two topics. The cost of fitting per language.

## Question generation limits

### No gate for "the question is its own fact rearranged"

**A finding, not an omission.** Two formulations were written and measured
against real rows; both refused questions as good as a benchmark question
gets.

For a single atomic fact, **a good question *is* the fact minus its answer**.
What separates a good one from a bad one is whether the answer is determinate
— and that is not lexical either.

### Two gates are opinions, and need a second model

`unanchored` and `leaks_source` are judgements, asked of
`QUESTIONS_PHRASING_MODEL`. When that is the writer's own model — which it
is with it and `QUESTIONS_VERIFIER_MODEL` unset — they are **turned off
rather than trusted**, and not asked at all. The rule half of `leaks_source`
still fires.

Recoverability stays on regardless, because it is checkable against the
passage.

### `cognitive_level` is NULL on older rows

**Deliberately not backfilled** from `question_type`: a kind's level can
change, and a column filled in afterwards would say a row was judged when
nothing had judged it.

### Near-twin questions that share only a passage

**Open after v0.2.2.** The duplicate bar now follows what two questions cite.
Twins that share only a passage and sit below `QUESTIONS_DUPLICATE_COSINE`,
or ask with a different question word, still pass: no rule built on cosine,
citations or question words separated them from sound neighbours without
rejecting usable questions. They are pinned as strict expected failures in
`tests/regression/test_question_verdicts.py`. Since v0.3.0 the release asks
the verifier whether each released question and its nearest released
neighbour want one answer, and keeps one of each pair it says do; the pool
still holds both.

### A comparison whose axis only the question names

**Open after v0.2.2.** `_contrasts` now splits an answer at the seam between
the two subjects the question names. A sound comparison whose axis lives only
in the question — each side gives a value on it, and the answer never says
what is compared — is still refused, because the rule that would subtract the
question's words was deferred. These rows are pinned as expected failures.

### A list answer's item count is not checked against its passage

**Open after v0.2.2.** `fitting` now reads a two-item answer with no verb as
a list, for a type that asks for a list first. Checking the number of items
against an enumerated passage waits for re-extracted facts: until a corpus is
extracted again, the evidence itself can be incomplete.

### The band grades spread, not hardness

**Open after v0.2.2.** Difficulty adds a point each for spanning passages,
documents and topics, for a long answer and for being a follow-up. That is
retrieval spread, not how hard a question is to answer, and the release's
band share is drawn on it. Which of the two the band should grade is a
product decision, not yet taken. The spread the fold citations used to add
is gone: see `make questions-rescore`.

### The entailment rescue scores a bare answer

**Open after v0.2.2.** When the round trip fails, the entailment pass scores
the bare key against the passage. The alternatives were calibrated — other
multilingual entailment models, the key read with its question, other
hypothesis shapes — and none rescued more sound rows than it admitted bad
ones in both languages without being tuned to the rows it was measured on.
The rescue is unchanged.

### The release reads no quality signal

**Open after v0.2.2.** The draw reads answerability, band, kind, language
and thread, and not how good a question is: even of two twins it keeps the
one its hash ranks first. It drains any bucket short of its quota, so a scarce kind is
released whole. Since v0.4.3 a thread ends at the first turn with no place
left, so its turns no longer carry a kind past its quota. The stored
confidence is too weak to order by. The levers are upstream.

### About a third of the kept unanswerable questions are answered by the corpus

**Open after v0.3.0, and the redesign tried in this cycle failed.** The
`settles` judgement that keeps a question written to have no answer still
reads too many of the ones the material does answer as silent, and a second
opinion from another model narrowed that but did not close it ([the
rates](https://github.com/hazemkhaled-94/qa_generator/blob/main/docs/bugs.md#unanswerable-questions-the-passages-answer)).
v0.3.17 writes an unanswerable slot only as a factoid, entity or reason
question, and v0.3.30 deals one only facts resting on one passage. The writer
fix of the previous cycle was found not to work as predicted: of 35 drafts the
passages answer, three readings of the same kind had already called every one
silent, and a further reading catches only 9 to 20% of such a leftover set. A
new settles prompt (7) that lists and quotes the passage's statements about the
asked case flagged 4 of 20 such drafts; in 16 the reader listed only silent
statements while its own replies said the passages give no answer. It was not
shipped.

A release holding such questions tests a chatbot for saying no to
questions it should answer, so from v0.3.0 to v0.4.5
`QUESTIONS_RELEASE_UNANSWERABLE` shipped at 0, waiting for the rate to reach
0.15 or less in every release language. **Still open in v0.5.0, and released
anyway.** v0.5.0 ships the ceiling at 0.10 again, so a release holds up to a
tenth unanswerable questions, though the rate is not met: on link U, 19 of 60
kept out-of-corpus rows and 20 of 60 base rows were answered by the corpus
after all ([Measurements](Measurements#unanswerable-kinds-v050)). Up to about
a third of the released unanswerable rows are therefore this known defect.
`0` releases none. **Two decisions stay open and are the user's**: release
only the unanswerable questions a person confirmed, or write unanswerable
slots as reason questions only, a type on which the writer fails less often.

### Heading levels read off numbering out of sequence

**Open after v0.3.0.** Docling puts numbering levels and style levels on one
scale, so a quoted `5.3` heading becomes the parent of the section it is
quoted in, and in a change log a stale numbered heading parents the rules
after it. Validating the numbering in sequence would remove the wrong parent;
it needs Docling's style inference, which is not a public interface, and the
right parent needs words.

### Two-column pages and a group heading set like its children

**Open after v0.3.0.** A two-column page can come out interleaved, and a
group heading in the same size as its children (a different family or
colour only) gets their level. Both need a better layout or heading model.

## Platform limits

### `EMBEDDING_MODEL` cannot be changed without a migration

The embedding columns on `passages`, `facts`, `questions` and `topics` are
`vector(1024)`. The worker refuses a model of another width at start-up rather
than letting the database refuse it one row at a time with nothing saying why.

Changing it means altering those columns, **re-embedding every stored
passage, fact and question**, and re-chunking if its window differs.

### The model is the bottleneck

Extraction and question generation are model calls, and question generation
takes most of a run's wall clock and spend — see [Measurements](Measurements).
A locally served model is one to two orders slower per call than a hosted
one. Scaling workers without scaling the model serving achieves nothing.

### Nothing backs itself up

PostgreSQL and the `documents` bucket are the two things that cannot be
regenerated. See [Operations](Operations#backups).

### The small spaCy models silently change what a fact is

`de_core_news_sm` does not tag a German modal as a finite verb. The medium
pipelines are required, not preferred.

## Operational limits

### Retention is off until asked

**Until `make logs-retention` has run once, nothing is deleted.** That is the
state the stack ships in. It ages what Elasticsearch holds; the log files are
`make logs-prune`'s.

### `init.sh` runs once

`configs/postgres/init.sh` only runs on the first boot of an empty volume.
Every change to it needs re-running by hand on an existing stack.

### A Grafana dashboard edited in the UI is lost when its JSON changes

The edit is kept until the provisioned file changes, which overwrites it.
Write a kept edit back to the JSON.

## Known upgrade paths

Each is marked `ponytail:` in the code, naming the ceiling **and** the
upgrade.

| Shortcut | Ceiling | Upgrade |
|---|---|---|
| Worker poll loop | One cheap query per worker per interval | `LISTEN`/`NOTIFY` on the status column |
| Label carry-over | Greedy; a label can land on the second-best topic | Solve as an assignment problem |
| `pyLDAvis.js_PCoA` | `np.linalg.eig` on a symmetric matrix returns complex values | `eigh` |
| Relevance log-of-zero | Every divide-by-zero inside `pyLDAvis.prepare` is silenced, not only that one | Floor the topic-term matrix at an epsilon before the call |

## The next cycle

In the order the evidence points to:

1. **A full build on this code.** Nothing since v0.3.12 has been built end to
   end. It would measure what only replays and calibrations have shown: the
   needs_both check's effect on the stored two-passage share and the weld rate,
   compound questions through the real deal, and the release size.
2. **Padded questions that cite a bridge.** The largest part of what the
   needs_both check leaves. It needs either a passage column on
   `question_facts` or a bridge written so that it states what only each of
   its passages holds; the second is what a bridge test at extraction would
   enforce.
3. **A bridge prompt written per relation, with its probes confirmed by a blind
   reader**, then the bridge test at extraction on top of it.
4. **Questions that need three passages**, starting with a comparison or total
   across three sections under one parent, tested by the needs_both reading over
   three passages.
5. **Unanswerable questions**: v0.5.0 releases them at a ceiling of 0.10
   with a third of the kept ones answered by the corpus; the two decisions
   above, to bring that share down.
6. **A reading of the passage's own count** for German spelled counts
   (llm-nlp-12), and a picture-text filter.
7. **The review's 38 open low findings** (NUL bytes in request bodies, text
   handed unescaped to the page tables and a few abbreviation cuts are the
   main ones): each is small and none changes a stored row on its own.

## Not planned

**Splitting the services further.** They share one PostgreSQL schema, one
`Status` enum and one container image, and two stages own different columns of
the same `documents` row. That is the right shape at this size; splitting
further would mean a schema and a migration history each, and a contract
between them that is not a table.

**Moving the stages into Dagster.** The watch loop, the lease sweep and
`FOR UPDATE SKIP LOCKED` are the execution model and they work.

**A quality threshold on the topics or the model's answers.** Those are
measurements, not assertions. A threshold would fail on somebody else's corpus
rather than on a regression.

## Next

- [Design Decisions](Design-Decisions) — why each of these is where it is
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Assembled from the "Limits" sections of the service READMEs and of
[`README.md`](https://github.com/hazemkhaled-94/qa_generator/blob/main/README.md#limitations).*
