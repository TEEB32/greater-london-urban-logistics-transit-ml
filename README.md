# Greater London Urban Logistics Transit-Time Modelling (2021–2025)

## Project status and data integrity

This repository contains a reproducible machine-learning comparison using official Department for Transport (DfT) annual local A-road speed statistics for all 33 Greater London local authorities (32 boroughs plus the City of London), covering calendar years 2021–2025.

**Important scope limitation:** the DfT table is not a file of individual delivery journeys. Its published local A-road speed estimates are flow-weighted and based on in-vehicle GPS observations; the sample includes cars and light vans, but the published table does not isolate commercial delivery vehicles. It contains annual road-level averages, not parcel records, dispatch events, individual origin–destination trips or actual delivery timestamps.

The notebook therefore models a derived road travel-time-intensity proxy, **minutes per kilometre**, calculated from the published average speed. It does **not** predict observed end-to-end logistics transit time or an actual delivery ETA. These records must not be described as 4,931 observed delivery journeys.

The original proposal's TfL Journey Planner API approach should also be reviewed: a public-transport journey planner does not supply observed goods-vehicle delivery journeys. No synthetic rows are included in this repository.

## Dataset

- **File:** `data/greater_london_a_road_speeds_2021_2025.csv.gz`
- **Valid observations:** 1,849 annual authority–road records
- **Geography:** 33 Greater London local authorities
- **Road units:** 374 unique authority–road combinations
- **Years:** 2021, 2022, 2023, 2024 and 2025
- **Source table:** DfT CGN0503e, average speeds on locally managed A roads by local authority and road name
- **Published measure:** annual flow-weighted average speed in miles per hour
- **Derived target:** `travel_time_mins_per_km = 60 / (average_speed_mph × 1.609344)`

Rows with unavailable source values were excluded; they were not imputed. The notebook derives km/h and minutes/km from the published speed values when it runs.

## Single-notebook execution (lecturer requirement)

Open `notebooks/greater_london_road_travel_time_analysis.ipynb` in Jupyter or Google Colab and select **Run all**. It loads the compressed CSV directly from this repository's `main` branch using the raw GitHub URL. There is no manual data-upload step and no second notebook is required.

The one notebook runs the entire sequence:

1. Install/check dependencies and load the committed GitHub dataset.
2. Validate records, year range and Greater London authority coverage.
3. Clean the data, construct the target, and perform exploratory analysis.
4. Split training and test data by complete authority–road units to prevent the same road entering both partitions.
5. Fit the Naive Mean Baseline and Multiple Linear Regression.
6. Tune Random Forest and Gradient Boosting using five-fold GroupKFold cross-validation.
7. Compare holdout RMSE, MAE and R² for all four models.
8. Examine residuals and calculate permutation and tree-based feature importance.
9. Print a reproducibility record and document interpretation limits.

The error metrics are measured in **minutes per kilometre**, not minutes per delivery. Feature importance represents predictive association, not causality.

## Interpretation cautions

- The data covers locally managed A roads, not every street or road class in Greater London.
- The published sample includes cars and light vans; the table does not isolate commercial delivery vans.
- The annual table has no individual trip timestamps, dispatch windows, delivery time, journey legs, shipment/vehicle IDs, route distances or disruption flags.
- The DfT's 2025 release identifies a break in the local A-road time series from April 2025 due to a change in the underlying GPS vehicle sample. Comparisons across this break need caution.
- This study is a reproducible road-level proxy analysis. It does not, by itself, validate a delivery-time prediction system.

## Route to a more direct freight dataset

A relevant candidate is the Compass GPS material held by the Healthy and Sustainable Places Data Service (HASP). The 2023 LGV/HGV speeding dataset and 2024 hourly LCV/HCV road-link dataset are safeguarded; access conditions and any application/approval must be completed before use. These products are road-link-level speed/behaviour data, not automatically full shipment-level origin-to-destination delivery records.

## Official sources

1. Department for Transport, [Average speed, delay and reliability of travel times (CGN)](https://www.gov.uk/government/statistical-data-sets/average-speed-delay-and-reliability-of-travel-times-cgn).
2. Department for Transport, [Travel time measures for local A roads: January to December 2025](https://www.gov.uk/government/statistics/travel-time-measures-for-the-strategic-road-network-and-local-a-roads-january-to-december-2025/travel-time-measures-for-local-a-roads-january-to-december-2025-report).
3. Department for Transport, [Travel time statistics background quality report](https://www.gov.uk/government/publications/road-congestion-and-travel-time-statistics-information/travel-time-statistics-background-quality-report).
4. HASP, [Compass vehicle speeding behaviour 2023 — road-link level](https://data.hasp.ac.uk/browser/dataset/10547/0).
5. HASP, [Compass HCV and LCV vehicle speed data 2024 — hourly road-link level](https://data.hasp.ac.uk/browser/dataset/17858/0).

## Repository layout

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
