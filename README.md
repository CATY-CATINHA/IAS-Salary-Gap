# Who Doesn’t Tell Their Salary?

How missing pay data and imputation shape the measured gender pay gap.

Individual project for Artificial Intelligence and Society, 2026/2027.

## Questions

1. In the real data, is missing salary associated with gender and other variables? (observed missingness)
2. When reported salaries are removed in a controlled way and imputed, how far does the gender pay gap move from the reference? (generated missingness)

The two analyses are kept separate. Nothing is imputed in the first one, and its results are not used as ground truth in the second.

## Data

Stack Overflow Annual Developer Survey, from [StackExchange/Survey](https://github.com/StackExchange/Survey), folder `packages/archive/<year>`. The data are not included in this repository.

Download the results file of each edition and save it as `data/<year>.csv`:

| Year | File in the source repository | Used in |
|---|---|---|
| 2017 | `results.csv` | notebook 01 |
| 2018–2022 | `results.csv` | notebooks 01 to 04 |
| 2026 | `survey_results_public.csv` | notebook 01 |

## Setup

Tested with Python 3.11.

```bash
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt   # Windows
# .venv/bin/python -m pip install -r requirements.txt         # macOS, Linux
```

## Notebooks

Run them in this order, from the `EDA` folder, with the `.venv` kernel.

| Notebook | Content |
|---|---|
| `01_survey_exploration.ipynb` | Data quality and choice of editions, countries, population and outlier rule |
| `02_reference_gap.ipynb` | US reference gap, raw and adjusted, by year |
| `03_missing_real.ipynb` | Observed missingness: logistic regression of missing salary, in five countries |
| `04_simulation.ipynb` | Generated missingness (MCAR, MAR, MNAR), imputation and robustness checks |

## Reproducibility

- Random seeds are fixed in the code.
- Notebook 04 saves results in `results/` and does not recompute files that already exist. Delete that folder to run everything again, or after changing any setting.
- A full run of notebook 04 takes considerably longer than the others.

## Repository layout

```
EDA/              notebooks
data/             survey files (not versioned)
results/          saved simulation results
requirements.txt
README.md
```