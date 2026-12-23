# Milan and Paris · PM2.5 in 2024

How did the distribution of daily fine particulate matter differ between Milan and Paris? I used Python and [OpenAQ](https://openaq.org/) to compare the level, spread and seasonality of PM2.5 readings from monitoring stations in the two cities.

[Open the analysis notebook](milan_paris_air_quality_analysis.ipynb) · [OpenAQ daily measurements](https://docs.openaq.org/resources/measurements)

![Daily PM2.5 with rolling averages in Milan and Paris in 2024](Time%20Series%20Analysis.png)

## What the original run showed

Milan had a higher median and a longer upper tail. The biggest spikes occurred in colder months. The original run retained **2,689 sensor-day observations** after excluding an out-of-area sensor, duplicates and negative readings.

| City | Sensor days | Median (µg/m³) | Middle 50% (µg/m³) |
| --- | ---: | ---: | ---: |
| Milan | 791 | 13.40 | 8.30–29.40 |
| Paris | 1,898 | 9.08 | 6.31–13.50 |

The table counts each available sensor reading once. For the plots, I averaged the available readings for each city and date. Differences in station coverage can influence both comparisons. This descriptive analysis cannot establish a cause for the gap.

[Box plot](Statistical%20Distribution%20%28Box%20Plot%29.png) · [Histogram](Frequency%20Histogram.png)

## Run locally

Use Python 3.12 and a personal [OpenAQ API key](https://docs.openaq.org/using-the-api/api-key).

```bash
python -m pip install -r requirements.txt
python -m jupyter lab milan_paris_air_quality_analysis.ipynb
```

Run the cells in order. The notebook reads `OPENAQ_API_KEY` or prompts for it with hidden input. It writes intermediate CSVs and three plots to the working directory. Credentials and generated files should stay local.

The figures and table above describe the original run. The current notebook uses local calendar dates and applies the year filter before computing summaries. A new run can differ because of these changes, revised measurements or a different station list. The name search uses the first 1,000 candidate locations per country.
