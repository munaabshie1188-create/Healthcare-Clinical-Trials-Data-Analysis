# Healthcare Clinical Trials Data Analysis

A data cleaning and exploratory analysis project on a clinical trials dataset, built with Python (pandas, numpy, seaborn, matplotlib).

## Project Overview

This project takes a raw, messy clinical trials dataset and walks through the full pipeline: inspection, cleaning, and analysis. The goal is to demonstrate practical data wrangling on real-world-style issues — inconsistent text formatting, mixed date formats, missing values, and duplicate records — before extracting insights about trial geography, disease focus, sponsorship, status, and enrollment.

## Dataset

`clinical_trials.csv` — a small sample dataset with the following columns:

| Column | Description |
|---|---|
| `Trial_ID` | Unique identifier for each trial |
| `Country` | Country where the trial was conducted (raw, inconsistent format) |
| `Disease` | Disease/condition under study |
| `Start_Date` | Trial start date (mixed formats in raw data) |
| `Status` | Trial status (Active, Completed, Terminated) |
| `Sponsor` | Sponsoring organization |
| `Enrollment` | Number of participants enrolled |

## Data Cleaning Steps

1. **Standardize country names** — strip whitespace, normalize casing, and map variants (e.g., "usa", "USA" → "United States")
2. **Handle missing values** — fill missing `Country_Standard` with "Unknown" and missing `Enrollment` with 0
3. **Fix date formats** — parse mixed `Start_Date` formats and extract a clean `Year` column
4. **Remove duplicates** — drop redundant columns and duplicate records (excluding `Trial_ID`), then reset the index

## Analysis & Visualizations

- **Top countries** conducting clinical trials
- **Most studied diseases**
- **Trial activity trend over time**
- **Top sponsors** funding research
- **Trial status distribution** (Active / Completed / Terminated)
- **Enrollment size distribution**

Each chart is accompanied by a short written insight interpreting the result.

## Key Learnings

- Data cleaning is foundational — uncaught inconsistencies in casing, dates, and missing values would silently break downstream grouping and trend analysis.
- Dictionary-based standardization is fragile; unmapped variants pass through unchanged unless explicitly checked.
- Mixed date formats require careful, format-aware parsing rather than a one-size-fits-all assumption.
- Missing-value strategies (fill vs. flag vs. drop) should be deliberate and documented, since they affect downstream statistics.
- Outliers (e.g., a terminated trial with 0 enrollment) are easier to spot by cross-referencing multiple views of the same data.

See the notebook's conclusion section for the full write-up.

## Requirements

```
pandas
numpy
matplotlib
seaborn
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn
```

## How to Run

1. Clone this repository
2. Ensure `clinical_trials.csv` is in the same directory as the notebook
3. Open `Healthcare_Clinical_Trials_Analysis.ipynb` in Jupyter Notebook / JupyterLab / VS Code
4. Run all cells in order

## Output

The cleaned dataset is exported as `cleaned_clinical_trials.csv` for reuse in further analysis.

## Project Structure

```
.
├── Healthcare_Clinical_Trials_Analysis.ipynb   # Main analysis notebook
├── clinical_trials.csv                          # Raw input data
├── cleaned_clinical_trials.csv                  # Cleaned output data
└── README.md
```
