# DataMorgana features

What the FAQ Generator takes from the DataMorgana paper, and where each part lives: Simone Filice, Guy Horowitz, David Carmel, Zohar Karnin, Liane Lewin-Eytan and Yoelle Maarek. 2025. [*Generating Q&A Benchmarks for RAG Evaluation in Enterprise Settings*](https://aclanthology.org/2025.acl-industry.33/). In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 6: Industry Track)*, pages 469–484, Vienna, Austria. doi:10.18653/v1/2025.acl-industry.33.

The project stays one method, its own pipeline, and adds the paper's ideas to it. The four sources taken after it are on [Papers Features](Papers-Features).

| The paper | Here |
|---|---|
| Plain-language categories of questions and of users, mutually exclusive within a categorization, combined across them, each with a probability (Figures 2 and 3, Table 5) | `QUESTIONS_CATEGORIZATIONS`, the paper's JSON as one setting, edited in the settings panel or through `PATCH /settings/questions`; a category's `role` (`question` or `user`), `words` bounds and `form` (`question` or `query`). Each categorization is dealt per topic by an exact quota in a hashed order ([Configuration](Configuration-Reference)) |
| The generation prompt, its question and user blocks (Figure 4) | The writer's `THE QUESTION` and `THE ASKER` blocks; an answer and an explanation that ignore the asker ([Stage Question Generation](Stage-Question-Generation)) |
| The default categories | Phrasing (concise, verbose) × Premise (direct, with-premise) × Linguistic variation (similar-to-document, distant-from-document), since v0.4.3. Expert and the two search queries are given as opt-in JSON: they missed the floor in calibration ([Measurements](Measurements)) |
| No unanswerable questions | The project's extension: unanswerable questions are written and checked, and categorized since v0.5.0 ([Papers Features](Papers-Features), UAEval4RAG) |
| Six quality metrics, an LLM judge scoring 1 to 3, normalised (Figures 5–7) | The paper's judge in the assessment phase: `rubric_*` metrics from one call per question, "3 approves" ([The Assessment Phase](The-Assessment-Phase)) |
| Five diversity metrics: n-gram diversity, self-repetition, word and part-of-speech compression ratios, homogenization (Appendix E) | `make diversity FILE=<workbook>`, with `SIZE=` for equal sizes |
| Fifty draws to 80% and a t-test to compare two methods (Appendix E.2) | `make diversity FILE= AGAINST=` |
| Results per category | `make diversity BY=category` (and `BY=kind`), with the share inside each category's word bounds and the factoid and open-ended shares |
| Few documents (Figure 1) | `make diversity BY=document` |
| Conversations as future work | Already written: follow-up threads |

Not taken: the Vanilla, Know Your RAG and DeepEval baselines (comparators, not features: the v0.4.0 calibration link is the before), fidelity to real questions (dropped with the real-question reference set), and a visual editor (the JSON is edited as text).
