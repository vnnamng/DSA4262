# Notebook Writing Plan: Dreaddit Stress Classification (Assignment 2)

This file is a **section-by-section writing guide** for [assignment_2/submission.ipynb](assignment_2/submission.ipynb), aligned with:
- Assignment brief in [assignment_2/QUESTION.md](assignment_2/QUESTION.md)
- Data files in [assignment_2/data/dreaddit-train.csv](assignment_2/data/dreaddit-train.csv) and [assignment_2/data/dreaddit-test.csv](assignment_2/data/dreaddit-test.csv)
- Column definitions in [assignment_2/DATA_COLUMN.md](assignment_2/DATA_COLUMN.md)

---

## 0) Notebook Cover + Reproducibility Header

### What to write (markdown)
- Title: “Stress Detection from Reddit Posts (Dreaddit): Predictive Modeling + Sense-making”.
- 3–5 sentence abstract:
  - Problem: identify stressed vs non-stressed posts.
  - Metric: F1-score on provided test set.
  - Approach summary: text baseline + engineered feature model + best final model.
  - Promise: interpretability, error analysis, subreddit analysis, ethics.
- Reproducibility note:
  - Random seeds fixed.
  - Package versions printed.
  - Test set used only once for final evaluation.

### What to include (code)
- Imports and global config.
- Seed setting for `numpy`, `random`, and any ML framework.
- Optional environment/version printout for reproducibility.

---

## 1) Motivation and Task Framing

### What to write (markdown)
Use a concise narrative directly tied to [assignment_2/QUESTION.md](assignment_2/QUESTION.md):
- Why this task matters in mental health AI (signals are indirect, language is informal).
- Define target clearly:
  - `label=1` stressed
  - `label=0` non-stressed
- Explain evaluation philosophy:
  - Primary metric: F1 (balance precision/recall).
  - Why F1 is better than plain accuracy for potentially imbalanced classes.
- State your project goals:
  1. Build strong predictive model.
  2. Understand where model succeeds/fails.
  3. Provide deployment-aware ethical discussion.

---

## 2) Data Loading and Schema Mapping

### What to write (markdown)
- Mention train/test files and that split is predefined.
- Summarize column groups using [assignment_2/DATA_COLUMN.md](assignment_2/DATA_COLUMN.md):
  - Core text/context: `text`, `subreddit`, `sentence_range`, `post_id`
  - Labels/meta: `label`, `confidence`, `id`
  - Social metadata: `social_*`, `social_timestamp`
  - Readability/sentiment: `syntax_*`, `sentiment`
  - Psycholinguistic features: `lex_liwc_*`, `lex_dal_*`

### What to include (code)
- Load train and test CSVs.
- Display shape, head, dtypes.
- Quick schema checks:
  - expected columns present in both files
  - duplicated `id` check
  - missing-value summary

---

## 3) Data Quality and Exploratory Analysis (EDA)

### What to write (markdown)
Structure this section into short subsections with interpretation after each figure/table.

#### 3.1 Label balance
- Report class counts/proportions in train.
- Comment on imbalance severity and likely effect on model behavior.

#### 3.2 Subreddit landscape
- Show post counts by `subreddit`.
- Discuss heterogeneity: communities may use different language styles.

#### 3.3 Text characteristics
- Distribution of text length (characters + tokens).
- Compare lengths by class and by subreddit.
- Comment on noise patterns (very short posts, punctuation-heavy, etc.).

#### 3.4 Numeric feature overview
- Summaries for `social_*`, `sentiment`, `syntax_*`.
- Small correlation view among selected numeric features.
- Brief interpretation (e.g., weak/strong separability hints).

#### 3.5 LIWC/DAL signal preview
- Show top 10 lexical/affect features with largest mean difference between classes.
- Explain these are **associations**, not causal effects.

### What to include (code)
- Class distribution bar plot.
- Subreddit frequency plots + class proportion by subreddit.
- Text length feature engineering (`n_chars`, `n_words`) and plots.
- Descriptive stats table for key numeric columns.
- Mean-difference ranking for selected `lex_liwc_*` and `lex_dal_*` columns.

---

## 4) Preprocessing and Feature Design

### What to write (markdown)
Explain each design choice and its rationale.

#### 4.1 Data splitting policy
- Keep official test untouched.
- Create train/validation from training set using stratification on `label` (and optionally `subreddit`).

#### 4.2 Text preprocessing
- Minimal cleaning philosophy (preserve emotionally relevant punctuation/negation where useful).
- TF-IDF setup:
  - word n-grams and possibly char n-grams
  - min/max document frequency settings

#### 4.3 Numeric preprocessing
- Feature blocks used:
  - social (`social_*`)
  - readability/sentiment (`syntax_*`, `sentiment`)
  - psycholinguistic (`lex_liwc_*`, `lex_dal_*`)
- Missing value imputation (median).
- Scaling (standardization) for linear models.

#### 4.4 Combined feature strategy
- Use a column-wise pipeline:
  - text transformer + numeric transformer
  - single classifier head
- Emphasize leakage prevention by fitting transforms only on training folds.

### What to include (code)
- Programmatic column grouping.
- Train/validation split.
- Reusable preprocessing + modeling pipeline objects.

---

## 5) Baselines and Model Candidates

### What to write (markdown)
Introduce each model as a hypothesis.

#### 5.1 Baseline A: Majority class
- Purpose: minimum reference performance.

#### 5.2 Baseline B: TF-IDF + Logistic Regression
- Strong, interpretable text baseline.

#### 5.3 Candidate C: TF-IDF + Numeric + Logistic Regression
- Tests whether metadata + LIWC/DAL add predictive value.

#### 5.4 Candidate D: Tree boosting on numeric features (e.g., XGBoost/LightGBM)
- Captures non-linear patterns in hand-crafted features.

#### 5.5 Candidate E: all-MiniLM-L6-v2 + model2vec + lightweight classifier
- Generate sentence embeddings from `text` using `all-MiniLM-L6-v2`.
- Compress embeddings with `model2vec` (e.g., PCA/SVD-style reduction) to a compact size (suggest: 64–192 dims).
- Train a lightweight classifier on compressed vectors:
  - primary: small MLP (1 hidden layer, dropout, early stopping)
  - fallback: logistic regression if MLP is unstable on validation
- Keep this candidate CPU-friendly and reproducible (fixed seed, batched embedding inference, no heavy fine-tuning).
- Compare against TF-IDF baselines to test whether compact semantic embeddings improve F1.

### What to include (code)
- Train all candidates on same validation split or with stratified CV.
- Hyperparameter search for key knobs only (keep scope controlled).
- Save validation metrics for comparison table.

---

## 6) Model Selection and Validation Results

### What to write (markdown)
- Present a clean model comparison table:
  - F1, precision, recall (and optionally ROC-AUC).
- Explain selection criterion (best validation F1 + stability/interpretability/runtime tradeoff).
- Short argument for chosen final model.

### What to include (code)
- Consolidated results dataframe.
- Confusion matrix + classification report for top models on validation.

---

## 7) Final Training and Test Evaluation

### What to write (markdown)
- State that final model is retrained on full training set.
- Evaluate once on provided test set.
- Report primary metric (test F1) prominently.
- Also report precision and recall to contextualize false positives/negatives.

### What to include (code)
- Refit final pipeline on full train.
- Predict on test.
- Test metrics + confusion matrix.

---

## 8) Required Deep-Dive Analyses (Sense-making)

Include at least 3 strong analyses. Recommended set:

### 8.1 Subreddit difficulty analysis

#### What to write
- Per-subreddit F1/precision/recall on test.
- Identify easiest/hardest subreddits.
- Discuss likely linguistic reasons (community norms, domain-specific language, sarcasm, post length).

#### What to include (code)
- Grouped metrics by `subreddit`.
- Ranked chart/table.

### 8.2 High-confidence error analysis

#### What to write
- Extract false positives/false negatives with highest model confidence.
- For each error type, show 5–10 examples and discuss patterns.
- Typical themes to discuss: ambiguous wording, context missing, metaphor, mixed sentiment.

#### What to include (code)
- Predicted probabilities.
- Tables of top-confidence misclassifications including `text`, true label, predicted label, probability, subreddit.

### 8.3 Signal discovery (features/phrases)

#### What to write
- For linear models:
  - top positive/negative text n-grams by coefficient magnitude.
  - top numeric features by absolute standardized coefficient.
- For tree models:
  - SHAP/global importance summary.
- Interpret in human terms and caution against over-interpretation.

#### What to include (code)
- Coefficient extraction and ranked feature tables/plots.
- Optional SHAP summary for numeric model.

---

## 9) Interpretability Section (Assessment Criterion)

### What to write (markdown)
- Explain **how** predictions are explained:
  - global explanations (important features overall)
  - local explanations (why specific post predicted stressed/non-stressed)
- Include 2–3 local case studies with short commentary.

### What to include (code)
- At least one global interpretability method (coefficients/SHAP).
- At least one local explanation example (e.g., SHAP for single sample, token contribution for text model).

---

## 10) Clinical Ethics and Deployment Considerations

### What to write (markdown)
Directly tie to the assignment’s ethics criterion:
- Risks:
  - False negatives: missed distress.
  - False positives: unnecessary escalation/flagging.
  - Bias and uneven performance across communities (`subreddit`).
  - Privacy/surveillance concerns in social media monitoring.
- Safeguards:
  - Human-in-the-loop triage.
  - Use as decision support, not diagnosis.
  - Periodic subgroup audits and threshold calibration.
  - Data minimization and retention controls.

---

## 11) Conclusion

### What to write (markdown)
- 1 paragraph summary of model performance and key insights.
- 1 paragraph on practical recommendation (where model can help).
- 1 paragraph on limitations and next steps:
  - domain shift
  - annotation noise (`confidence`)
  - richer context (thread-level, user history not available)

---

## 12) Appendix (Optional but Recommended)

### What to write/include
- Full hyperparameter grid.
- Full per-class metrics.
- Extra plots/tables not in main narrative.
- Runtime and hardware notes.

---

## Suggested Notebook Cell Flow (Concise Checklist)

1. Title + abstract + reproducibility.
2. Problem framing and metric choice.
3. Load data + schema check.
4. EDA (labels, subreddit, text length, key numeric distributions).
5. Preprocessing pipeline definition.
6. Baseline models.
7. Advanced candidates + tuning.
8. Validation comparison and model selection.
9. Final test evaluation.
10. Deep dives: subreddit difficulty, error analysis, signal discovery.
11. Interpretability (global + local).
12. Ethics, deployment notes, final conclusion.

---

## Minimum Deliverable Quality Bar

- Clean, executable notebook from top to bottom.
- Test set untouched until final evaluation section.
- At least one strong model beyond trivial baseline.
- At least 3 auxiliary analyses with interpretation (not just plots).
- Explicit ethics discussion with concrete safeguards.
