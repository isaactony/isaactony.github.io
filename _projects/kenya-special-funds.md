---
title: A quarter of Kenya's unit trust money is now in special funds, and three quarters of that is Mansa-X
summary: I rebuilt the Capital Markets Authority's figures on special funds, every special fund approval it has announced, and Standard Investment Bank's Mansa-X fact sheets and audited accounts. Special funds went from 5% of unit trust assets in 2020 to 27% in June 2026, and the four Mansa-X funds hold three quarters of that. The shilling fund has reported between 15% and 21% a year after its 5% charge, about three quarters of its income came from offshore trading, and the charge took a fifth of what it earned in 2025.
topic: Finance
short: CMA statistics and approvals alongside Mansa-X's fact sheets and audited accounts.
date: 2026-12-13
tools: Python, Postgres, dbt, Metabase
image: /assets/img/kenya-special-funds/special_share.png
repo: https://github.com/isaactony/kenya-special-funds
---

Mansa-X is the unit trust I hear about most in Kenya at the moment. People quote returns close to 20% a year, which is more than twice what a Treasury bill has paid in most of the last seven years, and the fund has grown so fast that its four funds now hold nearly one shilling in five of everything in Kenyan unit trusts. It is also a special fund, a kind of unit trust that only got its own rules in 2023. So I wanted to find out what a special fund actually is, how much of the industry they now hold, and what the official documents and the fund's own accounts say about where Mansa-X's returns come from.

This follows on from my [project on money market funds](/projects/kenya-money-market-funds/), which found that most of the new money going into unit trusts was no longer going to money market funds. A good part of it was going here.

<figure>
  <img src="/assets/img/kenya-special-funds/special_share.png" alt="Area chart of special funds' share of all unit trust assets from March 2020 to June 2026, flat at about 5% until mid 2023, jumping to 13% in September 2023 and to 20% in September 2024 when Mansa-X enters the statistics, and rising to 26.6% or KSh 253 billion in June 2026">
</figure>

## Where the numbers come from

The Capital Markets Authority publishes two sets of documents that cover unit trusts, which it calls collective investment schemes. The [quarterly statistical bulletin](https://www.cma.or.ke) has every scheme's assets, and the quarterly Collective Investment Schemes report has the split by fund type and, from 2025, every fund by name. I took 70 bulletins from the CMA's website and 27 CIS reports from the Internet Archive, because the CMA's research portal had an expired certificate when I went to download them, which is the same set I used for the money market project. The CMA also announces every new scheme and sub-fund in a [press release](https://www.cma.or.ke/category/press-release/), so I downloaded all 80 release pages on its site and read the eleven that approve special funds. The rules themselves are in the [Capital Markets (Collective Investment Schemes) Regulations 2023](https://www.cma.or.ke/download/34/regulations/5017/the-capital-markets-collective-investment-schemes-regulations-2023.pdf).

For Mansa-X itself I used what [Standard Investment Bank](https://sib.co.ke) publishes. That is seven quarterly fact sheets from March 2024 to September 2026, the audited financial statements of the Standard Investment Trust Fund for [2024](https://sib.co.ke/wp-content/uploads/2025/05/SITF-TRUST-FUND-AFS-2024-Signed_compressed.pdf) and [2025](https://sib.co.ke/wp-content/uploads/2026/04/SITF_TRUST-FUNDS-AFS-31ST-DEC-2025_Signed.pdf), which is the scheme Mansa-X sits in, and two presentations. The 2024 accounts carry 2023 as their comparative year, so the accounts cover 2023 to 2025. Treasury bill rates come from the bulletins, and inflation and the shilling's dollar exchange rate come from the IMF. Every file is listed with its address and SHA-256 hash in the repository.

## What a special fund is

The 2023 regulations created special funds as a separate kind of unit trust with looser limits than the others. A special fund's investment strategy is approved case by case through its information memorandum, and it may hold up to 80% of its assets in alternative investments, put up to 25% with a single bank, institution or insurer, and invest up to 25% in a related company, against 10% for other kinds of fund. It may also borrow, at a ratio the manager sets and discloses, which ordinary unit trusts may not. In return the minimum investment is KSh 100,000 and the fund has to have the word "special" in its name, so a buyer can tell what they are getting.

The first press release approving a special fund that I found is from May 2024. Across eleven press releases from 16 May 2024 to 18 November 2026 it named 66 special funds and currency classes, counting a shilling and a dollar class of the same fund separately. Mansa-X's four funds, a shilling fund, a dollar fund and a shilling and dollar Shariah fund, were among the 13 announced on 1 August 2024. The biggest single batch came on 14 November 2024, when VCG alone had eight approved. One release in July 2026 also approved a twelve-fund scheme for Karsis without naming its funds, so I left it out of the count.

<figure>
  <img src="/assets/img/kenya-special-funds/approvals.png" alt="Step chart of special fund classes announced by the CMA, rising from 11 in May 2024 to 24 in August 2024, 35 in November 2024 and in smaller steps to 66 in November 2026, with the August 2024 step marked as the release that included Mansa-X's four funds">
</figure>

## How fast they grew

Special funds held KSh 4.1 billion in March 2020, which was 5.3% of all unit trust assets, and KSh 252.8 billion in June 2026, which was 26.6%. That is a striking change, but the line doesn't measure the same thing all the way through. Until 2024 the CIS reports called it "other funds", and later reports reprint the earlier quarters under the new name. It jumped from KSh 9.9 billion to KSh 27.4 billion in the September 2023 quarter, which is when Britam's scheme grew by KSh 19.7 billion in the bulletin, from 13.7 to 33.4 billion. That would account for it, but the reports don't break the line down by fund until 2025, so I can't confirm it from the documents.

The second jump is clearer. In June 2024 special funds held KSh 26.8 billion, or 10.6% of the industry. In September 2024 they held KSh 62.4 billion, or 19.7%, and KSh 34.2 billion of that was Standard Investment Bank, appearing in the bulletin's scheme table for the first time. Every other special fund together held KSh 28.1 billion, hardly more than the quarter before. Mansa-X wasn't new money arriving in the industry that quarter. It was an existing fund that the statistics had started to count.

<figure>
  <img src="/assets/img/kenya-special-funds/special_split.png" alt="Stacked bars of special fund assets each quarter from September 2024 to June 2026, split into Standard Investment Bank and every other special fund, with Standard Investment Bank's share above each bar rising from 55% to 77% in December 2025 and settling at 75% in June 2026">
</figure>

From then on Standard Investment Bank's share of special fund money rose almost every quarter, from 54.9% in September 2024 to 77.2% in December 2025, and it was 74.6% or KSh 188.6 billion in June 2026. That is 19.9% of everything in Kenyan unit trusts, nearly one shilling in five. The other special funds grew too, from KSh 28.1 billion to KSh 64.2 billion, but without Standard Investment Bank special funds would be 6.8% of the industry rather than 26.6%.

The fund's own documents fill in the years before the CMA counted it. The shilling fund started in January 2019 and the dollar fund in late 2022. The audited accounts put the shilling fund at KSh 12.4 billion at the start of 2023, KSh 19.5 billion at the end of 2023 and KSh 39.1 billion at the end of 2024. The 2024 accounts say that the fund was re-registered under the 2023 regulations and given an updated registration certificate in July 2024, and the 2025 accounts describe it as registered as a special collective investment scheme. By the September 2026 fact sheet the shilling fund was KSh 196.3 billion and the dollar fund the equivalent of KSh 24.2 billion.

<figure>
  <img src="/assets/img/kenya-special-funds/mansa_x_size.png" alt="Scatter of the Mansa-X funds' size from every source from 2023 to 2026, with the shilling fund's audited figures rising from 12.4 billion to 107 billion, fact sheet figures reaching 196 billion in September 2026, CIS report figures in between, and the CMA bulletin's figure for all four funds, with a shaded period before September 2024 marked as not in the CMA's statistics">
</figure>

Where the CMA's figures and the fund's own overlap they mostly agree. In June 2025 and December 2025 the fact sheet and the CIS report print the same size for the shilling fund, and the bulletin's figure for Standard Investment Bank in June 2026, KSh 188.62 billion, is exactly the sum of the four Mansa-X funds in the CIS report. The one difference worth explaining is at the end of 2025, where the balance sheet gives KSh 107.12 billion and the fact sheet and CIS report KSh 107.35 billion. The gap is KSh 237.6 million of withholding tax payable, which I come back to in the checks. The one gap I couldn't explain is September 2024, when the bulletin puts Standard Investment Bank at KSh 34.2 billion and the fact sheet's two funds alone add up to about KSh 38.4 billion.

## Who runs them

The June 2026 CIS report lists 42 special funds from 21 managers. Most of them are small. Twenty-nine hold less than KSh 1 billion and twelve hold less than KSh 100 million, and the median fund has KSh 503 million. The Mansa-X shilling fund alone holds KSh 163.8 billion, which is 64.8% of all special fund money and more than the other 41 funds put together, which hold KSh 88.9 billion. After the two Mansa-X funds come Faida's Oak Multi Asset Special KES Fund with KSh 19.0 billion and Madison's Wealth Fund with KSh 10.4 billion, and the 27 funds outside the largest fifteen hold KSh 7.0 billion between them.

<figure>
  <img src="/assets/img/kenya-special-funds/fund_sizes.png" alt="Horizontal bars of the fifteen largest special funds in June 2026, led by Mansa-X Special Fund KES at 164 billion, then Mansa-X USD at 21, Oak Multi Asset Special KES Fund at 19 and Madison Wealth Fund at 10, with the rest under 7 billion and a note that the other 27 funds hold 7.0 billion between them">
</figure>

The number of funds keeps growing while most stay small. There were 29 special funds in March 2025, 22 of them under KSh 1 billion, and there were 42 in June 2026, 29 of them under KSh 1 billion. Measured by manager, the Herfindahl-Hirschman index was 5,667 in June 2026 and the five largest managers held 91.2% of the money. In currency terms 88.5% of special fund assets are in shilling funds, 11.4% in dollar funds and 0.1% in Sanlam's sterling fixed income fund.

<figure>
  <img src="/assets/img/kenya-special-funds/fund_strip.png" alt="Dot strip of every special fund in the CMA's fund-by-fund tables for March, June, September and December 2025 and June 2026 on a log scale from 1 million to 100 billion shillings, with Mansa-X funds in orange near the top, most other funds below the 1 billion line, and the count under 1 billion rising from 22 of 29 to 29 of 42">
</figure>

## What Mansa-X says it returned

Each fact sheet prints the fund's return for every quarter since the middle of 2022 as a bar chart, and for every year since 2019. The shilling fund has reported a gain in every one of the 18 quarters from the second quarter of 2022 to the third quarter of 2026, between 2.61% in the last quarter of 2022 and 6.05% in the second quarter of 2025. Over the same period the 91-day Treasury bill paid between about 1.9% and 4.1% a quarter. These are returns after the fund's 5% annual charge, which the fact sheets call net.

<figure>
  <img src="/assets/img/kenya-special-funds/quarterly_returns.png" alt="Bars of the Mansa-X shilling fund's quarterly net return from the second quarter of 2022 to the third quarter of 2026, every bar between 2.61% and 6.05%, with a line for the Treasury bill's quarterly share of its annual rate between about 2% and 4% and a dashed line for inflation over each quarter">
</figure>

By year, the shilling fund reported 19.01% for 2019, 18.75% for 2020, 15.45% for 2021, 15.59% for 2022, 18.01% for 2023, 19.53% for 2024 and 20.74% for 2025. Against the average 91-day Treasury bill rate in each year, that is between 4.31 points more, in 2024 when bills paid 15.22%, and 12.44 points more, in 2025 when they paid 8.30%. After inflation the reported return was between 5.98% in 2022 and 16.06% in 2024. I only use inflation from 2020, because the IMF's price index changes basket during 2019 and gives that year a figure well above the one the Kenya National Bureau of Statistics published.

<figure>
  <img src="/assets/img/kenya-special-funds/annual_returns.png" alt="Grouped bars for 2019 to 2025 of the Mansa-X shilling fund's yearly net return between 15.45% and 20.74%, the 91-day Treasury bill's average rate between 6.9% and 15.2%, and inflation from 2020 between 3% and 9%">
</figure>

The yearly figure is put together in a way I didn't expect. In all six years I could check, the printed annual return is the four quarterly returns added up, not compounded. Compounding the same quarters gives a higher number every time. For the shilling fund that is 19.26% instead of 18.01% for 2023, 21.00% instead of 19.53% for 2024 and 22.40% instead of 20.74% for 2025, and the dollar fund's years are 0.56 to 0.68 points higher too. So the yearly figure on the fact sheet understates what the quarters imply. The growth figure on the same sheet, which shows what KES 1,000,000 invested at the start would be worth now, does compound the quarters, and five of its six steps between sheets match the compounded quarterly returns to within 0.003%. By September 2026 it stood at KSh 3,987,637.87, which works out at roughly 19.5% a year since January 2019.

<figure>
  <img src="/assets/img/kenya-special-funds/summed_vs_compounded.png" alt="Dot plot for the shilling fund's 2023 to 2025 and the dollar fund's 2023 to 2025, comparing the printed yearly return, which is the four quarters added, with the four quarters compounded, which is higher by 1.25 to 1.66 points for the shilling fund and 0.56 to 0.68 points for the dollar fund, with the printed gross return further right">
</figure>

The dollar fund reported 12.10% for 2023, 12.50% for 2024 and 13.37% for 2025, in dollars. For anyone who measures their money in shillings the result depends almost entirely on the exchange rate. The shilling lost a lot of ground against the dollar in 2023, so 12.10% in dollars was 42.16% in shillings at the year-end rate. In 2024 the dollar lost 17.4% of its value in shillings and the dollar fund's 12.50% became a loss of 7.04%. In 2025 the rate barely moved and the two figures were almost the same.

<figure>
  <img src="/assets/img/kenya-special-funds/usd_in_shillings.png" alt="Paired bars for 2023, 2024 and 2025 of the Mansa-X dollar fund's return in dollars, 12.1%, 12.5% and 13.4%, and in shillings at the year-end exchange rate, 42.2%, minus 7.0% and 13.1%, with the change in shillings per dollar under each year">
</figure>

## What the accounts show

The fact sheets say what the fund returned. The audited accounts say where the money came from, and for the shilling fund that is mostly abroad. Its total income was KSh 3.7 billion in 2023, KSh 6.4 billion in 2024 and KSh 17.2 billion in 2025, and income from offshore trading made up 79%, 78% and 75% of it. In 2025 offshore trading brought in KSh 12.85 billion, Kenyan government and sovereign debt KSh 2.03 billion, fair value gains KSh 1.25 billion, credit instruments and deposits KSh 0.88 billion and everything else KSh 0.19 billion.

<figure>
  <img src="/assets/img/kenya-special-funds/income_sources.png" alt="Stacked bars of the Mansa-X shilling fund's income by source for 2023, 2024 and 2025, totalling 3.7, 6.4 and 17.2 billion shillings, with offshore trading making up 79%, 78% and 75%">
</figure>

The fund's financial services charge was KSh 0.80 billion in 2023, KSh 1.22 billion in 2024 and KSh 3.60 billion in 2025, which is 21.4%, 19.1% and 20.9% of total income. In other words a fifth of what the fund earns goes to the manager before anything reaches the investors. As a share of the average of the opening and closing balances owed to unit holders the charge was 5.03%, 4.16% and 4.92%, which is close to the 5% a year the fact sheet states. An average of two year-end balances is only a rough measure of what a fund this fast-growing held during the year, so I wouldn't read much into 2024 coming out lower.

<figure>
  <img src="/assets/img/kenya-special-funds/charge_waterfall.png" alt="Waterfall for 2025 from offshore trading income of 12.85 billion shillings, adding fair value gains, government debt, credit and deposits and other income to a total of 17.20 billion, then subtracting the 5% charge of 3.60 billion to leave 13.60 billion for investors">
</figure>

The fact sheets also set a performance fee of 10% of returns above a hurdle of 25% for the shilling fund and 15% for the dollar fund. In all three years the accounts' total expenses are the financial services charge and nothing else, so no performance fee was charged. That is worth noting for 2025, when the gross return printed on the fact sheet was 25.74%, above the shilling hurdle. The fact sheet doesn't say exactly how the hurdle is measured, so I can't tell from the documents whether a fee would have been due. The printed gross is also not an independent figure, since in all eleven fund years it is exactly the net return plus five points.

Money moved in and out in large amounts. Investors put KSh 9.5 billion into the shilling fund in 2023, KSh 23.6 billion in 2024 and KSh 77.9 billion in 2025, and took out KSh 5.3 billion, KSh 9.2 billion and KSh 23.4 billion. Every year the redemptions came to about a third of the fund's average balance, 33.4%, 31.4% and 32.1%, even though new money is locked in for six months.

<figure>
  <img src="/assets/img/kenya-special-funds/flows.png" alt="Grouped bars of money into and out of the Mansa-X shilling fund and the surplus credited to investors for 2023, 2024 and 2025, with money in rising from 9.5 to 77.9 billion shillings, money out from 5.3 to 23.4 billion and the surplus from 2.9 to 13.6 billion, and the fund's balance rising from 12.4 to 107.1 billion over the three years">
</figure>

The balance sheet shows how much of that money sits abroad. Offshore investments were 55.6% of the shilling fund's assets at the end of 2023, when another 18.3% was receivables, 74.3% at the end of 2024 and 53.8% at the end of 2025. The drop in 2025 is mostly a move into Kenyan government and sovereign bonds, which went from 1.6% of the fund to 24.9%. Three of the fact sheets give a regional split of the shilling fund's exposure that I could read in full, and the Americas were 45%, 53% and 53% of it in June 2025, December 2025 and March 2026, with Africa at 31%, 23% and 25%.

<figure>
  <img src="/assets/img/kenya-special-funds/asset_mix.png" alt="Horizontal stacked bars of the Mansa-X shilling fund's assets at the end of 2023, 2024 and 2025, with offshore investments at 56%, 74% and 54%, Kenyan government and sovereign bonds growing to 25% in 2025, and bank deposits, credit, shares and receivables making up the rest">
</figure>

<figure>
  <img src="/assets/img/kenya-special-funds/geography.png" alt="Horizontal stacked bars of the Mansa-X shilling fund's exposure by region on the June 2025, December 2025 and March 2026 fact sheets, with the Americas at 45%, 53% and 53%, Africa at 31%, 23% and 25%, and Europe at 16% to 18%">
</figure>

The top holdings on the fact sheets are less concentrated than I expected for a fund this size. At the end of 2025 the largest line was a block labelled fixed income instruments at 14.03%, then interest rate derivatives at 5.07% and an S&P 500 position at 2.90%. The largest single company was Alphabet at 1.94%, followed by Advanced Micro Devices, Goldman Sachs and Eli Lilly at between 1.5% and 1.9%. The interest rate derivatives line and the regional split are as close as the documents get to explaining how the fund handled the dollar's 15.8% fall against the shilling in the first quarter of 2024, a quarter in which it still reported 5.62%. Neither the accounts nor the fact sheets say how much of the offshore book is hedged back to shillings.

<figure>
  <img src="/assets/img/kenya-special-funds/top_holdings.png" alt="Horizontal bars of the ten largest holdings of the Mansa-X shilling fund at 31 December 2025, led by fixed income instruments at 14.03%, interest rate derivatives at 5.07% and the S&P 500 at 2.90%, with single companies Alphabet, Advanced Micro Devices, Goldman Sachs and Eli Lilly highlighted at between 1.52% and 1.94%">
</figure>

## What a buyer accepts in return

Put together, the documents describe what a Mansa-X investor signs up for in exchange for those returns. The shilling fund's minimum is KSh 250,000 and the dollar fund's USD 2,500, well above the regulatory floor of KSh 100,000, and money is locked in for six months, after which there is no redemption charge. The 5% annual charge is taken on the balance whether the fund does well or not, and in 2025 it came to a fifth of everything the fund earned. Around three quarters of the income depends on markets outside Kenya, and the investor's return depends on how well that exposure is hedged, which the documents don't show. The regulations also allow a special fund to borrow, to keep up to 80% of its assets in alternative investments and to put a quarter with one counterparty, none of which a money market fund may do. None of this makes the fund a good or bad choice, but it is a different product from a money market fund, and the CMA's statistics now put the two side by side in the same tables.

## Checking the documents

Before trusting any of these figures I checked the documents against themselves and each other. The special funds in each CIS table should add up to their total and to the special funds line in the fund-type table, and fund types to the industry total. Every approval I transcribed should be named in its press release. Each fact sheet should print the same quarterly returns as the sheets before it, gross should be net plus the charge, the yearly return should match the quarters and the growth figure should compound them. In the accounts, income less charges should equal the surplus, asset lines should add up to total assets, unit holder balances should roll forward from the opening balance, and each comparative figure should match the year it was first printed in. That is 354 checks, and 343 pass.

<figure>
  <img src="/assets/img/kenya-special-funds/checks.png" alt="Horizontal bars for sixteen kinds of check, mostly entirely blue for passed, with orange segments for failures whose cause was found in the PDF on the special funds total label, quarterly returns printed consistently, the growth figure, unit holder balances and comparative figures, 343 of 354 in total">
</figure>

I traced each of the other eleven back to the PDF and wrote the cause into a seed file, and the build fails if a new failure appears without one. Two are labels. The special funds tables in the March 2025 and June 2026 CIS reports close with a row called "Total Balanced Funds AUM", although the amount is the special funds total. Two more are the dollar fund's quarterly chart, which on the March 2024 and December 2024 sheets labels the fourth quarter of 2023 as the fourth quarter of 2024. Four are the growth figure. The March 2024 shilling figure is about 0.17% lower than the later sheets imply, and the dollar fund's figure is USD 14,949.02 on both the December 2025 and March 2026 sheets although the fund returned 2.88% in between. Its steps into December 2025 and September 2026 don't follow from the printed returns either. The 2025 accounts account for three. Note 10 closes the shilling fund's unit holder balances KSh 237,560,034 above the balance sheet, which is exactly the withholding tax payable in note 11, and the 2025 report restates 2024's credit instruments net of a KSh 296,840,476 expected credit loss allowance that the 2024 report showed as a separate line.

## How I built it

The CMA documents go through `pdftotext -layout` and the same parsers as in the money market project, which keep the file, page and line of every value. The fact sheets needed a different approach, because the returns are printed as labels on bar charts. I ran `pdftotext -bbox` to get the position of every word and assigned each percentage to the quarter label underneath it, which is how I could tell when two bars carried the same label. The accounts parser reads each statement line by line with its note number, current year and prior year columns and the heading above it. Long labels often wrap and leave their amounts on the next line, so a line that holds only amounts is joined to the text above it, and a note number that lands in the first amount column is moved back out.

Everything else is dbt on Postgres 16, with 36 models, six seed files and 27 tests. The seeds map each CIS row to a manager and fund, map each account line to a measure, hold the 54 approvals transcribed from the press releases and explain each known problem in the sources. The fiddliest part was the statement of changes in unit holder balances. The 2025 accounts print each year as its own one-column block, one below the other, so the column a figure sits in says nothing about its year. The staging model numbers the blocks by counting the dated lines above each row and gives every line in a block the year printed inside it.

{% raw %}
```sql
blocks as (
    select *, count(year_in_label) over (partition by file, fund, page order by line) as block
    from classified
),

dated as (
    select *,
           case when kind = 'changes'
                then max(year_in_label) over (partition by file, fund, page, block) end as block_year
    from blocks
)
```
{% endraw %}

The intermediate model then takes each figure from the face of the statements when they itemise it and from the notes when they don't, and keeps the prior year column, which is where 2023 comes from. The tests check that every document in the manifests was loaded, that every fund row in the CIS reports matches exactly one fund pattern, that no fund, return or audited figure appears twice, that the shilling fund's income sources add up to its total income, and that no check fails without an explanation.

## The dashboards

There are five dashboards in Metabase, defined in a YAML file in the repository and deployed through the API. The first covers special funds in the industry and the CMA's approvals, the second the funds and their managers with a manager filter, the third Mansa-X's returns, the fourth its accounts and holdings, and the fifth the checks with a filter by check.

<figure>
  <img src="/assets/img/kenya-special-funds/dashboard-market.png" alt="Metabase dashboard with special fund assets of 252.8 billion shillings, a 26.6% share of unit trust assets, a 74.6% Mansa-X share of special funds and 42 funds, an area chart of the special fund share since 2020, stacked bars of Mansa-X and other special funds, a step line of approvals, approvals by manager and a table of every approval">
</figure>

<figure>
  <img src="/assets/img/kenya-special-funds/dashboard-managers.png" alt="Metabase dashboard with a table of special funds in June 2026 led by Mansa-X KES at 163.84 billion, bars of special fund assets each quarter, lines for the largest fund, the four Mansa-X funds and the largest five managers, the Herfindahl index by quarter, funds by size, a currency donut, a median fund of 503 million and 21 managers">
</figure>

<figure>
  <img src="/assets/img/kenya-special-funds/dashboard-returns.png" alt="Metabase dashboard with the shilling fund's 2025 return of 20.74% as printed and 22.40% compounded, a Treasury bill average of 8.30% and no loss-making quarters, quarterly bars against the Treasury bill and inflation, a table of printed, compounded and gross returns, yearly returns against the Treasury bill and inflation, and the dollar fund in dollars and shillings">
</figure>

<figure>
  <img src="/assets/img/kenya-special-funds/dashboard-accounts.png" alt="Metabase dashboard with 2025 income of 17.2 billion shillings, a charge of 3.6 billion, a charge share of 20.9% and an offshore asset share of 53.8%, stacked income by source, a waterfall from income to surplus, money in and out, assets by type, regional exposure, top holdings and every audited figure">
</figure>

<figure>
  <img src="/assets/img/kenya-special-funds/dashboard-checks.png" alt="Metabase dashboard with checks by type, a 96.9% pass rate, no failures without a cause, figures read by source, a table of failed checks and why, and the fact sheets' growth figure step by step against the compounded quarters">
</figure>

The most useful thing the CMA could add would be a yearly return for every special fund, calculated the same way for all of them and net of fees, next to the sizes it already publishes. At the moment the only returns available for any special fund are the ones its manager prints, and as the yearly figures here show, even a careful fact sheet can be put together in a way that a reader wouldn't assume.

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [industry_quarterly.csv](/assets/data/kenya-special-funds/industry_quarterly.csv) | 26 | Total unit trust assets, special funds, money market funds and Standard Investment Bank by quarter from March 2020, with shares |
| [special_funds.csv](/assets/data/kenya-special-funds/special_funds.csv) | 170 | Every special fund in the CMA's fund-by-fund tables with its manager, currency, assets, share and rank |
| [special_fund_approvals.csv](/assets/data/kenya-special-funds/special_fund_approvals.csv) | 54 | Every special fund named in a CMA press release, with the number of classes and the release it comes from |
| [mansa_x_quarterly_returns.csv](/assets/data/kenya-special-funds/mansa_x_quarterly_returns.csv) | 34 | Each Mansa-X fund's quarterly net return with the Treasury bill, inflation and the exchange rate for the quarter |
| [mansa_x_annual_returns.csv](/assets/data/kenya-special-funds/mansa_x_annual_returns.csv) | 11 | Yearly net and gross returns as printed, the quarters added and compounded, the Treasury bill, inflation and the dollar fund in shillings |
| [mansa_x_accounts.csv](/assets/data/kenya-special-funds/mansa_x_accounts.csv) | 261 | Every audited figure for both funds for 2023 to 2025 with the report, page and column it comes from |
| [mansa_x_size.csv](/assets/data/kenya-special-funds/mansa_x_size.csv) | 38 | The size of the Mansa-X funds from the accounts, fact sheets, CIS reports and bulletins |
| [mansa_x_portfolio.csv](/assets/data/kenya-special-funds/mansa_x_portfolio.csv) | 175 | Top holdings and regional exposure from each fact sheet |
| [checks.csv](/assets/data/kenya-special-funds/checks.csv) | 354 | Every check with its status and, for failures, the cause |
