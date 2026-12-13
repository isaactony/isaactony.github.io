---
title: Kenya's forest accounts and what the satellites saw
summary: KNBS published natural capital accounts for Kenya's forests in October, reporting a net gain of 124,003 hectares between 2019 and 2024. I rebuilt the tables in a warehouse, checked them against each other and set them beside the satellite record. The arithmetic holds up. The deforestation figures do not match what satellites detect, county by county or in total.
topic: Food and environment
short: KNBS forest accounts rebuilt, checked against each other and set beside the satellite record.
date: 2026-12-12
tools: Python, Postgres, PostGIS, rasterio, dbt, Metabase
image: /assets/img/kenya-forest-loss/agreement_scatter.png
repo: https://github.com/isaactony/kenya-forest-loss
---

At the end of October the Kenya National Bureau of Statistics published the [Kenya Natural Capital Accounts for Forests](https://www.knbs.or.ke/wp-content/uploads/2026/10/Kenya-Natural-Capital-Accounts-for-Forests-Report.pdf), a 78 page report that treats forest the way the national accounts treat any other asset. There is an opening stock, additions and removals during each year and a closing stock, for the country and for every county from 2019 to 2024. The headline was good news. Forest grew from 3,467,483 hectares to 3,591,486, or from 5.86% to 6.07% of Kenya's land, because 342,427 hectares of afforestation outweighed 218,424 hectares of deforestation.

Numbers like these end up in budget speeches and donor reports, so I wanted to know how much weight they can carry. I did two things with them. First I pulled every table out of the PDF and checked whether the report agrees with itself. Then I set the county figures beside the satellite record of tree cover loss that most of the world uses, the Hansen Global Forest Change data from the University of Maryland, to see whether the two tell the same story.

<figure>
  <img src="/assets/img/kenya-forest-loss/stock_flow.png" alt="Waterfall chart of Kenya's forest accounts from 2020 to 2024, with afforestation bars going up and deforestation bars going down each year, ending in a net gain of 124,003 hectares">
</figure>

## How the accounts were made

The method section is worth reading before the numbers. KNBS did not map forest for each year. It joined two existing datasets. The first is SLEEK, a Landsat land cover map at 30 metres that Kenya built with Australian funding and that stops in 2018. The second is IMPRESS, an FAO project that estimated land cover from 2015 to 2023 by having people look at satellite images of sample points on Collect Earth Online. SLEEK values for the missing years were scaled by the ratio between the two datasets, and 2024 was projected with the Forecast function in Excel from the IMPRESS trend. County figures come from zonal statistics against KNBS's own county boundaries.

That matters for everything that follows. The national series is partly a survey estimate and partly a projection, and the last year in it was not observed at all. I mark 2024 as a projection in every chart.

## Checking the tables against each other

Tables 4 to 9 of the report overlap a lot. The county table gives each county's area in 2019, its afforestation, its deforestation and its area in 2024, so every row should add up. Its totals should match the national stock account in table 8, which should match the canopy classes in table 4, which should match the forest strata in table 5. Table 6 gives each county's forest as a share of its land, which I can check against the area of the county polygon. Tables 6 and 7 give rankings, which should follow from the numbers beside them.

I wrote each of these as a test in the warehouse, one row per check with the page it comes from, and ran all 313. Of those, 306 pass.

<figure>
  <img src="/assets/img/kenya-forest-loss/checks_grid.png" alt="Grid of 313 small squares grouped by table, all blue except one orange square in table 5 and six in table 6">
</figure>

Six of the seven failures are not really errors. They are county shares in table 6 that don't match my polygon areas, and four of them are Homa Bay, Siaya, Kisumu and Migori, where OCHA's county boundaries take in a large piece of Lake Victoria and KNBS's evidently do not. Mombasa and Turkana are the other two. The seventh is real. The six forest strata in table 5 add up to 3,516,000 hectares for 2019, within a thousand of the 2021 total, while the table prints a 2019 total of 3,467,000. Something in the 2019 column of that table is wrong.

So the bookkeeping is careful. Every county row adds up, the counties sum to the national totals within two hectares and each year's closing stock follows from the year before and that year's flows.

## The same numbers, again and again

While checking the county table I kept seeing numbers I had already seen. Garissa's deforestation is 3,057 hectares. So is Kiambu's, and so is Kilifi's afforestation. Kajiado and Tharaka-Nithi both gained exactly 429 hectares, Mandera and Vihiga exactly 539, and West Pokot lost exactly as much as it gained, 1,968 hectares each way. Of the 83 flows in table 9 that are not zero, ten repeat a figure printed elsewhere in the same table.

<figure>
  <img src="/assets/img/kenya-forest-loss/repeated_values.png" alt="Left, a strip of the 83 county flow values on a log scale with repeated values in orange. Right, a histogram of repeats in 20,000 simulated sets of 83 random figures, almost all between 0 and 2, with the observed 10 marked far to the right">
</figure>

Independent measurements don't do that. If you draw 83 numbers at random across the same range, you get 0.4 repeats on average, and in 20,000 simulated draws not one set came close to ten. The likeliest explanation is the sample design. If each county's change was estimated by counting sample points and multiplying by the area each point stands for, the same few multiples will turn up again and again. I tried to find a single area per point that would explain all the figures and couldn't, so the weighting probably varies by stratum. Either way, the county flows are coarse estimates printed to the hectare, and a county that shows 429 hectares of new forest may have had one or two sample points change class.

## What the satellites show

The Hansen data marks every 30 metre pixel on Earth that had tree cover in 2000 and the year it lost it. It is not a measure of deforestation in the sense KNBS means. It counts any loss of trees taller than five metres, including a plantation harvested on rotation and trees burnt in a fire, and it doesn't count regrowth after 2012. It is still the closest independent record there is, and because it counts harvest and fire as well, on paper it should show more loss than a deforestation account, not less.

It shows less. At 15% canopy, which is the threshold in Kenya's own forest definition, satellites detected 91,182 hectares of tree cover loss from 2020 to 2024. KNBS reports 218,424 hectares of deforestation, 2.4 times as much. At the 30% canopy that Global Forest Watch uses by default the satellite figure falls to 58,589.

<figure>
  <img src="/assets/img/kenya-forest-loss/national_yearly.png" alt="Line chart of hectares lost each year from 2001 to 2024. Satellite loss at 15% and 30% canopy stays between about 7,000 and 31,000 hectares. KNBS deforestation from 2020 to 2024 rises to 68,939 hectares in 2023 and falls to 27,782 in the projected 2024">
</figure>

The years don't line up either. KNBS has deforestation climbing to 58,953 hectares in 2022 and 68,939 in 2023. The satellite record has 2022 as the year with the least tree cover loss since the series began, 10,932 hectares, and the average for 2020 to 2024 is 18,236 hectares a year, lower than the 24,042 a year from 2015 to 2019.

The canopy threshold explains part of the gap in area but not in loss. At 15% canopy the satellites count 7.6 million hectares of tree cover in 2000, more than twice KNBS's forest, because Hansen counts trees on farms and in wooded grassland that Kenya's definition leaves out. You have to raise the threshold to between 25% and 30% before the satellite extent comes down to the size of KNBS's forest, and at that threshold the loss is smaller still.

<figure>
  <img src="/assets/img/kenya-forest-loss/canopy_thresholds.png" alt="Two bar charts by canopy threshold from 10% to 75%. Left, tree cover in 2000 falls from 11 million hectares to under 1 million, with KNBS forest at 3.5 million marked as a dashed line. Right, satellite loss 2020 to 2024 falls from about 100,000 hectares, all below the KNBS deforestation line at 218,424">
</figure>

## County by county

The national totals hide a pattern that is clearer county by county. I put each county's KNBS deforestation for 2019 to 2024 against its satellite loss for 2020 to 2024 on log scales, with a band for agreement within a factor of two. Only 11 of the 47 counties fall inside it.

<figure>
  <img src="/assets/img/kenya-forest-loss/agreement_scatter.png" alt="Log-log scatter plot of KNBS deforestation against satellite loss for 47 counties, with a diagonal line of equal values and a shaded band for a factor of two. Most counties sit well above the band. Turkana, Makueni and Samburu are far above it, Kilifi and Kwale below it, and several counties sit on the axes at zero">
</figure>

Most of the counties above the band are dry. Turkana, Makueni, Samburu, Marsabit, Mandera and Wajir together record 45,805 hectares of deforestation in the accounts. Satellites found 1,107. Turkana alone has 21,302 hectares of deforestation and 45,280 of afforestation in the accounts, which makes it the biggest gainer in the country, but the satellite record shows only 28,121 hectares of tree cover there at 15% canopy in 2000 and 157 hectares lost in the five years. KNBS puts Turkana's forest at 245,235 hectares in 2019. Most of what the accounts class as forest in Turkana is not tree cover the Hansen data can see, and the report doesn't say what changed on the ground to produce both the largest gain and one of the largest losses in the country.

The coast goes the other way. Kilifi, Lamu and Kwale lost 19,414 hectares of tree cover according to the satellites, while the accounts record 5,758 hectares of deforestation there. Eight counties have no deforestation at all in the accounts, and all eight show some loss in the satellite record, from 10 hectares in Isiolo to 1,451 in Siaya.

<figure>
  <img src="/assets/img/kenya-forest-loss/county_dumbbell.png" alt="Dumbbell chart of 47 counties, each with an orange dot for KNBS deforestation and a blue dot for satellite loss on a log scale, sorted from counties where KNBS is far higher to counties where satellites are far higher">
</figure>

Where the two sources do agree is on the place that matters most. Narok has the largest loss in both, 28,240 hectares in the accounts and 14,623 from the satellites. The heat map below shows that Narok's loss is not new. It has lost an average of 0.6% of its tree cover every year since 2001.

<figure>
  <img src="/assets/img/kenya-forest-loss/loss_heatmap.png" alt="Heat map of 25 counties by year from 2001 to 2024, coloured by the share of 2000 tree cover lost each year, with Kiambu, Narok, Kwale, Nandi and Baringo darkest and the 2020 to 2024 accounts period outlined">
</figure>

## A second KNBS report

On 9 December KNBS released another set of accounts, the Kenya Wildlife Accounts National Baseline Report. According to [The Mount Kenya Times](https://mountkenyatimes.co.ke/kenya-dense-forest-loss-knbs-report-2026/), it finds that dense forest across Kenya's wildlife ecosystems fell by 27%, from 1,142,176 hectares in 2021 to 833,835 in 2025. The forest accounts published six weeks earlier have dense forest rising over the same years, from 2,269,186 hectares in 2021 to 2,289,231 in 2024. The two reports cover different areas and probably use different maps, so the figures can't be compared directly. But they come from the same bureau and point in opposite directions, and anyone quoting either of them should know the other exists.

## How I built it

Everything runs in a Postgres warehouse with PostGIS, modelled in dbt and served through Metabase. The KNBS tables come out of the PDF with `pdftotext -layout` and a parser that finds each table by its caption, keeps the page and line of every printed value and reads brackets as negatives the way an accountant would. Every value keeps its page number all the way to the dashboards, so any figure can be traced to where it is printed.

The checks are a dbt model with one row per comparison. Each row has the value worked out from other cells, the value printed, a tolerance for rounding and, where a check fails for a known reason, the reason. A dbt test fails the build if any check fails without an explanation, so if KNBS revises the report and something new breaks, I find out.

{% raw %}
```sql
select 'Table 9: 2019 area + afforestation - deforestation = 2024 area' as check_name, '9' as table_no, page, line,
       county_name as subject, area_2019_ha + afforestation_ha - deforestation_ha as expected,
       area_2024_ha as printed, 2 as tolerance
from {{ ref('stg_knbs__county_flows') }}
```
{% endraw %}

For the satellite side I used Global Forest Watch's published county statistics, which are the Hansen data summed over GADM county boundaries at eight canopy thresholds. I didn't want to rely on someone else's sums without checking them, so I also downloaded the Hansen rasters for Kenya myself, reading only the rows that cover Kenya from the four global tiles, and summed them over OCHA's county polygons with each pixel weighted by its true area on the ground. That pipeline reads about 750 million pixels and finishes in under a minute. For Kenya as a whole my loss figures land within 0.2% of Global Forest Watch's at every threshold, and tree cover in 2000 within 2%. County by county 39 of the 47 are within 5%, and the ones that aren't, like Kakamega and Bungoma, are where the two sets of boundaries disagree about where one county ends and the next begins. That comparison is a dbt test too, so I can trust the published county figures and use them for the charts.

## The dashboards

There are three dashboards in Metabase. The first puts the two records side by side, the second has every county and the third has the checks and the repeated figures with their page numbers.

<figure>
  <img src="/assets/img/kenya-forest-loss/dashboard-overview.png" alt="Metabase dashboard with the KNBS net gain, deforestation, satellite loss and checks passed, a line chart of deforestation and satellite loss by year, a bar chart of KNBS flows and a scatter plot of counties">
</figure>

<figure>
  <img src="/assets/img/kenya-forest-loss/dashboard-county.png" alt="Metabase dashboard with a table of counties and bar charts of KNBS net change and satellite loss for all 47 counties">
</figure>

<figure>
  <img src="/assets/img/kenya-forest-loss/dashboard-checks.png" alt="Metabase dashboard with checks by table, figures printed for more than one county and the checks that failed with their reasons">
</figure>

None of this means Kenya is losing forest faster than it is gaining it. The satellite record can't see planting, and the accounts may be right that tree planting has added real forest since 2019. What it does mean is that the deforestation side of the accounts doesn't match the best independent evidence, that the county figures are too coarse to rank counties on and that the 2024 figures are a projection. The useful next step would be for KNBS to publish the sample points behind IMPRESS, so the county estimates could come with a margin of error.

## Download the data

Everything behind this article is available as CSV. Areas are in hectares and shares are fractions, so 0.06 means 6%.

| File | Rows | What it holds |
| --- | ---: | --- |
| [county_forest.csv](/assets/data/kenya-forest-loss/county_forest.csv) | 47 | Every county with KNBS forest area, afforestation and deforestation next to satellite tree cover and loss |
| [national_yearly.csv](/assets/data/kenya-forest-loss/national_yearly.csv) | 24 | Satellite loss for each year from 2001 and KNBS flows and forest area for 2019 to 2024 |
| [county_loss_yearly.csv](/assets/data/kenya-forest-loss/county_loss_yearly.csv) | 2,256 | Satellite tree cover loss for each county and year at 15% and 30% canopy |
| [canopy_thresholds.csv](/assets/data/kenya-forest-loss/canopy_thresholds.csv) | 8 | Kenya's tree cover in 2000 and its loss at each canopy threshold |
| [knbs_checks.csv](/assets/data/kenya-forest-loss/knbs_checks.csv) | 313 | Every check on the KNBS tables with the value worked out, the value printed and the page |
| [knbs_repeated_values.csv](/assets/data/kenya-forest-loss/knbs_repeated_values.csv) | 11 | Figures printed for more than one county in table 9 |
| [knbs_tables.csv](/assets/data/kenya-forest-loss/knbs_tables.csv) | 550 | Every value extracted from tables 4 to 9 of the report, with its page and line |

The forest accounts are KNBS's [Kenya Natural Capital Accounts for Forests](https://www.knbs.or.ke/wp-content/uploads/2026/10/Kenya-Natural-Capital-Accounts-for-Forests-Report.pdf), published in October 2026. The satellite data is Hansen and others, [Global Forest Change 2000 to 2024, version 1.12](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2024-v1.12/download.html) from the University of Maryland, CC BY 4.0, and the county statistics are Global Forest Watch's [Kenya country data](https://www.globalforestwatch.org/dashboards/country/KEN/), CC BY 4.0. County boundaries are OCHA's [Kenya administrative boundaries](https://data.humdata.org/dataset/2c0b7571-4bef-4347-9b81-b2174c13f9ef) and population is the 2019 census from OCHA's [Kenya subnational population statistics](https://data.humdata.org/dataset/cod-ps-ken), both CC BY-IGO. The wildlife accounts figures are from the [Mount Kenya Times report](https://mountkenyatimes.co.ke/kenya-dense-forest-loss-knbs-report-2026/) of 11 December 2026. The code is [on GitHub](https://github.com/isaactony/kenya-forest-loss).
