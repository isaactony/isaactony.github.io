---
title: A month of cash aid in northern Kenya buys less than a week of food
summary: Kenya's Hunger Safety Net Programme pays about 133,800 households KSh 2,700 a month. I priced a standard food basket in its eight counties from WFP market data and found that one payment covers five to seven days of food for a family of six. The amount hasn't changed since 2016, and some months are paid almost five months late.
topic: Humanitarian
short: WFP market prices, a rebuilt food basket and official payment dates for eight counties, scheduled in Airflow, modelled in dbt on DuckDB and shown in Streamlit.
featured: 1
skill: Scheduled pipelines and validation
built: A monthly Airflow pipeline that prices a food basket from 149 markets, tested against 21 published figures and typically within 5% of them.
date: 2026-12-23
tools: Python, Airflow, DuckDB, dbt, Streamlit
image: /assets/img/kenya-cash-value/days_of_food.png
repo: https://github.com/isaactony/kenya-cash-value
---

The Hunger Safety Net Programme is Kenya's main cash support for families in the dry north. It pays about 133,800 households in Turkana, Marsabit, Wajir, Mandera, Garissa, Isiolo, Samburu and Tana River, and each one is due KSh 2,700 a month. I wanted to know what that money buys at the prices those families face, and whether it still buys it by the time it arrives.

In June 2026 one monthly payment covered 19% of a month's food in the median county, which is a little under six days. It went furthest in Samburu, at 6.7 days, and least far in Mandera, at 4.7. The programme was never meant to pay for all of a family's food, so falling short of a full month isn't a failure in itself. The question is whether the gap is the size anyone intended, and the history of the payment suggests that it isn't.

<figure>
  <img src="/assets/img/kenya-cash-value/days_of_food.png" alt="Bar chart of the days of food one KSh 2,700 payment buys for a family of six in June 2026. Mandera 4.7, Turkana 5.1, Garissa 5.4, Wajir 5.6, Isiolo 6.1, Tana River 6.2, Marsabit 6.2 and Samburu 6.7">
</figure>

## The amount stopped moving in 2016

When the programme began, the payment was set at 75% of the value of a World Food Programme ration at 2006 prices. In its second phase it was supposed to be raised every July to keep up with inflation, and for a few years it was. It went from KSh 2,300 in 2013/14 to 2,550 and then to 2,700 in July 2016. The government's statement of September 2025 still gives KSh 2,700.

Consumer prices rose by 68% between 2016 and 2025. Had the payment followed them it would have been about KSh 4,530 in 2025. Instead, the KSh 2,700 paid today is worth what KSh 1,609 was worth in 2016, a loss of 40%.

<figure>
  <img src="/assets/img/kenya-cash-value/real_value.png" alt="Line chart from 2016 to 2025. The payment stays at KSh 2,700, the amount it would be if raised with inflation climbs to KSh 4,530, and its value in 2016 shillings falls to KSh 1,609">
</figure>

Restoring the lost increases would help, but it wouldn't close the gap. At KSh 4,530 the payment would cover 32% of the food basket in the median county. Covering half of it would take about KSh 7,000.

<figure>
  <img src="/assets/img/kenya-cash-value/what_it_would_take.png" alt="Bar chart against a median food basket of KSh 14,068. The payment today covers 19%, the payment if raised with inflation 32%, and half the basket is KSh 7,034">
</figure>

## When the money arrives

I put together a record of payments from statements by the National Drought Management Authority, which runs the programme, and from news reports of them. Four announcements between January and December 2026 say which months they covered, and together they account for every month from September 2025 to August 2026.

On average the money for a month was announced 77 days after that month ended. The payments for February to June 2026 came together in the middle of July, and the ones for July and August were reported on 22 December, which is 144 days after the end of July. The programme's own schedule was a payment every two months, so some waiting is built in, but not this much. The independent evaluation of the programme puts the delays down to late releases of money from the Treasury.

<figure>
  <img src="/assets/img/kenya-cash-value/payment_timeline.png" alt="Timeline of twelve monthly payments from September 2025 to August 2026 with the days between the end of each month and the announcement of its payment, ranging from 13 days for June 2026 to 144 days for July 2026">
</figure>

I expected the late payments to have lost value while families waited, and they mostly didn't. The median food basket fell from about KSh 16,200 in December 2023 to KSh 14,100 in June 2026, so a payment that came late usually bought about as much as it would have on time. What the delay does is leave a family without the money for months. I found no announced payment at all between 19 February and 13 July 2026, and none between then and late December.

These are the dates payments were announced, not the dates families collected them. There are details the averages hide too. Mandera, for example, was paid for February 2026 in the February announcement, ahead of the other counties.

## Rebuilding the food basket

The Kenya Cash Working Group defines a minimum food basket for a family of six, made up of maize flour, rice, beans, cowpeas, vegetable oil, milk, leafy vegetables, salt and sugar. REACH publishes its cost for each county in quarterly factsheets. I had three of those, which was too few to follow the cost over time. The same quarterly market surveys also appear, market by market, in the food price file WFP publishes on the Humanitarian Data Exchange, so I rebuilt the basket from there. That gave 5,169 prices from 149 markets and a basket cost for 75 county and quarter combinations.

The three factsheets then became the test. Across 21 county baskets my version is 0.1% higher on average, and the typical difference is 4.4% in one direction or the other. The largest is 11.6%, in Isiolo in March 2026, where it moves the answer by less than a day of food.

<figure>
  <img src="/assets/img/kenya-cash-value/validation.png" alt="Scatter plot of 21 published food baskets against the rebuilt ones, with the points lying close to the line that marks a perfect match">
</figure>

Not every item was priced in every round. Beans were missing from the December 2024 survey, for instance. The model fills a gap with the median of the other counties when at least three have a price, and otherwise with the county's own rounds before and after. Each price records where it came from, and estimates make up 4.4% of the basket's cost on average. Markets inside the refugee camps are left out because they are surveyed separately.

{% raw %}
```sql
select county, round_month, item,
    case when seen is not null then 'surveyed'
         when counties >= 3 then 'other counties'
         when prev is not null and next is not null then 'between rounds'
         when coalesce(prev, next) is not null then 'nearest round' end as price_from,
    case when seen is not null then seen
         when counties >= 3 then others
         when prev is not null and next is not null
             then prev + (next - prev) * date_diff('day', prev_month, round_month)
                                       / date_diff('day', prev_month, next_month)
         else coalesce(prev, next) end as price_kes
from joined
```
{% endraw %}

## Keeping it up to date

An Airflow pipeline is set to refresh the study each month. It downloads the WFP prices and the World Bank's inflation series, checks each file before it replaces the last good copy, loads them into DuckDB and runs dbt. One of the dbt tests compares the rebuilt basket with the published factsheets and fails if any county drifts more than 15% away, and nothing reaches the app unless every test passes. The payment dates are kept in a small seed file with a link to the source of each one, because they come from press statements and need a person to read them.

## The app

The Streamlit app shows what a payment buys in each county over time, and has a tab where you can set a different payment or household size and see how many days of food it would cover.

<figure>
  <img src="/assets/img/kenya-cash-value/app_own.png" alt="Set your own payment tab of the app, with sliders for the monthly payment and household size above a bar chart of the days of food covered in each county">
</figure>

<figure>
  <img src="/assets/img/kenya-cash-value/app_arrived.png" alt="When it arrived tab of the app, with the timeline of monthly payments above a table of each announcement, its amount, the number of households and a link to the source">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [basket.csv](/assets/data/kenya-cash-value/basket.csv) | 75 | Cost of a month of food by county and quarter, the share one payment covers and the days of food it buys |
| [item_prices.csv](/assets/data/kenya-cash-value/item_prices.csv) | 675 | The price of each basket item by county and quarter, and whether it was surveyed or estimated |
| [payments.csv](/assets/data/kenya-cash-value/payments.csv) | 6 | Announced payments with amounts, households and sources |
| [payment_delay.csv](/assets/data/kenya-cash-value/payment_delay.csv) | 12 | Each month from September 2025 to August 2026 and how long its payment took |
| [real_value.csv](/assets/data/kenya-cash-value/real_value.csv) | 10 | The payment against consumer prices, 2016 to 2025 |
| [validation.csv](/assets/data/kenya-cash-value/validation.csv) | 22 | Published food baskets beside the rebuilt ones |
| [checks.csv](/assets/data/kenya-cash-value/checks.csv) | 7 | What was checked and what it found |

Food prices are from [WFP on the Humanitarian Data Exchange](https://data.humdata.org/dataset/wfp-food-prices-for-kenya), CC BY-IGO. The basket and published costs are from the Kenya Cash Working Group and [REACH](https://repository.impact-initiatives.org/document/impact/bc09d755/REACH_KEN_Factsheet_JMMI-Q1-ASAL-Counties_March-2026.pdf). Inflation is the [World Bank's consumer price index](https://data.worldbank.org/indicator/FP.CPI.TOTL?locations=KE), CC BY 4.0. The history of the payment is from Oxford Policy Management's evaluations of the programme's [second](https://www.opml.co.uk/files/Publications/a0013-evaluation-kenya-hunger-safety-net-programme/operational-monitoring-synthesis-report.pdf) and [third](https://www.opml.co.uk/sites/default/files/2025-09/gefa-evaluation-hsnp3-operational-monitoring-synthesis-report.pdf) phases, and the current amount from the [National Drought Management Authority](https://ndma.go.ke/statement-on-disbursement-of-cash-transfers-to-households-in-8-arid-counties/).
