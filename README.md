# Air Passenger Forecasting


---
> [!IMPORTANT]
> This project is made using the data published by [`Stats Canada`](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=2310007901)
> I am currenly working on forecasting the passenger volume after considering econnomic factors

## Notebooks

### [analysis.ipynb](/script/analysis.ipynb)

The notebook [analysis.ipynb](/script/analysis.ipynb) is used to forecarst and document the process. it uses data from January 1981 to October 2025. the dataset used for this specific analysis can be found [here](/dataset/dataset.csv).

The notebook is documented and explains steps.

### [automated_forecasting.ipynb](/script/automated_forecasting.ipynb)

To automate the forecasting I combined statistics canada Statistics Canada Web Data Service (WDS) API and github actions.

[automated_forecasting.ipynb](/script/automated_forecasting.ipynb) notebook is used for automation it is mostly the same methodology except it uses Statistics Canada Web Data Service (WDS) API to fetch new data and used `ploty` to generate interactive visualization. Click [here](https://www.nikhilaji.com/projects) to see the plot

Update frequency: `2 weeks`

## Plots

All the plots generated during the process can be found [here](/plots).

The plots include:

* [Auto Correlation Function (ACF) and Partial Auto Correlation Function (PACF)](/plots/ACF_PCF_plot.png)
* [Passenger trend from 1981 to 2025](/plots/passenger_trend.png)
* [Seasonal decomposition plot (includes trend, seasonality, and residuals)](/plots/diagnostics_plot.png)
* [Train-Test Split: Actual vs. Predicted Passenger Counts](/plots/train_forecast.png)
* [Forecast till October 2027](/plots/future_forecast_plot.png)
* [Automated forecast](/plots/automated_forecast.png)
* [Model diagnostics](/plots/diagnostics_plot.png)
___

## Evaluation Metrics (analysis.ipynb)

* Mean Absolute Percentage Error (MAPE): ~3.13

* Root Mean Square Error (RMSE): ~319817.3

## License
This project is licensed under [MIT License](LICENSE)


---
