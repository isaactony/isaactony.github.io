---
title: Medical cover grew to 41% of Kenya's general insurance, and three quarters of it goes back out in claims
summary: I rebuilt ten years of the Insurance Regulatory Authority's quarterly statistics, insurer by insurer and class by class. Medical premium went from KES 38.2bn in 2016 to 93.3bn in 2025, from 31.4% to 41.1% of general premium, and medical claims took between 70% and 78% of earned premium every year. Motor fell from 35.9% to 27.1%, and life premium passed general premium for the first time in 2025.
topic: Finance
short: Ten years of IRA quarterly statistics from 33 workbooks and 3 PDFs, modelled in dbt on DuckDB and shown in Streamlit.
date: 2026-12-16
tools: Python, DuckDB, dbt, Streamlit
image: /assets/img/kenya-insurers/share_by_group.png
repo: https://github.com/isaactony/kenya-insurers
---

I wanted to see what Kenyan insurers actually sell, and whether they make money on it, one company at a time rather than from the headline totals. The Insurance Regulatory Authority publishes a statistics workbook every quarter with each insurer's premium, claims and claims ratio for every class of business, from aviation to medical. Each workbook is a snapshot, so I put ten years of them together.

The clearest change is medical cover. In 2016 it brought in KES 38.2bn, 31.4% of what insurers wrote in general business. By 2025 it brought in 93.3bn, 41.1% of the total, and it had overtaken motor in 2020. Throughout that time insurers paid out between 70% and 78% of their earned medical premium in claims, more than in the business as a whole.

<figure>
  <img src="/assets/img/kenya-insurers/share_by_group.png" alt="Line chart of the share of insurers' general premium by class from 2016 to 2025. Medical rises from 31.4% to 34.4% in 2020 and 41.1% in 2025. Motor falls from 35.9% to 27.1%. All other classes move between 31.9% and 36.5% and end at 31.9%">
</figure>

## Where the numbers come from

IRA's quarterly reports page has a statistics file for every quarter from Q1 2018 to Q2 2026, plus Q4 2016 and Q3 2017. I downloaded all 36 of them, 22 MB in total. Thirty three are Excel workbooks and three, Q3 2018, Q4 2018 and Q4 2020, are PDFs. The Q4 2017 link on the site gives a web page instead of a file, so 2017 is the one year I have no full-year figures for.

Every figure is year to date and in thousands of shillings, so a Q4 file holds the whole year. The workbooks keep the same layout from 2016 to 2026, a column for each of 14 classes followed by the total, with insurers in one block and reinsurers in another. What moves is the appendix numbering. Gross premium by class is Appendix 13 in 2016 and Appendix 18 in 2026, so my parser finds each sheet by its title instead.

The PDFs took more work. Q3 2018 and Q4 2020 have ruled tables that came out cleanly, but most Q4 2018 pages have no ruling lines and space their numbers out one character at a time, with gaps between the digits of one number almost as wide as the gaps between two numbers. I rebuilt those rows from the position of every character, tried several gap widths and kept the one that gave the most rows whose classes add up to their own total. The script stops if any premium or claims row doesn't add up, and in the end every general insurance page in Q4 2018 came out with all 43 company and total rows.

## Building the warehouse

I loaded the parsed cells, 106,014 of them, into DuckDB and modelled them with dbt. The hardest part was the company names. Across the ten years the files use 110 different spellings for general and life companies, and some of the differences are real changes. UAP became Old Mutual General in 2022, Barclays Life became Absa Life in 2020, and Metropolitan Cannon became Cannon General in 2023. A seed file maps every spelling to a company and a brand, and I joined renames into one brand but started a new brand after a merger, so Jubilee Allianz General from 2023 and Sanlam Allianz from late 2025 stand on their own.

The checks compare my company sums with IRA's own total row for every quarter, table and block, and every company's classes with its own total column. All of those match. They also found three quirks in the files. The Q4 2024 workbook adds a block of micro insurers with its own total row and then prints a claims ratio total that is the sum of every company's ratio, over 2,000%. The Q3 2025 workbook has no reinsurers heading, so its five reinsurers sit among the insurers, which is why the seed rather than the file decides which companies are reinsurers. And from 2023 IRA splits life pensions into personal pensions and deposit administration, which I add back together. The checks table ends with 22 checks passing and 10 explained, and all 32 dbt tests and models build cleanly.

The claims ratio needed its own method. IRA prints each company's incurred claims ratio, its claims incurred divided by its net earned premium, but before 2023 it doesn't print the earned premium, so I can't simply add ratios across companies. I recovered each company's earned premium from its claims and its ratio and then added both sides.

{% raw %}
```sql
select
    year, quarter, company, brand, kind, class_name,
    max(value) filter (where measure = 'claims_incurred') / 1000 as claims_incurred_kes_m,
    max(value) filter (where measure = 'claims_ratio') as claims_ratio_published,
    case when max(value) filter (where measure = 'claims_ratio') <> 0
         then max(value) filter (where measure = 'claims_incurred') / 1000
              / (max(value) filter (where measure = 'claims_ratio') / 100)
    end as net_earned_premium_kes_m
from {{ ref('stg_ira__company_values') }}
where book = 'general'
group by all
```
{% endraw %}

For every class above 3% of premium, the industry ratios this gives match IRA's own totals to within 0.1 points in every year where IRA's totals are clean. The small classes, such as aviation and matatu cover, drift further because a few companies print a ratio of 0 for them, so I only report ratios for the larger classes.

## Medical cover

Medical premium grew every year I have, from 38.2bn in 2016 to 51.4bn in 2021 and 93.3bn in 2025. That is 2.4 times its 2016 level, while general premium as a whole grew 1.9 times, from 121.7bn to 227.2bn. Motor grew too, from 43.7bn to 61.5bn, but much more slowly, and its share fell from 35.9% to 27.1%.

<figure>
  <img src="/assets/img/kenya-insurers/medical_premium.png" alt="Bar chart of insurers' gross medical premium in KES billions: 38.2 in 2016, 40.3 in 2018, 42.4 in 2019, 45.0 in 2020, 51.4 in 2021, 54.9 in 2022, 66.3 in 2023, 76.2 in 2024 and 93.3 in 2025">
</figure>

The money doesn't stay with the insurers for long. In 2025 they earned 70.7bn of net medical premium and incurred 54.9bn of medical claims, a ratio of 77.7%. The lowest the medical ratio got in any year was 70.2% in 2020 and the highest 78.0% in 2024. Motor private cover swings more, from 68.4% in 2018 to 85.8% in 2021, and commercial motor rose from 57.8% in 2016 to 78.7% in 2021 before easing to 69.7%. For all classes together the ratio crept up from 62.3% in 2016 to 69.8% in 2025, and medical, now the largest class, is a big part of why.

<figure>
  <img src="/assets/img/kenya-insurers/claims_ratios.png" alt="Line chart of claims incurred as a share of net earned premium from 2016 to 2025. Medical stays between 70.2% and 78.0% and ends at 77.7%. Motor private moves between 68.4% and 85.8% and ends at 73.6%. Motor commercial rises from 57.8% to a peak of 78.7% in 2021 and ends at 69.7%. All classes rise from 62.3% to 69.8%">
</figure>

A claims ratio isn't a profit margin, because commissions and running costs come on top, but a class where three quarters of the premium goes straight back out leaves little room for either. The ratio also differs a lot between the big medical writers. In 2025 Jubilee Health, the largest, had a claims ratio of 81.9% across its business, while Old Mutual General and Britam were both at 67.5%.

Medical is also more concentrated than the market as a whole. Twenty two insurers wrote some medical cover in 2025, but Jubilee Health, AAR and Old Mutual General wrote 43.8% of it between them, and the top five, with CIC and APA, wrote 63.1%. That is down from 73.9% in 2016, though, and newer names such as Bupa, at 5.7% in its first year in the tables, are taking a share.

<figure>
  <img src="/assets/img/kenya-insurers/medical_leaders.png" alt="Horizontal bar chart of shares of insurers' medical premium in 2025: Jubilee Health 18.3%, AAR 13.4%, Old Mutual General 12.1%, CIC 10.9%, APA 8.5%, Britam 7.6%, Bupa 5.7%, GA 5.1%, First Assurance 4.0% and Heritage 3.9%">
</figure>

General insurance overall is not dominated by anyone. The five largest brands held 40.7% of premium in both 2016 and 2025, and in 2025 those were CIC at 9.1%, APA at 8.5%, Old Mutual General at 8.1%, GA at 7.5% and Jubilee Health at 7.5%.

## Life business

The life side of the industry grew even faster. Life insurers took in 73.1bn in 2016 and 235.4bn in 2025, and in 2025 that was more than the 227.2bn of general premium for the first time in these files. Most of the growth came from pensions, which brought in 104.7bn in 2025, 44.5% of life premium against 38.0% in 2016. Investment products jumped from 7.9bn in 2024 to 30.3bn in 2025, and 22.2bn of that was written by Britam Life and APA Life.

<figure>
  <img src="/assets/img/kenya-insurers/life_vs_general.png" alt="Line chart of insurers' gross premium in KES billions from 2016 to 2025. General rises from 121.7 to 227.2. Life rises from 73.1 to 235.4 and passes general in 2025">
</figure>

<figure>
  <img src="/assets/img/kenya-insurers/life_classes.png" alt="Line chart of life premium by class in KES billions from 2016 to 2025. Pensions rise from about 28 to 104.7, life assurance from about 19 to 46.3, and investments stay near 4 until 2023 before rising to 7.9 in 2024 and 30.3 in 2025">
</figure>

Britam Life is the largest life brand with 22.6% of life premium in 2025, ahead of ICEA Lion Life at 13.9% and Jubilee Life at 13.0%.

The first half of 2026 shows the same direction. Insurers wrote 141.9bn of general premium from January to June, 9.2% more than a year earlier, and 59.2bn of it was medical. The claims ratio for all classes in that half was 76.0% against 73.2% in the first half of 2025, because the motor ratios rose to 84.1% for private cars and 91.2% for commercial vehicles while medical eased to 77.2%, so I'll be watching whether the full year ends higher than 2025's 69.8%.

## The app

The app reads Parquet exports of the marts with DuckDB, like my air quality project, and runs on Streamlit Community Cloud from the repository. It has tabs for the classes of business, the claims ratios, market share by brand with a year slider and a medical only switch, one insurer at a time, the life business, the first half of 2026 and the data checks.

<figure>
  <img src="/assets/img/kenya-insurers/app_classes.png" alt="Streamlit app with four metrics, KES 227bn of general premium in 2025, a medical share of 41.1%, a medical claims ratio of 77.7% and KES 235bn of life premium, above stacked bars of premium by medical, motor and other classes and a line chart of their shares from 2016 to 2025">
</figure>

<figure>
  <img src="/assets/img/kenya-insurers/app_insurers.png" alt="Insurers tab of the app with a year slider, a bar chart of market share by brand in 2025 led by CIC at about 9%, APA, Old Mutual General, GA and Jubilee Health, a line chart comparing three brands over time and a table of the top five and top ten brands' share each year">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [general_class_year.csv](/assets/data/kenya-insurers/general_class_year.csv) | 135 | Full-year general premium, claims paid, claims incurred, recovered earned premium and claims ratio by class, insurers only |
| [general_brand_year.csv](/assets/data/kenya-insurers/general_brand_year.csv) | 330 | Full-year premium, medical and motor premium, market share, medical share, rank and claims ratio by brand |
| [general_company_year.csv](/assets/data/kenya-insurers/general_company_year.csv) | 4,950 | Full-year premium, claims and IRA's claims ratio for every insurer and class |
| [general_half_year.csv](/assets/data/kenya-insurers/general_half_year.csv) | 135 | January to June premium and claims ratio by class, 2018 to 2026 |
| [life_class_year.csv](/assets/data/kenya-insurers/life_class_year.csv) | 72 | Full-year life premium and share by class |
| [life_brand_year.csv](/assets/data/kenya-insurers/life_brand_year.csv) | 221 | Full-year life premium, market share and rank by brand |
| [companies.csv](/assets/data/kenya-insurers/companies.csv) | 110 | Every company name in the files with the company, brand and type it maps to, and a note on renames and mergers |
| [checks.csv](/assets/data/kenya-insurers/checks.csv) | 32 | Every check with the observed and expected figures, its status and, where it didn't match, the cause |
