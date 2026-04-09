# DSA210 Project — Life Expectancy Prediction with Enriched Gapminder Data

## Project idea
This project studies a simple but important question:

**Which country-level factors are associated with life expectancy, and how well can we predict life expectancy using economic and structural indicators?**

The main dataset is the built-in **Gapminder** country-year dataset. To satisfy the course requirement of enriching a public dataset with an additional dataset, I merged it with **UN country classification metadata** that adds information such as income group, OECD membership, landlocked status, small-island status, oil-exporter status, and more.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── src/
│   └── run_analysis.py
├── data/
│   ├── external/
│   │   └── country_classifiers.csv
│   └── processed/
│       └── gapminder_enriched.csv
├── outputs/
│   ├── figures/
│   ├── tables/
│   ├── hypothesis_tests.json
│   ├── model_metrics.json
│   └── project_summary.json
└── docs/
    ├── proposal.md
    ├── final_report.md
    ├── ai_usage_disclosure.md
    └── submission_steps.md
```

## Data sources
1. **Gapminder dataset** accessed through `plotly.express.data.gapminder()`.
2. **UN country classifiers** from the UN-OSAA `nexus-pipeline` repository (`country_classifiers.csv`).

## Methods used
- Data cleaning and merging
- Feature engineering
- Exploratory data analysis
- Hypothesis testing
  - Welch t-test
  - one-way ANOVA
  - Pearson correlation
- Machine learning
  - Linear Regression
  - Random Forest Regressor

## Main results
- Enriched dataset size: **1704 rows**, **142 countries**, **12 time points (1952–2007)**
- Country-classifier merge match rate: **98.6%**
- OECD countries have about **16.44 more years** of life expectancy on average than non-OECD countries.
- Landlocked countries have about **13.41 fewer years** of life expectancy on average than non-landlocked countries.
- Correlation between log GDP per capita and life expectancy: **0.808**
- Best model: **Random Forest**
  - **R² = 0.928**
  - **RMSE = 3.324**
  - **MAE = 2.471**

## How to run
Create and activate a virtual environment, then install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the full analysis:

```bash
python src/run_analysis.py
```

This script will:
- load the datasets
- merge and clean them
- save the processed dataset
- create figures and tables
- run hypothesis tests
- train ML models
- export results to the `outputs/` folder

## Notes for submission
- The course guidelines require Python code, documentation, a GitHub repo, and explicit disclosure of AI use.
- I therefore included:
  - `docs/final_report.md`
  - `docs/proposal.md`
  - `docs/ai_usage_disclosure.md`
  - reproducible Python code

Before submitting, you can optionally personalize the motivation section with your own wording.
