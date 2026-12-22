# Product Requirements (PRD)

[Overview](README.md) · [Architecture](HLD.md) · [Implementation details](LLD.md)

## Product goal

Help a building manager decide when to investigate electricity demand and help an analyst assess how well the available data explains consumption. The deliverable is a reviewable notebook with downloadable evidence.

## User questions and acceptance criteria

| ID | User question | Acceptance criterion | Evidence |
| --- | --- | --- | --- |
| PR-01 | When should I check overnight demand? | Show a mean for each hour from 0 to 23 and identify the highest and lowest hours | [Daily profile](README.md#a-day-in-the-data) |
| PR-02 | How does consumption vary across apartment types? | Show each type’s mean alongside its observation count and flag the small Type B sample | [Type comparison](README.md#how-do-apartment-types-compare) |
| PR-03 | Which months have the largest totals? | Provide totals grouped by calendar month and explain how coverage affects comparisons | [Monthly data](data/processed/monthly_usage.csv) and [aggregation rules](LLD.md#exploration-and-exports) |
| PR-04 | Which model gives the smallest typical error? | Compare six regressors using MAE and R² on the same split and exclude predictions that use test answers | [Model comparison](README.md#model-comparison) |
| PR-05 | Can another analyst inspect and repeat the work? | Link the input, notebook and results. Document dependencies, seed, execution order and file writes | [Run instructions](README.md#run-locally) and [regression procedure](LLD.md#regression-procedure) |

## Review workflow

1. Locate the peak hour and compare it with adjacent hours.
2. Check apartment-type sample sizes and monthly coverage before comparing groups.
3. Use the results to choose a follow-up investigation, such as reviewing the operating hours of shared equipment.
4. Record any explanation as a hypothesis until independent meter or equipment data confirms it.

## Scope and release criteria

The current scope covers historical summaries and offline model evaluation. Individual billing, automated waste alerts and live forecasting are outside scope.

A published finding should link back to its source, distinguish means from totals and retain the original consumption scale. A model score is eligible for comparison only when the prediction can be produced without the observed test response.

The existing tuned result fails that requirement. A future forecasting release would also need a defined prediction horizon, inputs available at prediction time and evaluation on a later date range.
