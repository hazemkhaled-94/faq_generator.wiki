# FAQ Generator

Generates a **verified question-and-answer dataset** from a corpus of
documents, so that a retrieval-augmented chatbot can be measured against a
fixed benchmark rather than assessed by impression.

Documents are uploaded, parsed into passages, broken down into atomic facts
that each cite one sentence of their source, and turned into questions with
known answers. Questions that deliberately have no answer in the corpus are
included, to test whether a chatbot recognises the limits of its knowledge.
As shipped, the release holds up to a tenth of them
(`QUESTIONS_RELEASE_UNANSWERABLE=0.10`). The judgement that keeps them
still keeps about a third that the corpus answers, a known defect, so some
released ones test a chatbot for saying no to a question it should answer;
at 0 the release holds none
([Limitations And Roadmap](Limitations-And-Roadmap#about-a-third-of-the-kept-unanswerable-questions-are-answered-by-the-corpus)).

Everything but a hosted model runs on infrastructure you control. **No
document content leaves the deployment**, except to whichever model provider
you configure — and with a locally served model, not even that. The
architecture supports local serving through Ollama; the run on
[Measurements](Measurements) used hosted models.

---

## Start here

| If you want to… | Read |
|---|---|
| Get it running | [Getting Started](Getting-Started) |
| Understand how it fits together | [Architecture](Architecture) |
| Know what the words mean | [Glossary](Glossary) |
| See what a real run produced | [Measurements](Measurements) |
| Understand why a stage does not start itself | [The Queue Model](The-Queue-Model) |
| Call it from code | [API Reference](API-Reference) |
| Drive it from a terminal | [CLI Reference](CLI-Reference) · [Make Reference](Make-Reference) |
| Fix something that has gone wrong | [Troubleshooting](Troubleshooting) |

---

## The pipeline

A document moves through six stages, in this order. **Nothing starts by
itself** — each stage after ingestion is a queue, and somebody or something
has to ask.

```
upload ──▶ parse ──▶ chunk ──▶ extract ──▶ fit topics ──▶ write questions
             │         │          │            │              │
         documents  passages    facts       topics        questions
```

| Stage | Turns | Into | Page |
|---|---|---|---|
| 1. Ingestion | an uploaded file | a stored document | [Stage: Ingestion](Stage-Ingestion) |
| 2. Parsing | a PDF | a structured document | [Stage: Parsing](Stage-Parsing) |
| 3. Chunking | that document | numbered passages | [Stage: Chunking](Stage-Chunking) |
| 4. Extraction | passages | facts citing a sentence | [Stage: Extraction](Stage-Extraction) |
| 5. Topic modelling | the corpus | topics per language | [Stage: Topic Modelling](Stage-Topic-Modelling) |
| 6. Question generation | a topic's facts | questions with known answers | [Stage: Question Generation](Stage-Question-Generation) |

## The four things this produces

| | | |
|---|---|---|
| [Passage](What-Is-A-Passage) | A chunk of a document with numbered sentences | The unit everything is traced back to |
| [Fact](What-Is-A-Fact) | One claim, citing one sentence **by number** | The unit an answer must rest on |
| [Topic](What-Is-A-Topic) | A group of words the corpus uses together | The unit of work and of coverage |
| [Question](What-Is-A-Question) | A question with a known answer and cited facts | The dataset |

## What makes it different

**A citation is an index, not a quote.** Every sentence of every passage is
numbered. A fact says "sentence 4" and the span is resolved from stored
offsets, so a citation cannot be approximately right. **No citation check
reads a similarity**: chunking has no threshold at all, and extraction's one
is the `duplicate` refusal.

**Nothing that fails is thrown away.** A fact that fails a check and a
question that fails a gate are both stored with the reason. The rate at which
that happens is the only honest measure of how well the models did, so it
belongs in the data and not in a log.

**Nothing is pretrained on a domain.** The parser, the chunker and the topic
model work over whatever the documents say. No word list, no ontology and no
domain model has to be supplied.

**Every judgement a model makes has somewhere for a person to disagree.**
See [Review Workflow](Review-Workflow).

---

## Full contents

**Orientation** — [Getting Started](Getting-Started) ·
[Architecture](Architecture) · [Glossary](Glossary) · [FAQ](FAQ)

**Concepts** — [The Queue Model](The-Queue-Model) ·
[What Is A Passage](What-Is-A-Passage) · [What Is A Fact](What-Is-A-Fact) ·
[What Is A Topic](What-Is-A-Topic) ·
[What Is A Question](What-Is-A-Question)

**Stages** — [Ingestion](Stage-Ingestion) · [Parsing](Stage-Parsing) ·
[Chunking](Stage-Chunking) · [Extraction](Stage-Extraction) ·
[Topic Modelling](Stage-Topic-Modelling) ·
[Question Generation](Stage-Question-Generation)

**After the pipeline** — [The Assessment Phase](The-Assessment-Phase)

**Surfaces** — [API Reference](API-Reference) ·
[CLI Reference](CLI-Reference) · [Make Reference](Make-Reference) ·
[Frontend Guide](Frontend-Guide)

**Infrastructure** — [Database Schema](Database-Schema) ·
[Object Storage](Object-Storage) · [The Archive](The-Archive) ·
[Prompts And Versions](Prompts-And-Versions) ·
[Configuration Reference](Configuration-Reference) ·
[Services And Ports](Services-And-Ports) · [The LLM Layer](The-LLM-Layer) ·
[The NLP Layer](The-NLP-Layer)

**Running it** — [Operations](Operations) · [Scaling](Scaling) ·
[Observability](Observability) · [Troubleshooting](Troubleshooting) ·
[Orchestration](Orchestration)

**Quality** — [Measurements](Measurements) · [Testing](Testing) ·
[Review Workflow](Review-Workflow) ·
[Evaluation Harness](Evaluation-Harness)

**Meta** — [Development Workflow](Development-Workflow) ·
[Design Decisions](Design-Decisions) ·
[Limitations And Roadmap](Limitations-And-Roadmap)

---

*This wiki is written to stand on its own. Where a page and the file it names
in its footer disagree, **the file in the repository wins** — it is next to
the code and is the one a test can check.*
