---
title: Most of the new money in Kenya's unit trusts is no longer going to money market funds
summary: I rebuilt the Capital Markets Authority's bulletins and collective investment scheme reports from 2016 to 2026 in a warehouse. Unit trusts grew from KSh 57 billion to KSh 949 billion in eight years, but money market funds took only 42% of the money added since 2021 and now hold under half of it. The CMA stopped publishing fund yields in 2020, and in the year it did publish them the average fund paid 1.3 to 2.3 points more than the 91-day Treasury bill.
topic: Finance
short: Ten years of CMA bulletins and CIS reports rebuilt as one dataset, checked 2,394 ways.
featured: 5
skill: Reconciliation
built: 70 bulletins and 27 scheme reports rebuilt as one dataset, then compared with each other and with outside figures in 2,394 checks. Each failure has a recorded reason.
date: 2026-12-13
tools: Python, Postgres, dbt, Metabase
image: /assets/img/kenya-money-market-funds/fund_type_share.png
repo: https://github.com/isaactony/kenya-money-market-funds
---

Money market funds have become the default answer in Kenya to the question of where to keep savings. Friends recommend them, banks sell them, and since 2025 you can buy one from the M-Pesa menu. I wanted to see what the official numbers say about two things people argue about. Do these funds actually pay more than a Treasury bill or a savings account once inflation is taken out? And whose funds is the money going into?

The Capital Markets Authority regulates the industry and publishes two sets of documents that cover it. The [quarterly statistical bulletin](https://www.cma.or.ke) has a table of every unit trust scheme's assets, a table of what the schemes hold and a page of Central Bank interest rates. The quarterly Collective Investment Schemes report, published on the CMA's research portal at cmarcp.or.ke, has the split between money market, fixed income, equity and special funds and, from 2025, every fund by name. I downloaded 70 bulletins and 27 CIS reports and rebuilt them as one dataset covering December 2016 to June 2026.

<figure>
  <img src="/assets/img/kenya-money-market-funds/industry_growth.png" alt="Area chart of total unit trust assets from March 2018 to June 2026, rising slowly from 57 billion shillings to about 250 billion in mid 2024 and then steeply to 949 billion, with a dashed line in June 2026 shillings starting at 90 billion">
</figure>

## Where the numbers come from

The bulletins are on the CMA's website. The CIS reports were harder, because the research portal's security certificate had expired when I went to download them and I didn't want to switch off certificate checks to get around it. The Internet Archive had copies of 27 of the 30 reports from 2019 to 2026, so I took them from there and recorded each archive address and SHA-256 hash in the repository. The three that are missing are the reports for June 2021, September 2021 and March 2026. Most of what they would have said is repeated in the next report, which reprints the previous eight quarters, but there is no fund-by-fund table for March 2026.

I also looked for the thing I most wanted, which was fund yields. The CMA printed an average money market fund yield in its CIS reports for the four quarters of 2019 and then stopped. The March 2020 report repeats the December 2019 figures exactly, and none of the 22 reports after it has a yield at all. Nor does any bulletin or the twenty capital markets soundness reports I searched. The individual funds publish their own yields every day, but only as a running figure that isn't archived anywhere official, and the third-party sites that collect them are snapshots taken at different times. So the yield question has to be answered with the four official yield figures and with the rates the funds invest in, which are published every month.

<figure>
  <img src="/assets/img/kenya-money-market-funds/lineage.png" alt="Grid of quarters from 2017 to 2026 showing which document covers each kind of figure, with scheme assets and interest rates in every quarter, fund types from 2018, fund-by-fund figures and CIS asset classes only from 2025, and average yields only in the four quarters of 2019">
</figure>

## How fast the industry grew

Unit trusts held KSh 56.6 billion in March 2018 and KSh 948.7 billion in June 2026. Even after inflation that is more than ten times as much, KSh 90 billion in June 2026 shillings growing to KSh 949 billion. Most of it happened in the last two years. Assets were KSh 254 billion in June 2024 and grew 59% in the year to June 2026 alone, and the number of schemes reporting went from 17 at the end of 2016 to 45.

For most of that time this was a money market industry. Money market funds held about 80% of the assets in 2018 and 90% in 2021. Since then their share has fallen almost every quarter, to 48.5% in June 2026, and the reason is not that money market funds shrank. They grew from KSh 121 billion to KSh 460 billion. Everything else grew faster.

<figure>
  <img src="/assets/img/kenya-money-market-funds/fund_type_share.png" alt="Stacked area chart of the share of unit trust assets by fund type from 2018 to 2026, with money market funds falling from about 90% to 48% and fixed income rising to 24% and special and other funds to 27%">
</figure>

Of the KSh 814 billion added between December 2021 and June 2026, money market funds took KSh 338 billion, or 42%. Fixed income funds, which mostly hold longer government bonds, took KSh 224 billion. The rest, KSh 249 billion, went into what the reports call special funds, and almost all of that is one manager. Equity funds added KSh 2 billion in four and a half years, which says a lot about how Kenyan savers feel about the stock market.

<figure>
  <img src="/assets/img/kenya-money-market-funds/growth_waterfall.png" alt="Waterfall chart from 135 billion shillings in December 2021 to 949 billion in June 2026, with money market funds adding 338 billion, special and other funds 249 billion, fixed income 224 billion and equity 2 billion">
</figure>

## Who is taking the money

At the end of 2019 CIC Asset Management ran 39% of the industry. Its share kept rising to a peak of 41.7% at the end of 2021, and then the industry outgrew it. CIC's scheme still holds KSh 105 billion, more than it ever has, but that is 11% of the total now. The two schemes ahead of it barely registered in 2019. Sanlam, now SanlamAllianz, went from 3.6% of the industry to 18.1%. Standard Investment Bank's scheme had almost nothing in it until September 2024, when it reported KSh 34 billion, and it held KSh 189 billion in June 2026, 19.9% of everything. Its Mansa-X special funds are the special funds in the waterfall above. The CIS report for June 2026 lists the Mansa-X shilling fund at KSh 164 billion and the dollar fund at KSh 21 billion.

<figure>
  <img src="/assets/img/kenya-money-market-funds/scheme_dumbbell.png" alt="Dumbbell chart of each scheme's share of unit trust assets in December 2019 and June 2026, with Standard Investment Bank new at 19.9%, Sanlam rising from 3.6% to 18.1% and CIC falling from 39.1% to 11.1%, Britam from 12.9% to 7.5% and ICEA Lion from 10.5% to 2.5%">
</figure>

That makes the industry much less concentrated than it was. The Herfindahl-Hirschman index of scheme shares, which adds up the squares of each scheme's share, peaked at 2,219 at the end of 2021 and was 1,020 in June 2026. No scheme has held more than a fifth of the industry since CIC lost its lead.

<figure>
  <img src="/assets/img/kenya-money-market-funds/concentration.png" alt="Line chart from 2017 to 2026 of the share held by the largest scheme, CIC rising to about 42% in 2021 and then falling, with Sanlam and then Mansa-X leading at around 19% and 20%, and the largest three falling from about 66% to 49%">
</figure>

The small multiples show how sudden it was. Most of the large schemes grew slowly until 2024 and then steeply, and several of them didn't report at all until recently. Absa first appears at the end of 2021 and KCB, Etica and Jubilee in 2023.

<figure>
  <img src="/assets/img/kenya-money-market-funds/scheme_multiples.png" alt="Small multiples of assets for the twelve largest schemes from December 2019 to June 2026, with Mansa-X and Sanlam rising steeply from 2024 to 189 and 171 billion shillings and CIC rising steadily to 105 billion">
</figure>

Inside the money market funds the CIS reports have been listing every fund since March 2025, which gives a sharper picture than the scheme totals. The SanlamAllianz Money Market Fund held KSh 127.8 billion in June 2026, 27.8% of all money market money, having grown by KSh 55.5 billion in fifteen months. The CIC Money Market Fund shrank from KSh 81.8 billion to KSh 71.0 billion over the same time, the only large fund to shrink in a period when money market funds as a whole grew by 44%. Ziidi, the fund sold through M-Pesa, went from KSh 7.4 billion to KSh 19.9 billion and is now the eighth biggest money market fund in the country.

<figure>
  <img src="/assets/img/kenya-money-market-funds/mmf_funds.png" alt="Horizontal bar chart of the sixteen largest money market funds in June 2026 with a marker for March 2025, led by SanlamAllianz at 127.8 billion shillings up from 72, CIC at 71.0 down from 82, and Ziidi highlighted at 19.9 up from 7.4">
</figure>

## Whether the funds beat Treasury bills and inflation

A money market fund in Kenya mostly holds Treasury bills, bank fixed deposits and cash, so the 91-day Treasury bill rate is the natural benchmark and the bank savings rate is what most of its customers would otherwise get. The bulletins reprint the Central Bank's monthly rates and the IMF publishes the same series, so I used the bulletins and checked every month against the IMF. Inflation is twelve-month change in the IMF's consumer price index for Kenya, and a real rate here is (1 + rate) / (1 + inflation) minus 1.

<figure>
  <img src="/assets/img/kenya-money-market-funds/rates.png" alt="Line chart of the 91-day Treasury bill rate, bank savings rate and inflation from 2012 to 2026, with the Treasury bill mostly between 6% and 10% and peaks near 21% in 2012, 22% in 2015 and 17% in 2024, savings between 1.3% and 7%, and four dots for the CMA's average money market fund yield in 2019 between 8.4% and 8.9%">
</figure>

From January 2012 to September 2026 the Treasury bill paid less than inflation in only 16 of 177 months. The savings rate paid less than inflation in 149 of the 176 months with a figure. It went from 1.7% in August 2016 to over 6% two months later, when the law that capped bank lending rates also put a floor under deposit rates, and drifted back down after the floor was removed in 2018. Outside those two years anyone with money in a savings account was losing to prices most of the time, and in early 2012, when inflation was over 15%, they were losing 12 to 14 points a year.

<figure>
  <img src="/assets/img/kenya-money-market-funds/real_rates_heatmap.png" alt="Two heatmaps of real rates by year and month from 2012 to 2026, the 91-day Treasury bill mostly blue for above inflation with dark blue in 2024, and bank savings mostly orange for below inflation except from late 2016 to 2019">
</figure>

The four yields the CMA did publish all sit above both. The average shilling money market fund had an effective annual yield of 8.38% in March 2019, 8.91% in August, 8.64% in December and 8.70% in February 2020. Against the Treasury bill in the same month that is 1.3 to 2.3 points more, and against inflation it is a real return of 1.4% to 3.9%. A savings account paid 4.0% to 5.0% in those months. The reports don't say whether the yield is measured before or after management fees, so I can't say more than that the funds were paying more than the bill they hold most of. The dollar funds paid 3.0% to 3.6% over the same period.

<figure>
  <img src="/assets/img/kenya-money-market-funds/yield_dumbbell.png" alt="Dumbbell chart for five report dates from March 2019 to March 2020 showing the bank savings rate around 4% to 5%, inflation between 4.3% and 7.2%, the Treasury bill around 6.6% to 7.3% and the average money market fund yield between 8.38% and 8.91%, with the last row marked as a repeat of the one before">
</figure>

What I can't do is say whether that held after 2020, when the Treasury bill went to almost 17% in 2024 and then back down to under 9%. The funds' daily yields from that period exist, but not in any form the regulator stands behind.

## What the schemes hold

The asset-class tables show the same story from the other side. Through 2024 the schemes held 40% to 50% of their money in government securities and most of the rest in fixed deposits and cash, which is what you would expect from an industry that was mostly money market funds. Offshore investments were under half a percent until June 2024. They were 6.2% three months later and 13.9% in June 2026, KSh 132 billion, which lines up with the Mansa-X dollar fund and the dollar money market funds.

<figure>
  <img src="/assets/img/kenya-money-market-funds/asset_mix.png" alt="Stacked bar chart of what unit trusts held each quarter from March 2019 to June 2026, with government securities around 40% to 50%, fixed deposits and cash shrinking, and offshore investments in orange appearing in late 2024 and reaching 14% in June 2026, with a gap at March 2026">
</figure>

For 2025 and 2026 this chart uses the CIS reports and not the bulletins, for a reason I only found by comparing them. The bulletin for the third quarter of 2026 prints the same eight amounts for June 2026 as the CIS report, but against different labels. The KSh 131.7 billion the CIS report calls offshore is cash in the bulletin, the KSh 126.3 billion of cash is unlisted securities, and so on down four rows. Taken at face value the bulletin says unlisted securities tripled in a year. The CIS report, which also has fund-by-fund holdings, and the offshore trend through 2025 both say the bulletin's labels are the ones that moved.

## Checking the CMA's figures

Before trusting any of this I checked the documents against themselves and each other. Schemes should add up to the total in every bulletin, fund types to the total in every CIS table, and money market funds to the money market total. Each bulletin's industry total should match the CIS report for the same quarter. Each rate should be within a point of the IMF's copy, the deposit rate should be above the savings rate, and no table should be last quarter's table again. That is 2,394 checks, and 2,350 pass.

<figure>
  <img src="/assets/img/kenya-money-market-funds/checks.png" alt="Horizontal bars for twelve kinds of check, each almost entirely blue for passed with small orange segments for failures with a known cause, 2,350 of 2,394 in total">
</figure>

Every one of the 44 failures has a reason written down in a seed file, and the build fails if a new failure appears without one. Most are the 23 rate rows whose own date doesn't agree with the quarter heading above them, which I dated from the rows around them, and ten rates that are more than a point away from the IMF's copy. Nearly all of those are 2012 Treasury bill rates, which the bulletins print against the following month, so those months use the IMF figure, as does April 2018, where the row is garbled. The others are single errors. The December 2019 scheme table adds up to KSh 76.6 billion under a total of KSh 76.1 billion. June 2019's fixed income and equity figures look swapped, and every later report repeats them. The June 2018 asset table is March's amounts under reordered labels. Every bulletin from mid 2015 to late 2016 gives April 2015's deposit rate as 1.9%, the savings rate.

<figure>
  <img src="/assets/img/kenya-money-market-funds/restatements.png" alt="Left, a dot plot of revised fund figures by dataset, two industry totals, three fund-type figures and six scheme figures, mostly within 1%, one fund-type figure revised by 3% and three small scheme figures revised by 18% to 31%. Right, bars of interest rate months printed with different values, 38 of 167 for the Treasury bill and 6 to 13 for the other rates">
</figure>

Most quarters are printed more than once, so I could also see what the CMA revises. Its fund figures hardly change. Of 762 scheme figures printed twice, six differ by more than rounding, and of 34 industry totals, which each CIS report reprints back to 2018, two were revised, June 2022 by KSh 0.8 billion. The rates are different. Each month's rates are reprinted in two to nineteen bulletins, and 86 of 993 rate months appear with more than one value. The Treasury bill is the worst, with 38 months printed two different ways. Most of these are a decimal place or a month's shift, but it means anyone using a single bulletin for a rate is trusting whichever version that bulletin happened to carry.

<figure>
  <img src="/assets/img/kenya-money-market-funds/rate_printings.png" alt="Calendar grid from 2012 to 2026 with the number of bulletins that printed each month's Treasury bill rate, from 1 to 19, and 38 orange cells where the printings disagree, clustered in 2012, 2015 to 2016 and 2018 to 2020">
</figure>

## How I built it

The PDFs go through `pdftotext -layout` and two Python parsers that keep the file, page and line of every value. The bulletins' rate tables needed the most care. Each cell is assigned to its column by its position under the header, and each row is dated from both its own label and the quarter heading above it, because the two often disagree. The scheme tables run across page breaks and wrap long names onto a second line, so the parser reads each bulletin as one long list of lines and keeps the line above each row in case the name continues there.

Everything else is dbt on Postgres 16. Seeds hold the column layout and units of each bulletin's scheme table (some are in billions and some in shillings), the 49 patterns that turn 145 different printed scheme names into one name per manager, and the known source issues. The rates model is a good example of how the checks feed back into the data. It takes the value printed most often for each month and falls back to the IMF only where the bulletins are clearly wrong.

{% raw %}
```sql
chosen as (
    select
        coalesce(cma.month, imf.month) as month,
        coalesce(cma.measure, imf.measure) as measure,
        case when cma.value is null or abs(cma.value - imf.value) > 1
             then imf.value else cma.value end as value,
        cma.value is null or abs(cma.value - imf.value) > 1 as replaced_from_imf
    from cma
    full join (select * from imf where month >= '2012-01-01') as imf
        using (month, measure)
)
```
{% endraw %}

The fund-type tables needed a different trick. The CIS reports have tables of eight quarters by fund type, but also per-fund tables whose rows are labelled "Money Market Fund" too. Rather than guess from captions, the model keeps a block of rows only if its columns add up to the industry total for that quarter, which throws out everything that isn't the industry table without naming any of them. There are 24 tests, including that every document in both manifests was loaded, that every printed scheme name matches exactly one pattern, and that the checks have no failure without an explanation.

## The dashboards

There are four dashboards in Metabase, defined in a YAML file in the repository and deployed through the API. The first covers the industry, the second the schemes and funds with a scheme filter, the third the rates and the official yields, and the fourth the checks, the revisions and which document covers which quarter.

<figure>
  <img src="/assets/img/kenya-money-market-funds/dashboard-industry-overview.png" alt="Metabase dashboard with total assets of 948.7 billion, a money market share of 48.5%, growth of 59% and 45 schemes, stacked assets by fund type, a waterfall of growth since 2021, shares by fund type, real and reported totals and the asset mix by quarter">
</figure>

<figure>
  <img src="/assets/img/kenya-money-market-funds/dashboard-who-holds-the-money.png" alt="Metabase dashboard with a table of schemes in June 2026, the share of the six largest schemes over time, the largest scheme and largest three, total scheme assets, the twenty largest money market funds and the funds that grew most since March 2025">
</figure>

<figure>
  <img src="/assets/img/kenya-money-market-funds/dashboard-yields-and-rates.png" alt="Metabase dashboard with the Treasury bill rate, inflation and the last official fund yield, a line chart of rates since 2012, real rates by year, the CMA's average fund yields and the number of months printed differently by year">
</figure>

<figure>
  <img src="/assets/img/kenya-money-market-funds/dashboard-checks.png" alt="Metabase dashboard with checks by type, the share of revised figures by dataset, a table of failed checks with reasons, revised fund figures and a table of quarters covered by each document and year">
</figure>

The single most useful change the CMA could make would be to publish a monthly yield for every money market fund, net of fees, alongside the assets it already publishes. It collected and printed an industry average for a year, so the data exists. Until it does, the question of whether these funds beat the Treasury bill can only be answered for 2019.

## Download the data

| File | Rows | What it holds |
| --- | ---: | --- |
| [industry_quarterly.csv](/assets/data/kenya-money-market-funds/industry_quarterly.csv) | 34 | Total assets by quarter, split into money market, fixed income, equity and everything else, and in June 2026 shillings |
| [scheme_quarterly.csv](/assets/data/kenya-money-market-funds/scheme_quarterly.csv) | 951 | Each scheme's assets, share and rank by quarter, with the bulletin it comes from |
| [concentration.csv](/assets/data/kenya-money-market-funds/concentration.csv) | 39 | Number of schemes, Herfindahl-Hirschman index and the shares of the largest scheme and largest three |
| [money_market_funds.csv](/assets/data/kenya-money-market-funds/money_market_funds.csv) | 264 | Every money market fund's assets in the five quarters with a fund-by-fund table |
| [rates_monthly.csv](/assets/data/kenya-money-market-funds/rates_monthly.csv) | 177 | Monthly Treasury bill, deposit, savings, lending and Central Bank rates, inflation and real rates |
| [mmf_yields.csv](/assets/data/kenya-money-market-funds/mmf_yields.csv) | 10 | The CMA's average shilling and dollar money market fund yields, 2019 and 2020, with the month's rates |
| [asset_mix.csv](/assets/data/kenya-money-market-funds/asset_mix.csv) | 230 | What the schemes held each quarter by asset class, with the document it comes from |
| [checks.csv](/assets/data/kenya-money-market-funds/checks.csv) | 2,394 | Every check with its status and, for failures, the reason |
| [restatements.csv](/assets/data/kenya-money-market-funds/restatements.csv) | 1,882 | Every figure printed in more than one document, with the first and last value |

The bulletins and soundness reports come from the [Capital Markets Authority](https://www.cma.or.ke), the CIS reports from the CMA's research portal through the [Internet Archive](https://web.archive.org), and the interest rates and consumer price index from the [IMF's data portal](https://data.imf.org). The code, the dbt project and the dashboard definitions are in the [repository](https://github.com/isaactony/kenya-money-market-funds).
