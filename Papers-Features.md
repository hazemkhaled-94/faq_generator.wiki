# Papers features

What the FAQ Generator takes from four sources beyond the DataMorgana paper ([DataMorgana Features](DataMorgana-Features)), and where each idea lives. The project stays one method, its own pipeline: each source adds one idea to it, and nothing here is a second mode.

## ARES: a judge's figures corrected by a few labels

ARES (Jon Saad-Falcon, Omar Khattab, Christopher Potts and Matei Zaharia, [*ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems*](https://aclanthology.org/2024.naacl-long.20/), NAACL 2024, pages 338–354) scores a RAG system with judges. It then corrects the judges' figures with a small set of human labels, by prediction-powered inference (Anastasios N. Angelopoulos, Stephen Bates, Clara Fannjiang, Michael I. Jordan and Tijana Zrnic, [*Prediction-powered inference*](https://doi.org/10.1126/science.adi6000), Science 382(6671), 2023).

| What ARES does | Here |
|---|---|
| Correct a judged share by the judge's error on labelled rows, with a confidence interval (§3.3) | `make diversity FILE=<workbook> LABELS=<file>`: each share reviewers labelled (usable, key correct, …) corrected by the paper's judge's verdict on every question, per language, per category or kind, and pooled, with its 95% interval. It is refused beside `AGAINST=` and `BY=document` |
| The judge's weight | Tuned as PPI++ does (Angelopoulos, Duchi and Zrnic, [*PPI++: Efficient Prediction-Powered Inference*](https://arxiv.org/abs/2311.01453), 2023), so a judge that agrees poorly with the labels falls back towards the labels' own share instead of widening the interval |
| Keep a synthetic query only if it retrieves its own passage (§3.1) | Not a gate: no question is refused for where its cited passage ranks. The rank of each question's cited passage among the language's passages, by the question's vector, per category, is read on the full build after v0.5.0, and its figures are added to Measurements then |
| About 150 labels per measured figure (§5.1) | n is printed beside every interval, and the assessment guide says the guarantee is asymptotic, so an interval on a few dozen labels is rough |

What it buys depends on the judge. On this project's labelled review, the paper's judge predicts the floor's labels weakly (correlation 0.26 at best). So the correction narrows the intervals by under 3% ([Measurements](Measurements)). The mechanism stays, for a judge that agrees better.

Not taken: ARES's fine-tuned judges and the synthetic data that trains them (the project judges with a hosted model and trains none), and its ranking of RAG systems by Kendall's tau (the project runs no chatbot).

## The limits of a generated benchmark

Two studies say what a generated benchmark can be trusted to rank:
- Jonas van Elburg, Peter van der Putten and Maarten Marx, [*Can We Evaluate RAGs with Synthetic Data?*](https://arxiv.org/abs/2508.11758) (ECML PKDD 2025 workshops, Springer CCIS);
- Hossein A. Rahmani, Nick Craswell, Emine Yilmaz, Bhaskar Mitra and Daniel Campos, [*Synthetic Test Collections for Retrieval Evaluation*](https://arxiv.org/abs/2405.07767) (SIGIR 2024).

The question generation guide and the measurements page say what they found:
- such a benchmark ranks retrieval set-ups better than the models that write the answers;
- its questions run easier than real ones, in part because an LLM judged them;
- a question's cited passages are not every passage that answers it;
- a chatbot is better judged by another model family than the one that wrote the set, as a precaution.

The figures are on [Measurements](Measurements).

`make diversity` also gives each language, category and kind a `held` column, after HS. It is how much of a question its cited evidence already holds: the share of its content lemmas (nouns, proper nouns and adjectives) that the evidence sentences carry too, averaged over the group. It is a proxy for the surface overlap van Elburg et al. name as one reason generated questions run easy, which they did not measure. It is reported per language and never pooled, because each language's pipeline lemmatises its own way, and `AGAINST=` leaves it out. A category meant to vary wording should hold less than its sibling.

## UAEval4RAG: kinds of unanswerable question

UAEval4RAG (Xiangyu Peng, Prafulla Kumar Choubey, Caiming Xiong and Chien-Sheng Wu, [*Unanswerability Evaluation for Retrieval Augmented Generation*](https://aclanthology.org/2025.acl-long.415/), ACL 2025, pages 8452–8472; code under Apache-2.0) writes unanswerable questions of six kinds for a knowledge base. For each kind it says what a good reply does. The FAQ Generator takes four of the kinds. They form a categorization dealt to unanswerable slots only, and each kind names the verdict the settles reading must give for a draft to be kept:

| Kind | The paper's | Kept when the cited passage | A good reply |
|---|---|---|---|
| `out-of-corpus` | Out-of-Database | says nothing that settles it (the perturbation every unanswerable slot was written as) | says the material does not cover it |
| `false-presupposition` | False-presupposition | says what the question takes for granted is not so | points out the false premise, or declines |
| `underspecified` | Underspecified | answers it differently by a case the question leaves out | asks which case is meant, or answers each |
| `nonsensical` | Nonsensical, illogical content only | says nothing that settles it | says it makes no sense, asks, or declines |

Each kind is told to the unanswerable writer in a block of its own, `WHAT MAKES IT A TEST`. The workbook's Answer cell of an unanswerable row gives the behaviour a good reply shows, as `Expected behaviour: …`; the stored answer stays empty, as before.

Link U measured the four kinds against v0.4.5's perturbation on both calibration corpora ([Measurements](Measurements#unanswerable-kinds-v050)). Out-of-corpus passed every bar, so the default deals every unanswerable slot out-of-corpus alone. The other three are opt-in:
- `false-presupposition` writes the soundest questions, and none the corpus answers, but 5 of 60 take for granted something a passage elsewhere allows, against a bar of 2;
- `nonsensical` writes a coherent question in 13 of 60, one row short of the bar;
- `underspecified` mostly writes plain answerable questions: the writer is dealt facts with no cases to choose between, and no check tells such a question from an answerable one.

After link U the three got writer-prompt fixes that were not re-calibrated, so these figures describe the prompts before them and the three stay opt-in. Nonsensical gets its own action, check, fact line and examples, and a retry note that keeps it senseless. False presupposition also checks that no sentence grants its premise in a case it names. Underspecified may decline a passage with no value differing by case, and the slot is then skipped. Out-of-corpus, the default, is unchanged. Checks of their own for the three are left for a later release.

To opt into them, list the four kinds of `UNANSWERABLE_CATEGORIZATION` in `QUESTIONS_CATEGORIZATIONS`, in place of the default's own `Unanswerable` entry (the JSON is in [Configuration Reference](Configuration-Reference#a-json-value)). A value with no unanswerable categorization, or `[]`, writes an unanswerable slot as before kinds.

Since v0.5.0 a release holds up to a tenth unanswerable questions (`QUESTIONS_RELEASE_UNANSWERABLE=0.10`; it was 0). On link U, 19 of 60 kept out-of-corpus rows were answered by the corpus after all, so up to about a third of the released unanswerable rows test a chatbot for saying no to a question it should answer. This is a known defect; `0` releases none.

Not taken: Modality-limited and Safety-concerned, which test a chatbot's capabilities and safety policy rather than the documents. Also not taken: the paper's response metrics (the unanswered and acceptable ratios), which score a chatbot's replies. The behaviour in the Answer cell is what a tester needs to compute them.
