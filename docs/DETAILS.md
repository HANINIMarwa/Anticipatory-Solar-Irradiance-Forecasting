# Anticipatory Solar Irradiance Forecasting: details

Short version: [README](../README.md).

## Data

Hourly weather and irradiance data for five Saudi cities, 2019 to 2024, one file per city in `data/raw`. The processed files keep the hours from 5:00 to 19:00.

Features in `data/processed`: time features, clear-sky ratio, a dust proxy, wind direction (sin/cos), interaction terms, and 1 h and 3 h trends.

Split by year: train 2019-2022, validation 2023, test 2024.

## Models

- **Forecaster:** one Random Forest per city that predicts GHI.
- **First alert model** (`models/meta`): a LightGBM regressor.
- **Improved alert model** (`models/meta_improved`): a LightGBM classifier. It uses the forecast errors of the last hours as extra features.

In the result files, an hour is a real alert when the forecast error three rows later is above 100 W/m². In 2024 this is 5 to 6 % of the hours, and 12 % in Abha.

## Alert results (2024)

Computed from `results/meta` and `results/meta_improved`.

| City | Recall, first model | Recall, improved model | Precision, improved model |
| --- | ---: | ---: | ---: |
| Riyadh | 5 % | 67 % | 35 % |
| Jeddah | 12 % | 49 % | 28 % |
| Abha | 2 % | 78 % | 32 % |
| Dammam | 8 % | 53 % | 37 % |
| Qassim | 2 % | 60 % | 30 % |

The improved model finds more large errors but gives more false alerts. This choice favours not missing critical hours.

## Figures

The notebooks in `colab_all_figures/` draw the figures. They do not read the files in `data/` or `results/`: the values are written in the code, and figures 2, 5, 7, 8 and 10 also use randomly generated values. Use the files in `results/` to check the numbers.

![Model comparison](../colab_all_figures/figures/fig3_performance_comparison.png)

## Repository structure

```
data/raw/                 hourly data per city
data/processed/           features and train/val/test split
models/*_baseline_rf.pkl  Random Forest forecasters
models/meta/              first alert models
models/meta_improved/     improved alert models
results/baseline/         errors of the forecaster
results/meta/, results/meta_improved/   alert predictions per city
colab_all_figures/        one notebook per figure, and the PNG files
```

## Limits

The feature engineering and training scripts are not in the repository, so the full pipeline cannot be run again from here.
