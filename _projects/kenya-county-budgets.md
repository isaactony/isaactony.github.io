---
title: Kenya's counties are spending less of their development budgets
summary: I pulled the county tables out of three Controller of Budget reports and rebuilt them in a database. Counties left KES 107 billion of development money unspent last year, up from 80.7 billion two years earlier.
topic: Public finance
short: County tables pulled out of three Controller of Budget reports and rebuilt in a database.
date: 2026-12-11
tools: Python, Postgres, dbt, Metabase
image: /assets/img/kenya-county-budgets/development-unspent.png
---

Every year the Controller of Budget publishes a long report on how Kenya's 47 county governments used their money. The latest one, covering the year to June 2026, runs to 935 pages. I had been meaning to look at the county tables properly for a while, so I took the last three reports, pulled the tables out of the PDFs and loaded them into a database where I could compare the years and check the arithmetic.

The clearest thing in the numbers is that counties are spending a smaller share of their development budgets each year. In FY 2023/24 they spent 57.5% of the money set aside for roads, water, health facilities and other projects. Last year, FY 2025/26, they spent 54.2%. Because the budgets grew at the same time, the amount left unspent at the end of the year went from KES 80.7 billion to KES 107.0 billion.

<figure>
  <img src="/assets/img/kenya-county-budgets/development-unspent.png" alt="Stacked bars of county development budgets by year, split into spent and unspent. Unspent rises from KES 80.7 billion in FY 2023/24 to KES 107.0 billion in FY 2025/26 as the share spent falls from 57.5% to 54.2%.">
  <figcaption>Development budgets of all 47 counties. Source: Controller of Budget.</figcaption>
</figure>

Salaries and running costs, which make up the recurrent budget, don't show the same slide. Counties spent between 89% and 91% of their recurrent budgets in all three years, so when money arrives late or spending is slow to get going, it is the projects that end up waiting.

## County by county

The national figure hides a lot of variation. Kisumu and Nairobi have been near the bottom for all three years, with Kisumu at 37%, 29% and 26% and Nairobi at 39%, 29% and 28%. Siaya dropped from 65% to 27% in two years. Narok is the strangest case, since it had the highest rate of any county in FY 2023/24 at 90% and was down to 34% by last year. At the other end, Kilifi, Wajir and Mandera all spent 80% or more of their development budgets in FY 2025/26.

<figure>
  <img src="/assets/img/kenya-county-budgets/development-by-county.png" alt="Dot plot of the share of development budget spent by each of the 47 counties in FY 2023/24 and FY 2025/26, sorted by the latest year. Kisumu, Siaya and Nairobi are below 30%. Narok fell from 90% to 34%.">
  <figcaption>Share of development budget spent, FY 2023/24 against FY 2025/26.</figcaption>
</figure>

In shillings, Nairobi left the most unspent last year at KES 9.6 billion, followed by Kiambu at 5.7 billion and Kisumu at 5.0 billion. The summary tables don't say why any particular county fell behind, and I would rather not guess. The county chapters later in each report go into that, and they are what I would read next.

## Pending bills

Pending bills are invoices a county has received but not paid by the end of the financial year, and most of them are owed to suppliers and contractors. The national total has hardly moved in three years. It was KES 182.0 billion in June 2024, 183.0 billion in June 2025 and 172.5 billion in June 2026.

<figure>
  <img src="/assets/img/kenya-county-budgets/pending-bills.png" alt="Stacked bars of pending bills at 30 June for Nairobi and the other 46 counties. Totals are KES 182.0, 183.0 and 172.5 billion. Nairobi's share is 118.4, 86.8 and 86.9 billion, between 195% and 280% of its budget.">
  <figcaption>Pending bills at 30 June, executive and county assembly combined. The FY 2025/26 report calls them trade payables.</figcaption>
</figure>

Half of that belongs to Nairobi, which owed KES 86.9 billion at the end of June 2026, nearly twice its annual budget. Two years earlier the city owed even more, KES 118.4 billion, and the figure fell sharply in FY 2024/25. The national total stayed flat anyway because the other 46 counties added almost KES 33 billion in the same year. The tables don't say whether Nairobi's bills were paid, written down after verification or moved somewhere else, and I would want to know that before reading much into the drop.

Outside Nairobi the largest debtor is Kilifi, at KES 8.1 billion or 40% of its budget. Kilifi also had the best development spending rate last year, which is a reminder that spending a lot and owing a lot can go together.

## Own-source revenue

Revenue is where the news is better. Counties collected KES 96.1 billion of their own revenue in FY 2025/26, compared with 58.9 billion two years earlier, and reached 90% of what they had targeted.

<figure>
  <img src="/assets/img/kenya-county-budgets/own-source-revenue.png" alt="Stacked bars of own-source revenue by year, split into ordinary revenue and FIF and AiA, with each year's target marked. Collection reaches 90.3% of a KES 106.5 billion target in FY 2025/26.">
  <figcaption>Own-source revenue against target. FIF is the Facility Improvement Fund and AiA is appropriations in aid.</figcaption>
</figure>

Most of the increase came from FIF and AiA, which is mainly money that county hospitals collect and keep under the Facility Improvement Fund. That stream went from KES 16.7 billion to 40.4 billion. Ordinary revenue, meaning the rates, permits and fees counties have always collected, stayed at about KES 42 billion for two years and only rose last year, to 55.7 billion. Fifteen counties met their targets in FY 2025/26, up from ten in FY 2023/24. I would treat a few of the individual results with care, though. Mombasa reported 252% of its target and Garissa 166%, which probably tells you more about how those targets were set than about how well the money was collected.

## Getting the tables out of the PDFs

None of this is published as a spreadsheet. The county tables sit in chapter 2 of each report, and the reports are 637, 607 and 935 pages long. Thankfully they were laid out in InDesign and have a proper text layer, so I didn't need any OCR. Almost everything else about the tables changes from one year to the next, though.

I used `pdftotext -layout`, which keeps the columns lined up with spaces, and wrote a Python script that finds each table and reads it line by line. My first version looked the tables up by number, and that broke straight away because the absorption table is Table 2.3 in the FY 2023/24 report and Table 2.5 in the two after it. Matching on the title worked better once I had stopped it from matching the table of contents, which repeats every title with a row of dots after it, and allowed for the FY 2025/26 report renaming pending bills to "trade payables".

| Table | FY 2023/24 | FY 2024/25 | FY 2025/26 |
| --- | --- | --- | --- |
| Budget, spending and absorption | 2.3, page 28 | 2.5, page 52 | 2.5, page 43 |
| Own-source revenue | 2.1, page 24 | 2.1, page 46 | 2.1, page 36 |
| Pending bills | 2.5, page 31 | 2.9, page 58 | 2.10, page 51 |

Reading the rows was the fiddly part. Splitting each line wherever there are two or more spaces works until a cell is empty, and then a row with eight numbers in a nine-column table gives you no way of knowing which column is missing. The numbers are right-aligned, so I used the rows on the same page that have every column filled in to work out where each column ends, and then put each value in the column whose right edge is closest. If two values land in the same column, the script stops instead of guessing.

```python
for text, end in values:
    j = min(range(width), key=lambda k: abs(anchors[k] - end))
    if cells[j] is not None:
        sys.exit(f"page {page} line {line}: two values fall in column {j + 1}: {raw.strip()}")
    cells[j] = text
```

Long county names caused a smaller problem. Elgeyo/Marakwet is printed with "Elgeyo/" on the line above its numbers and "Marakwet" on the line below, which leaves the row itself without a label, so the script joins those two fragments back together. I also kept the page number, the line number and the raw text of every row. That ended up being the most useful thing I did in the whole project, because any odd-looking number could be checked against the PDF in a few seconds. The final extract has 432 rows, which is 47 counties plus a total row for each of the nine tables.

## Modelling and checking

The rows go into Postgres as plain text, and dbt does everything after that. The units turned out to be unstable too. The FY 2023/24 revenue and pending bills tables are in shillings, while the FY 2024/25 versions of the same tables are in millions, and the two later reports add columns the first one doesn't have. Instead of handling that in SQL, I wrote a seed file that lists every column of every table for each year with what it measures and its unit, 75 rows in all. A staging model then unpacks the cells, turns a dash into zero and a number in brackets into a negative, and scales everything to shillings using the seed.

```sql
case
    when cell is null then null
    when cell ~ '^[-–—]$' then 0
    else (case when cell ~ '^\(.*\)$' then -1 else 1 end)
         * regexp_replace(cell, '[^0-9.]', '', 'g')::numeric
end as printed_value
```

Because each table carries its own arithmetic, the data can be checked against itself. A county's total budget should equal recurrent plus development, a printed absorption rate should match spending divided by budget, and the total row should equal the sum of the 47 counties. In the two later reports the pending bills table also prints each county's budget, which should match the budget in the absorption table six to eight pages earlier. I wrote all of these into one dbt model that records every check along with its page and line. It runs 1,833 checks, allowing KES 150,000 of rounding on sums and one percentage point on rates.

Two of them fail, and in both cases the mistake is in the report rather than in my extraction. In the FY 2024/25 revenue table the total row prints a performance of 4,145% where the figures in that row work out to 76.76%. In the same report's pending bills table, the grand total of KES 183,028.75 million is half a million more than the executive and assembly totals it should add up to. The text of that report also quotes the pending bills total three different ways, as KES 183.06 billion, 176.80 billion and 183.03 billion.

<figure class="wide bordered">
  <img src="/assets/img/kenya-county-budgets/dashboard-report-checks.png" alt="The Report checks dashboard in Metabase, listing checks by report and table, the two failures with page and line, and the three source PDFs with their page counts, sizes and SHA-256 hashes.">
  <figcaption>The report checks dashboard in Metabase, with the two failures and the page and line each one comes from.</figcaption>
</figure>

There are also dbt tests that stop the build if a table doesn't have exactly 47 counties and a total, if a row label doesn't match a county, or if a cell has no definition in the seed. The arithmetic checks only warn, since I already know the reports contain two errors and I don't want those to block everything else.

## The dashboards

The results are in five Metabase dashboards, covering an overview, development spending, pending bills, own-source revenue and the report checks. I didn't build them by clicking around the Metabase editor. They are defined in a YAML file with the models, metrics, questions and card positions, and a Python script deploys that file through the Metabase API, updating cards that already exist and archiving any that have been taken out. Metabase connects to the warehouse through a Postgres role that can only read the marts schema.

<figure class="wide bordered">
  <img src="/assets/img/kenya-county-budgets/dashboard-overview.png" alt="The County budgets overview dashboard in Metabase, with headline numbers for FY 2025/26, three-year trend charts and a table of all 47 counties.">
  <figcaption>The overview dashboard.</figcaption>
</figure>

One detail I was careful about is that every rate on the dashboards is a ratio of sums, total development spending over total development budget, rather than an average of the county rates. An average would give Lamu the same weight as Nairobi.

A low spending rate doesn't automatically mean a county did a bad job. Sometimes the budget was never realistic in the first place, and none of these numbers say whether the projects that were paid for actually got finished. Pending bills are also reported by the counties themselves, and the switch to "trade payables" in the latest report may turn out to be more than a change of name.

Three years is a short run, and the Controller of Budget has been publishing these reports for more than a decade. Since the script finds tables by title and the column definitions live in a seed, adding the earlier reports should mostly mean adding rows to that seed, and that is what I plan to do next.

## Download the data

Everything behind this article is available as CSV. Amounts are in Kenyan shillings, and rates are fractions, so 0.542 means 54.2%.

| File | Rows | What it holds |
| --- | ---: | --- |
| [county_budgets_by_county_year.csv](/assets/data/kenya-county-budgets/county_budgets_by_county_year.csv) | 141 | One row per county and financial year with budget, spending, share spent, unspent development budget, own-source revenue against target and pending bills |
| [report_checks.csv](/assets/data/kenya-county-budgets/report_checks.csv) | 1,833 | Every arithmetic check run against the reports, with its page and line, the printed and expected values and whether it passed |
| [cob_extracted_table_rows.csv](/assets/data/kenya-county-budgets/cob_extracted_table_rows.csv) | 432 | The rows exactly as they came out of the PDFs, with page, line, the cells as printed and the raw text |

In the first file, columns starting with `osr_` are own-source revenue, `fif_aia` is the Facility Improvement Fund and appropriations in aid, and `pending_bills_term` records whether the report called them pending bills or trade payables. The figures are the Controller of Budget's, so please credit that office if you reuse them.

The reports are the Controller of Budget's County Governments Budget Implementation Review Reports for FY 2023/24, 2024/25 and 2025/26, available from [cob.go.ke](https://cob.go.ke).
