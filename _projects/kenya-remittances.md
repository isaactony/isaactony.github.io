---
title: Kenya's remittances stopped growing in 2026
summary: Seven years of Central Bank of Kenya remittance data by sending country, rebuilt and reconciled in dbt. The twelve months to September 2026 were the first to fall, and two countries explain why.
date: 2026-10-30
tools: Python, Postgres, dbt, Metabase
image: /assets/img/kenya-remittances/remittances-by-month-usd.png
---

For seven years, money sent home by Kenyans abroad only went one way. It grew from about three billion dollars in 2020 to just over five billion in 2025, which makes it one of the largest sources of foreign currency the country has. Then, in the twelve months to September 2026, it slipped.

<figure>
  <img src="/assets/img/kenya-remittances/remittances-by-month-usd.png" alt="Remittances by month, USD, February 2019 to September 2026">
</figure>

The drop is small, $5.03 billion against $5.08 billion the year before, about 1%. But the Central Bank's country-level file starts in February 2019, and May 2026 was the first month in it where the rolling twelve-month total came in below the year before. It has stayed below every month since, and the reason turned out to be more interesting than the headline.

<figure>
  <img src="/assets/img/kenya-remittances/twelve-months-to-september.png" alt="The twelve months to September 2026, $5.0 billion, down 0.95% on the year before" style="max-width: 360px">
</figure>

I built this from the Central Bank's own monthly files, with a Postgres warehouse, dbt for the modelling and testing, and Metabase for the dashboards. The first half of this article is what the data says. The second half is how I got it into a state I'd trust, because the source files needed more work than I expected.

## Two countries explain the drop

When I lined up every sending country's last twelve months against the twelve before, 32 of the 39 lines in the data were up. The total fell because two of the seven that went down did so by a lot.

<figure>
  <img src="/assets/img/kenya-remittances/biggest-changes.png" alt="Biggest changes on the year before, USD millions">
</figure>

The United States sent $267 million less, and Saudi Arabia $180 million less. Everything else together added about $400 million, which is why the national total only dipped. The US matters most because it is half of everything Kenya receives, 49% in the last twelve months.

### The United States

The US decline has a clear starting point. Through 2025 the monthly figure sat between $200 and $250 million. From January 2026 it fell, with April, May and June the three weakest months since early 2024.

<figure>
  <img src="/assets/img/kenya-remittances/united-states-monthly.png" alt="United States, monthly USD, January 2024 to September 2026">
</figure>

January 2026 is also when a new US federal tax on remittances came in, 1% on transfers sent abroad. I wouldn't put the drop down to the tax alone, though. It only applies to transfers paid for in cash, money orders or cashier's cheques, and most of the diaspora sends from a bank account or a card through an app, which the tax doesn't touch. The timing lines up, but a 10% fall needs a bigger explanation than a 1% charge on part of the flow. Stricter US immigration enforcement over the same period is the other obvious candidate, and that is a question for data I don't have.

### Saudi Arabia

Saudi Arabia looks completely different. It doesn't decline, it drops in a single month and stays there.

<figure>
  <img src="/assets/img/kenya-remittances/saudi-arabia-and-uae-monthly.png" alt="Saudi Arabia and UAE, monthly USD, since January 2023">
</figure>

Remittances from Saudi Arabia ran at around $30 million a month until July 2025, then fell to $16 million in August and have drifted lower since. A real change in behaviour doesn't usually look like a step. A step like this more often means something changed in the reporting, such as a money transfer company being reclassified or flows being routed through a different country. It's worth noticing that the United Arab Emirates, the other big Gulf sender, rose over the same period, so some of the money may simply be recorded under a different country. I'd raise it with the Central Bank before reading anything into it.

## The shilling changes what families get, not what gets sent

The question I most wanted to answer was whether the exchange rate changes how much people send. The shilling went through a dramatic stretch in this period. It slid from about 100 to the dollar in 2019 to almost 160 in January 2024, then recovered to around 130 within a few months and has barely moved since.

<figure>
  <img src="/assets/img/kenya-remittances/kes-per-usd-monthly.png" alt="KES per USD, monthly average of CBK indicative rates">
</figure>

If senders reacted to the rate, you'd expect more dollars when the shilling was weak, because each dollar went further at home, and fewer when it strengthened. The scatter below puts every month on one chart, with the year-on-year change in the exchange rate along the bottom and the year-on-year change in dollar remittances up the side.

<figure>
  <img src="/assets/img/kenya-remittances/exchange-rate-vs-growth.png" alt="Exchange rate change against remittance growth, year on year, one point per month">
</figure>

There's no pattern. The correlation across 80 months is −0.09, as close to nothing as real data gets. People seem to send what they planned to send in dollars, whatever the rate is doing.

What the rate does change is what arrives. Measured in shillings, remittances jumped while the currency was falling and stalled once it recovered.

<figure>
  <img src="/assets/img/kenya-remittances/usd-and-kes-monthly.png" alt="Remittances in USD and in KES, monthly">
</figure>

The yearly figures make the gap plain. 2025 brought in 1.9% more dollars than 2024, but 2.2% fewer shillings, because the average rate fell from 134.8 to 129.3. For a family in Kakamega or Kisii counting school fees in shillings, 2025 was a worse year than 2024, even though their relative abroad sent more.

<figure>
  <img src="/assets/img/kenya-remittances/by-year.png" alt="Remittances by year, in USD and KES, with the average rate">
</figure>

## Where the growth is coming from

The US is so large that it hides everything else on a normal chart, so I indexed each corridor to its own 2020 average. A value of 200 means a corridor now sends twice what it did in 2020.

<figure>
  <img src="/assets/img/kenya-remittances/corridor-index.png" alt="Quarterly remittances by corridor, 2020 average = 100">
</figure>

Australia and New Zealand lead by a distance, at close to five times their 2020 level by the third quarter of 2026. Canada is at about four times, and East Africa, mostly Tanzania and Uganda, at about three. The United Kingdom and the rest of Europe have roughly doubled. The United States and the Gulf, the two biggest corridors, are the slowest growers on the chart.

The table puts numbers on it. Australia has gone from 2.2% of all remittances in Kenya's first twelve months of data to 5.5% now, and Canada from 1.8% to 3.7%.

<figure>
  <img src="/assets/img/kenya-remittances/sending-countries.png" alt="Sending countries, twelve months to September 2026 against the twelve before and against 2019">
</figure>

The surprise is that Kenya has become more dependent on the US over the period, not less. Its share rose from 46.1% to 49.1%, because US remittances more than doubled, from $1.30 billion in the first twelve months of data to $2.74 billion in the twelve to September 2025, before this year's fall. The fast-growing corridors are still small, so a 10% drop from the US outweighs a 20% rise from Australia several times over.

<figure>
  <img src="/assets/img/kenya-remittances/by-country-last-12-months.png" alt="Remittances by country, October 2025 to September 2026">
</figure>

## December is losing its pull

Every region sends more in December than in an average month and less in February. To compare regions of very different sizes, I divided each month by the average month of the same year, so 1.00 is an ordinary month and 1.15 means 15% above it.

<figure>
  <img src="/assets/img/kenya-remittances/month-index-by-region.png" alt="Month index by region, 2020 to 2025, where 1.00 is an average month">
</figure>

December is the peak everywhere, from 1.09 in the Americas and Europe to 1.15 in Australia and Oceania. February is the low point for every region except Africa, which instead dips sharply in April, to 0.83. July runs above average almost everywhere too.

What I didn't expect was the trend inside December itself. In 2020, December brought in 16% more than an average month. By 2025 that had shrunk to 4%.

<figure>
  <img src="/assets/img/kenya-remittances/december-index.png" alt="December against the year's average month, 2020 to 2025">
</figure>

The chart of each year's months shows why. The months are converging. In 2020 the best month of the year brought in 1.44 times as much as the worst, and by 2025 that was down to 1.15, with a single bump in 2023.

<figure>
  <img src="/assets/img/kenya-remittances/calendar-month-by-year.png" alt="Remittances by calendar month, one line per year, 2020 to 2025">
</figure>

My guess is that remittances are becoming regular support rather than holiday gifts. More of the money pays for things like rent, school fees and loans every month, which spreads it more evenly across the year. I can't prove that from these files, but it's what I'd look at next, perhaps with the Central Bank's household remittances survey.

## How it's built

Everything above comes from two public sources, a warehouse I can rebuild from scratch in a few minutes, and tests that have to pass before any of it reaches a dashboard.

| Layer | What it does |
| --- | --- |
| Sources | CBK's remittances-by-country workbook and CBK's daily exchange rates |
| Loading | Python, into a Postgres 16 warehouse in Docker, exactly as the files arrive |
| Modelling | dbt: staging, intermediate and mart models, with tests |
| Dashboards | Metabase, defined in a YAML file and deployed through its API |

<figure class="wide bordered">
  <img src="/assets/img/kenya-remittances/dashboard-overview.png" alt="The remittances overview dashboard in Metabase">
  <figcaption>The overview dashboard in Metabase.</figcaption>
</figure>

### The remittances workbook

The Central Bank publishes remittances as an Excel sheet built for people to read, not for software. Years sit in merged cells above the months, countries are indented under their region with leading spaces, regional subtotals are mixed in with the countries, and there's a source note at the bottom with a stray number below it.

I decided not to clean any of that in Python. The loader stores the sheet one row per non-empty cell, 4,668 of them, with the row, the column and the text. All the interpretation then happens in dbt, where it is version-controlled and tested. For example, this is how each column finds its month, by taking the nearest year to its left and reading only the first three letters of the month, because the sheet spells it as both "Jun" and "June":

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

Rows are classified the same way. No indent means a region heading, "Total" means a subtotal, an indented line is a country, and anything below the source note is ignored. A seed file maps each country line to a clean name, an ISO code and a corridor, and a test fails the build if the Central Bank ever adds a country the seed doesn't know about.

### The exchange rate gap

The exchange rates were harder than I expected. The Central Bank's downloadable history of daily rates stops on 4 January 2024, and the monthly files are older still. The page that shows today's rate doesn't offer anything after that date either.

I ended up using Frankfurter, an open-source exchange rate service that republishes the Central Bank's own daily rates up to today. Because both sources cover 2019 to early 2024, I could check one against the other before trusting it. Of the 9,935 currency-days both publish, 9,924 match exactly and another seven are within 0.1%. The four disagreements are listed in the data checks below rather than quietly averaged away.

### The tests

The build runs 47 steps and 46 pass. The one warning is the four exchange rate disagreements, which I want to see on every build. The checks I care most about are reconciliations against the Central Bank's own numbers:

| Check | Cases checked | Failed |
| --- | ---: | ---: |
| Countries add up to CBK's regional subtotals | 552 region-months | 0 |
| Regions add up to CBK's grand total | 92 months | 0 |
| Every month appears exactly once, with no gaps | 92 months | 0 |
| The two exchange rate sources agree within 0.1% | 9,935 currency-days | 4 |

If any of the first three fails, the parsing has gone wrong somewhere and nothing should be trusted, so they stop the build.

## What the source files got wrong

Official data isn't clean data. Rather than fix problems silently in the code, the pipeline lists every one it works around, and a dashboard shows them alongside the reconciliation results.

<figure class="wide bordered">
  <img src="/assets/img/kenya-remittances/dashboard-data-checks.png" alt="The data checks dashboard in Metabase, with the reconciliation checks and the problems found in the source files">
  <figcaption>The data checks dashboard.</figcaption>
</figure>

The Central Bank's exchange rate file had the most:

- an embedded header row at line 243, followed by a row with a date and no rates
- a rate for the Australian dollar dated 22 January 2038, sitting between rows for 22 January 2018
- 12 rows with dates written day-first, like 11/10/2016, while every other row uses 2016-10-11
- 591 duplicate rows
- two currencies spelt two ways, "KES / USHS" and "KES/USHS", and "SINGAPORE $" and "SINGAPORE DOLLAR"

The remittances workbook prints Saudi Arabia as "Saudia Arabia" and spells month names both short and long. The Frankfurter series is missing one Australian dollar rate, on 10 September 2019, a day the other seven currencies have.

The 2038 date is a good example of why I'd rather flag than fix. It is almost certainly a typing slip for 2018, but correcting it in code would be a guess that nobody downstream could see. Excluding it and listing it costs nothing, because it falls outside the 2019 to 2026 window anyway.

## What this can and can't tell you

The data is monthly totals by country, as the Central Bank compiles them from banks and money transfer companies. It says nothing about who sends, how, or what the money pays for. So the explanations here for the US fall, the Saudi step and the flattening December are things the data is consistent with, not things it proves.

The country a remittance is recorded under is also the country the transfer company reports, which isn't always where the sender lives. That matters most for the Gulf, where the Saudi drop and the UAE rise could partly be the same money recorded differently.

If I take this further, the next steps are:

- adding the Central Bank's longer regional series, which goes back to 2004, to see whether any earlier year had a fall like this one
- tracking the US corridor month by month through 2026, to see whether the drop levels off
- an email alert in Metabase when the twelve-month total changes direction
- linking the household remittances survey, to test the idea that the money is becoming regular support

## Data

All the data behind this article can be downloaded as CSV. Amounts are in US dollars or Kenyan shillings as the column name says, exchange rates are shillings per unit of the foreign currency, and growth and share columns are fractions, so 0.491 means 49.1%.

| File | Rows | What it holds |
| --- | ---: | --- |
| [remittances_by_country_month.csv](/assets/data/kenya-remittances/remittances_by_country_month.csv) | 3,588 | One row per sending country and month, February 2019 to September 2026, in USD and KES, with region and corridor |
| [remittances_monthly_total.csv](/assets/data/kenya-remittances/remittances_monthly_total.csv) | 92 | The national total by month, with year-on-year changes and rolling twelve-month totals |
| [country_growth.csv](/assets/data/kenya-remittances/country_growth.csv) | 39 | Each sending country's last twelve months against the twelve before and the first twelve in the data, with shares |
| [fx_monthly.csv](/assets/data/kenya-remittances/fx_monthly.csv) | 744 | Monthly average and month-end CBK rates for eight currencies, with the number of trading days |
| [seasonality_index.csv](/assets/data/kenya-remittances/seasonality_index.csv) | 72 | The month index by region, 2020 to 2025, where 1.00 is an average month |
| [source_checks.csv](/assets/data/kenya-remittances/source_checks.csv) | 4 | The reconciliation checks against the Central Bank's own totals |
| [data_quality_issues.csv](/assets/data/kenya-remittances/data_quality_issues.csv) | 13 | Every problem found in the source files and how it was handled |

Rows with `is_residual` set to true are the Central Bank's "other" lines, such as "Other Africa", which cover countries it does not list by name. The numbers are the Central Bank of Kenya's, and any reuse should credit it.

## Sources

- [Central Bank of Kenya, diaspora remittances](https://www.centralbank.go.ke/diaspora-remittances/), the remittances-by-country workbook
- [Central Bank of Kenya, forex rates](https://www.centralbank.go.ke/rates/forex-exchange-rates/), the historical daily rates file
- [Frankfurter, Central Bank of Kenya provider](https://frankfurter.dev/providers/cbk/), CBK daily rates from 2024 onwards
- [Central Bank of Kenya, 2025 Remittances Household Survey Report](https://www.centralbank.go.ke/wp-content/uploads/2026/06/2025-Remittances-Household-Survey-Report.pdf)
- [CBH, the excise tax on remittance transfers](https://www.cbh.com/insights/articles/excise-tax-on-remittance-transfers-irc-section-4475-explained/) and [Bright!Tax, the US remittance tax](https://brighttax.com/blog/remittance-tax/)

Built with Python, Postgres 16, dbt-core 1.12 and Metabase 0.63, open-source edition.
