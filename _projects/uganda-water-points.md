---
title: One in seven of Uganda's water points had stopped working within two years of being built
summary: I used Uganda's national water survey of 2010 to see how the share of broken boreholes, springs, taps and tanks changes with age. Most of the rise comes in the first few years. Among community-run water points of the same kind, age and district, those with a committee collecting fees were 17 points less likely to be broken.
topic: Water
short: 64,851 water points from a national survey, compared like with like in PostGIS and dbt and shown in Streamlit.
date: 2026-12-24
tools: Python, Postgres, PostGIS, dbt, Streamlit
image: /assets/img/uganda-water-points/by_age.png
repo: https://github.com/isaactony/uganda-water-points
---

Building a borehole is the part of a water project that gets photographed. Whether it still gives water ten years later is harder to find out, because somebody has to go back and look. Uganda's Ministry of Water and Environment did that on a national scale in 2010, and its survey is now part of the Water Point Data Exchange, a public collection of water point records from governments and charities. I used it to see which water points last.

The survey has 64,851 water points with a known year of construction. Overall 18.6% weren't working. Of those built ten years earlier, 82% were.

<figure>
  <img src="/assets/img/uganda-water-points/by_age.png" alt="Share of water points not working by age in 2010. It is 8% for those built in the survey year, 14% for those one or two years old, 18% at ten years and 23% at twenty, with most of the rise in the first four years">
</figure>

## Most of the damage is early

Of the water points built the year before the survey, 14% were already out of action. By four years old it was 17%, and after that the share stayed between 17% and 21% until the water points were about fourteen years old. If they simply wore out I would have expected a steady climb.

There are two likely reasons for the flat stretch, and the survey can't separate them. Some water points probably fail early because of a poor site or poor construction, and the ones that get through the first years are the sound ones. Others break and are repaired, so that at any moment roughly the same share is waiting for a part or a mechanic. A third effect makes the older ones look better than they are. Water points that were abandoned long ago may never have been counted, although 726 are in the survey as decommissioned and I treat them as not working.

The rise is broadly similar for each kind of water point, but the level isn't. Allowing for age, public taps were the most likely to be broken at 23%, followed by rainwater tanks at 21% and deep boreholes at 20%. Protected springs and water kiosks were lowest, at 15%.

## Fees go with working water

The survey records whether a water committee collects fees. Among community-run water points, 10% of those with fees recorded were broken, against 24% of the rest. For deep boreholes the gap was 11% against 39%.

Those figures could be misleading if fees are more common in better-off districts or on newer water points. So I compared only water points of the same kind and age band within the same district, and combined the results. The gap grew. Water points with fees were 17 percentage points less likely to be broken, and 23 points less for boreholes.

<figure>
  <img src="/assets/img/uganda-water-points/fees.png" alt="Two charts for community-run water points. The share not working is lower with fees recorded for all kinds except rainwater tanks. Comparing like with like, the difference is 17 points for all kinds, 23 for deep boreholes, 16 for public taps, 15 for shared yard taps, 12 for protected springs and 5 for rainwater tanks">
</figure>

This doesn't prove that charging fees keeps water flowing. A broken borehole has nothing to charge for, so some committees will have stopped collecting because it failed. A blank in the survey may also mean that nobody asked. What it does show is that a working committee and a working water point are found together far more often than chance or geography would explain, and that is a reason to look at both.

## The finding that went away

My first look at the data suggested that institutions were poor at looking after water points. Those they ran were broken 27% of the time, against 18% for communities. For rainwater tanks it was 30% against 15%.

Almost all of that was location. Institutions ran more of their water points in districts where everything was failing more often. Within the same district, kind and age band, the difference drops to about one point overall and three for rainwater tanks.

<figure>
  <img src="/assets/img/uganda-water-points/managers.png" alt="Bar chart of the extra share of water points broken under institutions compared with communities. For all kinds it is 9 points in a simple comparison and 1 like with like. For rainwater tanks it is 16 points and 3">
</figure>

Place matters a great deal here. The share not working runs from 13% in the Eastern region to 25% in the Northern, where attacks by the Lord's Resistance Army had stopped only in 2006 and many families had recently returned from camps.

<figure>
  <img src="/assets/img/uganda-water-points/map.png" alt="Hexagon map of Uganda showing the share of water points not working in 2010. It is highest around Gulu and Kitgum in the north, west of Kampala and between Kampala and Mbarara, and lowest in the east between Kampala and Mbale">
</figure>

## Checking the labels against the original

The exchange combines records from many organisations and adds tidied columns so they can be compared. I started with those, and found that several say things the ministry never said. It recorded 61,824 water points as "Functional", and the tidied column calls them "Functional, needs repair". It recorded 23,741 protected springs that became protected wells, and 24,530 deep boreholes that were given a named model of hand pump. An analysis built on those columns would have reported a repair backlog that nobody had observed.

So the models use the ministry's own wording, and a dbt test confirms that the condition I assign agrees with the exchange's simple yes or no for every water point. A separate table lists each relabelling with its count.

I also hoped to follow water points over time by matching the 2010 survey to later ones. Only about twenty could be matched with any confidence on location, kind and year, so I left that out. Newer records do exist, but most come from single organisations and they aren't comparable. Among the eleven with at least 250 reports since 2016, the share not working runs from 0% to 36%. That is why this article describes 2010 and not the present.

## How the comparison works

The line in the first chart is an isotonic regression, the best-fitting line that is never allowed to fall. It suits data like this, where each water point was seen once and all that is known is whether it was working on that day. It can be written in plain SQL as the highest start and lowest end over every run of ages.

{% raw %}
```sql
runs as (
    select s.kind, s.age as lo, e.age as hi, sum(m.broken)::numeric / sum(m.points) as rate
    from a s
    join a e on e.kind = s.kind and e.age >= s.age
    join a m on m.kind = s.kind and m.age between s.age and e.age
    group by 1, 2, 3
),
floors as (
    select x.kind, x.age, r.lo, min(r.rate) as rate
    from a x join runs r on r.kind = x.kind and r.lo <= x.age and r.hi >= x.age
    group by 1, 2, 3
)
select kind, age, max(rate) as smoothed from floors group by 1, 2
```
{% endraw %}

The like-with-like figures are Mantel-Haenszel risk differences. The water points are split into groups by kind, age band and district, the two shares are compared inside each group, and the differences are averaged with more weight on the larger groups. Tests check that the smoothed line never falls and that it implies the same number of broken water points as were counted.

A further 4,430 surveyed water points have no year of construction and are left out. They were slightly more likely to be broken, at 22%.

## The app

The Streamlit app shows the age curve for each kind of water point, the map, the comparisons and a table of districts.

<figure>
  <img src="/assets/img/uganda-water-points/app_like.png" alt="Like with like tab of the app, with a choice of comparison and a chart of the difference in the share not working for each kind of water point">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [age.csv](/assets/data/uganda-water-points/age.csv) | 156 | Water points, the share not working and the smoothed share, by kind and age |
| [like_for_like.csv](/assets/data/uganda-water-points/like_for_like.csv) | 19 | Each comparison of fees or managers, simple and like with like |
| [districts.csv](/assets/data/uganda-water-points/districts.csv) | 119 | Districts with at least 100 water points |
| [kinds.csv](/assets/data/uganda-water-points/kinds.csv) | 6 | Kinds of water point, with the share not working before and after allowing for age |
| [managers.csv](/assets/data/uganda-water-points/managers.csv) | 15 | The share not working by kind and manager |
| [labels.csv](/assets/data/uganda-water-points/labels.csv) | 3 | Where the exchange's tidied label differs from what the ministry wrote |
| [checks.csv](/assets/data/uganda-water-points/checks.csv) | 9 | What was checked and what it found |

The records are from the [Water Point Data Exchange](https://www.waterpointdata.org/), downloaded in December 2026. The survey is by Uganda's Ministry of Water and Environment. Districts follow the exchange's current boundaries, so some didn't exist under those names in 2010.
