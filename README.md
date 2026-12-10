# A comparative analysis of machine learning regression models for predicting urban logistics transit times in Greater London (2021–2025)

## Project overview

This project compares four regression approaches for estimating road-level transit-time patterns relevant to urban logistics across Greater London. It combines Department for Transport (DfT) annual A-road speed statistics with annual average daily flow (AADF) records for light goods vehicles (LGVs), heavy goods vehicles (HGVs) and total motor traffic.

The analysis uses one observation per local-authority road segment and year. The target, `transit_min_per_km`, is derived from annual average road speed and represents estimated minutes per kilometre under annual average conditions. It is a road-level proxy, not an observed delivery-journey duration.

## Aim and research questions

The study compares a mean baseline, multiple linear regression, random forest and gradient boosting, and tests whether LGV and HGV traffic variables add predictive information.

- **RQ1:** Which of the four regression approaches predicts road transit time most accurately on road units held out from model training?
- **RQ2:** Do LGV and HGV variables reduce prediction error beyond location, year and total traffic?

## Data

The analysis uses two DfT sources:

- **Annual A-road speeds:** DfT table CGN0503e, Greater London local authorities, 2021–2025.
- **Annual average daily flow (AADF):** London-region road traffic records containing LGV, HGV and total motor-vehicle flows.

The source snapshots are stored in `data/`. Records are joined by local-authority code, road name and year. The notebook maps DfT local-authority identifiers to ONS area codes using the official DfT lookup. Where several AADF count points share a road-year key, their traffic values are aggregated to road level using link-length-weighted averages. These repeated keys reflect multiple count points and are not treated as erroneous duplicate observations.

## Research objectives

1. Prepare and combine Greater London A-road speed and traffic-flow data for 2021–2025.
2. Derive a consistent road transit-time measure in minutes per kilometre.
3. Explore the relationship between LGV/HGV traffic and road transit time.
4. Train and compare the four regression approaches.
5. Evaluate whether freight-traffic variables improve model performance.
6. Identify the variables that contribute most to model predictions.
7. Illustrate model predictions for selected five-kilometre A-road legs.

## Methodology

The notebook performs data loading, cleaning, feature engineering, exploratory analysis and a road-unit train/test split. Entire road units, defined by local-authority code plus road name, are assigned to either training or test data; an assertion checks that no road unit appears in both sets. Random Forest and Gradient Boosting are tuned using grouped five-fold cross-validation. The cross-validation RMSE is used to identify the cross-validation winner; holdout metrics are reported separately.

Performance is assessed using cross-validation RMSE, holdout RMSE, MAE, freight-weighted MAE and R-squared. Freight-weighted MAE weights road-level absolute errors by freight flow. An ablation comparison refits the models without the freight variables. Permutation importance on the held-out data examines predictor contributions.

The notebook records row and road-unit counts during cleaning, audits repeated join keys, checks impossible speed values and reports unmatched speed roads. Two robustness checks compare results after excluding 2025 and under a time-ordered design that trains on 2021–2023 and tests on 2024. The time-ordered check evaluates later-year performance; because road units may appear in both periods, it is not a test on entirely unseen road units.

## Models

- Naive Mean Baseline
- Multiple Linear Regression
- Random Forest Regression
- Gradient Boosting Regression

## Results

The final matched dataset contains **1,849 road-year observations across 374 road units**. All 1,849 speed records matched to the AADF data. No impossible speed values were identified for removal.

| Model | Grouped CV RMSE | Holdout RMSE | Holdout MAE | Freight-weighted MAE | Holdout R² |
|---|---:|---:|---:|---:|---:|
| Random Forest | **0.8056** | 0.8106 | 0.5914 | 0.5740 | 0.5279 |
| Gradient Boosting | 0.8162 | **0.7720** | **0.5774** | **0.5344** | **0.5718** |
| Naive Mean Baseline | 1.1252 | 1.1928 | 0.8936 | 1.2435 | -0.0222 |
| Multiple Linear Regression | 1.1321 | 0.9372 | 0.7207 | 0.6673 | 0.3690 |

Random Forest has the lowest grouped cross-validation RMSE and is the cross-validation winner. Gradient Boosting performs best on the main holdout RMSE, MAE, freight-weighted MAE and R². The results therefore show different strengths across the two ensemble models rather than one model leading every metric.

The freight-variable ablation does **not** show a consistent improvement across models. Adding freight variables reduces grouped CV RMSE for Multiple Linear Regression from 1.1421 to 1.1321 min/km. It increases CV RMSE for Random Forest from 0.7986 to 0.8056 and for Gradient Boosting from 0.8035 to 0.8162 min/km. The evidence does not support a general claim that freight variables improve predictive accuracy for every model.

The broad performance pattern remains similar when 2025 is excluded. The separate time-ordered check provides a later-year evaluation using 2021–2023 for training and 2024 for testing; its results are reported separately because it does not hold out entire road units across time.

## Research gap and scope

The study examines whether open road-speed and freight-count data can support road-level transit-time estimation when detailed delivery-journey data are not part of the analysis. It provides a reproducible comparison of regression approaches and a direct test of the incremental predictive value of freight counts.

The target is derived from annual average road speeds. The datasets do not contain observed delivery trips, parcel movements, journey timestamps or individual delivery routes. Speed observations cover cars and vans rather than lorries; LGV and HGV counts are separate traffic measures, and van counts include non-delivery use. The data do not provide time-of-day, weather, roadworks or individual journey-length information. Some traffic counts are estimates rather than direct observations. The DfT changed its GPS speed sample in April 2025, which may affect comparability across the study period. The analysis is limited to A-roads, and identified relationships are associations rather than causal effects.

## Run the analysis

Open `notebooks/greater_london_road_travel_time_analysis.ipynb` in Jupyter or Google Colab and select **Run all**. The notebook loads the road-speed data and the committed London AADF snapshot from this repository. No manual file upload is required.

Install the packages listed in `requirements.txt` before running the notebook locally. The notebook creates the audit tables, model-comparison and ablation tables, robustness tables, five-kilometre leg predictions, permutation-importance table and figures in `outputs/`.

## Repository structure

```text
greater-london-urban-logistics-transit-ml/
├── data/
│   ├── greater_london_a_road_speeds_2021_2025.csv.gz
│   ├── london_freight_flows_2021_2025.csv.gz
│   └── DATA_DICTIONARY.csv
├── notebooks/
│   └── greater_london_road_travel_time_analysis.ipynb
├── outputs/
│   ├── cleaning_log.csv
│   ├── unmatched_roads.csv
│   ├── model_comparison.csv
│   ├── freight_variable_ablation.csv
│   ├── robustness_without_2025.csv
│   ├── robustness_time_ordered_2024.csv
│   ├── five_km_leg_predictions.csv
│   ├── permutation_importance.csv
│   ├── freight_share_scatter.png
│   └── permutation_importance.png
├── .github/
│   └── workflows/
│       └── execute-analysis.yml
├── README.md
└── requirements.txt
```


## Reproducibility and validation

The notebook requires the committed road-speed and London AADF compressed CSV files. It does not download or replace the AADF snapshot. The GitHub Actions workflow executes the notebook twice in separate clean kernels, compares SHA-256 hashes for every generated output, and verifies that both committed input files remain unchanged. It does not commit generated outputs or modify the datasets.

The time-ordered 2024 evaluation includes Linear Regression fold-level and road-level error diagnostics. The five-kilometre illustrative predictions report signed and absolute errors for the ten held-out 2025 observations with the highest aggregated freight flow.
