# Anticipatory Solar Irradiance Forecasting

This project forecasts hourly solar irradiance (GHI) for five Saudi cities. A second model warns when the forecast is likely to be wrong, so that grid operators can prepare.

## How it works

1. **Data:** hourly weather and irradiance data from 2019 to 2024, one file per city.
2. **Features:** time, clear-sky ratio, a dust proxy, wind direction and recent trends.
3. **Forecast:** one Random Forest per city predicts the irradiance.
4. **Alert:** a LightGBM model learns from past forecast errors and predicts the next large ones.

## Results

Test year 2024, not used for training. Computed from the files in `results/meta_improved/`.

| City | RMSE (W/m²) | MAE (W/m²) | R² | Large errors found |
| --- | ---: | ---: | ---: | ---: |
| Riyadh | 51.7 | 25.6 | 0.975 | 67 % |
| Jeddah | 49.5 | 25.9 | 0.977 | 49 % |
| Abha | 67.7 | 39.9 | 0.956 | 78 % |
| Dammam | 49.2 | 25.5 | 0.976 | 53 % |
| Qassim | 47.3 | 24.7 | 0.978 | 60 % |

Only 28 to 37 % of the alerts are correct: the model prefers false alerts to missed errors.

## Tools

Python, pandas, scikit-learn, LightGBM, Matplotlib, Jupyter

## Run it

Open a notebook in `colab_all_figures/` with Google Colab or Jupyter and run the cells in order to draw a figure.

## Notes

- Limits: the training scripts are not included. The figure notebooks use values written in the code, and some are simulated.
- Authors: Reda Jelfa and Marwa Hanini ([LinkedIn](https://linkedin.com/in/marwa-hanini-9421663b5), [GitHub](https://github.com/HANINIMarwa))
- More: [docs/DETAILS.md](docs/DETAILS.md)
