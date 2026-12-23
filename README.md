# Milan and Paris · PM2.5 in 2024

How did the distribution of daily fine particulate matter differ between Milan and Paris? In this team project we used Python and [OpenAQ](https://openaq.org/) to compare the level, spread and seasonality of PM2.5 readings from monitoring stations in the two cities.

[Open the analysis notebook](milan_paris_air_quality_analysis.ipynb) · [OpenAQ daily measurements](https://docs.openaq.org/resources/measurements)

![Daily PM2.5 with rolling averages in Milan and Paris in 2024](Time%20Series%20Analysis.png)

## What the final analysis showed

Milan had a higher median and a longer upper tail. The biggest spikes occurred in colder months. The final analysis retained **1,449 sensor-day observations** after excluding an out-of-area sensor, duplicates and negative readings.

| City | Sensor days | Median (µg/m³) | Middle 50% (µg/m³) |
| --- | ---: | ---: | ---: |
| Milan | 794 | 13.45 | 8.28–29.28 |
| Paris | 655 | 7.26 | 5.07–10.65 |

The table counts each available sensor reading once. For the plots, we filtered the timestamps to the report’s 2024 window and averaged readings by city and UTC start time. Differences in station coverage can influence both comparisons. This descriptive analysis cannot establish a cause for the gap.

[Box plot](Statistical%20Distribution%20%28Box%20Plot%29.png) · [Histogram](Frequency%20Histogram.png)

## Run locally

Use Python 3.12 and a personal [OpenAQ API key](https://docs.openaq.org/using-the-api/api-key).

```bash
python -m pip install -r requirements.txt
python -m jupyter lab milan_paris_air_quality_analysis.ipynb
```

Run the cells in order. The notebook reads `OPENAQ_API_KEY` or prompts for it with hidden input. It writes intermediate CSVs and three plots to the working directory. Credentials and generated files should stay local.

## Reproduction notes

The table and three figures come from the final project report. The API request uses `date_from` and `date_to`. To match the report, the plots use UTC start timestamps through midnight on December 31, which excludes later times that day. The rolling mean spans seven observations, so gaps can extend it beyond one week.

The station search checks the first 1,000 candidate locations per country. Station availability, measurement revisions and name-based filtering can affect a fresh run.
