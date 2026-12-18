---
title: In Kenya's pastoral counties, a failed rainy season was followed by more people in crisis three times out of four
summary: I set twelve IPC food insecurity analyses for Kenya's 23 arid and semi-arid counties against CHIRPS rainfall, Copernicus vegetation anomalies and WFP prices. After a season with less than 75% of normal rain, the share of people in IPC phase 3 or worse rose at the next count in 56% of county rounds, and in 74% of pastoral ones. After a normal season it rose in 19%. The October to December 2026 rains are running at 87% of normal, with Wajir, Isiolo, Meru and Samburu the driest.
topic: Humanitarian
short: IPC rounds against CHIRPS rainfall, FAPAR vegetation and WFP prices from HDX, modelled in dbt on DuckDB and shown in Streamlit.
date: 2026-12-18
tools: Python, DuckDB, dbt, Streamlit
image: /assets/img/kenya-drought-early-warning/asal_timeline.png
repo: https://github.com/isaactony/kenya-drought-early-warning
---

Kenya's arid and semi-arid counties, the 23 that the National Drought Management Authority calls the ASALs, cover most of the country's land and depend on two short rainy seasons a year. When those rains fail, the effect shows up months later in the IPC analyses, the twice-yearly count of how many people are in crisis or worse. I wanted to know how well the signals that are available early, the rainfall and the greenness of the land, warn of the rises that IPC later records.

They warn well in pastoral counties and much less well elsewhere. Over 253 county rounds from July 2021 to July 2026, a season with less than 75% of its normal rain was followed by a rise of at least 5 points in the share of people in IPC phase 3 or worse 56% of the time. In the pastoral counties of the north and east that figure was 74%. After a season at or above normal, the share rose in only 19% of rounds.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/asal_timeline.png" alt="Two charts sharing a time axis from 2020 to 2026. The top one shows the median rainy season across the 23 ASAL counties as a share of normal, with light brown bars for the 2021 long and short rains at 86% and 77%, dark brown bars for the 2022 long rains at 65%, the 2022 short rains at 73% and the 2025 short rains at 64%, and teal bars between 132% and 203% for 2023 and 2024. The bottom one shows people in IPC phase 3 or worse at each round, rising from 1.43 million in February 2021 to 4.39 million in January 2023, falling to 0.94 million in July 2024 and rising again to 3.27 million in February 2026 and 2.74 million in July 2026">
</figure>

## Where the numbers come from

I had planned to use NDMA's monthly county bulletins, which carry the drought phase and child malnutrition rates, but the bulletin archive would not load for me, so I built the project from open data on the Humanitarian Data Exchange instead. The IPC figures come from the Kenya acute food insecurity dataset, which gives the population in each phase for every county, sub-county and refugee camp in each analysis, both for the current period and the projection that follows. There are twelve analyses from February 2021 to July 2026, one after each rainy season.

The rainfall is CHIRPS v3.0 from the Climate Hazards Center at UC Santa Barbara, monthly from 1991 to November 2026. I read only the part of each Africa file that covers Kenya and averaged the pixels inside each county. Vegetation is the Copernicus Global Drought Observatory's FAPAR anomaly from the VIIRS satellite, a ten-day measure of how much sunlight the plants are absorbing compared with normal for the time of year, from 2012 onwards. Prices come from WFP's Kenya market monitoring, and I also loaded the JRC's monthly ASAP hotspot assessments, whose analyst comments describe each season as it unfolds.

## Building the warehouse

I loaded everything into DuckDB and modelled it with dbt. The staging models clean names and types, and the marts build up to one row per county per IPC round with the signals that came before it.

The IPC file took the most care. From July 2024 IPC reports Marsabit and Turkana by sub-county, and from February 2026 it lists Dadaab, Kakuma and Kalobeyei camps separately. County names also vary between rounds, with Homabay and Homa Bay, Taita and Taita Taveta, and TANA RIVER in capitals. A seed file maps every name IPC has used to a county and marks it as a county, sub-county or camp. The county mart adds sub-counties back together and leaves the camps out, so every round covers the same population. The February 2022 projection was reissued in April 2022, and where an analysis was redone I keep the later one.

The key join pairs each IPC round with the rainy season it assesses. A February analysis looks back on the October to December short rains of the year before, and a July analysis on the March to May long rains of the same year.

{% raw %}
```sql
season as (
    select r.county, r.analysis_month, s.pct_of_normal, s.rain_mm, s.normal_mm, s.season_year
    from rounds r join {{ ref('mart_rain_seasons') }} s
      on s.county = r.county
     and s.season = r.assessment
     and s.season_year = case when r.assessment = 'short rains' then year(r.analysis_month) - 1
                              else year(r.analysis_month) end
)
```
{% endraw %}

The checks caught two things I would otherwise have missed. My first rainfall source was Digital Earth Africa's copy of CHIRPS v2.0 on AWS, and a check that every county has a season for every IPC round failed for February 2024. The copy is missing December 2023, along with July 2022 and July and August 2024, so I switched to CHIRPS v3.0 from the Climate Hazards Center, which is complete. A second check found five counties in the January 2023 round with a population but no phase figures. None of them is an ASAL county, so they fall outside the analysis, and the check records them as explained. The checks table ends with 82 checks, 78 passing and 4 explained, and all the dbt tests pass.

## Four poor seasons, three times as many people in crisis

The number of people in phase 3 or worse in the 23 counties rose from 1.43 million in February 2021 to 4.39 million in January 2023, over a run of four rainy seasons that all came in below normal. Phase 4, the emergency level, peaked at 785,216 people in July 2022. The 2022 long rains were the worst of the run, with 21 of the 23 counties getting less than 75% of their normal rain.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/season_heatmap.png" alt="Heatmap of rain in each ASAL county's rainy seasons from the 2016 long rains to the 2026 long rains, as a share of the 1991 to 2020 normal, with counties grouped into pastoral, agro-pastoral and marginal agricultural. The 2016 short rains, 2017 long rains, 2019 long rains, 2022 long rains, 2022 short rains and 2025 short rains are brown across most rows, with Turkana at 16% in late 2016 and 20% in late 2021, Mandera at 23% and Wajir at 27% in the 2025 short rains. The 2018 long rains, 2019 short rains and 2023 short rains are dark teal almost everywhere">
</figure>

Then 2023 and 2024 were wet, with the ASAL median at 132% of normal in the 2023 long rains and 203% in the 2023 short rains, and the count fell to 0.94 million by July 2024. The 2025 short rains failed again, worst in the north east, where Mandera had 23% of its normal rain and Wajir 27%. In February 2026 the share in phase 3 or worse went from 30% to 50% in Mandera and from 15% to 50% in Tana River.

## Does the rain warn?

For each county and each round I compared the rain in the season the round assesses with the change in the share of people in phase 3 or worse since the round before. Across all 253 county rounds the correlation is -0.53, so drier seasons go with bigger rises. But the strength depends on how people make a living. In pastoral counties, where households live off livestock and pasture, it is -0.73. In agro-pastoral counties it is -0.30, and in the marginal agricultural counties of the east and coast -0.25.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/rain_vs_change.png" alt="Scatter plot of season rain as a share of normal, on a log scale from 20% to 300%, against the change in the phase 3 or worse share in points, for 253 county rounds coloured by livelihood. Pastoral points run from rises of 15 to 35 points at 25% to 60% of normal down to falls of 10 to 25 points above 150% of normal, with a correlation of -0.73. Agro-pastoral points have a correlation of -0.30 and marginal agricultural points -0.25, mostly between a fall of 10 and a rise of 15 points">
</figure>

I set a simple rule for a warning: a season under 75% of normal, or a vegetation anomaly below zero in the three months before the round. When both happened, the share rose by 5 points or more in 37 of 66 county rounds, 56%, and fell by 5 points or more in only 8%. When neither happened it rose in 14% of rounds and fell in 46%. Of the 80 rises in the five years, 63 came after at least one of the two warnings.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/warning_rates.png" alt="Bar chart of the share of county rounds where the phase 3 or worse share rose or fell by 5 points or more. With a dry season and browning vegetation, 66 county rounds, it rose in 56% and fell in 8%. With one of the two, 62 rounds, it rose in 42% and fell in 11%. With neither, 125 rounds, it rose in 14% and fell in 46%">
</figure>

The vegetation signal adds less than I expected, because it mostly repeats the rain. The two have a correlation of 0.74 across county rounds, and only 4 of the 70 dry seasons came with vegetation above normal. Where it helps is in showing how long a drought has lasted. In the vegetation record the land stayed browner than normal through most of 2017 and again from 2021 into early 2023, and those are the two long droughts of the period.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/vegetation_strip.png" alt="Heatmap of the monthly FAPAR vegetation anomaly in each ASAL county from 2012 to November 2026, from brown at minus 2.5 standard deviations to teal at plus 2.5. Brown runs across most counties through 2017 and from mid 2021 to early 2023, darkest in Kilifi, Kwale and Lamu in late 2021. Teal bands mark early 2018, late 2019 to 2020 and late 2023 to 2024, when Isiolo, Wajir and Mandera pass plus 2">
</figure>

## How IPC's own projections did

Every IPC analysis also projects the next few months, so I matched each county projection with the current analysis that followed it. Over 253 county projections the mean miss was 6.1 points, the projections were 1.5 points too high on average, and 59% were within 5 points.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/projections.png" alt="Dot plot of people in phase 3 or worse in the 23 ASAL counties, projected against found at the next round, for eleven pairs of rounds from February 2021 to July 2026. Most pairs are within half a million. January 2023 projected 5.44 million and the next round found 2.79 million, 2.65 million fewer. February 2025 projected 2.82 million and found 1.76 million. July 2025 projected 2.12 million and found 3.27 million, 1.15 million more. February 2026 projected 3.69 million and found 2.74 million">
</figure>

The biggest misses came when the rains surprised. In January 2023 IPC projected 5.44 million people in phase 3 or worse for the months ahead, expecting another poor season, and the long rains of 2023 turned out well, so the next round found 2.79 million. Wajir had been projected at 65% and came in at 30%. In July 2025 it went the other way. The projection of 2.12 million was made before the short rains, which failed, and the February 2026 round found 3.27 million, with Tana River projected at 25% and found at 50%. This is where rainfall monitoring is most useful, in telling you during the season whether the projection made before it still holds.

## What the markets say

For pastoral households the price of an animal against the price of grain matters as much as the harvest. WFP has both retail goat meat and maize prices over several years only for the markets in Kakuma and Kalobeyei in Turkana and Dadaab in Garissa, all refugee camp markets, so this part is a two-county case study. After the drought a kilo of goat meat bought 8.3 kilos of maize in Turkana on average in 2023, with a low of 6.7 in May 2023, and 8.7 in Garissa. In 2026 it bought 13.3 kilos in Turkana and 12.6 in Garissa, which is a much better position for anyone selling livestock to buy food.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/terms_of_trade.png" alt="Line chart of kilos of maize one kilo of goat meat buys in Turkana and Garissa camp markets from 2021 to November 2026. Both sit between 7.5 and 12.5 in 2021, with a gap through most of 2022. Turkana falls to 6.7 in May 2023 and Garissa to 6.5 in August 2023, then both climb to between 11 and 14 from 2024, ending near 13 for Turkana and 12 for Garissa">
</figure>

## This season

The October to December 2026 short rains are under way, and October and November brought 87% of normal rain across the ASAL counties. That hides a split. Turkana, Tana River, Kitui and Taita Taveta are above normal, but Wajir has had 60% of its normal rain, Isiolo 64%, Meru 64% and Samburu 69%. Three of those four are pastoral counties, where a dry season has been the strongest warning, and in each of them the July 2026 IPC projection expected the share in phase 3 or worse to fall. Wajir was projected to go from 30% to 20%, Isiolo from 15% to 10% and Samburu from 20% to 10%. The JRC's November hotspot assessment also names Isiolo, Samburu and parts of Marsabit and Wajir among the pastoral areas with below average rangeland biomass. December's rain is still to come, so this can change, but on what has fallen so far, the next IPC round in February 2027 is more likely to find those three counties the same or worse than better.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/current_season.png" alt="Two panels for the 23 ASAL counties. On the left, bars of October and November 2026 rain as a share of normal, from Wajir at 60%, Isiolo at 64%, Meru at 64% and Samburu at 69% up to Turkana at 112%, Taita Taveta at 115%, Kitui at 118% and Tana River at 121%. On the right, the phase 3 or worse share from July 2026 against the projection for November 2026 to January 2027, with Wajir going from 30% to 20%, Samburu from 20% to 10%, Mandera from 40% to 35% and Tana River from 40% to 45%">
</figure>

## The app

The project has a Streamlit app that reads Parquet exports of the marts with DuckDB, so it runs on Streamlit Community Cloud straight from the repository. You can filter by livelihood zone and see the current season county by county, the IPC rounds, the signals before each round, the projections, a single county's history and the terms of trade, along with the data checks.

<figure>
  <img src="/assets/img/kenya-drought-early-warning/app_this_season.png" alt="Streamlit app with a livelihood zone filter, metrics showing 2.74 million people in phase 3 or worse in July to October 2026, 2.12 million projected for November 2026 to January 2027 and short rains at 87% of normal with 4 of 23 counties under 75%, and a bar chart of October and November rain by county with a table below">
</figure>

<figure>
  <img src="/assets/img/kenya-drought-early-warning/app_county.png" alt="County tab of the app for Turkana, with the phase 3 or worse share at each round rising from 20% in 2021 to 50% in 2022 and 2023 and sitting at 35% in July 2026, the monthly vegetation anomaly from 2019, and rainy seasons as a share of normal, with the 2019 long rains, 2021 short rains, 2022 long rains and 2022 short rains in brown">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [ipc_county_rounds.csv](/assets/data/kenya-drought-early-warning/ipc_county_rounds.csv) | 562 | Population by IPC phase for each county and analysis, current and projected, with sub-counties added up and camps left out |
| [signals_before_ipc.csv](/assets/data/kenya-drought-early-warning/signals_before_ipc.csv) | 276 | Each current analysis for each ASAL county with the change in the phase 3 or worse share, the rain of the season it assesses and the vegetation anomaly in the three months before |
| [projection_accuracy.csv](/assets/data/kenya-drought-early-warning/projection_accuracy.csv) | 253 | Each county projection against the next current analysis, as shares and people |
| [rain_seasons.csv](/assets/data/kenya-drought-early-warning/rain_seasons.csv) | 3,408 | Long and short rains for every county from 1991, against the 1991 to 2020 normal, with a dryness percentile |
| [county_month.csv](/assets/data/kenya-drought-early-warning/county_month.csv) | 8,592 | Monthly rain against the normal and the FAPAR vegetation anomaly for every county from 2012 |
| [terms_of_trade.csv](/assets/data/kenya-drought-early-warning/terms_of_trade.csv) | 120 | Median goat meat and maize prices in Turkana and Garissa camp markets and the kilos of maize a kilo of goat meat buys |
| [asap_hotspots.csv](/assets/data/kenya-drought-early-warning/asap_hotspots.csv) | 114 | JRC ASAP monthly hotspot assessments for Kenya with warning levels and analyst comments |
| [checks.csv](/assets/data/kenya-drought-early-warning/checks.csv) | 82 | Every check with the observed and expected figures, its status and, where it didn't match, the cause |
