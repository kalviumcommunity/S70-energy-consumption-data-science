# Low-Level Design (LLD)

[Overview](README.md) · [Architecture](HLD.md) · [Requirements](PRD.md)

## Input contract

The first cell sets the working directory to the repository root when launched there or from the notebooks directory. Both analysis and regression read [apartment_energy_data.csv](data/raw/apartment_energy_data.csv).

| Field | Role | Handling |
| --- | --- | --- |
| `datetime` | Timestamp | Parse with pandas and extract hour, day of month and month |
| `temperature`, `pressure`, `windspeed` | Numeric inputs | Preserve the source scale before model-specific scaling |
| `apartment_type` | Category A, B or C | Group by label for exploration and use LabelEncoder for regression |
| `apartment_id` | Generated grouping label | Assign A0 through A49 using row index modulo 50. Exclude from predictors |
| `hour`, `day`, `month` | Calendar inputs | Recompute from the timestamp |
| `electricity_consumption` | Numeric target | Aggregate for reporting and hold out as the regression response |

## Exploration and exports

The [notebook](notebooks/energy_analysis.ipynb) inspects null counts, removes duplicate rows in memory and writes [cleaned data](data/processed/cleaned_data.csv). It also reassigns apartment IDs and writes to the raw input path. Preserve the original file before execution.

| Grouping key | Aggregation of electricity consumption | Export |
| --- | --- | --- |
| Hour of day | Mean across dates | [hourly_usage.csv](data/processed/hourly_usage.csv) |
| Month number | Sum across years | [monthly_usage.csv](data/processed/monthly_usage.csv) |
| Apartment type | Mean within each category | [type_usage.csv](data/processed/type_usage.csv) |
| Generated ID | Sum within each cyclic group | [apartment_usage.csv](data/processed/apartment_usage.csv) |

A monthly sum depends on the number of readings. Check coverage before attributing higher totals to seasonal behavior.

## Regression procedure

1. Reload the input CSV, parse dates and encode apartment type. The current notebook fits the encoder before splitting.
2. Select the columns in order as `temperature`, `pressure`, `windspeed`, `apartment_type_enc`, `hour`, `day`, `month`. Set the response to `electricity_consumption`.
3. Call `train_test_split` with `test_size=0.2` and `random_state=42`. The current 26,496 rows yield 21,196 training rows and 5,300 test rows.
4. Fit StandardScaler on the training features. Transform both partitions for Linear Regression and KNN. Use unscaled features for Decision Tree, Gradient Boosting, Random Forest and XGBoost.
5. Compare predictions with the same test labels. MAE gives the average absolute error on the source scale. R² compares squared error with the error of predicting the test mean. A negative R² falls below that baseline.

## Validation checks

| Check | Expected result for this snapshot |
| --- | --- |
| Group coverage | The 24 hourly groups cover hours 0–23. Type counts sum to 26,496 |
| Aggregation | Hour 1 has the highest mean at 314.48. Hour 15 has the lowest at 284.39 |
| Feature separation | Neither the response nor the generated ID appears in the seven feature columns |
| Original model ranking | Random Forest leads the six original entries in [the JSON](data/processed/global_model_results.json) on both metrics |
| Prediction independence | The extra tuned entry fails this check because its predictions include a fraction of the true test labels |

For a new tuning experiment, select parameters using training folds and calculate the final metrics once on untouched evaluation data.
