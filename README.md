# Greater London Urban Logistics Transit-Time Modelling (2021–2025)

## Project status and data integrity

This repository contains a reproducible machine-learning comparison using official Department for Transport (DfT) annual local A-road speed statistics for all 33 Greater London local authorities (32 boroughs plus the City of London), covering calendar years 2021–2025.

**Important scope limitation:** the public DfT table is not a file of individual delivery journeys. The published local A-road speed estimates are flow-weighted and derived from in-vehicle GPS observations; the sample includes cars and vans, but the published table does not isolate commercial delivery vehicles. It contains annual road-level averages, not parcel records, dispatch events, individual origin–destination trips or actual delivery timestamps. Therefore, the notebook predicts a derived road travel-time-intensity proxy (minutes per kilometre), **not observed end-to-end logistics transit time or delivery ETA**.

This distinction is material to the dissertation. The original proposal's idea of obtaining actual delivery-trip durations from the TfL Journey Planner should be revisited: TfL Journey Planner returns public-transport itineraries, not observations of goods-vehicle delivery journeys. Do not report these records as 4,931 freight or delivery trips. No synthetic rows are included.

If the assessment requires genuine trip-level LGV/HGV transit durations, access to a commercial-vehicle GPS dataset must be secured first. A relevant candidate is the Compass GPS data held by the Healthy and Sustainable Places Data Service (HASP); its 2023 road-link product and 2024 hourly LCV/HCV road-link product are safeguarded and require a successful access application. See links below.

## Data included

- **File:** `data/greater_london_a_road_speeds_2021_2025.csv.gz`
- **Valid records:** 1,849 annual authority–road observations
- **Geography:** 33 Greater London local authorities
- **Road units:** 374 unique authority–road combinations
- **Years:** 2021, 2022, 2023, 2024 and 2025
- **Source:** DfT CGN0503e, average speeds on locally managed A roads by local authority and road name
- **Published measurement:** annual flow-weighted average speed in miles per hour
- **Derived target:** `travel_time_mins_per_km = 60 / (average_speed_mph × 1.609344)`

The compressed CSV preserves the source speed observations; the notebook calculates derived fields during execution. Rows with unavailable values in the source table are excluded, not imputed.

## One-notebook execution (lecturer requirement)

Open `notebooks/greater_london_road_travel_time_analysis.ipynb` in Jupyter or Google Colab and select **Run all**. The notebook downloads the committed compressed CSV directly from this repository's `main` branch. There is no manual upload step and no second notebook is required.

The notebook runs the complete sequence:

1. Install/check dependencies and load the committed dataset from GitHub.
2. Validate the dates, coverage, source columns and records.
3. Clean and derive the target measure; perform exploratory analysis.
4. Create a grouped approximately 80/20 holdout split by authority–road unit to prevent the same road from appearing in both train and test.
5. Fit the Naive Mean Baseline and Multiple Linear Regression.
6. Tune Random Forest and Gradient Boosting using five-fold GroupKFold cross-validation.
7. Compare holdout RMSE, MAE and R² on the same held-out road units.
8. Examine residuals and calculate permutation and tree-based feature importance.
9. Print a reproducibility record and the data limitations.

The reported error units are **minutes per kilometre**, not minutes per delivery. Feature importance indicates predictive association, not causality.

## Important interpretation cautions

- DfT statistics represent annual averages on locally managed A roads, not all streets or every route in Greater London.
- The source sample includes cars and vans. The published road-level table does not identify delivery vans separately.
- The data has no trip timestamps, dispatch windows, actual delivery times, shipment/vehicle identifiers, route distances or observed disruption flags.
- The 2025 release reports a break in the local A-road time series from April 2025 because the underlying GPS vehicle sample changed. Year-to-year comparisons across that break must be treated cautiously.
- The study therefore provides a reproducible road-level proxy analysis. It does not, by itself, validate a delivery-time prediction system.

## Official sources and candidate freight data

1. DfT, [Average speed, delay and reliability of travel times (CGN)](https://www.gov.uk/government/statistical-data-sets/average-speed-delay-and-reliability-of-travel-times-cgn).
2. DfT, [Travel time measures for local A roads: January to December 2025](https://www.gov.uk/government/statistics/travel-time-measures-for-the-strategic-road-network-and-local-a-roads-january-to-december-2025/travel-time-measures-for-local-a-roads-january-to-december-2025-report).
3. DfT, [Travel time statistics background quality report](https://www.gov.uk/government/publications/road-congestion-and-travel-time-statistics-information/travel-time-statistics-background-quality-report).
4. HASP, [Compass Vehicle Speeding Behaviour 2023 – road-link level](https://data.hasp.ac.uk/browser/dataset/10547/0) (LGV and HGV GPS-derived, October 2023; safeguarded access requires successful application).
5. HASP, [Compass HCV and LCV Vehicle Speed Data 2024 – hourly road-link level](https://data.hasp.ac.uk/browser/dataset/17858/0) (April 2024; safeguarded access requires successful application).
6. Chen and Manley, [Geographic determinants of goods vehicle speeding in British cities](https://www.nature.com/articles/s44333-026-00106-3), 2026 (describes the underlying October 2023 GPS trajectory dataset).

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
