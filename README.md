# Bank Marketing — EDA, Statistical Testing & Pre-Call ML

A reusable, leak-free analysis workflow for the [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) (`bank-full.csv`).

## Overview
This notebook covers:
1. **Data Quality & Exploration:** Missingness, exact duplicates, explicit `unknown` categories, and univariate/bivariate distributions.
2. **Statistical Testing:** Chi-square tests with Cramér's V (categorical) and Mann–Whitney U tests (numeric), both adjusted with Holm multiple-testing correction.
3. **Pre-Call Machine Learning:** Stratified train/test split, scikit-learn `Pipeline` preprocessing, class-balanced models (Logistic Regression, Random Forest vs. Dummy baseline), 5-fold stratified CV, ROC/PR curves, and permutation feature importance.

> **Leakage Note:** The `duration` column is intentionally excluded from modeling because call duration is only known after a call ends.

## Project Structure
```text
bank-marketing-analysis/
├── data/                 # Place bank-full.csv here (ignored by Git)
├── notebooks/            # Main Jupyter notebook
├── outputs/              # Saved CSV reports (ignored by Git)
├── .gitignore
├── README.md
└── requirements.txt
```

## Setup & Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/bank-marketing-analysis.git
   cd bank-marketing-analysis
   ```
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Download `bank-full.csv` from the UCI repository and place it inside `data/` (note: the file uses a `;` delimiter).
4. Launch Jupyter and run `notebooks/bank_marketing_analysis.ipynb`.
