---
title: No African grid is both reliable and clean enough to run a data centre without diesel
summary: I set the 189 data centres listed in PeeringDB against World Bank Enterprise Survey outages, Ember generation data and World Bank electricity figures for Africa's 55 countries. Firms in the median African country report 3.9 power cuts a month against 0.2 in Europe. Only 16% of the listed data centres are in the 7 countries with under one cut a month, and none of those 7 gets half its electricity from clean sources.
topic: Data infrastructure
short: Enterprise Survey outages, Ember generation and PeeringDB data centres for 55 African countries, modelled in dbt on DuckDB and shown in Streamlit.
date: 2026-12-18
tools: Python, DuckDB, dbt, Streamlit
image: /assets/img/africa-data-centre-power/reliable_vs_clean.png
repo: https://github.com/isaactony/africa-data-centre-power
---

In my last study I counted where Africa's data can be kept and found 189 data centres listed in PeeringDB across the continent's 55 countries. A data centre is mostly a building that turns electricity into computing and heat, so the next question was whether the grids under those buildings can carry them. If the grid fails several times a month, the operator runs diesel generators, and the cost and emissions of that diesel end up in the price of hosting data locally. I wanted to know which countries could host data without that backup doing much of the work.

The short answer is none of them, on the tests I used. Firms in the median African country report 3.9 power outages in a typical month, against 0.2 in Europe and 0.4 in Asia. Seven African countries have fewer than one outage a month, but they hold only 31 of the 189 listed data centres, and every one of them makes most of its electricity from coal, gas or oil. The countries with clean grids, led by Kenya, have outages more often.

<figure>
  <img src="/assets/img/africa-data-centre-power/continents.png" alt="Horizontal bar chart of power outages firms report in a typical month in the median country of each continent. Africa 3.9 across 50 countries, Oceania 1.9, North America 1.2, South America 0.6, Asia 0.4 and Europe 0.2">
</figure>

## Where the numbers come from

The outage figures come from the World Bank Enterprise Surveys. In each round, the World Bank interviews a sample of formal firms in a country and asks how many power outages the firm had in a typical month, how long they lasted, what they cost in lost sales, whether the firm owns or shares a generator and whether electricity is a major constraint on the business. I wanted Doing Business as well, because it measured outage hours and the price firms pay per kilowatt hour, but that series ended in 2021 and its last figures are for 2019. So this study has no electricity price, and I measure the cost of an unreliable grid through generator ownership instead.

I first tried the World Bank's older API, which returned errors for the Enterprise Surveys, so I took both the surveys and the World Development Indicators from the World Bank's Data360 API. The indicators give electricity access, transmission and distribution losses, population and internet use. Electricity generation comes from Ember's yearly electricity data, which covers 54 of the 55 countries and gives total generation, the share from each source and the carbon intensity for each country's latest year, mostly 2024 or 2025. The data centre counts are the same PeeringDB download as before. PeeringDB's acceptable use policy allows research but not passing the records on, so the repository and the downloads below hold country counts only, and my loader never reads PeeringDB's contact columns.

## Building the warehouse

Everything loads into DuckDB and is modelled with dbt. The Enterprise Surveys arrive with every breakdown the World Bank publishes, by firm size, sector and exporter status, so the first staging model keeps only the figures for all firms and pivots seven questions into one row per country and survey round. That leaves 471 rounds worldwide, 138 of them in African countries. The World Bank model takes each indicator's latest value from 2015 on, and the Ember model takes each country's latest year with a generation figure.

The country mart joins those to the seed of 55 African Union countries and applies three tests. A country passes the reliability test if its latest survey is from 2020 or later and its firms report fewer than one outage in a typical month. It passes the clean test if renewables and nuclear make up at least half of generation. It passes the room test if a 20 MW data centre running all year, which uses 175.2 GWh, would take under 1% of everything the country generates. The size and the survey cutoff are dbt variables, so both can be changed in one place.

{% raw %}
```sql
with dc as (select {{ var('dc_mw') }} * 8760 / 1e6 as dc_twh),
-- base joins the country seed, survey, World Bank and Ember models, with
-- dc.dc_twh / nullif(e.generation_twh, 0) as dc_share_of_generation
select *,
       recent_survey and outages_per_month < 1 as test_reliable,
       clean_pct >= 50 as test_clean,
       dc_share_of_generation < 0.01 as test_room,
       coalesce((recent_survey and outages_per_month < 1)::int, 0)
         + coalesce((clean_pct >= 50)::int, 0)
         + coalesce((dc_share_of_generation < 0.01)::int, 0) as tests_passed
from base
```
{% endraw %}

A checks mart compares observed against expected figures and gives a reason for each one that differs. All 189 facilities land in the 55 countries, and Ember's clean and fossil shares add up to about 100% for all 54 countries it covers. Five countries have no survey since 2020: Algeria, Eritrea, Libya, Sudan and Western Sahara. Western Sahara is also missing from Ember and the World Bank. The surveys also publish a median outage length, but in 10 African survey rounds it is 0 hours even though firms report one or more outages a month, so I show it but don't use it. All 21 dbt tests pass.

## Where the data centres sit

Grouping the data centres by how often their country's grid fails shows how few are on a reliable one. 31 data centres (16%) are in the 7 countries with under one outage a month: Tanzania, Mauritius, Morocco, Tunisia, Cabo Verde, Equatorial Guinea and Seychelles, which has none listed. 52 are in countries with 1 to 3 outages a month, including Kenya's 14, and 64 are in countries with 3 to 10, including South Africa's 28 and Egypt's 6. 39 data centres (21%) are in countries with 10 or more, and 19 of those are in Nigeria, where firms report 10.9 outages a month.

<figure>
  <img src="/assets/img/africa-data-centre-power/outage_bands.png" alt="Horizontal bar chart of listed data centres by outages a month in their country. Under 1, 31 data centres (16%) in 7 countries. 1 to 3, 52 (28%) in 15 countries. 3 to 10, 64 (34%) in 20 countries. 10 or more, 39 (21%) in 8 countries. No survey since 2020, 3 (2%) in 5 countries">
</figure>

South Africa's figure needs care. Its latest Enterprise Survey is from 2020, when firms reported 7.7 outages a month, and that was before the load shedding of 2022 and 2023, which was the worst the country has had. The figure most likely understates what South African data centres went through, which is part of why operators there have been building their own solar and signing private power deals.

## Reliable grids burn fossil fuel, clean grids fail more often

Putting outages against the clean share of generation shows the problem in one picture. The top left of the chart, a grid with under one outage a month and at least half its power from clean sources, is empty. The reliable grids are thermal ones. Morocco gets 59% of its electricity from coal, Tunisia 92% from gas, and Mauritius 38% from coal and 42% from oil. Tanzania is the cleanest of the seven at 37%, with 59% from gas.

<figure>
  <img src="/assets/img/africa-data-centre-power/reliable_vs_clean.png" alt="Scatter plot of African countries with power outages a month on a log scale against clean electricity as a percentage of generation, dots sized by listed data centres. The shaded area under one outage a month holds Morocco, Tunisia, Seychelles, Tanzania, Cabo Verde, Equatorial Guinea and Mauritius, all below 40% clean. Kenya sits at 2.8 outages and 91% clean, Nigeria at 10.9 and 37%, South Africa at 7.7 and 18%">
</figure>

The clean grids are mostly hydro, and they fail more often. Ethiopia gets 96% of its electricity from hydro and its firms report 6.6 outages a month. DR Congo is 99% hydro with 11.6. Zambia is 86% hydro, and its firms report 21.6 outages a month, in a survey taken around the time the 2024 drought left the Kariba dam too low to run at full output. Kenya is the exception to the hydro pattern. Its 91% clean share comes from geothermal at 42%, wind at 15%, solar at 13% and hydro at 19%, and its firms report 2.8 outages a month, which is better than most of the continent but not under one.

So no country passes all three tests. Five pass two of them. Morocco and Tunisia are reliable and have room for a large data centre, but run on fossil fuel. Mozambique, Zambia and Ethiopia are clean and have room, but fail too often. 28 countries, including South Africa, Nigeria and Kenya, pass one, and 22 pass none.

## How many firms keep a generator

Generator ownership is the clearest sign of how much a grid's failures cost the people who use it. In the median African country with a recent survey, 46% of firms own or share a generator. In Nigeria it is 86%, in Liberia 91% and in Chad 87%. At the other end, where the grid rarely fails, almost no one bothers: 2.8% of firms in Morocco, 3.4% in Tunisia and 6.5% in Egypt. Kenya is high for its outage rate at 61%, which suggests that firms there don't trust the grid even when it holds.

<figure>
  <img src="/assets/img/africa-data-centre-power/generators.png" alt="Scatter plot of power outages a month on a log scale against the percentage of firms that own or share a generator, dots sized by listed data centres. Morocco 2.8% and Egypt 6.5% near the bottom, Kenya 61% at 2.8 outages, South Africa 63% at 7.7, Nigeria 86% at 10.9">
</figure>

A data centre is the extreme case of a firm with a generator, since every serious one has diesel backup whatever the grid does. The difference is how often the generators run. On a grid with 0.2 outages a month they are insurance. On a grid with 10 they are part of the power supply, and the fuel bill and the emissions belong in the cost of every server in the building.

## Some grids are getting better

The Enterprise Surveys have been run in most African countries several times since 2006, so I could compare each country's latest round with its first. Of the 45 countries with at least two rounds and one since 2020, 28 report fewer outages a month than in their first round and 17 report more. Tanzania fell from 9.1 in 2006 to 0.7 in 2023, Ghana from 9.5 in 2007 to 2.9 in 2023, and Kenya from 5.8 in 2007 to 2.8 in 2025. Nigeria fell from a peak of 32.8 in 2014 to 10.9 in 2025. Zambia went the other way, from 2.5 in 2007 to 21.6 in 2025, and South Africa from 0.9 in 2007 to 7.7 in 2020.

<figure>
  <img src="/assets/img/africa-data-centre-power/outage_trend.png" alt="Six small line charts of power outages a month at each Enterprise Survey round. Zambia rises from 2.5 in 2007 to 21.6 in 2025 and South Africa from 0.9 in 2007 to 7.7 in 2020, both in red. Nigeria falls from 32.8 in 2014 to 10.9 in 2025, Ghana from 9.5 to 2.9, Kenya from 5.8 to 2.8 and Tanzania from 9.1 to 0.7, in green">
</figure>

## How much room there is on the grid

The last test is size. Africa generates about 640 kWh of electricity per person a year across the 54 countries in Ember, against 6,390 kWh in Europe. A 20 MW data centre is a mid-sized colocation site by today's standards, and it would use 0.07% of South Africa's 242.8 TWh or Egypt's 241.6 TWh. But in Kenya, which generated 15.3 TWh in 2025, it would use 1.14%, and in Rwanda, which generated 1.1 TWh, it would use 15.5%. Of the 20 countries with at least three listed data centres, 13 would give more than 1% of their generation to one such building.

<figure>
  <img src="/assets/img/africa-data-centre-power/room_on_grid.png" alt="Horizontal bar chart of the electricity one 20 MW data centre would use as a share of yearly generation, for 20 countries with at least three listed data centres. South Africa and Egypt 0.07%, Morocco and Nigeria 0.38%, Kenya 1.14%, Tanzania 1.86%, Mauritius 5.03%, Rwanda 15.50% and Djibouti 38.17%">
</figure>

That matters for the AI data centres now being announced in Africa, some of them at 100 MW or more. In most of the continent a site that size would need new generation built for it, which is a chance to add clean power if the deal is written that way, and a strain on everyone else's supply if it isn't.

## What I take from it

The countries best placed to host data without diesel carrying the load are the ones where the grid is already reliable, which in Africa means North Africa and a few islands, and those grids run on fossil fuel. The countries with the cleanest power need generators more often. Kenya comes closest to having both, with a clean grid and outages that have fallen by half since 2007, but it is still at 2.8 outages a month and a large data centre would take more than 1% of its power. For anyone writing data localisation rules, the grid under the data centre deserves as much attention as the law over it.

## The app

The project has a Streamlit app that reads Parquet exports of the marts with DuckDB. You can hover over any country in the reliable or clean chart, see how the data centres split by outage band, change the data centre size with a slider and watch the share of each country's generation move, compare survey rounds for any set of countries, and read the full country table and the checks.

<figure>
  <img src="/assets/img/africa-data-centre-power/app_reliable_clean.png" alt="Streamlit app header showing 3.9 outages a month in the median African country against Europe 0.2 and Asia 0.4, 16% of data centres where outages are under 1 a month, 21% where they are 10 or more, and 0 of 55 countries passing all three tests, above the reliable or clean scatter plot">
</figure>

<figure>
  <img src="/assets/img/africa-data-centre-power/app_room.png" alt="Room on the grid tab of the app with a slider set to 20 MW and bars for every country with a listed data centre, from South Africa and Egypt near zero to Sierra Leone at about 60% of national generation">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [country_power.csv](/assets/data/africa-data-centre-power/country_power.csv) | 55 | Each African country's listed data centres, latest Enterprise Survey figures, Ember generation and mix, World Bank electricity access, losses, population and internet use, and the three tests |
| [outage_bands.csv](/assets/data/africa-data-centre-power/outage_bands.csv) | 5 | Countries, data centres and people by how many outages firms report in a typical month |
| [outage_trend.csv](/assets/data/africa-data-centre-power/outage_trend.csv) | 138 | Every Enterprise Survey round in an African country with its electricity figures |
| [continent_grid.csv](/assets/data/africa-data-centre-power/continent_grid.csv) | 6 | Median outages, generator ownership and electricity as a constraint by continent, with generation per person |
| [checks.csv](/assets/data/africa-data-centre-power/checks.csv) | 8 | Every check with the observed and expected figures, its status and, where it didn't match, the cause |

Outage and generator figures are from the [World Bank Enterprise Surveys](https://www.enterprisesurveys.org/) and electricity access from the [World Development Indicators](https://data.worldbank.org/), both CC BY 4.0. Generation data is from [Ember](https://ember-energy.org/data/yearly-electricity-data/), CC BY 4.0. Data centre counts are from [PeeringDB](https://www.peeringdb.com/).
