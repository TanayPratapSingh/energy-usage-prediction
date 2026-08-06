# eSC July Energy Demand Forecasting

Predicting residential energy demand for a July peak load scenario, and modelling how that demand
shifts under a warmer climate.

The driving question: if summers get hotter, does eSC Energy have enough supply to cover peak July
demand, and which levers reduce the peak without adding generation capacity?

**Live Shiny app:** https://prasadshimpi.shinyapps.io/eSc_july_pred/
**Full report:** [`Final_Energy_Usage_Report_With_Graphs.pdf`](Final_Energy_Usage_Report_With_Graphs.pdf)

## Approach

Per building energy usage was combined with weather data across a county level building population,
then modelled at hourly resolution. Two counterfactual scenarios were run against the fitted model
to estimate demand under changed conditions.

## Pipeline

Scripts in `CODE/` are numbered to run in order.

| Script | Purpose |
| --- | --- |
| `0.1_Understanding_data.Rmd` | Initial exploration of the raw data |
| `01_generate_function.R` | Shared helper functions used downstream |
| `02_prepare_building_map.R` | Builds the building to county mapping (`DATA/building_id_county_map.csv`) |
| `03_batch_process_buildings.R` | Processes each building's usage and weather series in batch |
| `04_combine_all_outputs.R` | Merges per building output into `DATA/final_combined_dataset.rds` |
| `05_EDA.R` | Exploratory analysis and the plotting functions reused by the Shiny app |
| `07_modelling.R` | Feature selection and baseline model fitting |
| `08_adding_removing_cols.R` | Feature ablation |
| `7.1_final model_RF.R` | Final Random Forest |
| `final_rf_model_fast.R` | Slimmed model retrained for fast app loading |

## Model

A Random Forest fitted with the `ranger` package, predicting `total_energy_usage` from five
predictors:

| Feature | Source column |
| --- | --- |
| `temp` | Dry Bulb Temperature in Celsius |
| `sqft` | `in.sqft`, building floor area |
| `occupants` | `in.occupants` |
| `setpoint` | `in.cooling_setpoint` |
| `hour` | Hour of day, derived from the timestamp |

Trained artifacts live in `DATA/` as `.rds`. The app loads
`final_rf_model_fast_clean.rds`, a reduced version kept small enough to deploy on shinyapps.io.

## Scenario analysis

Two counterfactuals were run against the fitted model:

- `09_5_degree warmer.R` raises dry bulb temperature by 5 degrees to approximate a hotter summer,
  and measures the resulting change in peak demand.
- `10_1 degree coolsetpoint.R` raises the cooling setpoint by 1 degree, testing whether a small
  thermostat change across the building population meaningfully cuts the peak.

## Shiny application

`eSc_july_pred/app.R` serves an interactive dashboard with two panels. The left explores usage
patterns through the plots defined in `05_EDA.R`. The right runs live predictions against the
Random Forest. It uses `shiny`, `ggplot2`, `dplyr`, `DT`, `readr` and `ranger`.

Run locally with:

```r
install.packages(c("shiny", "ggplot2", "dplyr", "DT", "readr", "ranger", "tidyverse", "lubridate"))
setwd("eSc_july_pred")
shiny::runApp()
```

## Repository layout

```
CODE/             Numbered R pipeline scripts
DATA/             Combined datasets and serialised models (.rds)
eSc_july_pred/    Self contained Shiny app with its own copy of data and model
```

## Notes for anyone rerunning this

The modelling scripts read data through absolute Windows paths from the original author's machine,
for example `C:/Users/PRASAD/Desktop/Syracuse/...`. Point these at `DATA/final_combined_dataset01.rds`
before running. The Shiny app uses relative paths and runs as is.

## Context

Group project for IST 687, Introduction to Data Science, at Syracuse University. The Shiny
deployment and the project report are hosted by teammate [@prasad11s](https://github.com/prasad11s).
