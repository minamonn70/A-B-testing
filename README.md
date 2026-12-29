# A/B Test Results Analysis

This project analyzes whether a new webpage produces a higher user conversion
rate than the existing webpage. It uses data cleaning, probability analysis,
hypothesis testing, and logistic regression to compare the two landing pages.

The analysis is provided in a Jupyter notebook and also as a pre-rendered HTML
report.

## Project files

| File | Description |
| --- | --- |
| `Analyze_ab_test_results_notebook.ipynb` | Interactive Jupyter notebook containing the complete analysis |
| `Analyze_ab_test_results_notebook.html` | Pre-rendered HTML version of the notebook |
| `ab_data.csv` | Experiment observations, including group assignment, landing page, and conversion status |
| `countries.csv` | Optional country mapping for each user ID |

## Dataset overview

### `ab_data.csv`

| Column | Description |
| --- | --- |
| `user_id` | Unique identifier for each user |
| `timestamp` | Time of the user's webpage visit |
| `group` | `control` or `treatment` experiment group |
| `landing_page` | `old_page` or `new_page` |
| `converted` | `1` if the user converted; `0` otherwise |

The data contains some rows in which the experiment group does not match the
landing page. The notebook identifies and removes these mismatches before
testing the hypothesis.

### `countries.csv`

Contains `user_id` and `country`, allowing country to be included in the
later regression analysis.

## Analysis sections

1. **Probability analysis** - Calculates conversion rates and validates the
   experiment data.
2. **A/B hypothesis test** - Tests whether the new page has a higher
   conversion rate than the old page.
3. **Regression analysis** - Fits statistical models and examines the effect
   of the landing page and country on conversion.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- Required Python packages:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `statsmodels`

## Run the project

Open PowerShell or Command Prompt in the project directory.

1. Create and activate a virtual environment:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell prevents the activation script from running, activate it with
Command Prompt instead:

```bat
.venv\Scripts\activate.bat
```

2. Install the required packages:

```powershell
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib statsmodels jupyter
```

3. Start Jupyter Notebook:

```powershell
jupyter notebook
```

4. Open `Analyze_ab_test_results_notebook.ipynb` in the Jupyter browser interface,
   then select **Run > Run All Cells** or run each cell with `Shift+Enter`.

Keep the notebook in the project directory because it reads `ab_data.csv` and
`countries.csv` using relative paths.

## View the existing report

The HTML report can be opened directly in a browser:

```powershell
Start-Process .\Analyze_ab_test_results_notebook.html
```

No Jupyter server is required to view this report.
