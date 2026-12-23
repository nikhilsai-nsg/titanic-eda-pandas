# Titanic Dataset — Exploratory Data Analysis (EDA)

**Data Science Internship — Project 1**

A complete, beginner-friendly Exploratory Data Analysis (EDA) of the classic RMS *Titanic* passenger dataset using **Python**, **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, and **Jupyter Notebook**.

---

## Project Structure

```text
Titanic-EDA-Pandas/
├── data/
│   └── titanic.csv         # Local copy of the Titanic dataset (891 rows x 15 columns)
├── titanic_eda.ipynb       # Main EDA notebook (code, outputs, charts, explanations)
├── requirements.txt        # Required Python packages
├── README.md               # Project documentation and key findings
└── .gitignore              # Ignores caches, virtualenvs, checkpoints, temp files
```

---

## Dataset Source

- **Source URL:** https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv
- **Local Path:** `data/titanic.csv`
- **Dimensions:** `891` rows × `15` columns
- **Offline Ready:** The CSV is stored locally inside `data/`, so the notebook does **not** download the dataset each time it runs.

---

## Technologies Used

- Python 3.13+ (compatible with Python 3.10+)
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Installation & Setup

1. Open a terminal inside the project directory:
   ```bash
   cd Titanic-EDA-Pandas
   ```

2. Create and activate a virtual environment:
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```

---

## How to Run the Notebook

### Option 1: Interactive Jupyter Notebook
```bash
jupyter notebook titanic_eda.ipynb
```
Then select **Kernel → Restart & Run All** to execute every cell from top to bottom.

### Option 2: Headless Execution via `nbconvert`
```bash
python -m nbconvert --to notebook --execute --inplace titanic_eda.ipynb
```

---

## Notebook Sections

1. **Introduction** — Purpose of EDA, background on the Titanic dataset, and project goals.
2. **Import Libraries** — Imports Pandas, NumPy, Matplotlib, Seaborn, and configures display/plot themes.
3. **Load Dataset** — Safely loads `data/titanic.csv` with error handling and displays `head()`, `tail()`, `shape`, `columns`, `info()`, and `describe()`.
4. **Data Cleaning** — Checks missing values (`isnull().sum()`), percentages, invalid values, and duplicates (`duplicated()`); cleans a working copy while preserving `df_raw`; optimizes categorical data types.
5. **Statistical Analysis** — Mean, median, mode, min, max, standard deviation, IQR, overall survival rate, and distributions by gender and class.
6. **Grouping and Aggregation** — Uses `groupby()` and `agg()` to analyze survival by gender, class, age group, embarkation port, and class × gender, plus average age by class.
7. **Data Visualization** — Clear, labeled charts:
   - Survival count bar chart
   - Survival by gender (counts & rate %)
   - Survival by passenger class (counts & rate %)
   - Age distribution histogram & survival density overlay
   - Fare distribution histogram & boxplot
   - Correlation heatmap of numerical & binary features
   - Supporting chart: survival rate by age group and class × gender heatmap
8. **Key Findings** — Seven data-backed insights from the actual computations.
9. **Conclusion** — Summary of findings, how Pandas helped, known limitations, and next steps.

---

## Data Cleaning Summary

- **Original (`df_raw`):** `891` rows × `15` columns, `869` missing cells (`deck`: 688 / 77.22%, `age`: 177 / 19.87%, `embarked`: 2 / 0.22%, `embark_town`: 2 / 0.22%).
- **Cleaned (`df`):** `891` rows × `14` columns, `0` missing cells.
  - Dropped `deck` from the working copy due to 77.22% missingness (preserved in `df_raw`).
  - Imputed `embarked` and `embark_town` with their mode (`'S'` / `'Southampton'`).
  - Imputed `age` using median age grouped by `pclass` and `sex` (e.g., 1st-class female `35.0`, 1st-class male `40.0`, 3rd-class female `21.5`, 3rd-class male `25.0`).
  - Retained all `891` rows despite `107` exact duplicate rows in the raw data (`118` after dropping `deck`), because Seaborn's Titanic dataset has no unique passenger identifiers (`PassengerId`, `Name`, or `Ticket`) and distinct passengers can legitimately share identical attributes.
  - Converted categorical text columns to `category` dtype (with `class` as ordered categorical `First < Second < Third`), reducing DataFrame memory usage from `354.8 KB` to `49.8 KB`.

---

## Key Findings

- **Overall Survival:** `342` of `891` passengers survived (**38.38%**); `549` did not survive (**61.62%**).
- **Gender Gap:** Female survival rate was **74.20%** (233 / 314) vs. male survival rate **18.89%** (109 / 577). `adult_male` had the strongest linear correlation with survival (**-0.56**).
- **Class Gap:** 1st class survived at **62.96%** (136 / 216), 2nd class at **47.28%** (87 / 184), and 3rd class at **24.24%** (119 / 491).
- **Class × Gender:** 1st-class females (**96.81%**) and 2nd-class females (**92.11%**) had the highest survival rates, while 3rd-class males (**13.54%**) and 2nd-class males (**15.74%**) had the lowest.
- **Age Group:** Children (0–12) survived at **57.97%** (40 / 69) and teens (13–17) at **47.73%** (21 / 44), higher than young adults (18–35: **35.74%**), adults (36–59: **38.21%**), and seniors (60+: **26.92%**).
- **Age by Class:** Average age decreased from 1st class (**38.27** cleaned / **38.23** raw) to 2nd class (**29.86** / **29.88**) to 3rd class (**24.80** / **25.14**).
- **Embarkation & Fare:** Southampton had the most passengers (**646 / 72.50%**, **33.90%** survival), while Cherbourg had the highest survival rate (**55.36%**, average fare **59.95**). Ticket fares were heavily right-skewed (median **14.45** vs. mean **32.20**, max **512.33**), with positive correlation to survival (**+0.26**).

---

## Known Limitations

- The dataset covers **891 passengers**, not the full historical manifest (over 2,200 passengers and crew).
- Without unique passenger IDs (`PassengerId`, `Name`, `Ticket`), exact duplicate rows cannot be verified as true duplicates vs. distinct passengers sharing the same values.
- `deck` was dropped from the working copy due to **77.22%** missing values; `age` imputation (**19.87%** missing) creates minor spikes around class/sex medians.
- Findings are descriptive and correlational, not causal.
