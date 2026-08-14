# Reproducible Python analysis

This folder contains the Python analysis for the Type 1 A&E project. The raw
CSV files used in the analysis are included in `data/raw/`, so the notebooks
can be rerun after installing the listed packages.

## Research question

How can information on the level, service geography and composition of Type 1
A&E workload in Scotland jointly inform demand planning for PHS?

## Folder setup

Before running the notebooks, create the following folders inside `code/`:

```text
code/
├── data/
│   └── raw/
├── notebooks/
└── results/
```

Place the five downloaded PHS activity files, the population denominator and
the Health Board lookup in `code/data/raw/`:

- `demographics.csv`
- `monthly_activity.csv`
- `referral.csv`
- `discharge.csv`
- `multiple_attendance.csv`
- `population_age_sex_scotland.csv` (Scotland-wide denominator used by the GLM)
- `health_board_lookup.csv` (codes and labels for treating Health Boards)

The raw CSV files remain unchanged. The first notebook creates
`data/processed/`; later notebooks create `results/tables/` and
`results/figures/`.

## Run order

Run the notebooks from `code/` or `code/notebooks/` in this order:

1. `00_data_preparation.ipynb`
2. `01_workload_and_repeat_attendance.ipynb`
3. `02_age_service_profiles.ipynb`
4. `03_forecasting_and_reconciliation.ipynb`
5. `04_planning_scenarios.ipynb`
6. `05_age_sex_rate_glm.ipynb`
7. `06_board_geography_and_robustness.ipynb`

The sequence follows the research questions: definitions and data quality,
workload and repeat-use composition, age-specific service profiles, matched
forecast evaluation, age-composition scenarios, the age--sex event-rate model,
and treating-Board workload with the fixed-weight leave-one-Board-out check.

The GLM notebook reads the prepared age--sex cells and Scotland-wide population
denominators. It fits Poisson and NB2 count models with a log exposure offset,
writes the model comparison and rate-ratio tables, and repeats the NB2 fit after
omitting each month in turn.

## Python environment

The analysis was run with Python 3.13. Install the recorded package versions:

```bash
python -m pip install -r requirements.txt
```

Then start Jupyter from the `code/` folder:

```bash
jupyter notebook
```

All notebooks in this folder have been executed successfully. Their saved
outputs allow the analysis to be reviewed without rerunning it, while a clean
run recreates the processed files, tables and figures from these seven raw CSVs.

The data-preparation notebook checks monthly totals and unknown categories.
The workload notebook establishes the national deprivation comparison. The
Board notebook checks common support, holds the complete national age--sex
weights fixed when each Board is left out, and records reweighted results as an
additional sensitivity analysis. The forecasting notebook uses matched origins
and horizons and reports paired differences by origin.
