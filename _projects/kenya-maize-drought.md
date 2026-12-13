---
title: Kenya's maize price rose after ten of the last eleven failed rainy seasons
summary: I built county rainfall for every month since 1991 from satellite estimates and lined it up against twenty years of WFP maize prices. When the rains fail across the country, the real wholesale price of maize rises by about a third over the following months. When they fail only in the dry north and east, it barely moves.
topic: Food and environment
short: County rainfall for every month since 1991 lined up against twenty years of maize prices.
date: 2026-12-12
tools: Python, Postgres, PostGIS, dbt, Metabase
image: /assets/img/kenya-maize-drought/nairobi-real-price.png
repo: https://github.com/isaactony/kenya-maize-drought
---

Everyone in Kenya knows that a drought makes unga more expensive. I wanted to see how reliable that is, how big the effect is and how long it takes, so I put two long records side by side. One is the World Food Programme's monthly maize prices for markets across the country, going back to 2006. The other is rainfall for each of the 47 counties in every month since 1991, which I built myself from CHIRPS satellite rainfall estimates.

Kenya has two rainy seasons, the long rains from March to May and the short rains from October to December. Between the 2006 long rains and the 2025 long rains there were 39 seasons, and in 11 of them the country as a whole got less than 80% of its normal rain. After ten of those eleven, the real wholesale price of maize was higher three to eight months after the season started than it had been just before it. The average rise was 35%. After the other 28 seasons the price fell by 5% on average.

<figure>
  <img src="/assets/img/kenya-maize-drought/nairobi-real-price.png" alt="Line chart of the real wholesale maize price in Nairobi from 2006 to 2026, with failed rainy seasons shaded and peaks in 2009, 2011, 2017 and 2022-23">
</figure>

The chart is the Nairobi wholesale price in 2025 shillings, so that a shilling in 2006 and a shilling today mean the same thing. Every big peak in the last twenty years comes a few months after a shaded band. The highest was July 2011, when a kilogram of maize cost the equivalent of 107 shillings today, after the long rains that year brought 57% of normal rain. In nominal terms the price went from about 16 shillings a kilogram in 2006 to a peak of 70 in May 2023, and in September 2026 it was 46.

## What happens after a failed season

To compare seasons I took the average real price in Nairobi, Eldoret and Kisumu in the three months before a season begins and compared it with the average from the third to the eighth month after it begins. That second window is when the harvest from the season would normally reach the market, so it is when a poor harvest should show.

<figure>
  <img src="/assets/img/kenya-maize-drought/price-change-after-seasons.png" alt="Dot chart of the change in real wholesale maize price after each rainy season, with poor seasons averaging plus 35% and normal or wet seasons averaging minus 5%">
</figure>

The two groups barely overlap. The poor seasons are spread from a small fall to more than doubling, with a median rise of 16%, and the three largest jumps were the 2011 long rains, the 2022 long rains and the 2010 short rains. Only one normal season, the 2008 long rains, produced a rise as large as the bigger drought years. I don't have a rainfall explanation for that one, and prices in 2008 were being pushed around by things outside this data.

| Season | Kenya rain, share of normal | Real price before, KES/kg | Real price after, KES/kg | Change |
| --- | ---: | ---: | ---: | ---: |
| 2007 short rains | 68% | 52.5 | 53.7 | +3% |
| 2008 short rains | 76% | 67.5 | 77.8 | +15% |
| 2009 long rains | 61% | 71.3 | 78.0 | +9% |
| 2010 short rains | 54% | 39.6 | 64.6 | +63% |
| 2011 long rains | 57% | 43.6 | 92.2 | +112% |
| 2013 short rains | 78% | 62.0 | 64.7 | +4% |
| 2016 short rains | 56% | 52.8 | 71.0 | +34% |
| 2017 long rains | 71% | 56.6 | 65.7 | +16% |
| 2019 long rains | 73% | 36.3 | 53.7 | +48% |
| 2022 long rains | 69% | 40.9 | 77.2 | +89% |
| 2022 short rains | 77% | 78.7 | 74.5 | −5% |

The table also shows that the size of the rise depends on where the price started. In 2010, 2011, 2019 and 2022 the price before the season was low, and those are the years where it jumped the most. In 2008 and 2009 it was already high and rose less. That fits a market where a cheap year leaves less stored grain to fall back on.

The timing is fairly consistent too. Correlating the yearly change in the Nairobi price with rainfall over the previous twelve months gives −0.53 in the same month and −0.58 two months later, fading to −0.31 by six months. Eldoret is almost the same at −0.57. A dry year shows up in the price within a season, not a year later.

## When the rain fails in the wrong place

The one poor season that didn't raise prices is the most useful one. In the 2022 short rains the country as a whole got 77% of its normal rain, but that average hides two very different places. The ten driest counties, from Turkana and Mandera to Kitui, got 56%, while the maize belt of Trans Nzoia, Uasin Gishu, Nandi, Bungoma and Nakuru got 158%. Kenya's maize mostly comes from the west, so a wet season there kept prices falling even as the dry counties went through their fifth season in a row with below-normal rain.

<figure>
  <img src="/assets/img/kenya-maize-drought/season-maps.png" alt="Four maps of Kenya showing county rainfall as a share of normal in the 2011, 2017 and 2022 long rains and the 2025 short rains">
</figure>

The maps show the difference. In 2011, 2017 and 2022 the shortfall reached the western highlands and the central counties as well as the north. In the 2025 short rains it sat almost entirely in the east. Mandera got 23% of its normal rain and Wajir 27%, and eight of the ten driest counties had a poor season, but the west was close to normal. That season can't go into the real-price comparison yet because there is no consumer price index for 2026, but in nominal terms the average of the three wholesale markets went from 52.7 shillings a kilogram in July to September 2025 to 56.4 in January to June 2026. That is about 7%, which is smaller than most of the countrywide failures and close to inflation.

<figure>
  <img src="/assets/img/kenya-maize-drought/seasons-share-of-normal.png" alt="Bar chart of Kenya-wide rainfall as a share of normal for every rainy season from 2006 to 2026, with eleven poor seasons highlighted">
</figure>

So the national average is a reasonable signal for the wholesale price, but it is a poor signal for the people who live in the dry counties. Their seasons fail more often than the country's. Isiolo, Tana River and Wajir each had 16 poor seasons out of 41 since 2006, against 12 for the country as a whole.

## Dry towns pay more, except in a drought

WFP also collected retail prices in towns in the dry counties, including Lodwar, Mandera, Marsabit and Kitui, until the end of 2020. Maize in those towns usually costs much more than it does wholesale in Nairobi, because it has to travel there. Lodwar is often two to two and a half times the Nairobi wholesale price.

<figure>
  <img src="/assets/img/kenya-maize-drought/dry-towns-vs-nairobi.png" alt="Line chart of retail maize prices in Kitui, Lodwar, Mandera and Marsabit as a multiple of the Nairobi wholesale price, 2006 to 2020, with dips in 2009 and 2017">
</figure>

What surprised me was what happens in a drought. You might expect the gap to widen, but it narrows. On average the four towns paid about 1.45 times the Nairobi price in 2009 and 1.44 times in 2017, against 1.83 in 2010 and 2018. The Nairobi price rises faster than the town price in a bad year, so the premium shrinks. I can only guess at the reasons from this data. Relief food and the fact that dry-county traders already price in transport could both be part of it.

The local link is weaker in the drier places than I expected. Correlating each market's yearly price change with its own county's rainfall gives −0.75 for the Kakuma refugee camps in Turkana, although their series only starts in 2021, and −0.74 for Marigat in Baringo, but only −0.28 for Lodwar and −0.20 for Mandera. Those towns buy maize grown somewhere else, so their price follows the national harvest more than their own rain.

## How I built it

The price side comes from WFP's Kenya food price dataset on the Humanitarian Data Exchange, about 29,500 rows covering 2006 to November 2026, with a separate file of 280 market locations. The rainfall comes from CHIRPS version 3.0, the Climate Hazards Center's monthly rainfall estimates for Africa at 0.05 degrees, about 5.5 km. County boundaries are OCHA's, and the consumer price index for Kenya is the World Bank's annual series.

The CHIRPS files cover the whole continent, and I only needed Kenya. They are tiled GeoTIFFs, so a small Python script reads them over HTTP with GDAL and fetches only the block of rows that covers Kenya, a grid of 170 by 210 cells, and writes a cropped file for each month. That made 430 months from January 1991 to October 2026 a 63 MB download. A loader then puts every file into a raw schema in Postgres as text, one row per cell per month, 14.4 million rows in all, and records the SHA-256 of each source so a rerun skips anything unchanged.

Everything after that is a dbt project on Postgres 16 with PostGIS. The key step is turning a grid into counties. A cell on a county boundary belongs partly to both, so each cell is weighted by the area it shares with each county, measured on the spheroid rather than in degrees, and a county's rainfall is the weighted sum of its cells.

{% raw %}
```sql
cell_overlaps as (
    select c.county_code, g.cell_row, g.cell_col,
           st_area(st_intersection(g.geom, c.geom)::geography) as overlap_m2
    from {{ ref('stg_chirps__cells') }} g
    join land_cells l using (cell_row, cell_col)
    join {{ ref('stg_boundaries__counties') }} c on st_intersects(g.geom, c.geom)
)
select county_code, cell_row, cell_col,
       overlap_m2 / sum(overlap_m2) over (partition by county_code) as weight
from cell_overlaps
where overlap_m2 > 0
```
{% endraw %}

A dbt test checks that every county's weights add up to one, and another checks that every county has a value for every month. The normal for each calendar month is the 1991 to 2020 average, which is the standard climate reference period, and a season counts as poor below 75% of normal for a county or 80% for the country.

I wanted an independent check on all of that, and WFP happens to publish its own CHIRPS rainfall for eight counties. It uses CHIRPS version 2 and its own long-term average, so the numbers aren't identical, but three-month rainfall as a share of normal should move together. Across all 430 months the correlation ranges from 0.87 in Turkana to 0.95 in Nairobi and Nyeri, and the build fails if any county falls below 0.85.

The prices needed more work than the rainfall. WFP's series aren't continuous. In 2021 and 2022 the wholesale prices for all five cities moved to a named market and a 90 kg bag, so Nairobi became Kangemi and Kisumu became Kibuye. I joined each old and new series with a seed file that says which market, unit and price type to use for each date range, and a model reports how the two compare in the months where both were quoted. For Nairobi the new series averaged exactly the same as the old one over ten overlapping months, and Nakuru was within 3%. Eldoret's new series ran 22% above the old one over 14 months, which is a real break, so I treat Eldoret's level after 2022 with care. Kisumu only overlaps for one month. Real prices use the World Bank's consumer price index, rebased to 2025.

## What the data got wrong

Every problem I found is a row in a data quality model with the market, month or source that caused it, 71 rows in all. The biggest group is market coordinates. In 25 markets the coordinates WFP gives fall in a different county from the one in the file, and most of them are older names from before the 2013 counties, like Moyale and Meru North. Two of them, Kipini and Vanga, are on the coast and their points fall outside every county. Hola has 68 quotes and no coordinates at all.

For years WFP quoted the same market both per kilogram and per 90 kg bag. Over 2006 to 2020 the two agree on average within 6%, but in 23 market-months they differ by more than a quarter, which is why I picked one unit per series instead of mixing them. There are 15 months missing inside series that are otherwise continuous. I left those as gaps rather than filling them, so the charts show a straight line across them. The rest is small. One WFP rainfall figure is still marked preliminary, and 2026 has no consumer price index yet.

## The dashboards

The Metabase layer is a YAML file deployed through the API, with four dashboards on the marts. The first has the headline numbers, the real wholesale price and every poor season with the price change after it.

<figure>
  <img src="/assets/img/kenya-maize-drought/dashboard-overview.png" alt="Metabase dashboard with poor-season counts, price changes, real wholesale prices by city and seasonal rainfall">
</figure>

The second is the county view, with a heat table of every county's seasons since 2016, the counties with the most poor seasons and the driest seasons on record.

<figure>
  <img src="/assets/img/kenya-maize-drought/dashboard-seasons.png" alt="Metabase dashboard with a heat table of county rainfall by season, poor seasons by county and the driest seasons on record">
</figure>

The third shows all 16 price series, wholesale, retail and the refugee camps, and the last has the series splices, the comparison with WFP's rainfall and the problems found in the sources.

<figure>
  <img src="/assets/img/kenya-maize-drought/dashboard-prices.png" alt="Metabase dashboard with nominal maize prices for every series, dry-county towns against Nairobi and a list of series">
</figure>

<figure>
  <img src="/assets/img/kenya-maize-drought/dashboard-checks.png" alt="Metabase dashboard with series splices, the rainfall cross-check against WFP and problems found in the sources">
</figure>

If I take this further, the next step would be to weight each county's rainfall by where maize is actually grown instead of by area, using a cropland map. That would sharpen the maize belt signal and probably explain the 2008 jump better than country-wide rain does.

## Download the data

Everything behind this article is available as CSV. Shares are fractions, so 0.68 means 68%, prices are in shillings per kilogram, and real prices are in 2025 shillings.

| File | Rows | What it holds |
| --- | ---: | --- |
| [county_seasons.csv](/assets/data/kenya-maize-drought/county_seasons.csv) | 3,336 | Long and short rains for every county from 1991, with rainfall, the 1991-2020 normal, the share of normal and whether it was poor |
| [county_rainfall_monthly.csv](/assets/data/kenya-maize-drought/county_rainfall_monthly.csv) | 20,209 | Monthly rainfall for every county from January 1991, with three and twelve month shares of normal |
| [maize_prices_monthly.csv](/assets/data/kenya-maize-drought/maize_prices_monthly.csv) | 2,377 | Monthly nominal and real maize prices for the 16 series, with empty prices where a month is missing |
| [season_price_response.csv](/assets/data/kenya-maize-drought/season_price_response.csv) | 39 | Every season from 2006 to the 2025 long rains with rainfall for Kenya, the maize belt and the dry counties, and the real wholesale price before and after |
| [series_splices.csv](/assets/data/kenya-maize-drought/series_splices.csv) | 5 | Where each wholesale series changed market or unit and how the old and new series compare |
| [data_quality_issues.csv](/assets/data/kenya-maize-drought/data_quality_issues.csv) | 71 | Every problem found in the sources, one row per case |
| [counties.csv](/assets/data/kenya-maize-drought/counties.csv) | 47 | Counties with area, normal annual rainfall, dryness rank and the dry-county and maize belt flags |

The maize prices are from the World Food Programme's [Kenya food prices dataset](https://data.humdata.org/dataset/e0d3fba6-f9a2-45d7-b949-140c455197ff) on the Humanitarian Data Exchange, published under CC BY-IGO. Rainfall is [CHIRPS version 3.0](https://www.chc.ucsb.edu/data/chirps3) from the Climate Hazards Center at the University of California, Santa Barbara. WFP's own county rainfall indicators, used only as a cross-check, are from [Kenya rainfall indicators at subnational level](https://data.humdata.org/dataset/83018a6e-87ce-4af0-bc58-0f614f87dd55) under CC BY. County boundaries are OCHA's [Kenya administrative boundaries](https://data.humdata.org/dataset/2c0b7571-4bef-4347-9b81-b2174c13f9ef), CC BY-IGO, and the consumer price index is the World Bank's [FP.CPI.TOTL series for Kenya](https://data.worldbank.org/indicator/FP.CPI.TOTL?locations=KE), CC BY 4.0. The code is [on GitHub](https://github.com/isaactony/kenya-maize-drought).
