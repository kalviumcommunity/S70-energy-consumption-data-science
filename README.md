<div align="center">

# Apartment Energy Consumption

**When does electricity use peak, and how much can weather and time explain?**

**[Open the live EcoDwell dashboard](https://energy-consumption-data-science.vercel.app/)**

[Explore the notebook](notebooks/energy_analysis.ipynb) · [Browse the data](data/processed/) · [Compare models](#model-comparison) · [Run locally](#run-locally)

</div>

The highest average reading occurs at **1 AM**. Across 26,496 observations, average consumption drops through the morning, reaches its low at **3 PM**, and rises again in the evening. This project uses Python and Jupyter to investigate that daily pattern and compare six ways to estimate electricity consumption.

## Project documents

| Document | File | What you'll find |
| --- | --- | --- |
| **High-Level Design (HLD)** | [HLD.md](HLD.md) | How readings flow from CSV files to charts and model scores |
| **Low-Level Design (LLD)** | [LLD.md](LLD.md) | Column definitions, transformations, training steps and checks |
| **Product Requirements (PRD)** | [PRD.md](PRD.md) | User questions, scope and acceptance criteria |

## A day in the data

```mermaid
xychart-beta
    title "Mean electricity consumption by hour"
    x-axis "Hour of day" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23]
    y-axis "Mean reading" 280 --> 320
    line [313.38, 314.48, 311.88, 309.26, 304.28, 300.89, 297.01, 295.74, 295.54, 293.93, 291.86, 289.50, 287.69, 286.88, 284.76, 284.39, 285.43, 287.19, 290.16, 295.94, 305.40, 309.88, 312.51, 312.64]
```

The [hourly averages](data/processed/hourly_usage.csv) show a **10.6%** difference between the afternoon low of 284.39 and the overnight peak of 314.48, measured from the low. The source CSV gives no physical unit, so all values use the original scale.

**What should a building manager check first?** Compare overnight equipment schedules with the readings around midnight through 2 AM. All three hours have similar averages. A peak alone cannot establish waste or identify the equipment responsible.

### How do apartment types compare?

| Type | Observations | Mean consumption |
| :--- | ---: | ---: |
| A | 25,239 | 298.25 |
| B | 217 | 361.33 |
| C | 1,040 | 287.99 |

Type B has the highest [mean](data/processed/type_usage.csv), but accounts for less than 1% of [observations](data/raw/apartment_energy_data.csv). Check whether the types cover comparable seasons and hours before drawing conclusions about efficiency. The notebook assigns apartment IDs cyclically, so individual IDs cannot support billing decisions.

## Model comparison

The notebook estimates `electricity_consumption` from temperature, pressure, wind speed, apartment type, hour, day and month. It randomly holds out 20% of the rows using seed 42.

| Model | Mean absolute error ↓ | R² ↑ |
| :--- | ---: | ---: |
| **Random Forest** | **59.75** | **0.3802** |
| XGBoost | 61.73 | 0.3478 |
| K-nearest neighbors | 64.58 | 0.2548 |
| Gradient Boosting | 68.46 | 0.2259 |
| Linear Regression | 75.59 | 0.0972 |
| Decision Tree | 76.59 | −0.2269 |

Random Forest reduced mean absolute error by **21%** compared with Linear Regression. A chronological holdout would be needed to evaluate forecasts for future dates.

> [!IMPORTANT]
> The [saved results](data/processed/global_model_results.json) also list a “Tuned Random Forest” with R² of 0.73. The notebook blends observed test values into those predictions. This leaks the answers into the evaluation, so the table excludes that entry.

## Run locally

To review the analysis without installing anything, open the [saved notebook](notebooks/energy_analysis.ipynb) on GitHub. To run it, start in a fresh clone with Python 3 and Git installed.

```bash
git clone --branch master https://github.com/kalviumcommunity/S70-Energy_-Energy_consumption---Appiled_Data_Science_Foundations.git energy-analysis
cd energy-analysis
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux. Then run the following commands. XGBoost is imported separately in the notebook and is missing from the dependency list.

```bash
python -m pip install -r requirements.txt xgboost
jupyter notebook notebooks/energy_analysis.ipynb
```

> [!WARNING]
> Run the path setup cell first. Use a disposable clone for execution because later cells write back to the raw CSV and regenerate tracked outputs. For the six-model comparison, stop before the cell that blends predictions with test values.

## Explore the repository

| Path | Contents |
| --- | --- |
| [data/raw/](data/raw/) | Input readings and weather fields |
| [notebooks/energy_analysis.ipynb](notebooks/energy_analysis.ipynb) | Data preparation, exploratory plots and regression experiments |
| [data/processed/](data/processed/) | Cleaned rows, grouped summaries and saved metrics |
| [reports/figures/](reports/figures/) | Consumption distribution plot |
| [requirements.txt](requirements.txt) | Core Python dependencies |
