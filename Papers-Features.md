# Papers features

What the FAQ Generator takes from four sources beyond the DataMorgana paper ([DataMorgana Features](DataMorgana-Features)), and where each idea lives. The project stays one method, its own pipeline: each source adds one idea to it, and nothing here is a second mode.

## ARES: a judge's figures corrected by a few labels

ARES (Jon Saad-Falcon, Omar Khattab, Christopher Potts and Matei Zaharia, [*ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems*](https://aclanthology.org/2024.naacl-long.20/), NAACL 2024, pages 338–354) scores a RAG system with judges. It then corrects the judges' figures with a small set of human labels, by prediction-powered inference (Anastasios N. Angelopoulos, Stephen Bates, Clara Fannjiang, Michael I. Jordan and Tijana Zrnic, [*Prediction-powered inference*](https://doi.org/10.1126/science.adi6000), Science 382(6671), 2023).

| What ARES does | Here |
|---|---|
| Correct a judged share by the judge's error on labelled rows, with a confidence interval (§3.3) | `make diversity FILE=<workbook> LABELS=<file>`: each share reviewers labelled (usable, key correct, …) corrected by the paper's judge's verdict on every question, per language, per category or kind, and pooled, with its 95% interval |
| The judge's weight | Tuned as PPI++ does (Angelopoulos, Duchi and Zrnic, [*PPI++: Efficient Prediction-Powered Inference*](https://arxiv.org/abs/2311.01453), 2023), so a judge that agrees poorly with the labels falls back towards the labels' own share instead of widening the interval |
| Keep a synthetic query only if it retrieves its own passage (§3.1) | Read, never gated: a measurement script ranks each question's cited passage among the language's passages by the question's vector, per category (see [Measurements](Measurements)) |
| About 150 labels per measured figure (§5.1) | Stated beside every interval: n is printed, and the guarantee is asymptotic |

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

`make diversity` also gives each language, category and kind `held`. It is how much of a question its cited evidence already holds: the share of its content lemmas that the evidence sentences carry too. It is a proxy for the surface overlap van Elburg et al. name as one reason generated questions run easy, which they did not measure. A category meant to vary wording should hold less than its sibling.
