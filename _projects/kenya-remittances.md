---
title: Kenya's remittances stopped growing in 2026
summary: I rebuilt the Central Bank of Kenya's remittances-by-country data in a database and found the first year-on-year fall since the series began, almost all of it from the United States and Saudi Arabia.
topic: Finance
short: The Central Bank's remittances by country rebuilt in a database.
date: 2026-10-30
tools: Python, Postgres, dbt, Metabase
image: /assets/img/kenya-remittances/remittances-by-month-usd.png
---

For as long as the Central Bank of Kenya has published remittances by sending country, the money Kenyans abroad send home has gone in one direction. It grew from about three billion dollars in 2020 to just over five billion in 2025, which makes it one of the country's largest sources of foreign currency. In the twelve months to September 2026 it slipped, from $5.08 billion to $5.03 billion.

<figure>
  <img src="/assets/img/kenya-remittances/remittances-by-month-usd.png" alt="Remittances by month, USD, February 2019 to September 2026">
</figure>

A 1% fall isn't dramatic on its own. What caught my attention was that May 2026 was the first month in the series, which starts in February 2019, where the rolling twelve-month total came in below the year before, and it has stayed below every month since. I wanted to know why, so I loaded the Central Bank's monthly files into a Postgres warehouse, modelled and tested them with dbt and built dashboards in Metabase. The first part of this article is what I found, and the second is how I got the data into a state I was willing to trust, which took more work than I expected.

## The United States and Saudi Arabia

When I compared each sending country's last twelve months with the twelve before, 32 of the 39 lines in the data had gone up. The total fell because two of the seven that went down fell a long way.

<figure>
  <img src="/assets/img/kenya-remittances/biggest-changes.png" alt="Biggest changes on the year before, USD millions">
</figure>

The United States sent $267 million less and Saudi Arabia $180 million less. Everything else together added about $400 million, which is why the national total only dipped. The US matters most because it accounts for half of everything Kenya receives, 49% over the last twelve months.

The US decline has a clear starting point. Through 2025 the monthly figure sat between $200 million and $250 million, and from January 2026 it started falling, with April, May and June the three weakest months since early 2024.

<figure>
  <img src="/assets/img/kenya-remittances/united-states-monthly.png" alt="United States, monthly USD, January 2024 to September 2026">
</figure>

January 2026 is also when the new US federal tax on remittances came in, a 1% charge on transfers sent abroad. I don't think the tax explains the drop by itself. It only applies to transfers paid for in cash, money orders or cashier's cheques, and most of the diaspora sends money from a bank account or a card through an app, which the tax doesn't touch. The timing fits, but a 10% fall needs a bigger cause than a 1% charge on part of the flow. Stricter immigration enforcement in the US over the same period is the other obvious candidate, and that is a question for data I don't have.

Saudi Arabia looks completely different. Instead of a gradual decline, remittances dropped in a single month and stayed down.

<figure>
  <img src="/assets/img/kenya-remittances/saudi-arabia-and-uae-monthly.png" alt="Saudi Arabia and UAE, monthly USD, since January 2023">
</figure>

They ran at around $30 million a month until July 2025, fell to $16 million in August and have drifted lower since. A genuine change in how people behave rarely looks like a step, and a step like this more often means something changed in the reporting, such as a money transfer company being reclassified or flows being routed through another country. Over the same period the United Arab Emirates, the other large Gulf sender, went up, so some of the money may simply be recorded under a different country now. I would raise it with the Central Bank before reading anything into it.

## The exchange rate

The question I most wanted to answer was whether the exchange rate affects how much people send. The shilling had an eventful few years. It slid from about 100 to the dollar in 2019 to almost 160 in January 2024, recovered to around 130 within a few months and has barely moved since.

<figure>
  <img src="/assets/img/kenya-remittances/kes-per-usd-monthly.png" alt="KES per USD, monthly average of CBK indicative rates">
</figure>

If senders reacted to the rate, you would expect more dollars to come in while the shilling was weak, because each dollar went further at home, and fewer once it strengthened. The scatter below puts every month on one chart, with the year-on-year change in the exchange rate along the bottom and the year-on-year change in dollar remittances up the side.

<figure>
  <img src="/assets/img/kenya-remittances/exchange-rate-vs-growth.png" alt="Exchange rate change against remittance growth, year on year, one point per month">
</figure>

I couldn't find any relationship. The correlation across 80 months is −0.09, which is about as close to nothing as real data gets, so it seems people send what they had planned to send in dollars whatever the rate is doing.

Where the rate does matter is in what arrives. Measured in shillings, remittances jumped while the currency was falling and stalled once it recovered.

<figure>
  <img src="/assets/img/kenya-remittances/usd-and-kes-monthly.png" alt="Remittances in USD and in KES, monthly">
</figure>

The yearly figures show the gap clearly. In 2025 Kenya received 1.9% more dollars than in 2024 but 2.2% fewer shillings, because the average rate fell from 134.8 to 129.3. For a family in Kakamega or Kisii paying school fees in shillings, 2025 was a worse year than 2024 even though their relative abroad sent more.

<figure>
  <img src="/assets/img/kenya-remittances/by-year.png" alt="Remittances by year, in USD and KES, with the average rate">
</figure>

## Where the growth is

The US is so large that it flattens every other country on an ordinary chart, so I indexed each corridor to its own 2020 average. A value of 200 means a corridor now sends twice what it did in 2020.

<figure>
  <img src="/assets/img/kenya-remittances/corridor-index.png" alt="Quarterly remittances by corridor, 2020 average = 100">
</figure>

Australia and New Zealand are well ahead of everyone else, at close to five times their 2020 level by the third quarter of 2026. Canada is at about four times, and East Africa, which is mostly Tanzania and Uganda, at about three. The United Kingdom and the rest of Europe have roughly doubled, while the United States and the Gulf, the two biggest corridors, have grown the slowest. In share terms, Australia has gone from 2.2% of everything Kenya received in the first twelve months of data to 5.5% now, and Canada from 1.8% to 3.7%.

<figure>
  <img src="/assets/img/kenya-remittances/sending-countries.png" alt="Sending countries, twelve months to September 2026 against the twelve before and against 2019">
</figure>

What I didn't expect was that Kenya has become more dependent on the US over the period rather than less. The US share rose from 46.1% to 49.1%, because US remittances more than doubled, from $1.30 billion in the first twelve months of data to $2.74 billion in the twelve months to September 2025, before this year's fall. The fast-growing corridors are still small, so a 10% drop from the US outweighs a 20% rise from Australia several times over.

## December

Every region sends more in December than in an average month and less in February. To compare regions of very different sizes, I divided each month by the average month of the same year, so 1.00 is an ordinary month and 1.15 is 15% above it.

<figure>
  <img src="/assets/img/kenya-remittances/month-index-by-region.png" alt="Month index by region, 2020 to 2025, where 1.00 is an average month">
</figure>

December is the peak everywhere, from 1.09 in the Americas and Europe to 1.15 in Australia and Oceania. February is the low point for every region except Africa, which dips sharply in April instead, to 0.83, and July runs above average almost everywhere.

The more interesting trend is inside December itself. In 2020 December brought in 16% more than an average month, and by 2025 that had shrunk to 4%.

<figure>
  <img src="/assets/img/kenya-remittances/december-index.png" alt="December against the year's average month, 2020 to 2025">
</figure>

Plotting each year's months on top of each other shows the months converging. In 2020 the best month of the year brought in 1.44 times as much as the worst, and by 2025 that ratio was down to 1.15, with a single bump in 2023.

<figure>
  <img src="/assets/img/kenya-remittances/calendar-month-by-year.png" alt="Remittances by calendar month, one line per year, 2020 to 2025">
</figure>

My guess is that remittances are turning into regular support rather than holiday gifts, with more of the money going on rent, school fees and loan repayments every month. I can't prove that from these files, but the Central Bank's household remittances survey would be a good place to test it.

## How I built it

Everything here comes from two public sources, the Central Bank's remittances-by-country workbook and its daily exchange rates. A Python loader puts them into a Postgres 16 warehouse in Docker exactly as they arrive, dbt turns them into tested models, and the Metabase dashboards are defined in a YAML file and deployed through the Metabase API. The whole warehouse can be rebuilt from scratch in a few minutes.

<figure class="wide bordered">
  <img src="/assets/img/kenya-remittances/dashboard-overview.png" alt="The remittances overview dashboard in Metabase">
  <figcaption>The overview dashboard in Metabase.</figcaption>
</figure>

The remittances workbook is an Excel sheet made for people to read rather than for software. Years sit in merged cells above the months, countries are indented under their region with leading spaces, regional subtotals are mixed in with the countries, and there is a source note at the bottom with a stray number underneath it. I decided not to clean any of that in Python. The loader stores the sheet as one row per non-empty cell, 4,668 of them, each with its row, column and text, and all of the interpretation happens in dbt, where it is version-controlled and tested. For example, each column finds its month by taking the nearest year to its left and reading only the first three letters of the month name, because the sheet spells June as both "Jun" and "June".

```sql
select
    m.column_number,
    make_date(y.year, m.month_number, 1) as month_start
from months m
join lateral (
    select year from years y
    where y.column_number <= m.column_number
    order by y.column_number desc
    limit 1
) y on true
```

Rows are classified in a similar way. A line with no indent is a region heading, a line starting with "Total" is a subtotal, an indented line is a country, and anything below the source note is ignored. A seed file maps each country line to a clean name, an ISO code and a corridor, and a test fails the build if the Central Bank ever adds a country the seed doesn't know about.

The exchange rates were harder. The Central Bank's downloadable history of daily rates stops on 4 January 2024, its monthly files are older still, and the page that shows today's rate has nothing after that date either. In the end I used Frankfurter, an open-source exchange rate service that republishes the Central Bank's own daily rates up to the present. Both sources cover 2019 to early 2024, so I could check one against the other before trusting it. Of the 9,935 currency-days they both publish, 9,924 match exactly and another seven are within 0.1%. The remaining four disagreements show up in the data checks rather than being quietly averaged away.

The build runs 47 steps and 46 of them pass. The one warning is those four exchange rate disagreements, which I want to see every time it runs. The checks I care about most are the reconciliations against the Central Bank's own totals.

| Check | Cases checked | Failed |
| --- | ---: | ---: |
| Countries add up to CBK's regional subtotals | 552 region-months | 0 |
| Regions add up to CBK's grand total | 92 months | 0 |
| Every month appears exactly once, with no gaps | 92 months | 0 |
| The two exchange rate sources agree within 0.1% | 9,935 currency-days | 4 |

If any of the first three failed, the parsing would have gone wrong somewhere and nothing downstream could be trusted, so those stop the build.

## Problems in the source files

I found a fair number of problems in the source files, and rather than fix them silently in code, the pipeline lists each one it works around and a dashboard shows them next to the reconciliation results.

<figure class="wide bordered">
  <img src="/assets/img/kenya-remittances/dashboard-data-checks.png" alt="The data checks dashboard in Metabase, with the reconciliation checks and the problems found in the source files">
  <figcaption>The data checks dashboard.</figcaption>
</figure>

The Central Bank's exchange rate file had the most. There is a header row embedded at line 243 followed by a row with a date and no rates, and an Australian dollar rate dated 22 January 2038 sitting between rows for 22 January 2018. Twelve rows have their dates written day-first, like 11/10/2016, while every other row uses 2016-10-11. There are 591 duplicate rows, and two currencies are spelt two different ways, "KES / USHS" and "KES/USHS", and "SINGAPORE $" and "SINGAPORE DOLLAR". The remittances workbook prints Saudi Arabia as "Saudia Arabia" and spells month names both short and long, and the Frankfurter series is missing one Australian dollar rate, on 10 September 2019, a day the other seven currencies have.

The 2038 date shows why I would rather flag a problem than fix it. It is almost certainly a typing slip for 2018, but correcting it in code would be a guess that nobody downstream could see. Leaving it out and listing it costs nothing, since it falls outside the 2019 to 2026 window anyway.

The data is monthly totals by country, compiled by the Central Bank from banks and money transfer companies, and it says nothing about who sends money, how they send it or what it pays for. So my explanations for the US fall, the Saudi step and the flatter December are things the data is consistent with rather than things it proves. The country a remittance is recorded under is also the country the transfer company reports, which isn't always where the sender lives, and that matters most in the Gulf, where the Saudi drop and the UAE rise could partly be the same money recorded differently.

If I take this further, I'd like to add the Central Bank's longer regional series, which goes back to 2004, to see whether any earlier year had a fall like this one. I also want to keep following the US corridor through 2026 to see whether the drop levels off, and to bring in the household remittances survey to test the idea that the money is becoming regular support.

## Download the data

Everything behind this article is available as CSV. Amounts are in US dollars or Kenyan shillings as the column name says, exchange rates are shillings per unit of the foreign currency, and growth and share columns are fractions, so 0.491 means 49.1%.

| File | Rows | What it holds |
| --- | ---: | --- |
| [remittances_by_country_month.csv](/assets/data/kenya-remittances/remittances_by_country_month.csv) | 3,588 | One row per sending country and month, February 2019 to September 2026, in USD and KES, with region and corridor |
| [remittances_monthly_total.csv](/assets/data/kenya-remittances/remittances_monthly_total.csv) | 92 | The national total by month, with year-on-year changes and rolling twelve-month totals |
| [country_growth.csv](/assets/data/kenya-remittances/country_growth.csv) | 39 | Each sending country's last twelve months against the twelve before and the first twelve in the data, with shares |
| [fx_monthly.csv](/assets/data/kenya-remittances/fx_monthly.csv) | 744 | Monthly average and month-end CBK rates for eight currencies, with the number of trading days |
| [seasonality_index.csv](/assets/data/kenya-remittances/seasonality_index.csv) | 72 | The month index by region, 2020 to 2025, where 1.00 is an average month |
| [source_checks.csv](/assets/data/kenya-remittances/source_checks.csv) | 4 | The reconciliation checks against the Central Bank's own totals |
| [data_quality_issues.csv](/assets/data/kenya-remittances/data_quality_issues.csv) | 13 | Every problem found in the source files and how it was handled |

Rows with `is_residual` set to true are the Central Bank's catch-all lines, such as "Other Africa", which cover countries it doesn't list by name. The figures are the Central Bank of Kenya's, so please credit it if you reuse them.

The sources are the Central Bank of Kenya's [diaspora remittances](https://www.centralbank.go.ke/diaspora-remittances/) workbook and [historical exchange rates](https://www.centralbank.go.ke/rates/forex-exchange-rates/), [Frankfurter's Central Bank of Kenya provider](https://frankfurter.dev/providers/cbk/) for rates from 2024 onwards, and the Central Bank's [2025 Remittances Household Survey Report](https://www.centralbank.go.ke/wp-content/uploads/2026/06/2025-Remittances-Household-Survey-Report.pdf). For the US remittance tax I relied on explainers from [CBH](https://www.cbh.com/insights/articles/excise-tax-on-remittance-transfers-irc-section-4475-explained/) and [Bright!Tax](https://brighttax.com/blog/remittance-tax/).
