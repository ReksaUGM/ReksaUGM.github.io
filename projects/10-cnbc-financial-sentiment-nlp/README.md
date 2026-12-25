# 10. Indonesian Financial News Sentiment Analysis Pipeline (NLP)

**Context:** Data Mining Practicum — Solo Capstone Assessment (Universitas Gadjah Mada)  
**Timeline:** June 2026 · **Role:** Solo Author  
**Tech Stack:** `Python` · `Sastrawi` · `Scikit-Learn` · `SciPy (Kruskal-Wallis)` · `Pandas` · `TF-IDF`

---

## 1. Problem Overview
Indonesian financial headlines rely heavily on local market jargon, abbreviations, and idiomatic sentiment cues that off-the-shelf English NLP pipelines fail to parse. This project built an end-to-end **Bahasa Indonesia 3-class sentiment classifier** (`Negative`, `Neutral`, `Positive`) over **7,808 labeled CNBC Indonesia financial headlines** (Q1 2024 – Q1 2025).

---

## 2. NLP Pipeline & Statistical Model Selection
1. **Domain-Specific Bahasa Indonesia Preprocessing:**
   - Custom Indonesian financial slang & abbreviation normalization dictionary.
   - Two-stage stopword filtering preserving directional sentiment negations.
   - Morphological normalization via **Sastrawi stemming**.
2. **Feature Representation:**
   - Sublinear **TF-IDF vectorization** with unigrams and bigrams (`7,935` informative n-gram features).
3. **Model Benchmarking & Non-Parametric Validation:**
   - Benchmarked **7 classifiers** via 5-fold cross-validation: Multinomial Naive Bayes, Logistic Regression, LinearSVC, Decision Tree, Random Forest, Gradient Boosting, and a **Voting Ensemble**.
   - Validated inter-model CV performance differences formally using the **Kruskal–Wallis rank test**.

---

## 3. Verified Hold-Out Test Performance (`N = 1,950` Headlines)

| Metric | Voting Ensemble (Winner) |
| :--- | :---: |
| **Test Accuracy** | **73%** |
| **Test Macro F1** | **0.72** |
| **Negative Class F1** | **0.77** |
| **Positive Class F1** | **0.76** |

---

## 4. Files in This Folder
- [`cnbc_indonesia_sentiment_nlp.ipynb`](./cnbc_indonesia_sentiment_nlp.ipynb) — Complete Bahasa Indonesia text preprocessing, TF-IDF vectorization, 7-model CV benchmark, Kruskal–Wallis test, and Voting Ensemble evaluation.
