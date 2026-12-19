---
title: GiveDirectly's cash transfers in Rarieda met six of 13 outcome targets, and single recipients gained the least
summary: I built a full monitoring and evaluation system, with a theory of change, a logframe, 17 indicator reference sheets and an Indicator Performance Tracking Table, on the public data from GiveDirectly's randomised trial in Rarieda. The transfers met their targets for spending, food security, assets, metal roofs, livestock and wellbeing, reached 95.8% of enrolled households, and did nothing detectable for health, schooling or women's empowerment.
topic: Monitoring and evaluation
short: A results framework, PIRS and IPTT for a real cash transfer trial, modelled in dbt on DuckDB and shown in Streamlit.
date: 2026-12-19
tools: Python, DuckDB, dbt, Streamlit
image: /assets/img/kenya-cash-mel/results_vs_target.png
repo: https://github.com/isaactony/kenya-cash-mel
---

Most of my projects so far answer a question with data. This one is about the system an NGO uses to answer the same question every quarter: the theory of change, the logframe, the indicator definitions and the tracking table that goes to the donor. I wanted to build one end to end on a real programme with real household data, so I used the most studied cash transfer in Kenya.

Between 2011 and 2013 GiveDirectly sent one-off transfers by M-Pesa to poor households in Rarieda, in Siaya County. Households qualified if they lived under a thatched roof. Most received KES 25,200, which was USD 404 at 2012 purchasing power parity, and a randomly chosen group received KES 95,200, or USD 1,525. Johannes Haushofer and Jeremy Shapiro evaluated it as a randomised trial, with 503 treatment households, 505 untreated neighbours in the same 60 villages and 432 households in villages that got nothing, and they published the full survey data under a CC0 licence.

Against the targets I set, the programme met six of its 13 outcome targets. Spending, food security, assets, metal roofs, livestock and psychological wellbeing all moved by more than the target, three more moved in the right direction but by less, and health, schooling, women's empowerment and children's days without food showed no change I could detect.

<figure>
  <img src="/assets/img/kenya-cash-mel/results_vs_target.png" alt="Dot chart of the change attributable to the transfers as a share of target for 13 outcome indicators, with 95% confidence intervals. Met: spending 135%, food security index 130%, assets 388%, metal roofs 235%, livestock 154% and psychological wellbeing 127%. Partly met: slept hungry 77%, revenue 27% and depression score 58%. No detectable change: children's days without food 41%, health index minus 17%, education index 44% and women's empowerment minus 5%">
</figure>

## The results framework

I started from what the programme was meant to do. Money in a household's hands should first go on food and basic needs, then on things that last, such as livestock and a metal roof, then perhaps into a farm or small business, and along the way it should lower the stress of being poor. The study also measured health, schooling and women's say in the household, so I added those as a fifth outcome. Under the outcomes sit two outputs, getting the full transfer to every enrolled household and putting a large share of the money in women's hands, and above them a goal of households being better able to meet basic needs.

<figure>
  <img src="/assets/img/kenya-cash-mel/theory_of_change.png" alt="Theory of change diagram. Transfers of USD 404 or USD 1,525 PPP lead to two outputs, households paid in full through M-Pesa and women controlling a large share of the money. These lead to five outcomes, eating more regularly, building assets, earning more, feeling less stressed, and better health, schooling and women's say, which lead to the goal of households being better off. Coloured dots show the status of each of the 17 indicators at endline">
</figure>

Each result got indicators taken straight from the survey, 13 outcome indicators and four output indicators in all, and each indicator got a Performance Indicator Reference Sheet with its definition, calculation, unit of analysis, disaggregation, data source, collection method, baseline, target and the data quality problems a reviewer should know about. All of it lives in one seed file in dbt. The staging model reads that file to decide which survey columns to unpivot, so adding an indicator is one new row, and the logframe, the 17 reference sheets, the tracking table and the dashboard all update from the same place.

The study set no targets, so I had to. Rather than pick a number for each indicator, I used one rule for all of them, an attributable change of 0.2 baseline standard deviations in the desired direction, which is a common benchmark for a small but meaningful effect. Metal roofs needed an exception because every eligible household had a thatched roof at baseline, so there was no spread to work from, and I set that target at 10 percentage points. For outputs the target is full delivery, and women recipients have a target of half.

## Judging results against a comparison group

A tracking table usually compares this year's value with the baseline. For a programme with a comparison group that would give the wrong answer here. Spending in treatment households went from USD 176 a month at baseline to USD 191 at endline, a gain of USD 15. Over the same months spending in the untreated neighbouring households fell from USD 182 to USD 158, so the change the transfers actually caused was much larger.

<figure>
  <img src="/assets/img/kenya-cash-mel/before_after.png" alt="Slope chart of monthly non-durable spending per household in USD PPP. Treatment households rise from 176 at baseline in 2011 to 191 at endline in 2012. Comparison households fall from 182 to 158. Before and after, treatment households gained USD 15, while against the comparison group the gain is USD 36">
</figure>

So for every outcome the "actual" column in my tracking table is the attributable change, estimated the way the paper does it. I compare treatment households with their untreated neighbours in the same village, controlling for each household's own baseline value, with village fixed effects and standard errors clustered by household. Before trusting anything else I checked that my estimates match the paper. All 13 do, to the two decimals the paper prints, including the standard errors, the comparison group means and the sample sizes. The spending effect is USD 35.66 on a comparison mean of USD 157.61, exactly as published.

The status in the table then follows a fixed rule, which sits in the dbt model rather than in anyone's judgement.

{% raw %}
```sql
case
    when i.level = 'Output' and p.target_pct is null then 'Monitoring only'
    when i.level = 'Output' and p.value_pct >= p.target_pct then 'Met'
    when i.level = 'Output' and p.value_pct >= 0.9 * p.target_pct then 'Partly met'
    when i.level = 'Output' then 'Not met'
    when o.p_value >= {{ var('significance_level') }} then 'No detectable change'
    when sign(o.achieved_change) <> sign(o.target_change) then 'Worse'
    when abs(o.achieved_change) >= abs(o.target_change) then 'Met'
    else 'Partly met'
end as status
```
{% endraw %}

The rule has consequences worth seeing. Revenue from farms, livestock and businesses rose by USD 16 a month, a third above the comparison group's USD 49, which most programmes would be pleased with. It still only reaches 27% of its target, because a few households with large businesses make the baseline spread very wide, so 0.2 standard deviations works out at USD 60. Assets went the other way and beat their USD 78 target almost four times over, at USD 302. A real programme would set targets with the field team and revise them after the first year, and seeing how one mechanical rule treats skewed money indicators is a good argument for doing that.

## Outputs

GiveDirectly's payment dates are linked to the survey, so I could build the output indicators from programme records. 482 of the 503 enrolled households, 95.8%, have a recorded payment, and the value of transfers to paid households was 97.6% of the planned total. The paper says 485 households had been paid by endline, three more than have payment dates in the public file, so my reach figure may be slightly low. The authors put the unpaid households down mainly to problems registering for M-Pesa.

<figure>
  <img src="/assets/img/kenya-cash-mel/reach_by_arm.png" alt="Horizontal bar chart of enrolled households with a recorded payment by endline. Large transfers 100.0%, 137 of 137. Small lump sum 96.4%, 186 of 193. Small monthly 91.9%, 159 of 173. All households 95.8%, 482 of 503">
</figure>

Breaking reach down by transfer arm shows where the problem was. Every one of the 137 large-transfer households was paid, but 14 of the 173 households due small monthly payments were not, one in 12. In a running programme that is the kind of gap a monthly output report should catch early. The timing also matters for the outcome numbers. For 7.4% of paid households the last payment came after their endline interview, and for the large transfers that rises to 9.4%, so some endline effects describe households that were still receiving money.

Women were the recipients in 53.9% of treatment households, above the target of half. That counts the wives in couples where the wife was randomly chosen as recipient, and the single women. The public data doesn't say whether 21 of the 110 single recipients were women or men, so I count them as not women and the true share is probably higher.

## Who benefited

The averages hide one group. Households where a single person received the transfer gained USD 286 in assets and became 30 percentage points more likely to have a metal roof, the biggest roof effect of the three recipient groups, but their spending, food security and wellbeing showed no detectable change. Their households are smaller, 3.7 people on average against 5.3 for couples, so a per-household spending gain would be smaller even if each person gained as much, but the food security and wellbeing indices don't depend on household size in the same way.

<figure>
  <img src="/assets/img/kenya-cash-mel/single_recipients.png" alt="Four panels of the attributable change by recipient with 95% confidence intervals. Spending: woman in a couple +42, man in a couple +44, single recipient +8 and not significant. Food security: +0.40 SD, +0.34 SD and minus 0.17 SD, not significant. Wellbeing: +0.36 SD, +0.22 SD and +0.04 SD, not significant. Assets: +268, +348 and +286 USD PPP, all significant">
</figure>

The way the money arrived mattered too. Large transfers raised assets by USD 506, small lump sums by USD 269 and small monthly payments by USD 177, so people who got the money at once bought more lasting things. Food security went the other way, rising by 0.34 standard deviations for the monthly arm against 0.09 for small lump sums, which was not significant. Wives and husbands as recipients gave similar gains in spending, USD 42 and USD 44, while wellbeing rose more when the wife received the money, by 0.36 against 0.22 standard deviations.

I treat these as questions for the next round of monitoring, not conclusions. Recipient and transfer arm were randomised, but the comparisons between them are not all ones the authors set out to test, and with this many subgroups some differences will appear by chance.

## Checks

The data checks model in dbt holds 47 checks, and the build fails if any of them fails. Beyond the 13 replication checks, it confirms the household counts, that 940 of the 1,008 baseline households were found again at endline, that attrition among the comparison households is the 7.1% the paper reports, and that every treatment household has exactly one recipient group and one transfer arm. It also checks baseline balance. Before any money was sent, treatment and comparison households differed by less than 0.1 standard deviations on all 12 indicators that had variation, and the largest gap was 0.08 on revenue. Three checks are marked explained rather than passing: the 482 against 485 paid households, the 21 single recipients of unknown sex, and the metal roof baseline with no variation.

## The dashboard

The dashboard reads Parquet exports of the marts with DuckDB. It has the tracking table with its status colours, the results against targets, a disaggregation view where you pick an indicator and see it by recipient, transfer arm, household size and respondent sex, the output indicators, a village view for planning follow-up visits, the reference sheets and the data checks. The same tracking table is in the repository as an Excel workbook, because that is the format most donors still ask for.

<figure>
  <img src="/assets/img/kenya-cash-mel/app_iptt.png" alt="Streamlit dashboard with four metrics, 6 of 13 outcome targets met, 95.8% of enrolled households paid, USD 36 of extra monthly spending and 1,440 households in the evaluation, above the Indicator Performance Tracking Table with ID, level, indicator, a coloured status column, baseline, target, endline means for treatment and comparison households, the actual change and its 95% confidence interval for all 17 indicators">
</figure>

<figure>
  <img src="/assets/img/kenya-cash-mel/app_groups.png" alt="Who benefited tab of the dashboard showing monthly spending by subgroup with confidence intervals. By household size, 1 to 3 people +14 and not significant, 4 to 6 people +41 and 7 or more +46. By recipient, man in a couple +44, single recipient +8 and not significant, woman in a couple +42. By transfer arm, large +51, small lump sum +32 and small monthly +28, above a table of the estimates">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [iptt.csv](/assets/data/kenya-cash-mel/iptt.csv) | 17 | The Indicator Performance Tracking Table: baseline, target, endline means, attributable change, confidence interval, p-value, % of target and status for every indicator |
| [iptt.xlsx](/assets/data/kenya-cash-mel/iptt.xlsx) | 17 | The same table as a formatted Excel workbook, with a second sheet summarising every reference sheet |
| [indicators.csv](/assets/data/kenya-cash-mel/indicators.csv) | 17 | The indicator dictionary: definition, calculation, unit, direction, disaggregation, data source, collection method and target rule |
| [disaggregation.csv](/assets/data/kenya-cash-mel/disaggregation.csv) | 134 | Attributable change for every outcome indicator overall and by recipient, transfer arm, household size and respondent sex |
| [outputs.csv](/assets/data/kenya-cash-mel/outputs.csv) | 202 | Output indicators with numerator, denominator and value, overall and by recipient, transfer arm and village |
| [village.csv](/assets/data/kenya-cash-mel/village.csv) | 1,560 | Endline mean of every outcome indicator by village and study arm, with the number of respondents |
| [balance.csv](/assets/data/kenya-cash-mel/balance.csv) | 13 | Baseline means for treatment and comparison households and the standardised difference |
| [checks.csv](/assets/data/kenya-cash-mel/checks.csv) | 47 | Every check with the observed and expected values, its status and, where it is explained, the reason |

The data is from Johannes Haushofer and Jeremy Shapiro, "The Short-Term Impact of Unconditional Cash Transfers to the Poor: Experimental Evidence from Kenya", *Quarterly Journal of Economics*, 2016, with replication files on [Harvard Dataverse](https://doi.org/10.7910/DVN/M2GAZN) under CC0. The outcome measures and the estimation method are theirs. The theory of change, logframe, targets, reference sheets and tracking table are mine. The code, the logframe and all 17 reference sheets are [on GitHub](https://github.com/isaactony/kenya-cash-mel).
