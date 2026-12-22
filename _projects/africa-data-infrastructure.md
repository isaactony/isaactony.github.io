---
title: Africa has a tenth of the world's internet users and about 3% of the places to keep their data
summary: I counted the data centres and internet exchanges listed in PeeringDB, the public cloud regions of AWS, Azure, Google Cloud and Oracle, their list prices, and a week of RIPE Atlas pings between African anchors. Africa has 10.1% of the world's internet users but 3.2% of listed data centres and 6 of 206 cloud regions, five of them in South Africa. Hosting there costs more, and 42 of 120 pairs of African countries talk about as slowly as they would through a hub in Europe or the Gulf.
topic: Data infrastructure
short: PeeringDB, cloud region lists, AWS and Azure prices and RIPE Atlas latency for 55 African countries, modelled in dbt on DuckDB and shown in Streamlit.
featured: 4
skill: API ingestion
built: Data centres, cloud regions, prices and network latency for 55 countries, collected from PeeringDB, RIPE Atlas and cloud provider sources into one dbt project on DuckDB.
date: 2026-12-18
tools: Python, DuckDB, dbt, Streamlit
image: /assets/img/africa-data-infrastructure/africa_share.png
repo: https://github.com/isaactony/africa-data-infrastructure
---

Much of the talk about African data sovereignty is about law. Kenya's Data Protection Act, Nigeria's data protection regulation and the African Union's data policy framework all say something about where personal data may be kept and who may see it. But a rule that data should stay in the country only works if there is somewhere in the country to put it. I wanted to measure that physical side: where Africa's data centres, internet exchanges and cloud regions are, what it costs to use them, and how far traffic between African countries travels before it arrives.

The short answer is that there is very little room, it is concentrated in a few countries, and it is dearer than the same service in Europe. Africa has 18.8% of the world's people and 10.1% of its internet users, but 3.2% of the data centres listed in PeeringDB, 3.2% of the world's internet exchange capacity and 2.9% of the public cloud regions run by AWS, Azure, Google Cloud and Oracle.

<figure>
  <img src="/assets/img/africa-data-infrastructure/africa_share.png" alt="Horizontal bar chart of Africa's share of five world totals. Population 18.8% and internet users 10.1% in grey, then listed data centres 3.2%, internet exchange capacity 3.2% and public cloud regions 2.9% in red">
</figure>

## Where the numbers come from

PeeringDB is the database network operators use to tell each other where they are. Data centre operators list their facilities, internet exchanges list themselves, and networks list which exchanges they connect to and at what port speed. I downloaded the facilities, exchanges and exchange connections through its public API in December 2026. PeeringDB's acceptable use policy allows research and analysis but not passing the records on, so the raw files stay on my machine. The repository, the app and the downloads below hold only country and continent totals. PeeringDB records also carry contact names, emails and phone numbers, and my loader never reads those columns.

For the cloud I used the region lists each provider publishes for its own tooling: AWS's ip-ranges.json, Google Cloud's cloud.json, Oracle's public IP ranges file and the regions in the Azure Retail Prices API. Prices come from the AWS Price List bulk files for Amazon S3 and data transfer, and from the Azure Retail Prices API for blob storage, bandwidth and a D4s v5 virtual machine. The AWS EC2 price files run to between 184 and 444 MB per region, so I left AWS server prices out and compared servers on Azure only. Population and internet use come from the World Bank.

Latency comes from RIPE Atlas. Its anchors are servers hosted by networks around the world, and every anchor pings every other anchor every four minutes as part of the anchoring mesh. There were 52 live anchors in 16 African countries. I took one hour of their results, 12:00 to 13:00 UTC, on each of the seven days from 10 to 16 December 2026, towards every African anchor and up to three anchors in each of 13 hub cities outside Africa: London, Frankfurt, Amsterdam, Paris, Marseille, Lisbon, Dublin, Dubai, Fujairah, Mumbai, Ashburn, New York and Singapore. That came to 401,366 results from 51 source anchors, and 92.4% of the 1.18 million pings were answered.

## Building the warehouse

Everything loads into DuckDB and is modelled with dbt. Two seeds do most of the joining work. One maps the 217 cloud regions the providers publish to a continent, and to a country and city for the African ones. The other lists the 55 African Union countries with their regional group. That second seed matters more than it looks, because PeeringDB files Egypt under the Middle East and leaves one South Sudan facility with no continent. I count every country in the seed as Africa and leave out the exchange in Reunion, which is a French department, so the continent totals and the country totals agree.

The latency marts work in two steps. For each pair of anchors I take the median over seven days of the fastest of three pings, which is the usual estimate of the path without queueing. Then for each African country and each target I keep the fastest anchor pair. The routing mart compares the direct round trip between two African countries with the fastest detour through a single hub, which is the round trip from each country to the same hub city added together.

{% raw %}
```sql
via as (
    select d.source_country, d.target_country, a.hub, a.hub_ms + b.hub_ms as via_ms
    from direct d join hub a on a.source_country = d.source_country
    join hub b on b.source_country = d.target_country and b.hub = a.hub
),
best_via as (select * from via qualify row_number() over (partition by source_country, target_country order by via_ms) = 1)
select d.source_country, d.target_country, d.direct_ms, v.hub as best_hub, v.via_ms,
       d.direct_ms / v.via_ms as direct_over_via,
       d.direct_ms >= {{ var('via_hub_ratio') }} * v.via_ms as likely_via_hub
from direct d left join best_via v using (source_country, target_country)
```
{% endraw %}

When the direct round trip is at least 90% of that detour, I treat the pair as most likely routed through the hub. That is an inference from timing rather than a traceroute, but light in fibre covers about 100 km per millisecond of round trip, so a direct path that takes as long as going to Lisbon and back has very little room to be going anywhere else.

The checks mart records 14 checks, 9 passing and 5 explained. One of them looks for pings faster than light allows over the distance between two anchors, and it found 7 anchor pairs. All of them were between Nairobi and an anchor registered at Chuka, about 140 km away, which answers in under a millisecond, so it is hosted in Nairobi. Pairs inside one country are not used in the country results, so it changes nothing, but it is a reminder that an anchor's listed location is what its host typed in. Another check found 1,346 exchange ports listed with a speed of 0, 37 of them at African exchanges. They count as connections but add nothing to capacity.

## Six cloud regions, five of them in South Africa

AWS, Azure, Google Cloud and Oracle publish 206 public regions between them once government, sovereign and China regions are left out. Six are in Africa. AWS has Cape Town, Google has Johannesburg, Azure has Johannesburg and Cape Town, and Oracle has Johannesburg and Casablanca. Asia Pacific has 61, Europe 56 and the Middle East 18.

<figure>
  <img src="/assets/img/africa-data-infrastructure/cloud_regions.png" alt="Stacked horizontal bar chart of public cloud regions by continent and provider. Asia-Pacific 61, Europe 56, North America 52, Middle East 18, South America 13 and Africa 6, with Africa's made up of one AWS, two Azure, one Google Cloud and two Oracle regions">
</figure>

AWS also runs a Local Zone in Lagos, a small extension of its Cape Town region, and has announced Local Zones in Nairobi and Johannesburg. Local Zones are not counted as regions here because they offer a limited set of services and depend on their parent region. For a ministry or a hospital in Nairobi or Accra that wants a full hyperscale cloud region in its own country, there is none.

## Data centres and exchanges

PeeringDB lists 189 data centres and 86 internet exchanges in Africa. South Africa has 28 data centres, Nigeria 19, Tanzania 15 and Kenya 14, so four countries hold 40% of the continent's listed facilities. Exchange capacity is even more concentrated. Of the 92,963 Gbps of port capacity at African exchanges, South Africa has 62,821 Gbps, or 68%. Nigeria has 10,109 Gbps and Kenya 8,899 Gbps, with 186 networks connected to Kenya's 8 exchanges.

<figure>
  <img src="/assets/img/africa-data-infrastructure/country_facilities.png" alt="Scatter plot of African countries with internet users in millions on a log scale against data centres listed in PeeringDB, coloured by region and sized by exchange capacity. South Africa sits highest at 28 data centres and 51 million users, then Nigeria at 19 and 98 million, Tanzania at 15 and Kenya at 14 with about 20 million users each. Egypt has 6 data centres for 88 million users and Algeria none for 37 million">
</figure>

At the other end, 13 countries have no data centre listed at all and 14 have no exchange. They include Algeria, with 36.7 million internet users, and Niger with 11.0 million. Egypt has 88.4 million internet users and 6 listed data centres. PeeringDB counts what operators choose to list, so these figures are a floor. A government data centre or a bank's private facility would not usually appear. What PeeringDB does show is where the shared, carrier-neutral space is, the kind a local company or an international one can actually rent and connect to.

The listed count has grown. Facilities still listed today that were first added by the end of 2020 number 99, and by 2026 that is 189. South America has 567.

<figure>
  <img src="/assets/img/africa-data-infrastructure/listing_growth.png" alt="Line chart of data centres listed in PeeringDB by the year they were first listed, from 2010 to 2026. South America rises to 567, Africa from 99 in 2020 to 189 in 2026, and the Middle East to 146">
</figure>

## What it costs to keep data in Africa

The prices tell the same story from the customer's side. I compared list prices for three things in each region: storing a gigabyte for a month, sending a gigabyte out to the internet, and running a 4 vCPU, 16 GB Linux server for a month.

Sending data out is where Africa is most expensive. A gigabyte leaving AWS Cape Town costs $0.154, against $0.090 from Ireland, Frankfurt or Milan, which is 1.7 times as much. From Azure in Johannesburg or Cape Town it is $0.181 against $0.087 in Europe, 2.1 times as much. Storage is closer. S3 in Cape Town costs $0.0274 per GB-month against $0.0230 in Ireland, and Azure blob storage in Johannesburg costs $0.0219 against $0.0192 in Paris. The Azure server costs $185 a month in Johannesburg and $241 in Cape Town, against $156 in Ireland and $140 in Virginia.

<figure>
  <img src="/assets/img/africa-data-infrastructure/cloud_prices.png" alt="Three bar charts of cloud list prices by region in US dollars. Data out per GB: Azure Cape Town and Johannesburg $0.181 and AWS Cape Town $0.154, against $0.087 to $0.090 in European regions. Storage per GB-month: AWS Cape Town and Azure Cape Town $0.0274, against $0.0192 to $0.0245 in Europe. A 4 vCPU 16 GB Azure server per month: Cape Town $241 and Johannesburg $185, against $156 to $168 in Europe">
</figure>

Egress pricing is the one that shapes what people build. An African service that keeps its data in Cape Town and serves users across the continent pays almost twice as much per gigabyte delivered as one hosted in Frankfurt. For a startup counting every dollar, that pushes the data abroad even when the law and the users would prefer it stayed.

## How far the traffic travels

Latency is where the missing infrastructure shows up in everyday use. From Kenya, Tanzania answers in 13 ms, Uganda in 16 ms and South Africa in 46 ms. Dubai answers in 93 ms. Nigeria takes 123 ms, and then come Paris at 128 ms, Frankfurt at 131 ms and London at 144 ms. Libya, Ghana, Burkina Faso, Sierra Leone and Cameroon are all slower to reach from Kenya than Paris, with Ghana at 180 ms and Cameroon at 254 ms.

<figure>
  <img src="/assets/img/africa-data-infrastructure/latency_from_kenya.png" alt="Horizontal bar chart of round-trip times from Kenya in milliseconds, red for African countries and blue for hub cities outside Africa. Tanzania 13, Uganda 16, Madagascar 42, South Africa 46, Somalia 54, Mozambique 67, Dubai 93, Nigeria 123, Paris 128, Frankfurt 131, Libya 137, London 144, Ghana 180, Burkina Faso 188, New York 206, Mumbai 220, Sierra Leone 225 and Cameroon 254">
</figure>

Across all 120 pairs of African countries that have anchors and hub measurements, 42 (35%) have a direct round trip at least 90% as long as the fastest detour through a single hub. Inside the same African Union region that happens for 4 of 30 pairs. Between regions it happens for 38 of 90. Ghana and Nigeria are 7 ms apart and Nigeria and Cameroon 20 ms, but Ghana and Madagascar take 316 ms, longer than the 266 ms it would take to reach Paris from each and add the two together. For the pairs that look routed through a hub, the fastest detour is most often through Lisbon or Paris.

<figure>
  <img src="/assets/img/africa-data-infrastructure/routing.png" alt="Scatter plot of 120 pairs of African countries, with the fastest detour through one hub outside Africa on the x axis and the direct round trip on the y axis, both in milliseconds, and a dashed line where they are equal. 42 pairs in red sit on or above the line between about 120 and 320 ms. 78 pairs in grey sit well below it, many under 100 ms">
</figure>

This is the part that matters most for sovereignty. When a request from Nairobi to a server in Douala behaves as if it went through Lisbon, the data has most likely left the continent on the way, whatever any law says about where it is stored. Kenya and Nigeria, at 123 ms against 237 ms through Paris, show that direct links between regions exist where operators have built them. Most pairs are not there yet.

## The app

The project has a Streamlit app that reads Parquet exports of the aggregate marts with DuckDB, so it runs straight from the repository. You can rank countries by data centres, exchanges, exchange capacity or facilities per internet user, look at the African cloud regions, compare prices by region, pick any African country with an anchor and see its round-trip times, and see the full routing matrix, along with the checks.

<figure>
  <img src="/assets/img/africa-data-infrastructure/app_countries.png" alt="Streamlit app header showing Africa's share of internet users 10.1%, listed data centres 3.2%, internet exchange capacity 3.2% and public cloud regions 2.9%, with the Countries tab ranking South Africa 28, Nigeria 19, Tanzania 15 and Kenya 14 data centres and a table of countries below">
</figure>

<figure>
  <img src="/assets/img/africa-data-infrastructure/app_routing.png" alt="Routing tab of the app reporting 42 of 120 pairs of African countries (35%) with a direct path about as slow as a detour through a hub outside Africa, above a heatmap of direct round-trip times between 16 African countries from under 50 ms to over 300 ms">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [country_infrastructure.csv](/assets/data/africa-data-infrastructure/country_infrastructure.csv) | 55 | Each African country's listed data centres, exchanges, networks and capacity at exchanges, cloud regions and RIPE Atlas anchors, with World Bank population, internet use, GDP per person and electricity access |
| [continent_summary.csv](/assets/data/africa-data-infrastructure/continent_summary.csv) | 7 | Data centres, exchanges, exchange capacity and cloud regions by continent, with world shares |
| [africa_share.csv](/assets/data/africa-data-infrastructure/africa_share.csv) | 5 | Africa's share of the world's people, internet users, data centres, exchange capacity and cloud regions |
| [listing_growth.csv](/assets/data/africa-data-infrastructure/listing_growth.csv) | 240 | Data centres and exchanges by continent and the year they were first listed in PeeringDB, with running totals |
| [cloud_regions.csv](/assets/data/africa-data-infrastructure/cloud_regions.csv) | 217 | Every AWS, Azure, Google Cloud and Oracle region with its continent, and country and city for the African ones |
| [cloud_prices.csv](/assets/data/africa-data-infrastructure/cloud_prices.csv) | 46 | Storage, data out and server list prices for 18 regions, against the cheapest European region |
| [latency_country.csv](/assets/data/africa-data-infrastructure/latency_country.csv) | 430 | Round-trip times from each African country to each other African country and hub city |
| [african_routing.csv](/assets/data/africa-data-infrastructure/african_routing.csv) | 238 | Direct round trip between each ordered pair of African countries against the fastest detour through one hub |
| [checks.csv](/assets/data/africa-data-infrastructure/checks.csv) | 14 | Every check with the observed and expected figures, its status and, where it didn't match, the cause |

Data centre and exchange figures are counted from [PeeringDB](https://www.peeringdb.com/). Latency is from the [RIPE Atlas](https://atlas.ripe.net/) anchoring mesh.
