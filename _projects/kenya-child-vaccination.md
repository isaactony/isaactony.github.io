---
title: Two counties have 41% of Kenya's unvaccinated young children, and distance doesn't explain why
summary: I set the 2022 Kenya Demographic and Health Survey against travel times to a health facility for 12.8 million populated map cells. Outside the North East, travel time accounts for about half of the difference in vaccination between counties. It suggests 76% of children in Garissa and Mandera should be fully vaccinated. The survey found 23% and 29%.
topic: Health
short: Kenya DHS vaccination rates against travel times for 12.8 million populated cells, joined in PostGIS, modelled in dbt and shown in Streamlit.
featured: 2
skill: Spatial joins and health surveys
built: Travel times for 12.8 million populated map cells joined to county vaccination rates in PostGIS, with dbt tests on every table the article uses.
date: 2026-12-23
tools: Python, Postgres, PostGIS, dbt, Streamlit
image: /assets/img/kenya-child-vaccination/distance_or_education.png
repo: https://github.com/isaactony/kenya-child-vaccination
---

In an earlier project I measured how far Kenyans live from a public health facility. That left a question I couldn't answer with a map alone, which is whether the distance changes anything for the people who live there. Childhood vaccination is a good place to look, because it takes several trips to a clinic in the first year of life and the national survey reports it for every county.

Across Kenya, 80% of children aged 12 to 23 months had all their basic vaccines in 2022, almost the same as the 79% found in 2014. The children who had received no vaccines at all are concentrated in a way I didn't expect. Garissa and Mandera have about 2.5% of the children in this age group and 41% of those with no vaccines. The survey is a sample, so that share could reasonably be anywhere from about 28% to 58%, but even the low end is more than ten times what their population would suggest.

<figure>
  <img src="/assets/img/kenya-child-vaccination/maps.png" alt="Two maps of Kenya's counties. Full vaccination is lowest in Garissa at 23%, Mandera at 29%, and Wajir and West Pokot at 49%. The share of people an hour or more from a facility by vehicle is highest in West Pokot at 38% and Samburu at 32%, and is 16% in both Garissa and Mandera">
</figure>

## Distance matters in most of the country

I measured distance as the share of a county's people who live an hour or more from the nearest public facility, using motorised transport on the main roads and walking everywhere else. In the 44 counties outside the North East, that share has a correlation of −0.74 with full vaccination. It is a closer match than women's education, poverty or the share of births in a health facility, and on its own it accounts for about 54% of the variation between those counties.

<figure>
  <img src="/assets/img/kenya-child-vaccination/distance_or_education.png" alt="Two scatter plots of full vaccination by county, against the share of people an hour or more from a facility by vehicle and against the share of women with no education. Vaccination falls steadily with both, and Garissa and Mandera sit far below the line for distance">
</figure>

Garissa and Mandera don't fit that line at all. In each of them about 16% of people are an hour or more from a facility by vehicle, which is similar to Kilifi, where 90% of children are fully vaccinated. A line drawn through the other counties puts both at 76%. The survey found 23% in Garissa and 29% in Mandera, so they fall short by 53 and 47 points. The next largest shortfall is Wajir, the third North Eastern county, at 20 points.

Adding the North East back in changes which measure looks most important. With all 47 counties, women's education has the strongest link at −0.79 and travel time drops to −0.62. More than half of the women surveyed in Garissa, Wajir and Mandera had no education, against 5% or fewer in most of the country. Education, poverty and distance also rise and fall together, so county figures can't separate them cleanly, and a comparison of counties can't show what stopped any one child from being vaccinated.

<figure>
  <img src="/assets/img/kenya-child-vaccination/associations.png" alt="Dot chart of how strongly nine county measures correlate with full vaccination, with and without the North East. Without it, travel time by vehicle is strongest at 0.74, followed by facility births, poverty and women's education. With all 47 counties, women's education is strongest at 0.79">
</figure>

## Never starting and not finishing

The low counties turn out to have two different problems. In Garissa and Mandera more than a third of children never received a first dose of the DPT vaccine, which protects against diphtheria, whooping cough and tetanus. In West Pokot 98% did, and in Wajir 95%, but by the third dose West Pokot had lost 24 points and Wajir 28.

<figure>
  <img src="/assets/img/kenya-child-vaccination/first_and_third_dose.png" alt="Dot chart of first and third DPT doses in the 12 counties with the lowest full vaccination. Garissa goes from 63% to 36% and Mandera from 64% to 44%, while the other ten counties all start above 90%">
</figure>

A programme would respond to those differently. Families in West Pokot and Wajir are already reaching a clinic once, so the work is in bringing them back, and West Pokot has the longest trips in the country. In Garissa and Mandera many families are not being reached the first time, and shorter trips alone look unlikely to change that.

## Garissa has gone backwards

Garissa wasn't always this far behind. In the 2014 survey 62% of its children were fully vaccinated, more than in Mandera, Wajir or West Pokot. Eight years later it was 23%. Each figure rests on about 100 children, but a fall of 39 points is about three times the margin of error for a simple random sample of that size. Mandera also fell, from 44% to 29%, though that change is close enough to the margin that I wouldn't lean on it.

<figure>
  <img src="/assets/img/kenya-child-vaccination/since_2014.png" alt="Line chart of full vaccination in 2014 and 2022. Kenya went from 79% to 80%, Garissa from 62% to 23%, Mandera from 44% to 29%, Wajir from 56% to 49% and West Pokot from 36% to 49%">
</figure>

The survey doesn't say why. It would take local knowledge to explain it, or the individual survey records, which the DHS Program shares with registered researchers.

## Building the pipeline

The survey figures come from the DHS Program's public API. The travel times are two 607 MB grids from the Data for Children Collaborative, which give the time to the nearest public facility for every 100 metre square, on foot and by vehicle. They use the same 2019 facility list as my earlier project. A Python loader reads the travel time at the centre of each of the 12.8 million populated cells in WorldPop's 2025 grid, and PostGIS works out which county each cell is in.

The travel grids leave out water, very steep slopes and a strip along the border, and some people live in all three. Dropping them would have made the border counties look better or worse than they are, so a cell without a value takes one from the nearest pixels up to about a kilometre away, and the warehouse records how far it had to look. That was needed for 0.4% of people. Another 0.02% had nothing close enough and are left out.

Writing a small test for that step was worth the time. It showed that a point far outside the grid was being given the value at the grid's edge, which would have invented travel times for settlements in the far north. A second problem was in the survey data. The API publishes facility births for several recall periods, so I keep only the one the DHS Program marks as preferred. It also repeats regional rows in two of its breakdowns, which I found when a dbt test that allows one value per county and indicator failed.

The comparison with distance is a dbt model that fits the line without the three North Eastern counties and then applies it to all 47.

{% raw %}
```sql
with line as (
    select regr_slope(fully_vaccinated_pct, motor_far_pct) as slope,
           regr_intercept(fully_vaccinated_pct, motor_far_pct) as intercept
    from {{ ref('mart_county') }}
    where county_name not in ('Garissa', 'Wajir', 'Mandera')
)
select c.county_name, c.fully_vaccinated_pct,
       l.intercept + l.slope * c.motor_far_pct as expected_pct,
       c.fully_vaccinated_pct - (l.intercept + l.slope * c.motor_far_pct) as gap_points
from {{ ref('mart_county') }} c cross join line l
```
{% endraw %}

As a check on the modelled times, the survey also asked women how long the trip to their nearest facility takes. The two agree reasonably well, with a correlation of 0.61 between the share of people an hour away on foot and the share of women who reported a trip of an hour or more. The county vaccination rates need more care. They rest on between 39 and 160 children each, and the average county's 95% interval is 17 points wide before allowing for the way the survey samples in clusters. A newer survey was carried out in 2025 and early 2026, but its vaccination figures were not in the API when I built this.

## The app

The Streamlit app maps each measure, lets you compare vaccination with any of them, and shows the expected and actual rate for every county.

<figure>
  <img src="/assets/img/kenya-child-vaccination/app_distance.png" alt="Distance tab of the app, with headline figures and a scatter plot of full vaccination against travel time by vehicle that can be switched to other measures">
</figure>

<figure>
  <img src="/assets/img/kenya-child-vaccination/app_expected.png" alt="Expected and actual tab of the app, listing every county with its surveyed vaccination rate and the rate its travel times would suggest, with Garissa and Mandera showing the widest gaps">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [county.csv](/assets/data/kenya-child-vaccination/county.csv) | 47 | Vaccination in 2014 and 2022, travel times, reported trips, education, poverty and births for each county |
| [expected.csv](/assets/data/kenya-child-vaccination/expected.csv) | 47 | The vaccination rate each county's travel times would suggest, beside the actual rate |
| [associations.csv](/assets/data/kenya-child-vaccination/associations.csv) | 9 | Correlation of each measure with full vaccination, with and without the North East, and 95% intervals |
| [groups.csv](/assets/data/kenya-child-vaccination/groups.csv) | 42 | National vaccination figures by education, wealth, residence and other groups, 2014 and 2022 |
| [checks.csv](/assets/data/kenya-child-vaccination/checks.csv) | 7 | What was checked in the data and what it found |

Survey figures are from the [DHS Program API](https://api.dhsprogram.com/), Kenya DHS 2014 and 2022. Travel times are from the [Data for Children Collaborative](https://data.humdata.org/dataset/kenya-motorised-travel-time-in-seconds-to-nearest-health-centre), CC BY, described in [Watmough and colleagues, 2022](https://doi.org/10.1038/s41597-022-01274-w). Population is from [WorldPop](https://www.worldpop.org/) and county boundaries from OCHA.
