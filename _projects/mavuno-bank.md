---
title: Building regional dashboards for a fictional Kenyan bank
summary: I simulated three years of core-banking data for a made-up bank with 43 branches, built its loan book in dbt and gave each regional manager dashboards that can only see their own region, with the rule enforced in Postgres.
topic: Finance
short: A simulated bank's loan book in dbt, with dashboards locked to each manager's region.
featured: 3
skill: Dimensional modelling and access control
built: A simulated bank with 7.9 million transactions, modelled in dbt. Postgres row-level security limits each regional manager to their own region, and dbt reapplies the policy on every build.
date: 2026-10-29
tools: Python, Postgres, dbt, Metabase
image: /assets/img/mavuno-bank/new-branch-vintage.png
---

A bank with branches from Mombasa to Busia usually wants every regional manager looking at the same scorecard, while each of them only sees their own region's customers and loans. The common way to do that is a region filter on every dashboard. It works until someone forgets to set it, opens the SQL editor or exports a question somebody else built.

I wanted to try doing it properly, with the rule enforced in the database instead of the dashboards. No bank publishes customer-level data, so I made one up. Mavuno Bank is fictional, but I tuned its numbers to published Kenyan banking figures so the loan book behaves like a real one. It has 43 branches in five regions and 31,147 customers, who made 7.9 million transactions between January 2023 and December 2025. Its 51,310 loans, some going back to 2017, come with 953,551 scheduled instalments and 509,865 repayments.

## Making up a bank

A seeded Python script writes the same seven files a nightly core-banking extract would deliver: branches, customers, accounts, transactions, loans, repayment schedules and repayments. The branches are in real towns, grouped into Nairobi Metro, Mount Kenya, Coast, Rift Valley, and Western & Nyanza, and the customer mix follows the regions, so farmers are about a quarter of individual customers in Mount Kenya and the Rift Valley but only 4% in Nairobi.

Every account runs month by month with a real balance. Salaries and deposits come in, spending goes out, and a withdrawal can never take the balance below zero. Each month a loan that is still paying can default, with a probability that depends on the product, the state of the economy that month, the branch, the loan officer and the borrower. A performing loan pays on time 87% of the time and a little late most of the rest. A defaulted loan sometimes cures, sometimes makes part-payments, and is written off somewhere between 540 and 1,260 days past due, which reflects how slowly Kenyan banks write loans off.

It took four rounds of tuning before the bank looked Kenyan. My first run gave a non-performing loan ratio of about 7%, less than half the sector's, deposits that doubled in three years and far too many transactions at the counter. After raising default rates, holding bad loans longer and slowing deposit growth, it came out close to the published figures.

| Measure | Published figure | Mavuno Bank |
| --- | --- | --- |
| Non-performing loans, December 2023 | 15.6% for the sector | 15.5% |
| Non-performing loans, December 2024 | 17.1% for the sector | 16.7% |
| Customer transactions outside the banking hall | over 92% at Co-op Bank in 2024 | 91% in 2023, rising to 94% in 2025 |

I also planted three things for the analysis to find. Branches opened in 2024 were pushed to lend three times the normal amount in their first year, with weaker borrowers. County government salaries ran 30 to 55 days late from March to June 2024. And one Nairobi branch, Moi Avenue, closed at the end of June 2025, with its book moving to Kenyatta Avenue.

The extract comes with the kind of faults a real one has. The job writes 3,974 rows twice, 1,005 customers have a missing or malformed KRA PIN, 286 individuals have no national ID, 158 people were onboarded twice, mostly through agents, 150 accounts have transactions dated before they were opened, 60 loans are still booked to the branch that closed and 9 loans were topped up without a new repayment schedule. The pipeline has to catch all of them.

## The warehouse

The extract goes into Postgres through a Python loader that stores every column as text, so a bad value can never stop a load and all the typing happens in dbt where it can be tested. It uses `COPY`, records each file's SHA-256 and row count, and skips files that haven't changed. The full 9.4 million rows load in 22 seconds.

<figure class="wide">
  <img src="/assets/img/mavuno-bank/architecture.png" alt="Diagram of the pipeline: core-banking extract, Python loader, Postgres warehouse with raw, staging, intermediate and mart layers, one reader login per audience, and Metabase">
</figure>

Staging is where the duplicates are removed and the last place names, ID numbers and phone numbers exist. A national ID becomes a SHA-256 hash, which is still enough to spot the same person under two customer numbers. Phone numbers in four different formats are normalised to `+2547…` or `+2541…`, and a KRA PIN only counts as valid if it matches `^A\d{9}[A-Z]$` for a person or `^P\d{9}[A-Z]$` for a business.

The branch closure is handled by a small macro, used anywhere a record is attributed to a branch on a date, so Moi Avenue keeps its history up to the closure and Kenyatta Avenue gets everything after it.

```sql
{% raw %}{% macro reporting_branch(branch_code, on_date, b='b') %}
    case when {{ b }}.closed_on is not null and {{ on_date }} > {{ b }}.closed_on
         then {{ b }}.merged_into else {{ branch_code }} end
{% endmacro %}{% endraw %}
```

## Working out how late each loan is

The core system doesn't say how late a loan is, so I had to derive days past due from the schedule and the payments, the way a bank's arrears engine would. Everything about loan quality rests on this one calculation.

Payments are applied to the oldest instalments first, and an instalment counts as covered once everything due up to and including it has been paid. A loan's days past due at a month end run from the due date of its oldest uncovered instalment, which is how the Central Bank of Kenya's guideline counts arrears. In SQL that comes down to a single join from each loan's month ends to its instalments, using running totals of what was due and what was paid.

```sql
select
    p.loan_id,
    p.month_end,
    coalesce(max(s.cumulative_principal) filter (where s.cumulative_due <= p.cumulative_paid + 0.5), 0)
        as principal_repaid,
    min(s.due_date) filter (where s.cumulative_due > p.cumulative_paid + 0.5 and s.due_date <= p.month_end)
        as oldest_unpaid_due_date
from paid p
join int_loan_schedule_cumulative s on s.loan_id = p.loan_id
group by 1, 2
```

The 50-cent tolerance is there because rounding in the schedule would otherwise leave some loans one cent in arrears forever. Each position is then classified using the bands in the CBK prudential guideline on asset classification, which I keep in a dbt seed so the rule is in version control.

| CBK class | Days past due | Minimum provision | Non-performing |
| --- | --- | --- | --- |
| Normal | 0 to 30 | 1% | No |
| Watch | 31 to 90 | 3% | No |
| Substandard | 91 to 180 | 20% | Yes |
| Doubtful | 181 to 360 | 100% | Yes |
| Loss | over 360 | 100% | Yes |

That gives a month-end loan book of 420,535 positions over 36 months, and the roll rates, vintage curves, collections worklist and branch scorecard are all built on top of it. The build runs 91 steps and 89 pass. The test I trust most rebuilds the core system's running balance from the transactions on all 7.9 million rows, and it only passes once the duplicate rows are gone. Another checks that the branch scorecard carries the whole loan book every month, including after the closed branch's loans move. The two warnings are the 60 loans still booked to the closed branch and the 9 loans whose principal no longer matches their schedule. Those are problems the bank would have to fix at source, so I report them on every build rather than failing it.

## Who sees what

Metabase's row-level permissions, which it calls sandboxing, are a paid feature, and I was using the free open-source edition, so the rule had to live somewhere else. I put it in Postgres, and I think that's the better place for it anyway, since a rule in the warehouse protects every tool that connects to it.

There are six warehouse logins, one for head office and one for each region, and they can only read the marts. Which regions each login may see is a dbt seed with ten rows, so changing someone's access means a reviewed pull request. A post-hook adds the same policy to every mart each time dbt rebuilds it, so a new mart can't go out without it.

```sql
{% raw %}alter table {{ this }} enable row level security;
create policy region_access on {{ this }} for select to bank_readers
    using (region_code in (
        select r.region_code from security.reader_regions r where r.role_name = current_user));
analyze {{ this }}{% endraw %}
```

In Metabase there's one connection per login, and a setup script creates a group, a collection and a test user for each audience through the API. The same models, metrics and dashboards are then deployed six times from a single YAML file. I nearly missed one thing here. Metabase gives its built-in All Users group full query access to every new database, and permissions add up across groups, so every regional manager would have been able to query the head office connection. The setup script now removes that access explicitly.

I didn't want to just assume it worked, so I wrote two checks. The first logs in to Postgres as each of the six readers and counts rows by region in every mart. The regional counts add up exactly to head office's, for example 8,885 + 6,805 + 4,209 + 5,548 + 5,700 = 31,147 customers, and every reader is refused the raw and staging schemas. The second signs in to Metabase as each test user and tries to read their own dashboards, run their own SQL, run SQL on another region's connection and open another region's question.

```
test user                          collections        dashboard regions      own SQL regions        other audience
head.office@mavuno.test            Head office        all five               all five               refused
nairobi.manager@mavuno.test        Nairobi Metro      Nairobi Metro          Nairobi Metro          refused
mountkenya.manager@mavuno.test     Mount Kenya        Mount Kenya            Mount Kenya            refused
coast.manager@mavuno.test          Coast              Coast                  Coast                  refused
riftvalley.manager@mavuno.test     Rift Valley        Rift Valley            Rift Valley            refused
westernnyanza.manager@mavuno.test  Western & Nyanza   Western & Nyanza       Western & Nyanza       refused
all Metabase access checks passed
```

The "own SQL regions" column is the one that matters. Each manager ran `select distinct region_name from marts.dim_branch` on their own connection and only got their own region back, because the policy applies whatever the query says.

## What head office sees

Head office sees a bank whose loan quality improved through 2025 while deposits grew by about a fifth, with most of the trouble in a few branches and products. By December 2025 it holds KES 18.5 billion of loans against KES 26.0 billion of deposits, and the non-performing loan ratio, which rose from 15.5% to 16.7% through 2024, is down to 13.6%.

<figure class="wide bordered">
  <img src="/assets/img/mavuno-bank/scorecard-head-office.png" alt="The head office branch scorecard in Metabase, with headline figures for December 2025, a branch league table sorted by NPL ratio and monthly charts">
  <figcaption>The head office branch scorecard.</figcaption>
</figure>

The league table is sorted by NPL ratio, and the top of it is where a credit manager would start. Syokimau, which opened in March 2024, already has 22.9% of its loans non-performing and has lent out twice what it holds in deposits. The three new branches lent KES 1.1 billion between them in their first twelve months. The vintage chart shows what that cost. Twelve months in, 24.1% of the money lent in a new branch's first year had reached 90 days past due, against 8.5% for the rest of the bank.

<figure>
  <img src="/assets/img/mavuno-bank/new-branch-vintage.png" alt="Share of principal that has reached 90 days past due by months on book, for loans disbursed in 2024, new branches' first year against all other lending">
</figure>

The county salary delays show up very differently. Check-off loans are repaid straight from the borrower's payslip, so when county salaries were late, so were the repayments. The share of county employees' check-off loans in the Watch class went from under 1% to 41.6% in April 2024 and was back to 0.8% by August, while the other employer groups didn't move.

<figure>
  <img src="/assets/img/mavuno-bank/check-off-watch.png" alt="Share of check-off loans in the Watch class by employer group, monthly, with county government loans jumping to about 40% from April to June 2024">
</figure>

A collections team that read that as a wave of defaults would have spent three months chasing people whose salaries simply hadn't arrived. The useful response would have been a call to the county treasuries.

The roll-rate matrix shows where each class's balance went a month later, averaged over 2025. Only 1% of the Normal book slips into Watch each month, but 41.7% of Watch balances move on to Substandard and only 13.9% get back to Normal, which is why the collections worklist is built around loans in Watch.

<figure>
  <img src="/assets/img/mavuno-bank/roll-rates.png" alt="Roll-rate matrix for 2025, showing the share of each CBK class's balance that moved to each class, or was repaid or written off, a month later">
</figure>

By product, SME working capital is the weakest book at 30.5% non-performing and check-off loans the strongest at 7.1%, with mortgages at 12.2% and corporate term loans at 9.6%.

<figure>
  <img src="/assets/img/mavuno-bank/npl-by-product.png" alt="NPL ratio by product in December 2025">
</figure>

One thing I hadn't planted was Nairobi's NPL ratio rising from 15.8% to 19.1% during 2025 while every other region improved. When I dug into it, the cause was concentration. A KES 101 million corporate loan at Kenyatta Avenue went past 90 days late in the last quarter, and six loans now make up 27% of Nairobi's non-performing balance. A regional ratio that rests on a few big exposures can swing on a single borrower, and that's worth knowing before anyone reads it as a problem across the whole region.

## What a regional manager sees

The Coast manager opens the same five dashboards and sees seven branches instead of 43, with nothing to filter and nothing to forget. I took these screenshots signed in as the Coast test user, so they show exactly what that account can reach.

<figure class="wide bordered">
  <img src="/assets/img/mavuno-bank/scorecard-coast.png" alt="The branch scorecard as the Coast regional manager sees it, with only the seven Coast branches">
  <figcaption>The same scorecard, signed in as the Coast manager.</figcaption>
</figure>

The Coast's NPL ratio fell from 17.2% to 13.2% over 2025 and its deposits grew 22% to KES 4.1 billion. The league table makes the next question obvious, since Mtwapa carries 33.8% non-performing loans on a KES 281 million book, more than double any other Coast branch.

The collections worklist turns that into a list of loans to chase. It has every loan in arrears on 31 December 2025, with the ones about to turn non-performing at the top, because a payment collected at 75 days past due keeps a loan out of the NPL ratio and one collected at 120 days doesn't. On the Coast that's 373 loans owing KES 140.2 million, and 24 of them, with KES 20.0 million of principal, will turn non-performing within 30 days. Clicking an officer in the arrears chart filters the list to their loans, and one Mtwapa officer is carrying far more arrears than anyone else in the region. The next step on each row comes from a simple escalation policy I made up, from an SMS reminder at 1 to 30 days past due up to recovery and legal action after 180.

<figure class="wide bordered">
  <img src="/assets/img/mavuno-bank/collections-coast.png" alt="The Coast collections dashboard, with arrears by stage and by loan officer and the list of loans in arrears">
  <figcaption>The Coast collections worklist.</figcaption>
</figure>

The channel dashboards show customers moving away from the counter. Across the bank, counter transactions fell from 9.3% of customer-initiated transactions in 2023 to 6.4% in 2025. I left salaries, fees and interest postings out of that measure, since no customer chose a channel for them. Nairobi Metro is the most digital region and Western & Nyanza the least, but all five are falling at about the same rate.

<figure>
  <img src="/assets/img/mavuno-bank/counter-share-by-region.png" alt="Counter share of customer transactions by region, monthly, 2023 to 2025">
</figure>

The data quality dashboard gives each branch its own list of problems with the team responsible for each one. The extract has 5,748 issues, 513 of them high severity. Overall KYC completeness is 95.6%, but Kapsabet, Mtwapa and Ongata Rongai are well below it at 86.5%, 87.5% and 87.9%. At those three branches agents account for 103 of the 133 incomplete records, which points at agent supervision more than branch staff. The 158 suspected duplicate customers matter for credit too, because a borrower with two customer records can hold two loans that no single exposure check would ever add together.

<figure class="wide bordered">
  <img src="/assets/img/mavuno-bank/data-quality.png" alt="The data quality dashboard, with open issues by problem and severity, KYC completeness by branch and the list of suspected duplicate customers">
  <figcaption>The data quality dashboard.</figcaption>
</figure>

## Things that went wrong

The most useful mistake was a chart that took four minutes to load. The check-off chart timed out in Metabase, and the same SQL run directly in Postgres as the head office reader took 243 seconds. The query plan showed why. The product name was a CASE expression in the Metabase model, the freshly built tables had no statistics, and the planner couldn't estimate the row-level security filter, so it expected one matching row and chose a nested loop that scanned all 31,147 customers for each of about 135,000 loan rows.

```
Nested Loop Left Join  (rows=1)
  Join Filter: (f.customer_id = c.customer_id)
  ->  Hash Join  (rows=1)
        ->  Parallel Seq Scan on fct_loan_month_end f  (rows=295)
  ->  Seq Scan on dim_customer c  (rows=15574)
```

I fixed it in the warehouse so every tool would benefit. Product names became a real column in the marts, the customer and branch keys got indexes, and the security post-hook now runs `ANALYZE` straight after adding the policy. The same query then ran in 156 milliseconds.

Another chart showed a branch with a counter share of 187%. Metabase groups the smallest bars of a chart into an "Other" bar by adding their values, which is fine for counts and nonsense for ratios. I turned the grouping off and made sure every ratio in the project is calculated as a ratio of sums, so it stays right whether you look at a branch, a region or the whole bank.

Because the data is simulated, none of this is a finding about a real bank. What it shows is that the models, tests and dashboards can find the problems I planted, and one I didn't. The loan book also leaves out penalty interest and fees, and provisions use the CBK minimums before collateral. Deploying per audience means six copies of everything in Metabase, 198 questions and 30 dashboards in all, but since they're generated from one YAML file in about 80 seconds that's easy to live with. If I come back to it, I'd like to add IFRS 9 expected credit loss beside the CBK classes, since that's how Kenyan banks report impairment in their accounts, and a CI job that runs both access checks on every pull request.

## Download the data

The CSV files below are aggregated from the marts. The customer and transaction-level extract is about 9.4 million rows, so I haven't published it, but the simulator uses a fixed seed and regenerates exactly the same data. All of it is made up, and amounts are in Kenyan shillings.

| File | Rows | What it holds |
| --- | ---: | --- |
| [branches.csv](/assets/data/mavuno-bank/branches.csv) | 43 | Each branch with its town, county, region, opening date and, for Moi Avenue, closure |
| [branch_month.csv](/assets/data/mavuno-bank/branch_month.csv) | 1,499 | The branch scorecard by month: loans, NPL and PAR30 balances, provisions, disbursements, write-offs, deposits, customers and channel counts |
| [loan_book_by_class.csv](/assets/data/mavuno-bank/loan_book_by_class.csv) | 6,532 | The month-end loan book by region, product and CBK class, with outstanding principal, arrears and required provisions |
| [roll_rates.csv](/assets/data/mavuno-bank/roll_rates.csv) | 14,134 | Loans and balances moving from one CBK class to another, or out of the book, from each month end to the next, by region and product |
| [vintage_curves.csv](/assets/data/mavuno-bank/vintage_curves.csv) | 8,777 | Loans disbursed each quarter from 2023 and how much had reached 90 days past due by each month on book |
| [channels_by_region_month.csv](/assets/data/mavuno-bank/channels_by_region_month.csv) | 1,620 | Transactions and their value by region, month and channel |
| [collections_worklist.csv](/assets/data/mavuno-bank/collections_worklist.csv) | 2,868 | Every loan in arrears on 31 December 2025, with its stage and next step |
| [data_quality_issues_by_branch.csv](/assets/data/mavuno-bank/data_quality_issues_by_branch.csv) | 297 | Counts of each data quality issue by branch, with severity and the team that fixes it |

The figures I calibrated against came from the [CBK, as reported by Eastleigh Voice](https://eastleighvoice.co.ke/loan%20defaults%20kenya/195609/loan-defaults-surged-to-17-per-cent-in-2024-due-to-tough-business-climate---cbk), [Co-op Bank's 2024 results, as reported by Kenyans.co.ke](https://www.kenyans.co.ke/featured/110146-co-op-bank-records-ksh348-billion-profits-2024-its-highest-history), and the [CBK Prudential Guidelines](https://www.centralbank.go.ke/wp-content/uploads/2016/08/PRUDENTIAL-GUIDELINES.pdf) for the arrears bands and provisions.
