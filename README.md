# Joke Popularity Prediction and Analysis

This repository contains an analytical project following the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) methodology. The project analyzes the Jester dataset of joke ratings, enriches it using Large Language Models (LLMs), and builds predictive models to estimate user preferences. 

*(Note: The main project notebook `report.ipynb` is written in Czech.)*

## 1. Business Understanding

**Goal:** Transform raw joke rating data into a predictive system capable of recommending jokes and understanding user preferences based on both collaborative ratings and semantic properties.

**Research Hypotheses:**
*   **H1 (Length):** Shorter jokes have higher average ratings than long story-based jokes. *(Expected: Users prefer quick punchlines.)*
*   **H2 (Controversy):** Jokes marked as `NSFW/Inappropriate` by an LLM will have a higher variance in ratings (they are polarizing).
*   **H3 (Semantics):** Models utilizing semantic features extracted by an LLM (e.g., category, complexity) will outperform basic statistical baselines.

## 2. Data Understanding

The primary data comes from the well-known **Jester Dataset**:
*   **Jokes (`jokes_texts.xlsx`):** A collection of 150 jokes in English.
*   **Ratings (`jokes_ratings.xls`):** A continuous rating matrix from 54,905 users. Values range from `-10.00` to `+10.00`. Missing values are encoded as `99`.

**Exploratory Findings:**
*   The distribution of ratings is highly skewed towards the maximum (`+10.00`). Users frequently reward jokes with full points.
*   Most users rated only a few jokes, while a specific segment rated the full set, creating a sparsity scenario typical in recommendation systems.

## 3. Data Preparation

*   **Reshaping:** Transformed the matrix from wide to long format (user_id, joke_id, rating).
*   **Data Cleaning:** Handled missing values (converting `99` to `NaN` and removing them). Filtered out 22 historically "removed" jokes that had very few ratings to reduce noise.
*   **Feature Engineering:** Used a local instance of **Llama 3.2** (via `Ollama`) to parse joke texts and extract structural metadata, saving them to `jokes_features.csv`:
    *   `category` (Pun, Story, One-liner, Satire, Dark Humor, Other)
    *   `is_nsfw` (Boolean)
    *   `topics` (Keywords)
    *   `complexity` (Low, Medium, High)

## 4. Modeling

We trained several models, gradually increasing their complexity, splitting the data into an 80/20 train/test evaluation set:

1.  **Baseline Models:** 
    *   *Global Mean:* A naive baseline predicting the global dataset average for all interactions.
    *   *User Mean:* A stronger baseline estimating ratings based solely on the historical average of the specific user.
2.  **Content-Based Filtering (Linear Regression):** 
    *   Uses user characteristics integrated with LLM-extracted semantic attributes (`category`, `complexity`, word count, etc.) to capture content preference logic.
3.  **Collaborative Filtering (SVD - Singular Value Decomposition):** 
    *   Matrix factorization model attempting to discover hidden (latent) factors underlying user-joke interactions. Optimized the number of latent factors ($k$) using 5-Fold Cross-Validation.

## 5. Evaluation

The models were evaluated using **RMSE** (Root Mean Squared Error) and **MAE** (Mean Absolute Error). 
Collaborative Filtering (SVD) ultimately achieved the lowest error margin, successfully modeling complex user-content relationships beyond simple explicit parameters.

### Hypothesis Findings:
*  **H1 (Length):** *Rejected.* Statistical analysis (Pearson correlation of 0.63) showed that users actually prefer *longer, story-based jokes* over quick one-liners.
*  **H2 (Controversy):** *Rejected.* A T-Test determined there is no statistically significant difference in rating variance between NSFW and Safe jokes.
*  **H3 (Semantics):** *Confirmed.* Supplementing our predictions with LLM semantic data (Content-Based) outperformed simple algorithmic baselines, proving that semantic features offer predictive value.

## 6. Deployment (Suggested Approach)

Based on the project findings, the optimal deployment strategy for a joke distribution API/App would be a **Hybrid System**:
1.  **For Existing Users:** Utilize the tuned **SVD Matrix Factorization** model. It reliably predicts top matches based on historical interaction similarity.
2.  **For New Content (Cold Start):** Utilize the **Content-Based Model** with LLM parameter extraction to approximate initial appeal.
3.  **For New Users:** Serve a mix of "Global Top" (globally highest-rated story-oriented jokes) to rapidly construct a starting preference profile.

---

### Tech Stack
*   **Python:** pandas, numpy, scikit-learn, scipy
*   **Data Viz:** matplotlib, seaborn
*   **LLM integration:** Ollama (Llama 3.2 local instantiation)