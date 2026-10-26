# FAQ Generator

FAQ Generator builds a question-and-answer dataset from a set of documents.
The dataset is a fixed benchmark for testing a retrieval-augmented chatbot.

The pipeline parses each document into passages, extracts facts that each cite
one source sentence, groups the passages into topics, and writes questions
with known answers. Some released questions have no answer in the corpus, up
to a tenth as shipped (`QUESTIONS_RELEASE_UNANSWERABLE=0.10`). About a third
of the kept ones are answered by the corpus, a known defect: see [Limitations
And
Roadmap](Limitations-And-Roadmap#about-a-third-of-the-kept-unanswerable-questions-are-answered-by-the-corpus).
Every service runs on the operator's own machines. Document text leaves only
to the configured model provider.

## Start here

| Goal | Page |
|---|---|
| Run it | [Getting Started](Getting-Started) |
| See how it fits together | [Architecture](Architecture) |
| Look up a term | [Glossary](Glossary) |
| See what a real run produced | [Measurements](Measurements) |
| Call the API | [API Reference](API-Reference) |
| Use the terminal | [CLI Reference](CLI-Reference), [Make Reference](Make-Reference) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## The pipeline

Nothing starts by itself. Each stage after ingestion is a queue that a
person or the orchestrator starts.

| Stage | Turns | Into | Page |
|---|---|---|---|
| 1. Ingestion | an uploaded file | a stored document | [Ingestion](Stage-Ingestion) |
| 2. Parsing | a PDF | a structured document | [Parsing](Stage-Parsing) |
| 3. Chunking | that document | numbered passages | [Chunking](Stage-Chunking) |
| 4. Extraction | passages | facts citing a sentence | [Extraction](Stage-Extraction) |
| 5. Topic modelling | the corpus | topics per language | [Topic Modelling](Stage-Topic-Modelling) |
| 6. Question generation | a topic's facts | questions with known answers | [Question Generation](Stage-Question-Generation) |

The four things it produces: a [passage](What-Is-A-Passage), a
[fact](What-Is-A-Fact), a [topic](What-Is-A-Topic) and a
[question](What-Is-A-Question).

## Page index

| Group | Pages |
|---|---|
| Orientation | [Getting Started](Getting-Started), [Architecture](Architecture), [Glossary](Glossary), [FAQ](FAQ) |
| Concepts | [The Queue Model](The-Queue-Model), [What Is A Passage](What-Is-A-Passage), [What Is A Fact](What-Is-A-Fact), [What Is A Topic](What-Is-A-Topic), [What Is A Question](What-Is-A-Question) |
| After the pipeline | [The Assessment Phase](The-Assessment-Phase) |
| Surfaces | [API Reference](API-Reference), [CLI Reference](CLI-Reference), [Make Reference](Make-Reference), [Frontend Guide](Frontend-Guide) |
| Infrastructure | [Database Schema](Database-Schema), [Object Storage](Object-Storage), [The Archive](The-Archive), [Prompts And Versions](Prompts-And-Versions), [Configuration Reference](Configuration-Reference), [Services And Ports](Services-And-Ports), [The LLM Layer](The-LLM-Layer), [The NLP Layer](The-NLP-Layer) |
| Running it | [Operations](Operations), [Scaling](Scaling), [Observability](Observability), [Troubleshooting](Troubleshooting), [Orchestration](Orchestration) |
| Quality | [Measurements](Measurements), [Testing](Testing), [Review Workflow](Review-Workflow), [Evaluation Harness](Evaluation-Harness), [DataMorgana Features](DataMorgana-Features), [Papers Features](Papers-Features) |
| Meta | [Development Workflow](Development-Workflow), [Design Decisions](Design-Decisions), [Limitations And Roadmap](Limitations-And-Roadmap) |

Where a page and the file named in its footer disagree, the file in the
repository is correct.
