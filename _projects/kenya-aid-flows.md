---
title: Most aid to Kenya can't be traced to a county
summary: I pulled every aid activity in Kenya out of the IATI bulk data, about 24,500 of them from 982 publisher files, and followed the money from 2019 to 2025. Funders reported $26.2 billion of spending, half of it loans. Of the $12.2 billion in grants, only about one dollar in ten is placed in a county outside Nairobi.
topic: Public finance
short: About 24,500 aid activities from 982 IATI publisher files, followed from 2019 to 2025.
featured: 6
skill: Integrating many publishers
built: About 24,500 aid activities from 982 IATI publisher files, brought into one model and traced to counties with PostGIS wherever the publisher gave a location.
date: 2026-12-12
tools: Python, Postgres, PostGIS, dbt, Metabase
image: /assets/img/kenya-aid-flows/where_grants_go.png
repo: https://github.com/isaactony/kenya-aid-flows
---

Every year donors, development banks, UN agencies and NGOs publish what they spend in Kenya to IATI, the International Aid Transparency Initiative. The point of the standard is that anyone can follow the money, from the funder to the organisation that spends it and to the place where it is spent. I wanted to know how far that actually gets you for Kenya, and in particular whether you can tell which counties the money reaches and whether the poorer ones get more.

So I took the whole IATI bulk download, every file from every publisher, pulled out the activities that involve Kenya and built a warehouse of their spending from 2019 to 2025. Counting only money that was actually disbursed or spent, and leaving out money passed from one publisher to another so it isn't counted twice, funders reported $26.2 billion. That works out at about $3.7 billion a year.

<figure>
  <img src="/assets/img/kenya-aid-flows/spend_by_year.png" alt="Stacked bar chart of aid spending in Kenya by year from 2019 to 2025, split into grants, loans and other finance, with totals between 3.0 and 4.5 billion dollars">
</figure>

Half of that is not aid in the sense most people mean. Loans account for $13.1 billion and grants for $12.2 billion, with the rest in equity, guarantees or finance with no type given. Most of the loans come from the World Bank and the African Development Bank, and the biggest of them are budget support, money paid straight into the Treasury in return for policy reforms. The total peaked at $4.5 billion in 2024. The drop in 2025 is partly real and partly late reporting, since not every publisher had filed the whole year when I downloaded the data.

## Where the grants go

Grants are where the county question matters, because they are what pays for clinics, food aid, water points and the NGOs that run them. Of the $12.2 billion in grants, $7.6 billion sits in activities that give no location at all. Another $1.1 billion is in activities whose only location is Kenya itself, and $0.6 billion names places I couldn't match to a county or that are in another country. That leaves $2.9 billion that can be placed in a county, and $1.7 billion of that is in Nairobi.

<figure>
  <img src="/assets/img/kenya-aid-flows/where_grants_go.png" alt="Bar chart of 12.2 billion dollars of grants by location, with 7.6 billion giving no location, 1.7 billion in Nairobi, 1.2 billion in the other 46 counties, 1.1 billion for Kenya as a whole and 0.6 billion unmatched">
</figure>

So for the other 46 counties together there is $1.2 billion over seven years, about 10% of the grants. I don't think that means only a tenth of the money reaches them. It means only a tenth of it is published in a way that lets you see it.

Nairobi's figure needs its own explanation, because most of what is placed there isn't spent there. Activities that name Nairobi as their only location account for $9.8 billion of net spending. Seven of them are World Bank budget-support loans worth $5.6 billion, each geocoded to the capital because that is where the Treasury is. National programmes that pay every county, like the Kenya Devolution Support Project, the Kenya Urban Support Program and the county climate fund FLLoCA, are also pinned to Nairobi. Two of WFP's refugee food assistance activities, worth $383 million between them, are geocoded to Nairobi even though the camps are in Turkana and Garissa. Nairobi's $386 in grants per person reflects where head offices are rather than where need is, so I leave it out of the comparisons that follow.

## The poorer counties do get more

Outside Nairobi the pattern is what you would hope for, though the gaps are wide. I compared each county's grants per person with the share of its people who are multidimensionally poor, from the Oxford Poverty and Human Development Initiative's estimates built on the 2022 Demographic and Health Survey. The correlation across the 46 counties is 0.59.

<figure>
  <img src="/assets/img/kenya-aid-flows/county_map.png" alt="Map of Kenya's counties shaded by grants per person from 2019 to 2025, darkest in Turkana and Garissa and lightest in the central highlands and the west">
</figure>

The map is darkest in the north and east and lightest in the central highlands and the west. If I split the 46 counties into the poorer half and the richer half by poverty rate, the poorer half has 8.7 million poor people and received $921 million in grants, about $106 per poor person. The richer half has 4.2 million poor people and received $295 million, about $70 each.

<figure>
  <img src="/assets/img/kenya-aid-flows/grants_against_poverty.png" alt="Scatter chart of grants per person against the poverty rate for 46 counties outside Nairobi, with Turkana and Garissa far above the rest and Mandera, Wajir and West Pokot low despite high poverty">
</figure>

Two counties do a lot of the work. Turkana got $369 per person and Garissa $222, and most of that is humanitarian money for Kakuma, Kalobeyei and Dadaab, which host most of Kenya's refugees. Humanitarian grants are $331 million of the $529 million placed in the two counties. Without them the correlation per person stays at 0.60, but per poor person the result turns around. Among the other 44 counties, the poorer half got $51 per poor person and the richer half got $74. Poorer counties get more per resident, just not enough more to keep up with how many of their residents are poor. Mandera is the poorest county in the country, with 81% of people poor, and got $45 per person, which comes to $55 per poor person. Wajir and West Pokot are close to that. At the other end, Kakamega, Bungoma and Kisii each got less than $4 per person. They have lower poverty rates but large populations, so they still have a lot of poor people.

I also checked the comparison against the two earlier projects in this portfolio. Grants per person correlate at 0.55 with the share of people living more than 5 km from a health facility, from my [health access project](/projects/kenya-health-access/), and at 0.44 with the number of poor rainy seasons between 2019 and 2025, from the [maize and drought project](/projects/kenya-maize-drought/). Remote and dry counties do get more. None of those links is strong enough for me to say the money follows need closely. Given how little of the money is placed at all, I don't think the data can say that either way.

## Who says where their money goes

Whether an activity can be placed depends almost entirely on who published it. The World Bank, the African Development Bank, WFP, UNHCR and Germany's development ministry place all or nearly all their spending in named counties. USAID, the US Department of Health and Human Services and the State Department place none of it, and between them they reported $5.3 billion. The Gates Foundation places 3%. Sweden's Sida, Finland's foreign ministry and British International Investment place nothing.

<figure>
  <img src="/assets/img/kenya-aid-flows/publisher_reporting.png" alt="Bar chart of the share of spending placed in a county for the 15 largest publishers in Kenya, with the World Bank, African Development Bank, WFP, UNHCR and Germany near 100 percent and USAID, US Health and Human Services, the Global Fund, the State Department, Sida and British International Investment at 0">
</figure>

Of the 367 publishers with spending in Kenya, 305 name no county for any of it. Many of them are small NGOs, but the large ones count too. Publishers that place at least 90% of their spending account for 56% of the money, so the half of the picture we can see is mostly the World Bank's.

Following money from one publisher to the next is harder still. IATI lets a funder name the activity of the organisation it pays, and when that organisation publishes too, the two records link up. Between 2019 and 2025 I found $819 million disbursed between activities of the same publisher, mostly World Bank trust funds feeding World Bank projects. Only $51 million went to a named activity of a different publisher. Another $1.29 billion went to organisations that publish to IATI themselves, but without naming the activity it paid for, so the link has to be guessed. Gavi's $270 million to UNICEF and the Global Fund's $189 million to Amref Health Africa are the largest examples.

## How I built it

The IATI Datastore API needs a key, so I used the IATI Bulk Data Service instead, a single 816 MB zip with every publisher's files, 13.3 GB of XML across 13,050 datasets. A Python script streams through it with lxml and keeps any activity that names Kenya as a recipient country, either on the activity or on a transaction. That came to 24,867 activities from 982 files in under four minutes. A loader puts each activity into Postgres as one XML document in a raw table, records the SHA-256 of every source and skips anything unchanged on a rerun.

Everything after that is a dbt project on Postgres with PostGIS, and the parsing happens inside the database with Postgres's xmltable. The staging models turn the documents into activities, 1.5 million transactions, sectors, locations and links between activities. Where the same activity appears in more than one file I keep the copy with the latest last-updated date. Values are converted to dollars with the World Bank's annual exchange rates, plus the IMF's rates for the SDR, which is the currency the African Development Bank and IFAD report in.

Three rules decide how much of each transaction belongs to Kenya and where it goes. If a transaction names its country, that wins. Otherwise I use the percentage the activity gives Kenya, or the whole amount if Kenya is the only country, or an equal split if it names several countries without percentages. A disbursement to another activity that also reports Kenya spending, or to an organisation that publishes its own Kenya spending, counts as passed on and drops out of the net figure. Each location is placed in a county by its point if the point falls inside Kenya, or by its name if the name is a county or one of 33 aliases such as Kakuma, Dadaab and Eldoret. Money is split equally across the counties an activity names.

The location rule needed one fix that changed the results. Some publishers give the location "Kenya" as a point at the centre of the country, and 1 N 38 E, the textbook coordinate for Kenya, falls in Samburu. The European Commission's point falls in Isiolo. My first build gave Samburu $319 in grants per person instead of $97, and gave Isiolo $665, which made it look like the best-funded county in Kenya. It is $83. Now any coordinate where at least 40% of the named locations are just "Kenya" counts as a country-centre point, and locations there count as Kenya as a whole.

{% raw %}
```sql
centre_points as (
    select lat, lon
    from (
        select round(latitude::numeric, 3) as lat, round(longitude::numeric, 3) as lon,
               trim(regexp_replace(name_clean, '[^a-z]+', ' ', 'g')) as words
        from locations
        where geom is not null
    ) p
    group by 1, 2
    having count(*) filter (where words ~ '^(ke )?(the )?(republic of )?(kenya|kenia)$') >= 3
       and count(*) filter (where words ~ '^(ke )?(the )?(republic of )?(kenya|kenia)$')
           >= 0.4 * count(*) filter (where words not in ('', 'ke'))
)
```
{% endraw %}

Sectors come from the activity's DAC sector codes with their percentages. When an activity has none, I fall back to the sectors on its transactions weighted by value, which cut the spending with no sector from $6.2 billion to $2.0 billion. The tests check that every split adds back up to the original amount, that net equals gross minus passed on for every activity, and that less than half a percent of spending is left without an exchange rate.

## What the data got wrong

Every problem I found is a row in a data quality model with the publisher and an example, 5,228 rows in all. The biggest group is the 3,631 disbursements from 65 publishers to organisations that publish to IATI but without naming the activity. Next come the 720 locations from 24 publishers that put Kenya at the centre of the country. Then 432 activities have sector percentages that don't add up to 100, and 269 name Kenya alongside other countries without saying how much is Kenya's.

Some activities appear in more than one file, 91 of them across 20 publishers. One IFC activity appears 264 times. There are 32 transactions in currencies with no exchange rate, 30 dated years in the future and 19 whose transaction type isn't an IATI code at all, including one where the type is a date.

## The dashboards

The Metabase layer is a YAML file deployed through the API, with four dashboards on the marts. The first has the totals, spending by year and type, the largest publishers, grants by sector and where the grants are said to go.

<figure>
  <img src="/assets/img/kenya-aid-flows/dashboard-overview.png" alt="Metabase dashboard with net spending, grants, loans and money passed between publishers, spending by year, the largest publishers, grants by sector and where grants are said to go">
</figure>

The second is the county view, with grants per person against the poverty rate, grants per poor person outside Nairobi and a table of every county.

<figure>
  <img src="/assets/img/kenya-aid-flows/dashboard-counties.png" alt="Metabase dashboard with a scatter of grants per person against the poverty rate, grants per poor person by county and a county table">
</figure>

The third shows what each publisher reports and the money passed between publishers, and the last has the problems found in the data and how each step of the method was applied.

<figure>
  <img src="/assets/img/kenya-aid-flows/dashboard-reporting.png" alt="Metabase dashboard with a table of publishers and the share of their spending with a county, a sector and a named receiver, and money passed between publishers">
</figure>

<figure>
  <img src="/assets/img/kenya-aid-flows/dashboard-checks.png" alt="Metabase dashboard with problems found in the IATI data and how Kenya's share, sectors and locations were worked out">
</figure>

The obvious next step is to go below the county. Many of the activities that are placed give a point for a specific town or facility, so the same model could show aid by sub-county or by distance from the nearest road, which says more about who is being reached than a county average does.

## Download the data

Everything behind this article is available as CSV. Money is in current US dollars and shares are fractions, so 0.81 means 81%.

| File | Rows | What it holds |
| --- | ---: | --- |
| [county_aid.csv](/assets/data/kenya-aid-flows/county_aid.csv) | 47 | Every county with population, poverty, grants and loans placed there, grants per person and per poor person |
| [county_sector_aid.csv](/assets/data/kenya-aid-flows/county_sector_aid.csv) | 978 | Money placed in each county by sector group and type of finance |
| [spend_by_publisher_year.csv](/assets/data/kenya-aid-flows/spend_by_publisher_year.csv) | 1,797 | Gross, passed-on and net spending for each publisher by year and type of finance |
| [activities.csv](/assets/data/kenya-aid-flows/activities.csv) | 10,414 | Every activity with spending in Kenya, with its publisher, location, main sector and money |
| [sector_spend.csv](/assets/data/kenya-aid-flows/sector_spend.csv) | 5,505 | Net spending by year, publisher, type of finance and sector |
| [publisher_reporting.csv](/assets/data/kenya-aid-flows/publisher_reporting.csv) | 367 | Each publisher's spending and the share of it with a county, a sector and a named receiver |
| [pass_through.csv](/assets/data/kenya-aid-flows/pass_through.csv) | 1,308 | Money passed from one publisher to another by year and how the two are linked |
| [data_quality_issues.csv](/assets/data/kenya-aid-flows/data_quality_issues.csv) | 5,228 | Every problem found in the data, one row per case |

The aid data is from the [IATI Bulk Data Service](https://bulk-data.iatistandard.org/), downloaded on 12 December 2026. Each publisher sets its own licence, and almost all are open licences such as CC BY, ODC-BY, CC0 and the UK Open Government Licence. The IATI codelists are from [iatistandard.org](https://iatistandard.org/en/iati-standard/203/codelists/). Poverty is the OPHI [Global MPI for Kenya](https://data.humdata.org/dataset/ken-mpi) on the Humanitarian Data Exchange, CC0, and population is the 2019 census from OCHA's [Kenya subnational population statistics](https://data.humdata.org/dataset/cod-ps-ken), CC BY-IGO. County boundaries are OCHA's [Kenya administrative boundaries](https://data.humdata.org/dataset/2c0b7571-4bef-4347-9b81-b2174c13f9ef), CC BY-IGO. Exchange rates are the World Bank's [PA.NUS.FCRF series](https://data.worldbank.org/indicator/PA.NUS.FCRF), CC BY 4.0, and the [IMF's exchange rate data](https://data.imf.org/) for the SDR. The code is [on GitHub](https://github.com/isaactony/kenya-aid-flows).
