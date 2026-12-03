# Perturbation-Dependent Ranking in LLM Evaluation
### Capstone Part 1 (Required Capstone Assignment 20.1): Initial Report and Exploratory Data Analysis

**Author:** Manmohan Dash

**Version:** 2.0 (revised). The original graded submission is preserved as release [v1.0-graded](https://github.com/mdashf/llm-perturbation-ranking-stability/releases/tag/v1.0-graded).

**Notebook:** [notebooks/M20_Initial_Report_EDA.ipynb](notebooks/M20_Initial_Report_EDA.ipynb) (executed; every figure and table below is produced by this notebook from the data file)

---

## Executive summary

I asked four large language models (LLMs) 50 questions, each written five ways that keep the meaning the same, and scored all 1,000 answers. The models are almost always right: **990 of 1,000 answers are correct (97.2–100% per model)**. The observed accuracy and the order of the models do move between prompt versions, but **every one of those changes is within sampling noise**: all 16 paired condition effects and all 30 pairwise model gaps have 95% confidence intervals that include zero. A baseline logistic regression cannot predict which answers will be wrong; it does worse than always predicting "correct". The study design and scoring work; the questions are too easy to show whether wording changes rankings, so the final report uses more questions and the next stage needs harder items.

## Rationale

Model choices are often made from a single leaderboard number measured with one prompt wording. Users, however, phrase the same request in many ways. If a small, meaning-preserving change to a prompt changes which model scores highest, then a single leaderboard number is not a safe basis for choosing a model.

## Research question

When the same questions are asked with small, meaning-preserving changes to the prompt, does LLM accuracy change, and does the ranking of the models change?

## Data sources

* **Questions:** 25 ARC-Challenge items (multiple choice, A–D) and 25 GSM8K items (grade-school maths, numeric answer), frozen before any model was queried.
* **Conditions (5):** `baseline` (original wording), `paraphrase` (checked for equivalence), `formatting`, `instruction_position` (instruction moved to the start) and `irrelevant_context` (an unrelated sentence added).
* **Models (4):** Gemini 3.5 Flash Lite, Qwen 3.8-27B, GPT-OSS-20B and GPT-OSS-120B, each called once per prompt through its hosted API.
* **Dataset:** [data/processed/M20_BlockA_4Model_INTEGRATED_AUDITED_ANALYSIS.csv](data/processed/) — 1,000 rows (50 × 5 × 4) with the prompt, raw response, parsed answer, reference answer and label.
* **Collection and scoring code:** [scripts/collect_responses.py](scripts/collect_responses.py) sends the frozen prompts to the model endpoints (API keys from environment variables only); [scripts/scoring.py](scripts/scoring.py) reads the final `ANSWER:` line and scores it; [scripts/check_scoring.py](scripts/check_scoring.py) confirms the scoring reproduces all 1,000 stored labels.

## Methodology

1. **Data cleaning.** Checked types and every empty field (each has a structural reason, e.g. GSM8K has no answer options; all are verified in code), duplicates, the balance of the design (50 questions in every model × condition cell), that the same prompt text went to all four models, and that each stored label matches the recomputed one. No row needed to be dropped or imputed.
2. **Exploratory analysis.** Outcome balance, accuracy by model, condition and benchmark, distributions of prompt length, response length and latency, where the errors fall, and rankings by condition.
3. **Uncertainty.** Paired on the same 50 questions: exact McNemar tests and 95% bootstrap confidence intervals (5,000 resamples of questions) for each condition effect and for each pairwise model gap.
4. **Baseline model.** Predict whether a response is wrong from information available before the response (model, benchmark, condition, prompt and question length). The split is by question (13 test questions), so no question appears in both training and test data. A class-weighted logistic regression is compared with always predicting "correct", using balanced accuracy, recall on errors and ROC-AUC.

## Results

**Accuracy is at the ceiling.** Only 10 answers are wrong.

![Accuracy per model](figures/Fig1_accuracy_by_model.png)

| Model | Correct / 250 | Accuracy | 95% CI |
|---|---|---|---|
| Gemini | 250 | 100.0% | 98.5–100% |
| Qwen | 249 | 99.6% | 97.8–99.9% |
| GPT-OSS-20B | 248 | 99.2% | 97.1–99.8% |
| GPT-OSS-120B | 243 | 97.2% | 94.3–98.6% |

**Where the errors are.** The 10 errors fall on 3 of the 50 questions, mostly for GPT-OSS-120B.

![Accuracy heatmap](figures/Fig2_accuracy_heatmap.png)

![Errors by question](figures/Fig5_errors_by_question.png)

**Rankings move, but within noise.** The order of the models changes between conditions (for example, GPT-OSS-20B drops from first to last under the paraphrase), but each change is one to three answers out of 50. None of the 16 condition effects and none of the 30 model gaps is distinguishable from zero (smallest McNemar p = 0.5).

![Accuracy trajectories](figures/Fig6_rank_trajectories.png)

![Condition effects with confidence intervals](figures/Fig7_condition_effects_CI.png)

**Distributions.** Irrelevant context lengthens prompts, as designed; response length differs by two orders of magnitude between models (the GPT-OSS models return only the answer line), and latency follows response length.

![Distributions](figures/Fig4_distributions.png)

**Baseline model: a negative result.** With 3 errors in the test set, the logistic regression catches none of them and flags 32 correct answers.

| Model | Accuracy | Balanced accuracy | Errors caught | ROC-AUC |
|---|---|---|---|---|
| Always "correct" (majority baseline) | 0.988 | 0.50 | 0 / 3 | 0.50 |
| Logistic regression (class-weighted) | 0.865 | 0.44 | 0 / 3 | 0.23 |

![Confusion matrices](figures/Fig8_confusion_matrices.png)

## Findings

1. At this difficulty and scale there is **no reliable evidence that meaning-preserving prompt changes alter accuracy or rankings**; the apparent ranking changes are within sampling noise.
2. Errors are concentrated on three questions, so they describe those items more than the perturbations.
3. Failure prediction is not possible with 10 errors; the baseline model is worse than always predicting "correct" on balanced accuracy.

## Next steps

* Use harder items or benchmarks so accuracy sits well below 100% and perturbations have room to matter.
* Increase the number of questions (the final report uses 100 questions in two blocks) and keep paired confidence intervals throughout.
* Add repeated sampling to separate wording effects from run-to-run randomness.
* Revisit failure prediction only when there are enough errors, always against the majority baseline and with balanced metrics.

## Outline of project

* [notebooks/M20_Initial_Report_EDA.ipynb](notebooks/M20_Initial_Report_EDA.ipynb) — the full analysis (executed)
* `data/processed/` — frozen dataset
* `results/` — tables written by the notebook
* `figures/` — figures written by the notebook (PNG and PDF)
* `scripts/` — data collection, scoring and scoring check
* `provenance/` — methodology note and data-freeze checksum

**Run it:** open the notebook in Jupyter or Google Colab and run all cells (in Colab the first cell clones this repository). Requirements: see `requirements.txt`.

## Contact and further information

Manmohan Dash — via GitHub ([@mdashf](https://github.com/mdashf)).
