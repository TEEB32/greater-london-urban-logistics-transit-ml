# A comparative analysis of machine learning regression models for predicting urban logistics transit times in Greater London (2021–2025)

## Project overview

This project compares machine-learning regression models for analysing road travel-time patterns relevant to urban logistics across Greater London. It combines annual A-road speed statistics with road traffic counts for light goods vehicles (LGVs) and heavy goods vehicles (HGVs).

## Aim

The study evaluates a mean baseline, multiple linear regression, random forest and gradient boosting. It also tests whether LGV and HGV traffic variables improve prediction of road transit time, measured in minutes per kilometre.

## Data

The analysis uses two Department for Transport datasets:

- **Annual A-road speeds:** DfT table CGN0503e, covering Greater London local authorities and the years 2021–2025. The source data is stored in data/.
- **Annual average daily flow (AADF):** London road traffic records containing LGV, HGV and total motor-vehicle flows. The downloaded 2021–2025 London snapshot is stored in data/london_freight_flows_2021_2025.csv.gz.

The datasets are joined by local-authority code, road name and year. The live AADF records provide a DfT local_authority_id, which the notebook maps to the ONS code through the official DfT local-authority lookup. The analysis derives road transit time in minutes per kilometre from average speed and constructs freight-flow measures from the LGV and HGV counts. The datasets are published under the Open Government Licence v3.0.

## Research objectives

1. Prepare and combine Greater London A-road speed and traffic-flow data for 2021–2025.
2. Derive a consistent road transit-time measure in minutes per kilometre.
3. Explore the relationship between LGV/HGV traffic and road transit time.
4. Train and compare the four regression approaches.
5. Evaluate whether freight-traffic variables improve model performance.
6. Identify the variables that contribute most to the selected model's predictions.
7. Illustrate model predictions for selected five-kilometre A-road legs.

## Methodology

The notebook performs data loading, cleaning, feature engineering, exploratory analysis and a road-level train/test split. Entire road units are assigned to either training or test data, and the notebook asserts that no road_unit appears in both sets. Random Forest and Gradient Boosting are tuned using grouped five-fold cross-validation. Model performance is assessed using cross-validation RMSE, holdout RMSE, MAE, freight-weighted MAE and R-squared. An ablation comparison evaluates model performance with and without freight-traffic variables, while permutation importance examines predictor contributions.

A cleaning log records row and road-unit counts throughout preparation. The notebook reports duplicate join keys in both source datasets, flags and removes impossible speed values (at or below zero or above 70 mph), and lists unmatched speed roads by local authority and road. Two robustness checks compare results after excluding 2025 and under a time-ordered design that trains on 2021–2023 and tests on 2024.

## Models

- Naive Mean Baseline
- Multiple Linear Regression
- Random Forest Regression
- Gradient Boosting Regression

## Research gap and limitations

The study addresses the challenge of analysing urban logistics transit-time patterns when detailed delivery-journey data is not available in the datasets used. It uses annual road-speed statistics and freight-vehicle traffic counts to examine whether road-level freight activity helps explain variation in transit-time estimates. The following limitations define the scope of the evidence and the questions that remain open for further research:

- **Proxy measure:** The target is derived from annual average road speeds. The datasets do not contain observed delivery trips, parcel movements, journey timestamps or individual delivery routes.
- **Vehicle coverage:** Speed observations cover cars and vans, rather than lorries. The LGV and HGV traffic counts are separate measures, and van counts include non-delivery use.
- **Limited journey conditions:** The datasets do not provide time-of-day, weather, roadworks or individual journey-length information.
- **Estimated traffic counts:** Some road-level traffic counts are estimates rather than direct observations.
- **Change in speed-data sample:** The DfT changed its GPS speed sample in April 2025, which may affect comparability across the study period.
- **Geographical and analytical scope:** The analysis is limited to A-roads. The relationships identified are associations and should not be interpreted as evidence of causation.

These limitations point to opportunities for further research using observed delivery-vehicle journeys, more detailed temporal and route-level information, and a broader range of road types.

## Run the analysis

Open notebooks/greater_london_road_travel_time_analysis.ipynb in Jupyter or Google Colab and select **Run all**. The notebook loads the road-speed data from this repository and uses the committed London AADF snapshot, so no manual file upload is needed.

The executed notebook and the outputs/ folder contain the data audit, unmatched-road list, model comparison, freight-variable ablation, robustness tables, five-kilometre leg predictions and figures. The notebook also downloads the AADF data and saves it to data/london_freight_flows_2021_2025.csv.gz when the snapshot is not present.

Install the packages listed in requirements.txt before running the notebook in a local Jupyter environment.

## Results

The executed notebook and outputs/ contain the results, including model-comparison and ablation tables, both robustness checks, the cleaning log, unmatched-road list, five-kilometre leg predictions and saved figures.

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
│   ├── freight_share_scatter.png
│   └── permutation_importance.png
├── .github/
│   └── workflows/
│       └── execute-analysis.yml
├── README.md
└── requirements.txt
```
