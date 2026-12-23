---
title: Airtel Money is gaining on M-Pesa, but M-Pesa is still adding more users
summary: I rebuilt almost eighteen years of the Communications Authority's quarterly statistics in a warehouse, including the operator figures that since 2022 only appear as labels on charts. M-Pesa's share of mobile money subscriptions has fallen from 97% to 89% since the end of 2023 and Airtel Money has grown fivefold, yet M-Pesa still took two in three of the new users. Money sent per M-Pesa user was flat in real terms for years and only rose after 2020.
topic: Telecom
short: Eighteen years of Communications Authority statistics, including figures read off charts.
featured: 4
skill: Document extraction and data quality
built: 66 regulator reports from 2008 to 2026 rebuilt as one dataset, including figures that only appear on charts. 687 checks, and the build fails on any new unexplained failure.
date: 2026-12-13
tools: Python, Postgres, dbt, Apple Vision OCR, Metabase
image: /assets/img/kenya-telecom-market/money_share_eras.png
repo: https://github.com/isaactony/kenya-telecom-market
---

Every quarter the Communications Authority of Kenya publishes a sector statistics report with subscriptions, traffic, mobile money and market shares for Safaricom, Airtel and the smaller operators. Taken one at a time they are easy to read. Taken together they are the longest public record of how Kenyans use phones and mobile money, and I wanted to use them to answer three questions that come up whenever anyone talks about fintech in Kenya. How dominant is M-Pesa still? How fast is Airtel Money catching up? And is the money people send each other growing in real terms, or only in shillings?

I downloaded all 66 reports on the Authority's [statistics page](https://www.ca.go.ke/statistics), from the quarter to December 2008 up to the quarter to June 2026, and rebuilt them as one dataset. That turned out to be most of the work, because the reports change shape over the years and in 2022 stop printing the operator figures as numbers at all.

<figure>
  <img src="/assets/img/kenya-telecom-market/money_share_eras.png" alt="Line chart of M-Pesa and Airtel Money shares of mobile money subscriptions from 2013 to 2026, with shaded bands for the four ways subscriptions were counted, ending at 88.8% for M-Pesa and 11.1% for Airtel Money">
</figure>

## Where the numbers come from

Up to 2021 each report has text tables with subscriptions for every operator and a mobile money table with subscriptions, agents and the value of transfers for every provider. I pulled these out with `pdftotext`, keeping the page and line of every value, and wrote a small parser that copes with what eighteen years of Word documents do to a table. Operator names wrap over two lines, so "Airtel Networks" sits on one line and "Limited" with the numbers on the next. Long numbers wrap too, a page number sometimes lands in the middle of a row, and one report uses an apostrophe as the thousands separator. Each of those cost me a wrong number somewhere before I found it.

From mid 2022 the tables go. The reports still give market totals in a summary table at the front, but the split by operator is only shown on bar and ring charts with the shares printed as labels. So I read the 203 labels on those charts myself for every report from 2022/23 onwards, and then checked my reading against an OCR pass with Apple's Vision text recogniser. Small labels and labels printed sideways are easy to miss, so each chart image is read four times, at its own size, enlarged and turned a quarter turn each way. Of the 202 values I read, 200 appear in the OCR text for the same chart. One of the other two is a label inside a ring chart that the OCR can't see at any size, which I checked by eye, and the other is a 0.6 that the OCR reads as 10.6 because the edge of the bar looks like a 1.

<figure>
  <img src="/assets/img/kenya-telecom-market/lineage.png" alt="Grid of quarters from 2010 to 2026 showing for each kind of figure whether it comes from a text table, the summary table, a chart or is not published, with operator figures switching from text tables to charts in 2022">
</figure>

Two quarters have no operator figures at all, March and June 2022, and a third is lost because the report for December 2022 reprints the September charts value for value. The value of transfers stops in June 2022 and hasn't been published since, which matters for the third question.

## How dominant M-Pesa is

In June 2026 M-Pesa had 88.8% of mobile money subscriptions and Airtel Money 11.1%, with Telkom's T-Kash too small to show. Safaricom had 69.8% of SIMs and 64.6% of mobile broadband subscriptions. Measured by the Herfindahl-Hirschman index, which adds up the squares of each firm's share, the mobile money market scores 8,009 out of a possible 10,000. American merger guidelines call anything above 2,500 highly concentrated, and the SIM and broadband markets are at 5,595 and 5,196.

<figure>
  <img src="/assets/img/kenya-telecom-market/concentration.png" alt="Line chart of the Herfindahl-Hirschman index for SIMs, mobile money and mobile broadband from 2010 to 2026, all well above the 2,500 line, with mobile money near 10,000 from 2020 to 2023 and falling to 8,009">
</figure>

The long view of mobile money shares needs care, because what the Authority counted as a subscription changed three times. Up to 2017 it was registered accounts, and on that basis Airtel Money had between 11% and 21%. From 2018 the table says active subscriptions, and in December 2019 it switched to active registered accounts. Airtel Money's count fell from 3.5 million to 330,000 in one quarter and M-Pesa's share jumped to 98.8%. Nothing happened in the market that quarter. A lot of Airtel Money accounts had simply never been used. The shares on the charts since 2022 don't say which definition they use, so I keep the four periods apart in every chart and don't compare a 2016 share with a 2026 one.

<figure>
  <img src="/assets/img/kenya-telecom-market/sim_history.png" alt="Stacked area chart of SIM subscription shares by operator from 2010 to 2026, with Safaricom between 62% and 81% throughout and Airtel growing to 26.8%">
</figure>

On SIMs the record is consistent from 2010 and Safaricom has never had less than 62.4%, its low point in March 2019. The last year is odd. Total SIMs went from 76.7 million to 88.0 million between June 2025 and June 2026, and Safaricom's share went from 65.1% to 69.8% at the same time, which means about 11.5 million new Safaricom SIMs in a year. The reports don't say what drove it.

## How fast Airtel Money is catching up

Since the charts only give shares, I worked out each provider's subscriptions as its share times the market total from the summary table, rounded to the nearest thousand because a share printed to one decimal is only accurate to about 27,000 subscriptions in a market of 54 million. On that basis Airtel Money went from about 1.1 million subscriptions in December 2023 to 6.0 million in June 2026, a little over five times as many in two and a half years. M-Pesa went from 36.9 million to 48.0 million over the same period.

<figure>
  <img src="/assets/img/kenya-telecom-market/airtel_index.png" alt="Two panels. Left, subscriptions indexed to December 2023 with Airtel Money rising to 544 and M-Pesa to 130. Right, quarterly change in Airtel Money's share, largest at 2.2 points in March 2024 and close to zero in the last three quarters">
</figure>

That growth looks dramatic on an index, but it is growth from a small base, and it is slowing. Airtel Money's share rose by 2.2 points in the first quarter of 2024 and by a little under a point a quarter on average from then to the end of 2025. The last three reports put it at 11.0%, 10.9% and 11.1%. Over the last year Airtel Money added 1.65 million subscriptions and M-Pesa added 4.58 million.

<figure>
  <img src="/assets/img/kenya-telecom-market/net_additions.png" alt="Waterfall chart from 38.0 million mobile money subscriptions in December 2023 to 54.0 million in June 2026, with M-Pesa adding 11.1 million, 69% of the growth, and Airtel Money adding 4.9 million, 31%">
</figure>

The market grew by 16.0 million subscriptions between December 2023 and June 2026, and M-Pesa took 11.1 million of them. So Airtel Money is winning a much bigger share of new users than of existing ones, about three in ten against one in ten, which is real progress for a provider that had under 3% two years ago. But over the last year M-Pesa added nearly three users for every one that joined Airtel Money, so the gap in users is still getting wider even as the gap in share narrows.

<figure>
  <img src="/assets/img/kenya-telecom-market/share_dumbbell.png" alt="Dumbbell charts of market share in December 2023 and June 2026 for SIMs, mobile money and mobile broadband, showing Airtel Money up from 2.9% to 11.1% while Safaricom's SIM share rose from 65.9% to 69.8%">
</figure>

It is also worth seeing that Airtel's gains are in mobile money only. Its share of SIMs fell from 29.0% to 26.8% over the same two and a half years and its share of mobile broadband barely moved, from 31.6% to 31.9%. Airtel Money is growing faster than Airtel itself, which suggests it is winning over people who already had an Airtel line rather than bringing new customers to the network.

## Whether people are sending more in real terms

The Authority published the value of person to person transfers for each provider from the end of 2015 to June 2022. Dividing by subscriptions gives the amount each subscription sent in a quarter, and dividing by the consumer price index, which I took from the IMF and rebased so that June 2022 is 100, turns it into June 2022 shillings.

Across all providers, each subscription sent KSh 14,703 a quarter at the end of 2015 and KSh 30,950 in the quarter to June 2022. Prices rose by 48% over those years, so in June 2022 shillings that is KSh 21,714 rising to KSh 30,950, a real increase of 43%. That is the headline answer, but I don't think it is the right one.

<figure>
  <img src="/assets/img/kenya-telecom-market/p2p_real.png" alt="Line chart of person to person transfers per mobile money subscription from 2015 to 2022, with M-Pesa in June 2022 shillings flat at about KSh 27,000 to 30,000 until mid 2020 and then rising to KSh 33,786, all providers in real terms rising from KSh 21,714, and all providers in shillings of the day below">
</figure>

The all providers figure is pulled around by who is in the table. In 2015 it includes 3.7 million Airtel Money accounts that sent almost nothing, which drags the average down, and those accounts disappear from the count in 2019 when the definition changes. Equitel Money, whose accounts sit on top of Equity Bank accounts and sent about KSh 67,000 each in the quarter to June 2019, drops out of the tables after that quarter. M-Pesa on its own is a cleaner series. Each M-Pesa subscription sent KSh 27,451 in June 2022 shillings at the end of 2015 and KSh 27,154 in the quarter to June 2020, so four and a half years with no real growth at all. Then it stepped up to KSh 32,373 in the next quarter and stayed there, reaching KSh 33,786 in September 2021, the last quarter with a figure for M-Pesa alone. That is 23% above 2015 in real terms, and nearly all of it arrived in one jump.

The jump lines up with the start of the pandemic, when the Central Bank and the operators made transfers under KSh 1,000 free from the middle of March 2020 to the end of that year. Fees came back in January 2021 and the real value per user didn't fall back, so the habit seems to have stuck. My answer to the third question is yes, money sent per user is higher in real terms than it was, but it grew in one step in 2020 rather than steadily, and there are no published figures to say what happened after June 2022.

<figure>
  <img src="/assets/img/kenya-telecom-market/p2p_index.png" alt="Index chart from December 2015 = 100 to June 2022 showing real value sent rising to 198, value per subscription to 143, consumer prices to 148 and subscriptions to 139">
</figure>

For the market as a whole, the real value of transfers nearly doubled between the end of 2015 and June 2022. Subscriptions grew by 39% and the real value per subscription by 43%, so the growth came about half from more users and half from each user sending more.

## Phones and agents

Two other series in the reports help explain why mobile money keeps growing. Smartphones passed feature phones on Kenyan networks in the quarter to September 2023, at 32.6 million against 32.0 million, and by June 2026 there were 52.3 million smartphones and 27.4 million feature phones. The agent network grew faster than the users it serves. There were 568,463 mobile money agents in June 2026, up from 301,890 four years earlier, and the number of subscriptions per agent fell from over 400 in 2011 to 95.

<figure>
  <img src="/assets/img/kenya-telecom-market/devices.png" alt="Line chart of smartphones and feature phones on mobile networks from December 2022 to June 2026, with smartphones passing feature phones in September 2023 and reaching 52.3 million against 27.4 million">
</figure>

<figure>
  <img src="/assets/img/kenya-telecom-market/agents.png" alt="Two panels. Left, mobile money agents by quarter from 2010 to 2026 rising to 568,000. Right, subscriptions per agent falling from over 400 to 95">
</figure>

The spike in agents in June 2019 is real in the source. That is the one quarter in which Equitel Money reported its 59,082 bank agents before dropping out of the table.

## Checking the Authority's figures

Before trusting any of this I checked the reports against themselves. In every table where operators are listed with a total, the operators should add up to the total, and 431 of 436 do. The five that don't each have a reason I could find in the report. In June 2021 the total agents row repeats M-Pesa's 283,357 instead of the real sum of 312,402. A business to customer total in the same report has two digits transposed. A provisional Airtel Money figure in June 2016 is the previous quarter's number and was left out of the total. The chart readings get three more checks, that each chart's shares add up to 100, that my reading appears in the OCR text and that a chart isn't a copy of the previous one. All 687 checks pass or fail for a reason that is written down in the repository, and a dbt test fails the build if a new failure appears without one.

<figure>
  <img src="/assets/img/kenya-telecom-market/checks.png" alt="Grid of 687 squares, one per check, grouped by type, with 677 blue for passed and 10 orange for failed with a known cause">
</figure>

Most quarters appear in two reports, once as the current quarter and again three months later as the previous one, so I could also see what gets revised. Of 809 figures printed more than once, 26 changed. Fifteen of those moved by less than 2%. The biggest ones are printing errors rather than revisions. In the report for March 2020, Telkom's prepaid and postpaid columns are swapped, giving it 20,499 prepaid lines, and the next report fixes it. The total deposits for March 2011 more than triple between reports because the later one gives the whole quarter.

<figure>
  <img src="/assets/img/kenya-telecom-market/restatements.png" alt="Dot plot of the 26 figures that changed between the first and last report to print them, on a symmetric log scale, with three large changes caused by swapped columns and a change of period and the rest mostly under 2%">
</figure>

The other thing that stands out is how often small providers' numbers are last quarter's numbers. Tangaza's figure of 503,556 mobile money subscriptions is given for eleven quarters in a row, from June 2014 to December 2016, and MobiKash's 1,772,696 for six. With counts that size an identical figure is almost never chance. It is a provisional number carried forward because the provider didn't file, and some of them are marked with an asterisk. That doesn't change anything about M-Pesa and Airtel, but it is a reason not to read much into the small providers' trends.

<figure>
  <img src="/assets/img/kenya-telecom-market/repeated_values.png" alt="Grid of quarters from 2013 to 2022 for seven mobile money providers, with orange cells where a figure is identical to the quarter before, concentrated in Tangaza and MobiKash">
</figure>

## How I built it

The reports, the OCR text and the consumer price index go into a Postgres warehouse and everything after that is dbt. The text tables are loaded as rows of values with their page, line and the text above and below them, and a seed file describes the columns of each table in each report, because a column that means the current quarter in one report means the previous quarter in another. Labels are resolved to operators in SQL by trying the row's own label first, then the line above it, then the lines below, which is how "Limited" with numbers beside it ends up as Airtel and not as whatever comes next. When a quarter is printed in more than one report, the latest report wins, and the earlier figures are kept for the restatements model.

The chart era is a seed of my readings joined to the summary table totals. This is the part that turns shares into subscriptions, falling back to share times total only where no table gives the figure.

{% raw %}
```sql
select
    s.as_of, s.market, s.entity, s.share_pct,
    t.total as market_total,
    coalesce(r.value, round(s.share_pct / 100 * t.total, -3)) as subscriptions,
    case when r.value is not null then 'reported' else 'share x total' end as method
from {{ ref('mart_market_shares') }} s
left join totals t using (as_of, market)
left join reported r using (as_of, market, entity)
```
{% endraw %}

The checks are one model with a row for everything checked and a status of pass, explained or fail, where explained means the failure is listed in a seed of known source issues with the reason. A second test fails if an explanation no longer matches any failed check, so the list can't go stale when I fix a parsing bug. All of it runs from four Python scripts and `dbt build`, and the PDFs are verified against SHA-256 hashes when they are downloaded.

## The dashboards

There are four dashboards in Metabase, all defined in a YAML file in the repository and deployed through the API. The first is an overview of the three markets, the second has every mobile money provider by quarter, the third has the transfer values in real terms and the fourth has the checks, the revisions and the repeated figures.

<figure>
  <img src="/assets/img/kenya-telecom-market/dashboard-market-overview.png" alt="Metabase dashboard with M-Pesa's share, Airtel Money subscriptions, total mobile money subscriptions and Safaricom's SIM share, mobile money shares over time, concentration by market, SIM shares by operator, a table of shares by market and charts of devices and subscriptions">
</figure>

<figure>
  <img src="/assets/img/kenya-telecom-market/dashboard-mobile-money-providers.png" alt="Metabase dashboard with stacked mobile money subscriptions by provider since 2022, new subscriptions by provider, quarterly change in Airtel Money's share, agents and tables of provider figures">
</figure>

<figure>
  <img src="/assets/img/kenya-telecom-market/dashboard-money-per-user.png" alt="Metabase dashboard with M-Pesa's real transfers per subscription in 2015 and 2021, a line chart of transfers per subscription in June 2022 shillings, an index of where the growth came from and a table by quarter">
</figure>

<figure>
  <img src="/assets/img/kenya-telecom-market/dashboard-checks.png" alt="Metabase dashboard with checks by type, revisions by size and tables of failed checks with reasons, revised figures and repeated provider figures">
</figure>

The most useful thing the Authority could do for anyone working on this market would be to go back to publishing the operator and provider figures as numbers, and to start publishing the value of transfers again. Without them the answer to how fast Airtel Money is catching up depends on someone reading labels off charts, and the answer to whether people are sending more stops in 2022.

## Download the data

Everything behind this article is available as CSV. Shares are in percent, values are in Kenya shillings and quarters are given by their last day.

| File | Rows | What it holds |
| --- | ---: | --- |
| [market_shares.csv](/assets/data/kenya-telecom-market/market_shares.csv) | 561 | Each operator's share of SIM, mobile money and mobile broadband subscriptions by quarter, and whether it comes from a table or a chart |
| [subscriptions_by_operator.csv](/assets/data/kenya-telecom-market/subscriptions_by_operator.csv) | 486 | SIM and mobile money subscriptions by operator, reported or worked out as share times total |
| [market_totals.csv](/assets/data/kenya-telecom-market/market_totals.csv) | 70 | Market totals by quarter for SIMs, mobile money, agents, data, broadband, smartphones and feature phones |
| [mobile_money_providers.csv](/assets/data/kenya-telecom-market/mobile_money_providers.csv) | 200 | Subscriptions, agents and transfer values for each mobile money provider, with the definition in use |
| [p2p_per_subscription.csv](/assets/data/kenya-telecom-market/p2p_per_subscription.csv) | 70 | Person to person transfers per subscription in shillings of the day and in June 2022 shillings |
| [market_concentration.csv](/assets/data/kenya-telecom-market/market_concentration.csv) | 123 | Herfindahl-Hirschman index and leader's share by market and quarter |
| [checks.csv](/assets/data/kenya-telecom-market/checks.csv) | 687 | Every check with its status and, for failures, the reason |
| [restatements.csv](/assets/data/kenya-telecom-market/restatements.csv) | 809 | Every figure printed in more than one report, with the first and last value |
| [repeated_values.csv](/assets/data/kenya-telecom-market/repeated_values.csv) | 86 | Provider figures identical to the quarter before |
| [chart_readings.csv](/assets/data/kenya-telecom-market/chart_readings.csv) | 203 | My readings of the share labels on the charts, with the report, page and image they come from |

The statistics are the Communications Authority of Kenya's [quarterly sector statistics reports](https://www.ca.go.ke/statistics) from the quarter to December 2008 to the quarter to June 2026. Consumer prices are the all items consumer price index for Kenya from the IMF's [CPI dataset](https://data.imf.org/), averaged over each quarter. The code, the list of reports with their hashes and every seed file are [on GitHub](https://github.com/isaactony/kenya-telecom-market).
