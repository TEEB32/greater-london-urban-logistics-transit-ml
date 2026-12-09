# A Comparative Analysis of Machine Learning Regression Models for Predicting Urban Logistics Transit Times in Greater London (2021–2025)

## Project Overview

This study applies machine-learning regression to examine road travel-time patterns relevant to urban logistics across Greater London. It uses the Department for Transport's annual local A-road speed statistics for 2021–2025 and converts reported average speeds into a travel-time measure expressed in minutes per kilometre.

Four regression approaches are developed and compared to determine which provides the strongest predictive performance on held-out authority–road units.

## Research Objectives

1. Prepare a consistent 2021–2025 dataset of local A-road speed observations across Greater London.
2. Explore differences in road travel-time intensity by year, local authority and road.
3. Derive a minutes-per-kilometre target from the published average-speed measure.
4. Develop and evaluate a Naive Mean Baseline, Multiple Linear Regression, Random Forest and Gradient Boosting model.
5. Compare model performance using Root Mean Squared Error (RMSE) and Mean Absolute Error (MAE), alongside R-squared.
6. Identify the features that contribute most strongly to model predictions.

## Study Area and Dataset

The study covers all **33 Greater London local authorities**: the 32 London boroughs and the City of London.

| Dataset characteristic | Description |
|---|---|
| Official source | UK Department for Transport (DfT), table CGN0503e |
| Reporting period | 2021–2025 |
| Geographic coverage | 33 Greater London local authorities |
| Valid observations | 1,849 authority–road–year records |
| Unique authority–road units | 374 |
| Road coverage | Locally managed A roads |
| Published speed measure | Annual flow-weighted average speed in miles per hour |
| Model target | `travel_time_mins_per_km` |

**Dataset file:** `data/greater_london_a_road_speeds_2021_2025.csv.gz`

**Data dictionary:** `data/DATA_DICTIONARY.csv`

The target variable is derived from the published average speed:

```
travel_time_mins_per_km = 60 / (average_speed_mph × 1.609344)
```

The resulting measure expresses the average travel time associated with one kilometre of road movement, using the annual speed reported for each authority–road–year observation.

## Methodology

The analysis follows a single reproducible workflow:

1. **Data acquisition:** load the DfT-derived dataset committed to this repository.
2. **Data preparation:** validate the reporting years and authority coverage, clean the required fields and construct authority–road identifiers.
3. **Target construction:** convert average speeds from miles per hour to kilometres per hour and calculate minutes per kilometre.
4. **Exploratory analysis:** examine the distribution of the target and compare annual and local-authority patterns.
5. **Feature preparation:** use year as a numeric feature and local authority and road name as categorical features.
6. **Training and testing:** create an approximately 80/20 holdout split by complete authority–road units.
7. **Model development:** train the four regression models and tune the Random Forest and Gradient Boosting models through five-fold GroupKFold cross-validation.
8. **Model evaluation:** compare predictions on the same holdout set using RMSE, MAE and R-squared.
9. **Feature analysis:** use permutation importance and tree-based feature importance to examine the contribution of the input features.

## Regression Models

| Model | Role in the comparison |
|---|---|
| Naive Mean Baseline | Reference model that predicts the training-set mean |
| Multiple Linear Regression | Linear regression benchmark using encoded categorical variables |
| Random Forest | Ensemble of decision trees, with hyperparameter tuning |
| Gradient Boosting | Sequential boosting regression model, with hyperparameter tuning |

## Model Findings

The holdout comparison produced the following results:

| Model | RMSE (minutes/km) | MAE (minutes/km) |
|---|---:|---:|
| **Random Forest** | **0.9569** | **0.7252** |
| Gradient Boosting | 0.9801 | 0.7662 |
| Multiple Linear Regression | 1.0761 | 0.7724 |
| Naive Mean Baseline | 1.2050 | 0.9564 |

Random Forest achieved the lowest RMSE and MAE among the four models in this evaluation. Gradient Boosting ranked second by RMSE, followed by Multiple Linear Regression and the Naive Mean Baseline.

The feature-importance analysis ranked **local authority** as the strongest predictor, followed by **road name** and **year**. The results show the value of modelling geographic and road-level differences when analysing travel-time patterns across Greater London.

## Reproducibility and Notebook

The complete analysis is contained in one Jupyter notebook:

[`notebooks/greater_london_road_travel_time_analysis.ipynb`](notebooks/greater_london_road_travel_time_analysis.ipynb)

Open the notebook in Jupyter or Google Colab and select **Run all**. The notebook loads the compressed dataset directly from this repository's public raw GitHub URL, then performs data validation, exploratory analysis, feature preparation, model training, tuning, evaluation and feature-importance analysis.

No manual CSV upload is required.

## Official Data Sources

1. Department for Transport, [Average speed, delay and reliability of travel times (CGN)](https://www.gov.uk/government/statistical-data-sets/average-speed-delay-and-reliability-of-travel-times-cgn).
2. Department for Transport, [Travel time measures for local A roads: January to December 2025](https://www.gov.uk/government/statistics/travel-time-measures-for-the-strategic-road-network-and-local-a-roads-january-to-december-2025/travel-time-measures-for-local-a-roads-january-to-december-2025-report).
3. Department for Transport, [Travel time statistics background quality report](https://www.gov.uk/government/publications/road-congestion-and-travel-time-statistics-information/travel-time-statistics-background-quality-report).

## Repository Structure

```
.
├── data/
│   ├── greater_london_a_road_speeds_2021_2025.csv.gz
│   └── DATA_DICTIONARY.csv
├── notebooks/
│   └── greater_london_road_travel_time_analysis.ipynb
├── README.md
└── requirements.txt
```
