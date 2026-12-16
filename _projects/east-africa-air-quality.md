---
title: Rush hour shows up in all four East African capitals, but the dry season only makes Kampala and Nairobi worse
summary: I combined hourly readings from 56 OpenAQ sensors, monthly satellite PM2.5 and CHIRPS rainfall for Nairobi, Kampala, Addis Ababa and Dar es Salaam. All four cities peak at 7am, but weekend mornings are only 8% cleaner in Kampala and no cleaner in Addis Ababa. Kampala averaged 42.7 µg/m³ from 2019 to 2024, 8.5 times the WHO guideline, and its dry months run 1.55 times its wet months. Addis Ababa is the exception, with its worst air in the June to September rains.
topic: Health
short: OpenAQ sensors, SatPM2.5 and CHIRPS rainfall from AWS, modelled in dbt on DuckDB and shown in Streamlit.
date: 2026-12-16
tools: Python, DuckDB, dbt, Streamlit
image: /assets/img/east-africa-air-quality/hour_profiles.png
repo: https://github.com/isaactony/east-africa-air-quality
---

I wanted to compare the air in four East African capitals, Nairobi, Kampala, Addis Ababa and Dar es Salaam, and to answer two questions people ask about them. Does the pollution follow the rush hour, and is it worse in the dry season? The pollutant I looked at is PM2.5, the fine particles that come from traffic, cooking fires, burning rubbish and dust, and that the World Health Organization says should average no more than 5 µg/m³ over a year and 15 µg/m³ over a day.

The answer to the first question is yes, with a twist. All four cities have their dirtiest hour at 7am, but in Kampala and Addis Ababa the morning peak is almost as high on Saturday and Sunday as it is on a working day. The answer to the second question depends on the city. Kampala and Nairobi are dirtier in their dry months, Dar es Salaam barely changes, and Addis Ababa has its worst air in the rains.

<figure>
  <img src="/assets/img/east-africa-air-quality/hour_profiles.png" alt="Four line charts of median PM2.5 by local hour for weekdays and weekends. Nairobi rises from about 12 at night to 22 at 7am and 24 at 7pm, with weekends a few points lower. Kampala falls to about 41 before dawn, jumps to 62 at 7am, drops to 29 in the afternoon and climbs to 59 at 9pm, with weekends close behind. Addis Ababa peaks at 32 at 7am on both weekdays and weekends. Dar es Salaam's single sensor peaks at 26 at 6am on weekdays and 17 at weekends">
</figure>

## Where the numbers come from

Everything comes from the Registry of Open Data on AWS. The ground readings are from OpenAQ, which collects air quality data from governments, embassies, researchers and sensor networks and keeps an hourly archive in a public S3 bucket. The archive is organised by location ID and has no index of where the locations are, so I used OpenAQ's API, which needs a free key, to list every location with a PM2.5 sensor inside a box over each city's built-up area. That gave me 56 usable locations after I dropped a batch of one-day test units in Addis Ababa. I then copied their whole history from the bucket, 21,998 daily files and 798,780 readings.

The sensors are a mix. The longest records come from the reference monitors at the US Embassies, published through AirNow, and from the GeoHealth hubs at hospitals and universities. Kampala also has 33 low-cost sensors run by AirQo and AirGradient, most of them installed since late 2025, and Nairobi has a handful of AirGradient units and one Clarity sensor. Dar es Salaam has a single AirGradient sensor, which started on 13 October 2026, and no reference monitor at all.

The satellite numbers are SatPM2.5, monthly PM2.5 at about one kilometre resolution from the Atmospheric Composition Analysis Group at Washington University in St. Louis. Each month for Africa is a 90 MB netCDF file, but I only needed four small boxes, so I read just the compressed chunks covering them over HTTPS. That took about 30 seconds a month for the 72 months from 2019 to 2024. For the seasons I used CHIRPS rainfall from Digital Earth Africa's copy, which is stored as Cloud Optimized GeoTIFFs, so I could read the window over each city from 426 monthly files without downloading any of them whole.

## Building the warehouse

I loaded the raw files into DuckDB and modelled them with dbt, the same way I've built my other projects on Postgres. DuckDB suited this one because the whole warehouse is a single file and the Streamlit app reads its exports directly. The staging models turn the archive's text columns into typed readings, and the marts build up from location hours to days, months, hour of day profiles and seasons.

The first thing to settle was what an OpenAQ timestamp means. Each daily file runs from 01:00 to midnight, so a reading stamped 07:00 is the average of the hour from 6 to 7am. I shifted every reading back to the start of its hour. The Clarity sensor reports several times an hour, which my first build counted as separate hours until a test caught 577 days with more than 24 of them, so the staging model now rounds every reading down to its hour.

The checks found three other problems. The US Embassy feeds write -999 for an hour with no reading, and there were 56,712 of those. Another 260 readings were below zero or above 1,000. Three AirNow feeds, one in Addis Ababa and two in Nairobi, carry the time zone UTC-01:00 for parts of 2021 to 2023 instead of East Africa's UTC+3. When I compared the daily cycle in those 7,975 hours with the same monitors' correctly stamped hours, the peaks came about six hours early, which no simple time zone correction explains, so I left them out. The checks table ends with 22 checks passing and 4 explained, and the 24 dbt tests pass.

For the hour of day profiles I only used complete days, those with at least 18 of 24 hours, so a sensor that drops out overnight can't bend the shape. For the seasons I let the rain decide. I took the CHIRPS normal for 1991 to 2020 and called each city's four driest calendar months dry and its four wettest wet.

{% raw %}
```sql
with normal as (
    select city, month(month) as calendar_month, avg(rain_mm) as normal_rain_mm
    from {{ ref('stg_chirps__rain') }}
    where year(month) between 1991 and 2020
    group by all
)
select
    city, calendar_month, normal_rain_mm,
    case when rank() over (partition by city order by normal_rain_mm) <= 4 then 'dry'
         when rank() over (partition by city order by normal_rain_mm desc) <= 4 then 'wet'
         else 'between' end as season
from normal
```
{% endraw %}

That puts Nairobi's and Dar es Salaam's dry season in June to September and Kampala's in January, February, June and July. Addis Ababa comes out differently, with its dry months October to January and its rains in June to September, when it gets 270 to 283 mm a month in July and August.

## Rush hour

In every city the morning is the worst time of day. On weekdays the reference monitors in Kampala average 57.7 µg/m³ between 6 and 9am against 30.5 in the early afternoon, nearly double. Addis Ababa goes from 30.0 in the morning to 20.8 at midday and Nairobi from 21.3 to 17.8. Pollution climbs again after dark, and in Kampala the evening from 6 to 10pm is nearly as bad as the morning at 51.3.

If traffic were the main cause, weekend mornings should be much cleaner. They are in Dar es Salaam, where the one sensor's morning average falls by 26% at weekends, and in Nairobi, where it falls by 17%. In Kampala it falls by only 8%, and in Addis Ababa it doesn't fall at all. The evenings hardly change anywhere. Commuter traffic is clearly part of the morning peak, but most of it would still be there without the commute. My guess is that the shape owes as much to cooking fires and to the still, shallow layer of air near the ground early in the morning and after sunset, which holds whatever is burnt close to the street, though these data can't separate the sources.

Pooling monitors that ran in different years could hide something, so I checked each monitor on its own. Of the 13 with at least 60 complete weekend days, 11 read higher on weekday mornings than on weekend mornings, but mostly by a few µg/m³. The biggest gaps are on Salama Road and Sir Apollo Kagwa Road in Kampala, at 12 and 9 µg/m³. Kyebando in Kampala and the US Embassy's Central monitor in Addis Ababa read higher at weekends.

<figure>
  <img src="/assets/img/east-africa-air-quality/weekday_weekend_monitors.png" alt="Dot plot of median PM2.5 between 6 and 9am at 13 monitors, weekdays against weekends. Sir Apollo Kagwa Road in Kampala is highest at 114 on weekdays and 105 at weekends. Most Kampala monitors sit between 45 and 75. Addis Ababa's Tikur Anbessa monitor reads 62 on weekdays and 55 at weekends, and the Nairobi monitors read between 12 and 22. Kyebando and Addis Ababa Central are higher at weekends">
</figure>

Sir Apollo Kagwa Road stands out for another reason. Its weekday mornings average 114 µg/m³, 1.8 times what Kampala's US Embassy monitor recorded at the same hours in 2017 to 2025. It is a low-cost AirGradient sensor, and those can read high in humid air, but it also sits on a busy road.

## How the cities compare

The ground monitors can't be compared directly because they ran in different years and Dar es Salaam has none, so for the overall levels I used the satellite. From 2019 to 2024 Kampala averaged 42.7 µg/m³, 8.5 times the WHO annual guideline. Addis Ababa averaged 26.5, Nairobi 17.1 and Dar es Salaam 12.6. Kampala was the worst every year, between 35.7 µg/m³ in 2024 and 48.3 in 2020, and none of the four came close to 5.

<figure>
  <img src="/assets/img/east-africa-air-quality/city_levels.png" alt="Line chart of satellite annual mean PM2.5 from 2019 to 2024. Kampala rises from 38 in 2019 to 48 in 2020 and 2021 and falls to 36 in 2024. Addis Ababa stays between 24 and 28, Nairobi between 15 and 19 and Dar es Salaam between 11 and 14, all well above the WHO guideline line at 5">
</figure>

The daily guideline tells the same story more bluntly. On 98% of the complete days at Kampala's reference monitors the average was above 15 µg/m³. The share is 88% in Addis Ababa and 74% in Nairobi. Dar es Salaam's one sensor was above it on 17% of its 54 complete days, though that is October to December only.

## The dry season

In Kampala and Nairobi the dry months are worse. Kampala's reference monitors average 66.2 µg/m³ in its dry months and 42.8 in its wet months, 1.55 times as much, and the satellite gives 1.45. January is the worst month on the monitors at 86.8 and April, in the long rains, the cleanest at 30.7. In Nairobi the monitors give 23.8 in the dry months against 17.2 in the wet ones, 1.39 times, with the highest levels in July and August, which are also Nairobi's coolest months. The satellite sees a smaller difference for Nairobi, 1.10 times, and puts its peak a little earlier, in June.

<figure>
  <img src="/assets/img/east-africa-air-quality/monthly_pattern.png" alt="Four line charts of mean PM2.5 by calendar month from 2019 to 2024, satellite and reference monitors, with each city's four driest months shaded. Nairobi rises from about 14 in February to 21 to 25 in June to August. Kampala has two peaks, about 50 in February and 55 in July, and a low of 30 in April and May. Addis Ababa climbs from 20 in November to 35 to 43 in June, in its rainy season. Dar es Salaam stays between 10 and 15 all year">
</figure>

Dar es Salaam hardly changes. The satellite puts its dry months at 13.3 µg/m³ and its wet months at 11.7, and its lowest month is May, at the end of the long rains.

Addis Ababa turns the question round. Its monitors average 38.0 µg/m³ in the June to September rains and 21.7 in the dry months from October to January, so the dry season is the cleaner one. The satellite agrees, with 32.3 against 21.3. Rain should wash particles out of the air, so I expected the opposite, and these data don't say why it happens. The kiremt rains are also Addis Ababa's coldest and cloudiest months, so more household burning and air trapped near the ground are the obvious candidates, but I haven't tested either.

<figure>
  <img src="/assets/img/east-africa-air-quality/dry_vs_wet.png" alt="Dot plot of mean PM2.5 in each city's four wettest and four driest months. Kampala's monitors read 66 in the dry months against 43 in the wet ones, 1.55 times. Kampala's satellite gives 1.45, Nairobi's monitors 1.39 and Nairobi's satellite 1.10. Addis Ababa is the other way round at 0.57 on the monitors and 0.66 on the satellite, and Dar es Salaam's satellite gives 1.14">
</figure>

## Satellite against the ground

Because the satellite carries most of the city comparison, I checked it against the monitors in the months where both have data. In Addis Ababa the two agree well. Over 51 months the monitors average 27.0 µg/m³ and the satellite 26.5, with a correlation of 0.69. In Kampala the satellite follows the ups and downs less closely, with a correlation of 0.35 over 43 months, and reads lower, 41.3 against 54.1, so the city's real levels are probably higher than the satellite says. Nairobi is the weakest match, with a correlation of 0.16 over 46 months. The monitors there swing more from month to month than the satellite does. The SatPM2.5 model is also calibrated against ground monitors where they exist, so it isn't a fully independent second opinion.

<figure>
  <img src="/assets/img/east-africa-air-quality/satellite_vs_ground.png" alt="Scatter plot of monthly reference monitor PM2.5 against satellite PM2.5. Addis Ababa's points sit close to the line of equality between 15 and 45. Nairobi's cluster between 10 and 30 with little pattern. Kampala's spread from 20 to 110 on the monitors and mostly fall below the line, with the satellite reading lower in the most polluted months">
</figure>

## The app

This is the first of my projects with a Streamlit app instead of a Metabase dashboard, and [you can use it here](https://east-africa-air-quality-73ebwyfc2dpwq7s4unjc9k.streamlit.app/). The app reads Parquet exports of the marts with DuckDB, so it needs no database server and runs on Streamlit Community Cloud straight from the repository. You can pick any of the four cities and switch the rush hour chart between reference monitors and low-cost sensors. There are also tabs for the seasons, the satellite series, the list of sensors with how many complete months each has, and the data checks.

<figure>
  <img src="/assets/img/east-africa-air-quality/app_rush_hour.png" alt="Streamlit app with a city picker, four metrics showing satellite mean PM2.5 from 2019 to 2024 and the multiple of the WHO guideline, and a line chart of median PM2.5 by hour for weekdays and weekends with a table of morning, midday and evening averages below">
</figure>

<figure>
  <img src="/assets/img/east-africa-air-quality/app_seasons.png" alt="Seasons tab of the app with monthly satellite PM2.5 for the four cities, grouped bars of rainfall by month and a table comparing dry and wet months for each city and source">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [hour_of_day.csv](/assets/data/east-africa-air-quality/hour_of_day.csv) | 1,908 | Median and mean PM2.5 by local hour, weekday or weekend, for each city and instrument type and for each location, with the hours behind each value |
| [city_monthly.csv](/assets/data/east-africa-air-quality/city_monthly.csv) | 520 | Each city's monthly reference monitor, low-cost sensor and satellite PM2.5 with rainfall and season |
| [location_monthly.csv](/assets/data/east-africa-air-quality/location_monthly.csv) | 851 | Monthly mean PM2.5 for each location from its complete days, with completeness |
| [daily.csv](/assets/data/east-africa-air-quality/daily.csv) | 19,499 | Daily mean PM2.5 for each location with the hours behind it and whether the day is complete |
| [seasons.csv](/assets/data/east-africa-air-quality/seasons.csv) | 48 | Each city's 1991 to 2020 rainfall normal by calendar month and whether the month is dry, wet or between |
| [season_compare.csv](/assets/data/east-africa-air-quality/season_compare.csv) | 8 | Dry and wet month means for each city from the monitors and the satellite, with the ratio and the correlation with rainfall |
| [locations.csv](/assets/data/east-africa-air-quality/locations.csv) | 68 | Every OpenAQ location with a PM2.5 sensor in the four city boxes, with provider, coordinates, first and last reading and complete months |
| [checks.csv](/assets/data/east-africa-air-quality/checks.csv) | 26 | Every check with the observed and expected figures, its status and, where it didn't match, the cause |
