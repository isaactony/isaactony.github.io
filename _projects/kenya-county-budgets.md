---
title: Kenya's county budgets, read from 2,179 pages of PDFs
summary: Three years of Controller of Budget reports, extracted from PDF, rebuilt and checked in dbt, and served in Metabase. Counties left KES 107 billion of development money unspent in FY 2025/26.
date: 2026-12-11
tools: Python, Postgres, dbt, Metabase
image: /assets/img/kenya-county-budgets/development-unspent.png
---

Kenya's 47 counties spent 54.2% of their development budgets in FY 2025/26, down from 57.5% two years earlier. Over the same period the development money left unspent at year end grew from KES 80.7 billion to KES 107.0 billion, while recurrent spending on salaries and running costs held close to 90% every year.

Those numbers come from the Controller of Budget's annual County Governments Budget Implementation Review Reports for FY 2023/24, 2024/25 and 2025/26. Together the three reports run to 2,179 pages and publish their county tables only as PDF. I extracted nine of those tables, rebuilt them in a Postgres warehouse with dbt, checked every printed total and rate against its own inputs, and put the result in five Metabase dashboards.

Out of 1,833 checks, two failed, and both are mistakes in the FY 2024/25 report itself. This article covers what the numbers show first, then how the pipeline works.

## Development budgets

<figure>
  <img src="/assets/img/kenya-county-budgets/development-unspent.png" alt="Stacked bars of county development budgets by year, split into spent and unspent. Unspent rises from KES 80.7 billion in FY 2023/24 to KES 107.0 billion in FY 2025/26 as the share spent falls from 57.5% to 54.2%.">
  <figcaption>Controller of Budget county budget implementation reports, FY 2023/24 to 2025/26. Absorption tables, all 47 counties.</figcaption>
</figure>

Development budgets pay for roads, clinics, water and other capital projects. They grew 23% over the three years, from KES 189.9 billion to KES 233.7 billion. Development spending grew only 16%, so each year a larger amount was left unspent.

Recurrent budgets tell a different story. Counties spent 90.5%, 90.7% and 89.2% of them, year after year. Salaries and running costs get paid, and the shortfall falls almost entirely on projects.

## Which counties fall behind

<figure>
  <img src="/assets/img/kenya-county-budgets/development-by-county.png" alt="Dot plot of the share of development budget spent by each of the 47 counties in FY 2023/24 and FY 2025/26, sorted by the latest year. Kisumu, Siaya and Nairobi are below 30%. Narok fell from 90% to 34%.">
  <figcaption>Controller of Budget absorption tables, FY 2023/24 and 2025/26. Rates recomputed from spending and budget.</figcaption>
</figure>

The decline is not spread evenly. Kisumu and Nairobi have been near the bottom in all three years, at 37%, 29% and 26% for Kisumu and 39%, 29% and 28% for Nairobi. Kisii is the one low performer that improved, rising from 29% to 41%.

The sharpest falls came from counties that used to lead. Narok spent 90% of its development budget in FY 2023/24, the highest of any county, and 34% two years later. Siaya fell from 65% to 27% and Homa Bay from 86% to 56%. At the top in FY 2025/26 are Kilifi at 85%, Wajir at 83% and Mandera at 80%.

In shillings, the largest gap is Nairobi's. It left KES 9.6 billion of development budget unspent in FY 2025/26, followed by Kiambu at KES 5.7 billion and Kisumu at KES 5.0 billion.

## Pending bills

<figure>
  <img src="/assets/img/kenya-county-budgets/pending-bills.png" alt="Stacked bars of pending bills at 30 June for Nairobi and the other 46 counties. Totals are KES 182.0, 183.0 and 172.5 billion. Nairobi's share is 118.4, 86.8 and 86.9 billion, between 195% and 280% of its budget.">
  <figcaption>Controller of Budget pending bills tables (trade payables in FY 2025/26), executive and county assembly combined.</figcaption>
</figure>

Pending bills are invoices a county has received but not paid by 30 June. Across all counties they barely moved over the three years, from KES 182.0 billion to KES 183.0 billion and then KES 172.5 billion. Behind them are suppliers and contractors waiting to be paid.

Nairobi dominates the total. In FY 2023/24 it owed KES 118.4 billion, 65% of the national figure and 280% of its own budget. That fell to KES 86.8 billion the next year, but the other 46 counties added almost KES 33 billion at the same time, so the total stayed flat. The report tables do not explain Nairobi's drop.

Outside Nairobi, Kilifi owed the most in FY 2025/26 at KES 8.1 billion, which is 40% of its budget. Machakos and Taita-Taveta owed 30% and 28% of theirs.

## Own-source revenue

<figure>
  <img src="/assets/img/kenya-county-budgets/own-source-revenue.png" alt="Stacked bars of own-source revenue by year, split into ordinary revenue and FIF and AiA, with each year's target marked. Collection reaches 90.3% of a KES 106.5 billion target in FY 2025/26.">
  <figcaption>Controller of Budget own-source revenue tables, FY 2023/24 to 2025/26. FIF is the Facility Improvement Fund, AiA is appropriations in aid.</figcaption>
</figure>

Revenue is the one clear improvement. Counties raised KES 96.1 billion of their own money in FY 2025/26, up from KES 58.9 billion two years earlier, and reached 90.3% of their combined target.

Most of that growth came from one stream. FIF and AiA, which is largely fees kept by county hospitals, rose from KES 16.7 billion to KES 40.4 billion. Ordinary revenue from rates, permits and fees was flat at about KES 42 billion for two years before rising to KES 55.7 billion.

County results vary widely. Fifteen of the 47 counties met their target in FY 2025/26, up from ten. Siaya collected 27% of its target, Kajiado 49% and Kisumu 50%, while Mombasa reported 252% and Garissa 166%. Rates that high usually say more about how the target was set than about collection.

## Getting tables out of 600-page PDFs

The three reports are 637, 607 and 935 pages long. They were typeset in InDesign, so each page has a real text layer and no OCR is needed. The work is in finding the right tables and putting every number back in the right column.

### Finding the tables by title

Table numbers move from year to year. The absorption table is Table 2.3 in the FY 2023/24 report and Table 2.5 in the two later ones. So the extractor ignores numbers and matches each table by its title, with a regular expression per table.

| Table | FY 2023/24 | FY 2024/25 | FY 2025/26 |
| --- | --- | --- | --- |
| Budget, spending and absorption | 2.3, page 28 | 2.5, page 52 | 2.5, page 43 |
| Own-source revenue | 2.1, page 24 | 2.1, page 46 | 2.1, page 36 |
| Pending bills | 2.5, page 31 | 2.9, page 58 | 2.10, page 51 |

Two things nearly broke this. The table of contents repeats every title, so lines with dot or dash leaders are skipped. And FY 2025/26 renamed pending bills to "trade payables", so that pattern accepts either phrase. Only chapter 2 headings count, since that chapter holds the tables that compare all 47 counties.

```python
TABLES = {
    "absorption": re.compile(r"County Budget Allocation, Expenditure,? and Absorption Rate", re.I),
    "own_source_revenue": re.compile(r"Own Source Revenue Collection", re.I),
    "pending_bills": re.compile(r"(Pending Bills|Trade Payables) for the Counties", re.I),
}
```

### Reading the rows

`pdftotext -layout` keeps the printed column layout as spaces. The script splits each page on form feeds, starts at the table heading and reads down until it reaches the Total row, following the table across page breaks for up to six pages. Running headers and page numbers are dropped on the way.

Each line is cut into cells wherever there are two or more spaces in a row. Text before the first number is the county label, and everything after it is a value. Values are kept exactly as printed, such as "1,234.56", "-" or "(12.40)", so that typing and units happen later where they can be tested.

### Blank cells and wrapped names

Splitting on spaces fails when a cell is empty. A row with eight values in a nine-column table gives no hint of which column is missing. The fix uses the fact that numbers are right-aligned. For each page, the script takes the rows that have every column and records where each column ends on the line. Every value is then placed in the column whose end position is nearest, and the script stops if two values land in the same column.

```python
for text, end in values:
    j = min(range(width), key=lambda k: abs(anchors[k] - end))
    if cells[j] is not None:
        sys.exit(f"page {page} line {line}: two values fall in column {j + 1}: {raw.strip()}")
    cells[j] = text
```

Long county names also wrap. "Elgeyo/" can sit on the line above its numbers and "Marakwet" on the line below. When a row of numbers has no label, the script joins the short text fragments directly above and below it. A row with no label and no fragments is a formula line under the header, such as "100 100 100", and is skipped.

The output is one CSV row per table line with the report year, table, page, line number, label, the cells as JSON and the raw line. That gives 432 rows: 47 counties and a Total row for each of nine tables. Every number in the warehouse can be traced back to its page and line in the PDF.

## Modelling in dbt

The CSV is loaded as text into a `raw` schema in Postgres 16, next to a `raw.cob_reports` table holding each PDF's SHA-256, size and page count. Everything after that is dbt 1.12, in three layers: staging views, intermediate tables and marts.

### Units live in a seed, not in code

The reports change their units without warning. The FY 2023/24 revenue and pending bills tables are in shillings, while FY 2024/25 prints the same tables in KES millions. FY 2024/25 and 2025/26 also add columns, such as each county's budget and the share of it owed in pending bills.

So a seed, `table_columns.csv`, says what each column means. It has 75 rows, one per report year, table and position, each naming a measure and a unit of `kes`, `kes_million` or `percent`. A new report year means adding rows to the seed, not changing SQL.

```csv
report_fy,table_key,position,measure,unit
2023/24,absorption,1,recurrent_budget,kes_million
2023/24,absorption,2,development_budget,kes_million
2023/24,absorption,7,recurrent_absorption_printed,percent
```

### Staging

`stg_cob__table_rows` matches each label to a county. Labels are cut down to lower-case letters, which removes footnote asterisks, apostrophes, hyphens and the slash in "Elgeyo/Marakwet". They are then joined to a seed of the 47 official county codes. Only one label needed an alias, "Nairobi City".

`stg_cob__table_values` unnests the JSON cells with their position, joins each to the seed and converts the printed text into a number. A dash becomes zero, brackets mean a negative and `kes_million` values are multiplied by a million, so every amount in the warehouse is in shillings.

```sql
case
    when cell is null then null
    when cell ~ '^[-–—]$' then 0
    else (case when cell ~ '^\(.*\)$' then -1 else 1 end)
         * regexp_replace(cell, '[^0-9.]', '', 'g')::numeric
end as printed_value
```

### Marts

The intermediate model pivots values into one row per county, year and table. The marts are `fct_county_budget`, `fct_county_revenue` and `fct_county_pending_bills`, with `dim_county`, a scorecard that ranks counties within each year, and two audit marts covered below.

Absorption rates are recomputed from spending and budget rather than taken from the page. The printed rates are kept in separate `_printed` columns so the two can be compared.

### Tests that fail the build

Four singular tests guard the extraction itself:

- every table has exactly 47 counties and one Total row
- every row label matches a county
- every cell position has a definition in the seed
- the report arithmetic check, set to warn rather than fail, because the reports do contain errors

The full build passes with one warning, which is the two report errors described next.

## Checking the reports against themselves

Every table in these reports contains its own arithmetic. A total budget is recurrent plus development, a grand total is executive plus assembly, and a printed rate is one column divided by another. If the extraction put a number in the wrong column, these identities break. So `mart_report_checks` tests all of them, row by row, and keeps the page and line of every result.

| Check | What it tests | Checks | Failed |
| --- | --- | ---: | ---: |
| Sum | Parts add up to the printed total in each row | 1,008 | 1 |
| Rate | Printed rates match the rate computed from the amounts | 672 | 1 |
| Cross-table | Each county's budget in the pending bills table matches the absorption table | 94 | 0 |
| Total row | The printed Total equals the sum of the 47 counties | 59 | 0 |

The tolerances allow for rounding in the source. Sums can be out by KES 150,000, which covers values rounded to two decimals of a million. Rates can be out by one percentage point. Total rows can be out by KES 1 million.

The cross-table check matters most for trust. It compares two tables that sit six to eight pages apart, extracted separately, and all 47 counties match in both FY 2024/25 and 2025/26. That rules out a whole class of column and row slips.

### The two failures

Both are in the FY 2024/25 report and both are in the source, not the extraction. The raw lines kept from the PDF show both values printed exactly as below.

| Table | Row | Page, line | Printed | Should be |
| --- | --- | --- | ---: | ---: |
| Own-source revenue | Total, revenue performance (%) | 47, 40 | 4,145 | 76.76 |
| Pending bills | Total, grand total (KES million) | 59, 53 | 183,028.75 | 183,028.25 |

The first is a value in the wrong cell, since a rate of 4,145% is not possible here. The second is a KES 0.5 million gap between the grand total and the executive and assembly totals it is meant to sum.

The same report is also inconsistent in its text. It gives FY 2024/25 pending bills as KES 183.06 billion in one passage and KES 176.80 billion in another, while chapter 2 gives KES 183.03 billion. Anyone quoting the report could pick any of the three. The table extracted here sums to KES 183,028.75 million, which agrees with chapter 2.

<figure class="wide bordered">
  <img src="/assets/img/kenya-county-budgets/dashboard-report-checks.png" alt="The Report checks dashboard in Metabase, listing checks by report and table, the two failures with page and line, and the three source PDFs with their page counts, sizes and SHA-256 hashes.">
  <figcaption>The Report checks dashboard. Every failure carries its page and line in the source PDF.</figcaption>
</figure>

## Dashboards as code

The marts are served through Metabase 0.63, running in Docker beside the warehouse. Metabase connects as `metabase_reader`, a Postgres role that can read the `marts` schema and nothing else.

None of the dashboards were built by clicking. A single `metabase.yml` file defines everything: four models, three metrics, 25 questions and five dashboards, with each card's position on the grid. A Python script deploys it through the Metabase API with an API key. It matches cards by name, updates them in place and archives any card that is no longer in the file, so running it twice changes nothing.

```yaml
metrics:
  - name: Development budget spent
    model: County budget
    description: Development spending as a share of the development budget.
    aggregation: [/, [sum, "@development_spend"], [sum, "@development_budget"]]
```

<figure class="wide bordered">
  <img src="/assets/img/kenya-county-budgets/dashboard-overview.png" alt="The County budgets overview dashboard in Metabase, with headline numbers for FY 2025/26, three-year trend charts and a table of all 47 counties.">
  <figcaption>The County budgets overview dashboard, as the read-only viewer sees it.</figcaption>
</figure>

### What is in the file

- **Models** give the marts readable column names and formats, such as KES amounts and whole-number percentages.
- **Metrics** define development spent, recurrent spent and revenue against target once, as a ratio of sums rather than an average of county rates. A county with a large budget then weighs as much as its money does.
- **Dashboard filters** for financial year default to FY 2025/26, so the latest year is what a visitor sees first.
- **Three-year trend cards** are written in SQL on purpose, so the year filter cannot cut them down to one bar.

### The five dashboards

| Dashboard | What it holds |
| --- | --- |
| County budgets overview | Headline numbers, three-year trends and a table of all 47 counties |
| Development spending | Share spent by county, the three-year change and the money left unspent |
| Pending bills | Bills by county, bills against budget and Nairobi against the other 46 |
| Own-source revenue | Collection against target by county and by revenue stream |
| Report checks | Every check by report and table, the two failures and the source PDFs with their hashes |

A second script signs in as a read-only viewer account, opens each dashboard in headless Chrome and saves a screenshot of the whole page and of each card. Those images were reviewed after each deploy. That review caught a chart that had put recurrent and development rates on two different axes, and county charts that had folded nine counties into an "Other" bar.

## Limits and next steps

The numbers measure money released and spent against the approved budget. They do not say whether a project was finished or worth its cost, and a low rate can mean a budget was inflated rather than that work stalled.

Pending bills are reported by the counties themselves. The FY 2025/26 report calls them trade payables, and the warehouse keeps that term in a `term_used` column because the definition may have shifted with the name. Part of the revenue growth also comes from Facility Improvement Fund collections at county hospitals, which are reported differently from ordinary revenue such as rates and fees.

Three years is a short series. The Controller of Budget has published these reports since FY 2013/14, and adding a year mostly means adding rows to the `table_columns` seed, as long as the tables keep their titles. The next steps are to load the earlier reports and add a scheduled job that rebuilds and re-checks everything when a new report comes out. Another is to extract the county chapters, which break spending down by department.

## Data

All the data behind this article can be downloaded as CSV. Amounts are in Kenyan shillings, and rates are fractions, so 0.542 means 54.2%.

| File | Rows | What it holds |
| --- | ---: | --- |
| [county_budgets_by_county_year.csv](/assets/data/kenya-county-budgets/county_budgets_by_county_year.csv) | 141 | One row per county and financial year: budget, spending, share spent, unspent development budget, own-source revenue against target and pending bills |
| [report_checks.csv](/assets/data/kenya-county-budgets/report_checks.csv) | 1,833 | Every arithmetic check run against the reports, with the page and line it came from, the printed and expected values and whether it passed |
| [cob_extracted_table_rows.csv](/assets/data/kenya-county-budgets/cob_extracted_table_rows.csv) | 432 | The rows exactly as extracted from the PDFs, before any typing, with page, line, cells as printed and the raw text line |

In the first file, `osr_` columns are own-source revenue, `fif_aia` is the Facility Improvement Fund and appropriations in aid, and `pending_bills_term` records whether the report called them pending bills or trade payables. The numbers are the Controller of Budget's, and any reuse should credit that office.

## Sources

- Controller of Budget, County Governments Budget Implementation Review Report, FY 2023/24, FY 2024/25 and FY 2025/26 (annual reports), downloaded from [cob.go.ke](https://cob.go.ke). File hashes are listed on the Report checks dashboard.
