---
title: One in seventeen Kenyans lives more than 5 km from a public health facility
summary: I measured the straight-line distance from every populated 100 metre square in Kenya to the nearest public dispensary, health centre and hospital. About 3.4 million people are more than 5 km from any of them, and the number of facilities a county has says almost nothing about who they are.
topic: Health
short: Distance from every populated 100 metre square in Kenya to the nearest public facility.
featured: 5
skill: Spatial SQL and performance
built: 38 million nearest-neighbour lookups in PostGIS, cut from an estimated 40 minutes to under eight with a new projection, index-assisted search and parallel workers.
date: 2026-12-11
tools: Python, Postgres, PostGIS, dbt, Metabase
image: /assets/img/kenya-health-access/distance-map.png
repo: https://github.com/isaactony/kenya-health-access
---

Kenya measures health access in many ways, but the one I kept running into in planning documents is distance. A common rule of thumb is that people should live within 5 km of a facility, which is roughly an hour's walk. I wanted to know how many Kenyans don't, and where they live, so I put a 2025 population grid and a geocoded list of public health facilities into the same database and measured the distance from every populated square to the nearest facility.

The answer is about 3.4 million people, or 5.9% of the 56.9 million people in the grid, who live more than 5 km in a straight line from the nearest public dispensary, clinic, health centre or hospital. The numbers grow fast as the facility gets bigger. 15.4 million people, 27%, are more than 5 km from a health centre or hospital, and 6.0 million, 10.5%, are more than 20 km from a public hospital.

<figure>
  <img src="/assets/img/kenya-health-access/distance-map.png" alt="Map of Kenya showing each populated square kilometre coloured by distance to the nearest public health facility">
</figure>

The map shows the pattern better than any number. The west, the central highlands and the coast strip are covered by a dense mesh of small facilities, with pale patches where a dispensary sits and slightly darker rings between them. The north and east are where the dark colours are, and people there live in a scatter of settlements that are often far from anything on the list.

## Where the distance falls

Wajir has the highest share of residents far from a facility, at 31%. Turkana and Narok follow at 27%, then Marsabit at 26%, Lamu at 24% and Samburu at 21%. At the other end, in Nairobi, Mombasa, Kisii, Nyamira and Vihiga effectively nobody lives more than 5 km from a public facility.

<figure>
  <img src="/assets/img/kenya-health-access/county-share-map.png" alt="Map of Kenya's counties shaded by the share of residents more than 5 km from a public facility">
</figure>

Narok was the one that surprised me. It isn't one of the arid northern counties that usually top these lists, but it has more people far from a facility than any other county, 387,000, because it combines a large population with wide rangeland between the towns. Narok South on its own has 127,000 people more than 5 km away, 47% of the sub-county. Only Wajir South, with 163,000, has more.

<figure>
  <img src="/assets/img/kenya-health-access/county-share-bars.png" alt="Counties with the highest share of residents more than 5 km from a public facility">
</figure>

## Counting facilities doesn't tell you much

The figure that usually stands in for access in county reports is facilities per head of population. I expected it to line up with distance at least roughly, and it doesn't. Across the 47 counties the correlation between facilities per 10,000 people and the share of residents more than 5 km away is 0.05, which is no relationship at all.

Kitui shows why. It has 355 public facilities, 2.85 for every 10,000 residents and one of the highest ratios in the country, and still 11% of its people are more than 5 km from one of them. Nairobi has 0.43 facilities per 10,000 people, among the lowest, and nobody is far from one. What matters is how spread out people are. The correlation between the far share and the logarithm of population density is −0.81. A dispensary in a dense county serves everyone around it, and a dispensary in a sparse county serves the settlement it was built in.

That also explains a figure I didn't expect. Garissa has the third-lowest facility ratio in the country but a median distance to a hospital of only 3.1 km, because much of its population lives in the Dadaab refugee complex. Hagadera Hospital, one of the camp hospitals, is the nearest public facility for 116,000 people.

## Hospitals are much further away

Distance to a hospital matters for births, surgery and anything that needs a doctor rather than a nurse. In Laikipia, 56% of residents are more than 20 km in a straight line from a public hospital, the highest share in the country, even though the list includes four in the county at Nanyuki, Nyahururu, Rumuruti and Doldol. Wajir, Marsabit and Isiolo are all close to half.

<figure>
  <img src="/assets/img/kenya-health-access/hospital-share-bars.png" alt="Counties with the highest share of residents more than 20 km from a public hospital">
</figure>

For the country as a whole, the gap between the first visit and the referral is plain when the three distances sit side by side. Most people live within 2 km of some public facility, but the most common distance to a hospital is between 2 and 10 km, and almost a million people are more than 50 km from one.

<figure>
  <img src="/assets/img/kenya-health-access/distance-bands.png" alt="Kenyans by distance to the nearest public facility, in millions">
</figure>

Turning the question around, I also counted, for each facility, how many people it is the nearest facility to. In the cities that number is enormous. Kisauni Dispensary in Mombasa is the nearest public facility for 178,000 people. In the north it picks out the places that carry the most weight. Diff Health Centre in Wajir is the nearest facility for 46,500 people who live more than 5 km from it, and Lontolio Dispensary in Marsabit for 32,800.

## How I built it

There were two problems with the obvious source. The Ministry of Health's Master Facility List is the official register, but the registry website wasn't reachable while I worked on this, and the most recent copy I could find, an August 2017 export of 8,932 facilities on the Humanitarian Data Exchange, has no coordinates. So I used the public facility list published by Maina and colleagues in 2019, which geocoded 6,146 Kenyan facilities run by the government, faith-based organisations and NGOs, and kept the 2017 list as a cross-check. For people I used WorldPop's 2025 population grid at 100 metres, which has 12.8 million populated cells holding 56.98 million people, and for boundaries the county and sub-county shapes from OCHA.

A Python script loads every file into a raw schema in Postgres as text, with geometry as well-known text and the raster as one row per populated cell, and records each file's SHA-256 so a reload skips anything unchanged. Loading the raster takes about 25 seconds. Everything after that is a dbt project on Postgres 16 with PostGIS.

The interesting part was making 38 million nearest-neighbour lookups fast enough to rerun. My first version measured geodesic distance on the sphere and took 18 seconds per 100,000 cells, which would have been close to forty minutes for the whole grid. I moved the geometry into a Lambert azimuthal equal-area projection centred on Kenya, registered it as its own spatial reference so PostGIS didn't have to parse a projection string on every call, and used PostGIS's index-assisted `<->` operator to find the nearest point. That still ran on a single core, because Postgres won't parallelise a lateral join in this shape. Wrapping each lookup in a small SQL function marked parallel safe fixed that, and the full model now takes under eight minutes on five workers.

{% raw %}
```sql
create or replace function {{ this.schema }}.nearest_public_distance(g geometry, min_tier int)
returns double precision language sql stable parallel safe as $$
    select f.geom_laea <-> g
    from {{ ref('int_public_facilities') }} f
    where f.tier_order >= min_tier
    order by f.geom_laea <-> g
    limit 1
$$
```
{% endraw %}

A projection always distorts something, so I tested it. On a sample of about 2,000 cells the projected distance is within 0.1% of the geodesic distance for anything under 500 km, and the dbt test fails if that ever goes above 0.2%. A second test brute-forces the nearest facility for a sample of cells by measuring the distance to every facility, and checks that the index found the same one. A third makes sure every person in the raster reaches the distance table, so no cells drop out in the joins.

Matching the 2019 list to the 2017 one was its own small project. Neither list shares an identifier with the other, so I matched names within each county using trigram similarity, after stripping words like "dispensary" and "health centre" that would otherwise make every name look alike. 4,773 of the 6,146 facilities, 78%, have a match with similarity of at least 0.6.

## What the data got wrong

102 facilities in the 2019 list have no coordinates. The source records them at latitude 0, longitude 0, which is in the Gulf of Guinea. I found them when the facility map in Metabase zoomed out to show half of Africa. Because they are 4,000 km from Kenya they can never be anyone's nearest facility, so the distances are unaffected, but they mean the true count of facilities is slightly higher than what the distances reflect. A further 128 facilities have coordinates that fall outside the county the list gives them, 22 of them outside every county, mostly along the coast and the borders. 23 points are shared by two or more facilities.

The county names needed help too. The 2019 list spells Taita Taveta as "Taveta" once and Trans Nzoia as "Transzoia", and the 2017 list writes "ELEGEYO-MARAKWET" for all 102 of its Elgeyo-Marakwet facilities. A small alias seed maps them. In the population grid, 19,255 cells holding 118,000 people fall outside every sub-county polygon, mostly on lake shores and the borders. They are counted in the national figures but not in any county.

The biggest caveat is in the method rather than the data. A straight line is the shortest possible distance, and real journeys follow roads, cross rivers and climb hills, so these numbers are a floor. The 2019 list also leaves out private facilities, which the 2017 list counts at 3,185, and misses anything built since. To see whether that changes the picture I added every hospital, clinic and doctor mapped in OpenStreetMap as an alternative, for the cells that were more than 5 km from a public facility. It only brought the total down from 3.36 million to 3.09 million, because OpenStreetMap's coverage is thin in exactly the places that are far from everything else.

## The dashboards

The Metabase layer is defined in a YAML file and deployed through the API, with four dashboards on top of the marts. The first shows the headline figures and the county table.

<figure>
  <img src="/assets/img/kenya-health-access/dashboard-overview.png" alt="Metabase dashboard with headline figures, counties by share far from a facility and distance bands">
</figure>

The facilities dashboard has the map, the mix of facility types and the facilities that are nearest to the most people, filterable by county and tier.

<figure>
  <img src="/assets/img/kenya-health-access/dashboard-facilities.png" alt="Metabase dashboard with a map of public facilities, facilities by tier and sector and the busiest facilities">
</figure>

The last one lists every problem found in the sources, with an example of each, next to a county-by-county comparison of the three facility lists.

<figure>
  <img src="/assets/img/kenya-health-access/dashboard-checks.png" alt="Metabase dashboard comparing facility lists by county and listing problems found in the sources">
</figure>

If I come back to this, the next step is travel time instead of distance, using the OpenStreetMap road network, and I'd like to rerun everything against the current Master Facility List once the registry is reachable again, which would bring private facilities and anything opened since 2019 into the count.

## Download the data

Everything behind this article is available as CSV. Distances are straight-line, populations are from WorldPop 2025 and are rounded to whole people, and share columns are fractions, so 0.309 means 30.9%.

| File | Rows | What it holds |
| --- | ---: | --- |
| [county_access.csv](/assets/data/kenya-health-access/county_access.csv) | 47 | One row per county with population, facility counts, people and shares beyond 5 km and 20 km, and median distances |
| [subcounty_access.csv](/assets/data/kenya-health-access/subcounty_access.csv) | 290 | The same measures for each sub-county |
| [public_facilities.csv](/assets/data/kenya-health-access/public_facilities.csv) | 6,146 | Every facility in the 2019 public list, with coordinates, the number of people it is nearest to and whether it matched the 2017 list |
| [distance_bands_national.csv](/assets/data/kenya-health-access/distance_bands_national.csv) | 21 | People by distance band to any facility, a health centre or hospital, and a hospital |
| [distance_bands_by_county.csv](/assets/data/kenya-health-access/distance_bands_by_county.csv) | 807 | The same bands for each county |
| [source_comparison.csv](/assets/data/kenya-health-access/source_comparison.csv) | 47 | Facility counts by county in the 2019 list, the 2017 Ministry list by sector, and OpenStreetMap |
| [data_quality_issues.csv](/assets/data/kenya-health-access/data_quality_issues.csv) | 257 | Every problem found in the sources, one row per case |

In public_facilities.csv the 102 facilities without coordinates have empty latitude and longitude.

The facility list is from Maina J, Ouma PO, Macharia PM and others, [A spatial database of health facilities managed by the public health sector in sub Saharan Africa](https://data.humdata.org/dataset/eb1ba830-9464-43c8-9370-28cee0c99f5d), Scientific Data, 2019, published under CC BY. The population grid is [WorldPop's 2025 constrained estimates](https://hub.worldpop.org/) at 100 metres, CC BY 4.0. Boundaries are OCHA's [Kenya administrative boundaries](https://data.humdata.org/dataset/2c0b7571-4bef-4347-9b81-b2174c13f9ef), CC BY-IGO. The 2017 [Kenya Master Health Facility List](https://data.humdata.org/dataset/7b9c2851-dc37-4a88-9dcb-62e55eb91baf) export is from the Ministry of Health via HDX, and [OpenStreetMap health facilities](https://data.humdata.org/dataset/hotosm_ken_health_facilities), exported by the Humanitarian OpenStreetMap Team, are © OpenStreetMap contributors under the ODbL. The code is [on GitHub](https://github.com/isaactony/kenya-health-access).
