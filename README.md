# Review Complexity and Critic Polarization on Rotten Tomatoes

**Case study question:** When a critic writes a longer, harder-to-read review, is the score more polarized or more measured?

You are a new data analyst at a film studio, and the marketing team wants an evidence-backed answer. You'll build a multiple linear regression model that connects how a review is written (its length and readability) to how extreme its score is. Then you'll test whether the pattern holds up on reviews the model has never seen.

**Start here:**
1. Read the **Hook document** for the scenario and your mission.
2. Read the **Rubric** for exactly what to produce and how it will be assessed.
3. Follow the steps in [How to run](#how-to-run) below.

---

## Repository contents

| Item | What it is |
|---|---|
| `Hook.pdf` | One-page scenario that introduces the case study |
| `Rubric.pdf` | What you will produce and how it will be assessed |
| `DATA/rotten_tomatoes_data_with_vars.zip` | Cleaned dataset (zipped): 120,622 Rotten Tomatoes critic reviews from 2021-01-01 onward |
| `SCRIPTS/movie-review_code.ipynb` | Analysis notebook: variable creation, exploratory analysis, regression model and model testing |
| `SUPPLEMENTAL MATERIALS/` | Background readings (see [References](#references)) |
| `README.md` | This file |

The data is zipped because the unzipped CSV (about 40 MB) is too large for GitHub's 25 MB browser upload limit.

---

## Data

**Source:** [Massive Rotten Tomatoes Movies & Reviews](https://www.kaggle.com/datasets/andrezaza/clapper-massive-rotten-tomatoes-movies-and-reviews) by andrezaza on Kaggle, scraped from Rotten Tomatoes in April 2023.
**License:** CC0: Public Domain.

The dataset in this repo has already been cleaned and filtered to critic reviews from 2021 onward. It does not include the model variables yet; you create those in the notebook. The columns you will start from are:

| Column | Meaning |
|---|---|
| `reviewText` | The text of the review |
| `standardizedScore` | The critic's score converted to a 0–100 scale |
| `isTopCritic` | Whether the reviewer is a Rotten Tomatoes "Top Critic" |

---

## How to run

You need a Google account to use [Google Colab](https://colab.research.google.com/). Nothing has to be installed on your computer.

1. **Fork this repository** to your own GitHub account. You'll do all of your work in your fork.
2. Download `rotten_tomatoes_data_with_vars.zip` from the repo's `DATA/` folder. **Do not unzip it.**
3. Download `SCRIPTS/movie-review_code.ipynb` and open it in Colab (*File → Upload notebook*).
4. Choose *Runtime → Run all*.
5. When Section 1 opens a file picker, upload `rotten_tomatoes_data_with_vars.zip`.
6. Wait for the notebook to finish. The grade-level step in Section 2 takes a minute or two. When prompted, allow Colab to download files. You will get `rotten_tomatoes_data_with_vars.csv` and `OUTPUT.zip`.
7. Put the results in your fork, as the rubric requires:
   - Move `rotten_tomatoes_data_with_vars.csv` into the `DATA/` folder, next to the zip.
   - Create an `OUTPUT/` folder and put the contents of `OUTPUT.zip` (5 PNGs and 9 CSVs) in it.
8. Write `Reflection.txt` (see the rubric for the questions) and add it at the top level of your fork.

The notebook installs `textstat` itself. Everything else it uses (pandas, numpy, matplotlib, seaborn, statsmodels, scikit-learn) comes with Colab.

### Finished repo layout

```
your-fork/
├── DATA/
│   ├── rotten_tomatoes_data_with_vars.zip   (already there)
│   └── rotten_tomatoes_data_with_vars.csv   (your output)
├── OUTPUT/
│   ├── (5 .png graphs)
│   └── (9 .csv tables)
├── Reflection.txt
└── (all original files from this repo)
```

---

## Notebook structure

| Section | What it does |
|---|---|
| 1. Load the cleaned data | Uploads and reads the zipped dataset |
| 2. Create the model variables | Builds `normalized_score`, `polarization`, `word_count` and `grade_level` |
| 3. Exploratory data analysis | Summary statistics and distribution plots; saves the data with the new variables |
| 4. Model development | 80/20 random train/test split, multiple linear regression with HC3 robust standard errors, assumption checks |
| 5. Model testing | Applies the model to the held-out 20%, compares it with a training-mean baseline and checks the success criteria |
| 6. Export all outputs | Saves every table and graph into `OUTPUT.zip` |

### Variables

- **normalized_score** = `standardizedScore` / 100, a score from 0 to 1
- **polarization** = |normalized_score − 0.5|, which runs from 0 (a middle score) to 0.5 (a perfect or zero score). A rave and a rant both count as highly polarized.
- **word_count**: the number of words in the review
- **grade_level**: the Flesch–Kincaid grade level, i.e. roughly the school grade needed to read the review

### Model

`polarization = b0 + b1·log(1 + word_count) + b2·grade_level + b3·is_top_critic`

Before fitting, word count and grade level are winsorized at the 1st and 99th percentiles to limit the influence of extreme values.

---

## Outputs

### Tables (CSV), saved to `OUTPUT/`

| File | Section | Contents |
|---|---|---|
| `summary_statistics.csv` | 3 | Count, mean, SD, min, quartiles and max of normalized score, polarization, word count and grade level |
| `coefficient_table.csv` | 4 | Each coefficient with its HC3 robust SE, t-value, p-value, 95% CI and standardized beta |
| `performance_table.csv` | 4 | Held-out MAE, RMSE and R² for the model vs. the training-mean baseline |
| `vif_table.csv` | 4 | Variance inflation factors (multicollinearity check) |
| `diagnostic_table.csv` | 4 | Breusch-Pagan, Jarque-Bera, Ramsey RESET and Durbin-Watson tests |
| `performance.csv` | 5 | R², MAE, RMSE and ±0.5 accuracy for the model and the baseline, on training and held-out data |
| `generalization.csv` | 5 | Training vs. held-out R², MAE and RMSE, with the difference |
| `criteria.csv` | 5 | YES/NO for each success criterion |
| `margin_table.csv` | 5 | Share of held-out predictions within ±0.05, ±0.10, ±0.25 and ±0.5 |

### Graphs (PNG), saved to `OUTPUT/`

| File | Section | Contents |
|---|---|---|
| `eda_distributions.png` | 3 | Histograms of word count and polarization |
| `eda_polarization_by_length.png` | 3 | Average polarization at each review length |
| `eda_grade_level.png` | 3 | Histogram of Flesch–Kincaid grade level |
| `model_diagnostics.png` | 4 | Residuals vs. fitted, normal Q-Q plot, observed vs. predicted, coefficients with 95% CIs |
| `model_testing.png` | 5 | Held-out residuals, observed vs. predicted, MAE/RMSE vs. baseline, R² vs. the 0.20 goal |

### Data file, saved to `DATA/`

| File | Section | Contents |
|---|---|---|
| `rotten_tomatoes_data_with_vars.csv` | 3 | The cleaned data plus the four new variables (downloaded separately, not in `OUTPUT.zip`) |

---

## Check your work

If your run matches the original analysis, your numbers should be close to these. Interpreting them is up to you in `Reflection.txt`.

| Measure | Expected result |
|---|---|
| Reviews modeled | 120,622 (96,497 training / 24,125 held-out) |
| Held-out R² | about 0.002 (goal was > 0.20) |
| Held-out MAE | about 0.111 (baseline about 0.112) |
| Held-out RMSE | about 0.132 (baseline about 0.132) |
| Overall F-test | p < 0.001 |

---

## Limitations to keep in mind

- Rotten Tomatoes critics are not a random sample of all moviegoers.
- Many reviews in the dataset are short excerpts of a longer published review.
- Critics use different scoring systems (out of 4, 5 or 10, letter grades), so converting them to a 0–100 scale involves judgment calls.
- All findings are associations, not causes.

---

## References

[1] andrezaza, "Massive Rotten Tomatoes Movies & Reviews," Kaggle, 2023. [Online]. Available: https://www.kaggle.com/datasets/andrezaza/clapper-massive-rotten-tomatoes-movies-and-reviews

[2] H. M. Varghese and A. Rooprai, "The box office is on pace for its best year since the pandemic. But fewer people are going to the movies," Reuters, Aug. 5, 2026. [Online]. Available: https://www.reuters.com/business/media-telecom/us-box-office-is-booming-fewer-people-are-going-movies-2026-08-05/ (PDF in `SUPPLEMENTAL MATERIALS/`)

[3] The Pennsylvania State University, "Lesson 7: MLR Estimation, Prediction & Model Assumptions," STAT 501: Regression Methods. [Online]. Available: https://online.stat.psu.edu/stat501/lesson/7 (PDF in `SUPPLEMENTAL MATERIALS/`)

[4] textstat developers, "textstat: Calculate statistical features from text," GitHub. [Online]. Available: https://github.com/textstat/textstat
