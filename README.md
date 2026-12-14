# What Does Rajshahi’s Weather Really Do?

An exploratory analysis of daily weather in Rajshahi, Bangladesh, from 2015 to 2025, using ERA5 reanalysis estimates.

## Questions

- Is there a clear trend in yearly average temperature or in the share of hot days?
- How do rainfall and other conditions vary by month and season?
- How do weather variables relate before and after removing calendar-month averages?

## Findings

1. **Rain is strongly seasonal.** July averages about 9.36 mm/day, compared with 0.10 mm/day in November.
2. **No clear warming trend in this period.** The fitted slope is +0.025 °C per year, but its 95% confidence interval (−0.03 to +0.08) includes zero. The hot-day trend is not statistically clear either.
3. **The temperature–rainfall correlation changes sign.** It is 0.22 across all days and about −0.3 after removing calendar-month averages. The monsoon is warm and wet, but within a given month, rainier days tend to be cooler than usual.

![Raw and month-adjusted correlations](correlation-comparison.png)

## Limitations

ERA5 combines observations with a weather model, so it is not a station record. This study uses one grid location and only 11 years, and it was not compared with local station data. Correlation does not show causation.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook rajshahi-weather-eda.ipynb
```

Run all cells from top to bottom. An internet connection is needed to download the data.

## Data

[Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (CC BY 4.0), ERA5 model.

## Use of AI

I used AI tools, to help write and revise the code and text in this project.
