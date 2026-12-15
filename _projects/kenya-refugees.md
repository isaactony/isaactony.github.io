---
title: Dadaab has taken two thirds of the 320,000 people added to Kenya's refugee register since 2022
summary: I put UNHCR's population statistics API, its Kenya files on HDX and the monthly statistics packages on its Kenya data portal into one warehouse. Kenya had 894,547 registered refugees and asylum seekers on 30 November 2026, 321,039 more than at the end of 2022, and 209,924 of the increase was in Dadaab. More than a quarter are asylum seekers still waiting for a decision, Dadaab's queue grew by 17,345 in the first ten months of 2026, and resettlement departures fell from 4,458 in 2024 to 530 by October 2026.
topic: Humanitarian
short: UNHCR's statistics API, HDX files and Kenya portal packages, checked in dbt and shown in Metabase.
date: 2026-12-15
tools: Python, Postgres, dbt, Metabase
image: /assets/img/kenya-refugees/operations.png
repo: https://github.com/isaactony/kenya-refugees
---

When people talk about refugees in Kenya the story is usually told through two places, the Dadaab camps near the Somali border and Kakuma in the far north west. In March 2025 the government launched the Shirika plan, which is meant to turn those camps into integrated settlements. I wanted to see what the numbers say about the people the plan is for, how many there are, where they come from, how they arrive and how few of them leave.

The short answer is that there are more of them than ever. UNHCR counted 857,045 refugees and asylum seekers in Kenya at the middle of 2026, more than at any point in its records, and its own monthly figures put the number at 894,547 on 30 November 2026. That is 321,039 more than at the end of 2022, and 209,924 of the increase was in Dadaab.

<figure>
  <img src="/assets/img/kenya-refugees/history.png" alt="Stacked area chart of refugees and asylum seekers in Kenya at the end of each year from the 1970s, near zero until 1990, rising to 402,194 in 1992, falling to between 200,000 and 250,000 for most of the 1990s and early 2000s, reaching 601,750 in 2011, dipping below 500,000 from 2016 to 2019 and climbing to 857,045 at mid-2026, with asylum seekers a growing part from 2023">
</figure>

## Where the numbers come from

There are three sources and they are all UNHCR's. The first is its [refugee population statistics API](https://api.unhcr.org/population/v1/), which gives the yearly figures behind the Refugee Data Finder under a CC BY 4.0 licence. From it I took Kenya's refugees and asylum seekers by country of origin from 1970 to mid-2026, asylum applications and decisions, returns, the age and sex breakdown, and the totals for nine neighbouring countries so Kenya could be compared with them. The second is the set of [UNHCR population files for Kenya on HDX](https://data.humdata.org/dataset/unhcr-population-data-for-ken), which add one thing the API doesn't have, a location for every row, so the population of each camp can be followed year by year.

The third is UNHCR's [Kenya data portal](https://data.unhcr.org/en/country/ken), and it is the most detailed. Each month UNHCR publishes a statistics package for Kenya as a PDF, with the population of every camp by origin, the people registered that month and why, the asylum claims waiting for a decision and the people who left. I used the packages from [July](https://data.unhcr.org/en/documents/details/123694) to [November 2026](https://data.unhcr.org/en/documents/details/125229), together with the portal's county figures and its exports of the population by origin. For the comparison with the counties I used the 2019 census figures that OCHA publishes on [HDX](https://data.humdata.org/dataset/cod-ps-ken).

Two of these sources need a word of caution. The API is built on UNHCR's own country codes, so Sudan is SUD and Tanzania is TAN, and asking for SDN or TZA returns nothing at all rather than an error. And the statistics packages are PDFs meant to be read, not parsed, so a lot of the work in this project went into reading their tables back into numbers and then checking them against everything else.

## Somalis in Dadaab, South Sudanese in Kakuma

Somalis have been the majority of Kenya's refugees in every year since 1991, and their share has never dropped below 50.3%, the level it reached in 2022. On 30 November 2026 there were 495,990 of them, 55.4% of everyone registered. South Sudanese came next with 220,679, then Congolese with 68,049, Ethiopians with 43,547, Burundians with 35,104 and Sudanese with 14,022.

<figure>
  <img src="/assets/img/kenya-refugees/origins.png" alt="Line chart of refugees and asylum seekers by country of origin from 1990 to mid-2026, with Somalia far above the rest, peaking above 500,000 in 2011 and 2012 and reaching 472,470 at mid-2026, Sudan and South Sudan together rising to 222,607, and DR Congo at 66,654, Ethiopia at 43,217 and Burundi at 35,048">
</figure>

Where people live depends almost entirely on where they come from. Dadaab is 96.8% Somali, and 86.6% of Somalis in Kenya live there. South Sudanese are in Kakuma camp and the Kalobeyei settlement next to it, which together hold 93.6% of them. The Congolese are the one large group that mostly lives in towns, with 60.0% of them in Nairobi, Mombasa and Nakuru, and almost all Eritreans live in those three cities too.

<figure>
  <img src="/assets/img/kenya-refugees/origin_location.png" alt="Table shaded by share showing registered refugees and asylum seekers by origin and location at 30 November 2026, with 429,496 Somalis in Dadaab, 140,121 South Sudanese in Kakuma camp and 66,445 in Kalobeyei, and 40,813 Congolese, 20,462 Ethiopians and 7,584 Eritreans in Nairobi, Mombasa and Nakuru">
</figure>

The households differ just as much. A Somali household registered in Kenya has 5.0 people on average and a South Sudanese one 6.1, against 2.6 for the Congolese and 2.2 for Ethiopians. In both of the two largest groups 55% of the people are children, and 61.6% of Somali households and 64.5% of South Sudanese ones are headed by a woman. Across everyone registered, 52.0% are under 18, and 4,153 of the 6,709 children registered without a parent or carer are South Sudanese.

<figure>
  <img src="/assets/img/kenya-refugees/households.png" alt="Two sets of horizontal bars by origin at 30 November 2026, people per household at 5.0 for Somalia, 6.1 for South Sudan, 2.6 for DR Congo, 2.2 for Ethiopia, 2.5 for Burundi, 3.4 for Sudan and 2.1 for Uganda, and the share who are children at 55% for Somalia and South Sudan, 42% for DR Congo and Burundi, 36% for Ethiopia, 37% for Sudan and 38% for Uganda">
</figure>

<figure>
  <img src="/assets/img/kenya-refugees/pyramid.png" alt="Population pyramid of refugees and asylum seekers in Kenya at the end of 2025 as a share of everyone, with 6.0% girls and 6.3% boys aged 0 to 4, 10.8% and 11.5% aged 5 to 11, 7.6% and 8.8% aged 12 to 17, 22.8% women and 23.3% men aged 18 to 59, and 1.7% and 1.3% aged 60 and over">
</figure>

## Dadaab filled up again

Dadaab's history has two peaks. The HDX location file puts 463,423 people there at the end of 2011, the year of the famine in Somalia, when two new camps, Ifo 2 and Kambioos, appear in the data for the first time. Over the next eight years the number halved to 217,151 at the end of 2019. About 69,000 people returned to Somalia in 2016 and 2017, which accounts for part of the fall, and Kambioos has no one recorded after 2016. Ifo 2 disappears from the file after 2017 and comes back in 2023, and by the end of 2025 Dadaab was back up to 406,731. Over the same years Kakuma grew steadily, from 85,860 in 2011 to 308,334 at the end of 2025 including Kalobeyei.

<figure>
  <img src="/assets/img/kenya-refugees/sites.png" alt="Line chart of refugees and asylum seekers by where UNHCR records them at the end of each year, with Dadaab peaking at about 463,000 in 2011, falling to about 217,000 in 2019 and rising to about 407,000 in 2025, Kakuma including Kalobeyei rising steadily to about 308,000, and urban areas staying between about 50,000 and 75,000">
</figure>

<figure>
  <img src="/assets/img/kenya-refugees/dadaab_camps.png" alt="Stacked area chart of people in each of Dadaab's camps from 2001 to 2025, Hagadera, Dagahaley and Ifo throughout, Ifo 2 and Kambioos added in 2011, Kambioos gone after 2016 and Ifo 2 gone after 2017 and back from 2023, with the total peaking above 450,000 in 2011, falling near 210,000 in 2018 and rising above 400,000 in 2024 and 2025">
</figure>

The statistics packages show the second rise in detail. At the end of 2022 Dadaab had 233,661 registered people, of whom just 1,428 were asylum seekers. On 30 November 2026 it had 443,585, and 155,356 of them were asylum seekers. So almost three quarters of Dadaab's growth since 2022 is people whose claims haven't been decided. Kakuma camp grew from 197,437 to 239,804 over the same period, Kalobeyei from 48,795 to 89,478 and the urban caseload in Nairobi, Mombasa and Nakuru from 90,918 to 119,081.

<figure>
  <img src="/assets/img/kenya-refugees/operations.png" alt="Grouped bars of registered population at the end of 2022 to 2025 and at 30 November 2026 for Dadaab, Kakuma and urban areas, with the asylum seeker part shaded lighter, Dadaab rising from 234,000 to 444,000 with a large asylum seeker share from 2023, Kakuma from 249,000 to 332,000 and urban from 91,000 to 119,000">
</figure>

To give a sense of scale, the 443,585 people registered in Dadaab are equal to 52.7 for every 100 people the 2019 census counted in Garissa county, and Kakuma and Kalobeyei's 331,881 are 35.8 for every 100 counted in Turkana. The census counted the camps as well, so this isn't a share of the county's population, but it shows how large the camps are next to the counties that host them. In Nairobi the 119,081 registered refugees and asylum seekers are 2.7 for every 100 residents, and they live in much smaller households, 1.8 people each against 5.5 in Garissa.

<figure>
  <img src="/assets/img/kenya-refugees/counties.png" alt="Horizontal bars of registered refugees and asylum seekers at 30 November 2026 per 100 people counted in the 2019 census, 52.7 in Garissa with 443,585 against 841,319, 35.8 in Turkana with 331,881 against 926,955, and 2.7 in Nairobi with 119,081 against 4,396,828">
</figure>

## A quarter of the caseload is waiting

In 2022 asylum seekers were 12.0% of Kenya's refugees and asylum seekers. A year later they were 22.1%, and by the end of 2024 they were 26.7%, where they have stayed since. On 30 November 2026 there were 241,747 of them, 27.0% of everyone registered.

<figure>
  <img src="/assets/img/kenya-refugees/asylum_share.png" alt="Stacked bars of refugees and asylum seekers at the end of each year from 2012 to mid-2026 with asylum seekers' share above each bar, between 6% and 12% until 2022, then 22% in 2023, 27% in 2024 and 26% in 2025 and mid-2026">
</figure>

The reason is in the asylum figures. In 2023 and 2024 Kenya received 180,964 asylum applications and decided 30,570 claims. Almost every decision Kenya makes is a recognition. It rejected 10 claims in 2023 and none in 2024, so the claims that are not decided don't go away, they wait. In 2025 the number decided rose to 33,722, slightly more than the 32,718 applications that year, but 18,100 of those were closed without a decision on the merits, and only 15,622 people were recognised as refugees.

<figure>
  <img src="/assets/img/kenya-refugees/decisions.png" alt="Grouped bars of asylum applications, recognitions and other decisions in Kenya each year from 2005 to 2025, with applications between about 5,000 and 40,000 a year until 2022, then 92,937 in 2023 and 88,027 in 2024, while decisions stay far below, apart from about 66,000 claims rejected or closed in 2014 and about 33,700 decisions in 2025">
</figure>

The monthly packages show where the queue is growing. From January to October 2026 the number of claims waiting in Dadaab went from 133,867 to 151,212, an increase of 17,345, while Kakuma's rose by 869 and the urban queue by 686. What surprised me is how little of Dadaab's increase comes through the package's own application line. It records 3,400 new applications in Dadaab over those ten months and 998 decisions, which leaves 14,943 people who joined the queue without being counted as applicants. The model labels them as other additions. Over the same months 23,996 people were registered in Dadaab, 23,380 of them Somali, and it looks as though most new arrivals there are registered straight into the queue.

<figure>
  <img src="/assets/img/kenya-refugees/backlog.png" alt="Line chart of asylum claims waiting for a decision at the end of each month from January to October 2026, Dadaab rising steadily from about 134,000 to 151,212, Urban flat and ending at 48,003, and Kakuma flat and ending at 38,344">
</figure>

## Who arrives and who leaves

Registration picked up through 2026. The packages record 242 people registered in January, all in Kakuma, then 2,993 in March when Dadaab started registering again, and 7,899 in October, for a total of 45,069 from January to October. Dadaab accounted for 23,996 of them and Kakuma for 19,529.

<figure>
  <img src="/assets/img/kenya-refugees/registrations.png" alt="Stacked bars of people registered each month of 2026 by operation, 242 in January and 642 in February all in Kakuma, then 2,993 in March, 4,304 in April, 3,988 in May, 4,751 in June, 6,719 in July, 6,153 in August, 7,378 in September and 7,899 in October, mostly Dadaab and Kakuma, and 7,111 in November with no split by operation">
</figure>

The packages also say why each person was added to the register, and for most of 2026 babies outnumbered new arrivals. In July 4,293 babies were registered against 2,276 new arrivals, and in September 4,880 against 2,466. November was different. Of the 7,111 people registered that month, 5,875 were new arrivals and 1,132 were babies. The register grew from 864,998 at the end of July to 894,547 at the end of November, by about 7,400 a month.

<figure>
  <img src="/assets/img/kenya-refugees/reasons.png" alt="Grouped bars for July to November 2026 of new arrivals registered, babies registered, records reactivated and records closed, with babies ahead of new arrivals in July, September and October, new arrivals slightly ahead in August, and 5,875 new arrivals against 1,132 babies in November">
</figure>

Very few people leave. Over the life of UNHCR's records, people going home from Kenya have come in waves. Between 1992 and 1995 a quarter of a million people returned, 110,419 of them in 1993. In 2016 and 2017, 33,803 and 35,409 people returned, almost all of them to Somalia, and the statistics package counts nearly all of those as returns UNHCR helped to organise. In 2025, 17,486 people returned, 16,259 of them to South Sudan, but the package counts only 1,167 assisted returns in that year.

<figure>
  <img src="/assets/img/kenya-refugees/returns.png" alt="Bars of refugees who returned to their own country from Kenya each year from 1990 to 2025, with a wave peaking at 110,419 in 1993, smaller ones in 2007 and 2008, a wave of about 34,000 and 35,409 in 2016 and 2017 matched by UNHCR-organised returns, and 17,486 in 2025 when organised returns were about 1,000">
</figure>

Resettlement to another country has nearly stopped. From 2015 to 2021 UNHCR submitted 28,993 people from Kenya for resettlement and 24,265 left. In 2024 4,458 people departed, but in 2025 only 1,838 did, and from January to October 2026 just 530 departed and 442 were submitted.

<figure>
  <img src="/assets/img/kenya-refugees/resettlement.png" alt="Grouped bars of people submitted for resettlement and people who left Kenya for a new country, 3,691 and 1,842 in 2022, 3,202 and 1,363 in 2023, 3,761 and 4,458 in 2024, 710 and 1,838 in 2025, and 442 and 530 in 2026 to October">
</figure>

## Kenya in the region

In 2011 Kenya hosted more refugees than any of its neighbours, with 601,750 against 290,179 in Ethiopia and 162,891 in Uganda. Its own numbers have grown since, but its neighbours' have grown much faster. At mid-2026 Uganda hosted 2,031,676 people, Ethiopia 1,125,531 and Sudan 885,688, which puts Kenya fourth with 857,045.

<figure>
  <img src="/assets/img/kenya-refugees/hosts.png" alt="Line chart of refugees, asylum seekers and others in need of protection hosted by each country from 2000 to mid-2026, Kenya highest in 2011 at about 600,000, Uganda rising past it after 2015 to 2,031,676, Ethiopia to 1,125,531, and Kenya at 857,045, with other countries in grey">
</figure>

## The Shirika plan

According to [UNHCR's announcement](https://www.unhcr.ca/news/unhcrs-grandi-hails-launch-of-kenyas-landmark-refugee-inclusion-plan/), President William Ruto launched the Shirika plan in Nairobi on 28 March 2025 with Filippo Grandi, then UN High Commissioner for Refugees. Shirika means cooperation in Kiswahili. The plan builds on the Refugees Act of 2021 and aims to turn the camps in Garissa and Turkana into integrated settlements and municipalities for refugees and the Kenyans who live around them.

The register doesn't track how the plan is going, but a [World Bank feature from May 2026](https://www.worldbank.org/en/news/feature/2026/05/18/as-aid-shrinks-jobs-become-central-to-self-reliance-for-host-communities-and-refugees-in-kenya) reports the Bank's survey findings. It puts the share of camp refugees in work at 7%, down from 13%, and in towns at 37%, down from 50%. Fewer than 1% hold a work permit, more than four out of five refugees in Kakuma, Kalobeyei and Dadaab are poor across several dimensions, aid made up about three quarters of camp refugees' income in 2024, and 64% of camp households had cut back on food. The feature names mobility and work permits as the places where carrying out the plan has fallen short.

Put next to the register, those figures make the scale of the task clear. The plan is for a population that has grown by more than 300,000 people since 2022, more than a quarter of whom are still waiting to be recognised as refugees, and the routes out through resettlement and return have narrowed to a few hundred or a few thousand people a year.

There is also a new emergency that none of the figures above include. Late in 2026 people fleeing insecurity across the border in southern Ethiopia began crossing into Kenya at Moyale in Marsabit county. UNHCR's [flash update of 2 December 2026](https://data.unhcr.org/en/documents/details/125176) reports more than 60,000 people displaced into Kenya, of whom 32,038 in 10,058 households had been profiled at seven sites. The [joint weekly update for 7 to 11 December](https://data.unhcr.org/en/documents/details/125225) says biometric registration began that week, and the [revised response plan](https://data.unhcr.org/en/documents/details/125147) for 22 October 2026 to 30 April 2027 targets 60,000 of an estimated 80,000 people in need. It needs US$28.9 million and was 25.2% funded, which leaves a gap of US$21.6 million.

## Checking the figures

Because the three sources overlap, a lot of the figures can be checked against each other, and I built 3,535 checks into the warehouse. All of them either pass or have a known cause, 3,439 match exactly and 96 differ for a reason I could trace. The API and the HDX totals agree exactly in every year from 2001 to 2025, and so does the HDX location file once every location is mapped to a camp or a town.

The packages are where the differences are. Their totals for the end of 2022 to 2025 are 22 to 28 people higher than the API's. The refugee table for the end of 2025 gives Kakuma camp 225,701, which is the figure for everyone in the camp, where its origin rows add up to 201,044, so I took refugees as everyone less asylum seekers. The October package revised July's recognitions in Kakuma from 95 to 1,065, but August's queue still opens from the old figure, which leaves a gap of 1,000. And the portal's export by origin folds Eritreans and Rwandans into its "other" group, so it can only be matched to the packages for the other origins.

The HDX location file had one oddity of its own. For 2019 and 2020 it lists a location called Bago Region (West), which is a region of Myanmar. Its mix of origins matches Nairobi's in 2018 almost exactly, with 29,725 Congolese against 28,977 and 10,680 Ethiopians against 10,720, and Nairobi has no row in either year, so I mapped it to Nairobi.

## How I built it

The pipeline is Python, Postgres 16 and dbt. A Python script pages through the UNHCR API and saves the portal's exports, and I downloaded the PDFs and HDX files by hand and recorded each one's address and SHA-256 hash. The statistics packages are read with pdftotext's word positions. The script groups words into rows by their baseline, puts each number under the column whose right edge is nearest, and fills the dashes UNHCR uses for empty cells into whichever column is left. The November package changed layout, so its summary page is read with a separate set of patterns.

Everything is loaded into a raw schema as text, and dbt does the rest with 33 models, four seeds and 41 tests. The seeds map UNHCR's 118 location names to camps and operations, match UNHCR's origin codes to ISO codes, hold the resettlement and return figures I read off the November package's charts and explain every check that doesn't match. The asylum backlog model works out the people who joined the queue without being counted as applicants.

{% raw %}
```sql
select
    month,
    operation,
    pending_begin,
    applied,
    recognised,
    rejected,
    closed,
    decided,
    pending_end,
    pending_end - pending_begin - applied + decided as other_additions
from {{ ref('stg_portal__rsd_monthly') }}
where package = '{{ var("year_end_package") }}'
```
{% endraw %}

The tests fail the build if any check fails without an explanation, if a camp, origin or month appears twice, or if a source table is missing or shorter than expected.

## The dashboards

There are four dashboards in Metabase, defined in a YAML file in the repository and deployed through the API, with 33 charts and tables between them. They cover the national picture, the camps, arrivals and the asylum queue, and the checks.

<figure>
  <img src="/assets/img/kenya-refugees/dashboard-overview.png" alt="Metabase dashboard with 894,547 registered on 30 November 2026, asylum seekers' share of 27.0%, Somalis' share of 55.4% and 321,039 added since the end of 2022, refugees and asylum seekers each year since 1990, origins at 30 November 2026, refugees and asylum seekers by origin, asylum seekers' share each year and a year by year table">
</figure>

<figure>
  <img src="/assets/img/kenya-refugees/dashboard-camps.png" alt="Metabase dashboard with Dadaab at 443,585, Kakuma camp at 239,804, Kalobeyei settlement at 89,478 and Nairobi, Mombasa and Nakuru at 119,081, people registered in each operation at each year end and month, refugees and asylum seekers by location, people in Dadaab's camps, people in Kakuma camp and Kalobeyei, registered per 100 people counted in 2019 and a table of origin by location">
</figure>

<figure>
  <img src="/assets/img/kenya-refugees/dashboard-flows.png" alt="Metabase dashboard with 5,875 new arrivals in November 2026, a Dadaab queue of 151,212 in October, 530 resettled in 2026 to October and 17,486 returned home in 2025, registrations each month of 2026, what changed the register each month, asylum claims waiting for a decision, asylum applications and decisions, returns each year, resettlement, refugees hosted by Kenya, Uganda and Ethiopia, and registrations by origin">
</figure>

<figure>
  <img src="/assets/img/kenya-refugees/dashboard-checks.png" alt="Metabase dashboard with a table of checks by type showing how many passed and how many needed an explanation, and a table of the 96 checks that needed an explanation with the expected and actual figures">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [population_yearly.csv](/assets/data/kenya-refugees/population_yearly.csv) | 57 | Refugees, asylum seekers and others in need of protection in Kenya at the end of each year from 1970 and at mid-2026, with asylum seekers' share and the change on a year earlier |
| [population_by_origin.csv](/assets/data/kenya-refugees/population_by_origin.csv) | 418 | Refugees and asylum seekers in Kenya by country of origin and year |
| [sites_yearly.csv](/assets/data/kenya-refugees/sites_yearly.csv) | 289 | People in each camp, settlement and town by year from the HDX location file, with children and asylum seekers |
| [operations.csv](/assets/data/kenya-refugees/operations.csv) | 54 | Registered refugees and asylum seekers in each operation and location at the end of 2022 to 2025 and at the end of each month from July to November 2026 |
| [origin_location.csv](/assets/data/kenya-refugees/origin_location.csv) | 50 | Registered refugees and asylum seekers by origin and location on 30 November 2026 |
| [monthly_flows.csv](/assets/data/kenya-refugees/monthly_flows.csv) | 5 | The register at the end of each month from July to November 2026, with registrations by reason, reactivations, closures and resettlement |
| [registrations_2026.csv](/assets/data/kenya-refugees/registrations_2026.csv) | 360 | People registered each month of 2026 by operation and origin, from the October package |
| [asylum_backlog.csv](/assets/data/kenya-refugees/asylum_backlog.csv) | 40 | Asylum claims waiting at the start and end of each month from January to October 2026 by operation, with applications, decisions and other additions |
| [asylum_decisions.csv](/assets/data/kenya-refugees/asylum_decisions.csv) | 27 | Asylum applications and decisions in Kenya each year, with the recognition rate |
| [solutions.csv](/assets/data/kenya-refugees/solutions.csv) | 201 | Returns by origin and year from the API, and assisted returns and resettlement from the November package |
| [host_countries.csv](/assets/data/kenya-refugees/host_countries.csv) | 259 | Refugees, asylum seekers and others in need of protection hosted by Kenya and nine neighbours each year, with each country's rank |
| [counties.csv](/assets/data/kenya-refugees/counties.csv) | 3 | Registered refugees and asylum seekers and households in Garissa, Turkana and Nairobi on 30 November 2026 against the 2019 census |
| [origin_profile.csv](/assets/data/kenya-refugees/origin_profile.csv) | 20 | Households, children, unaccompanied children and female-headed households by origin for refugees and asylum seekers on 30 November 2026 |
| [age_sex.csv](/assets/data/kenya-refugees/age_sex.csv) | 1,195 | Women and men by age band, origin and year |
| [checks.csv](/assets/data/kenya-refugees/checks.csv) | 3,535 | Every check with the expected and actual figures, its status and, where it didn't match, the cause |
