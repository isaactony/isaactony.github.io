---
title: Kenya now imports more than a quarter of its calories, and almost all of its wheat
summary: I modelled FAO's food balance sheets and trade matrix for Kenya and four of its neighbours from 2010 to 2024. The share of Kenyans' calories that came from imported food rose from 22% to 28%, wheat went from two thirds imported to 95%, rice imports more than tripled, and three quarters of the cooking oil supply is imported. Russia supplied 71% of the wheat in 2023, and the bill for five imported staples went from US$1.0 billion in 2010 to US$2.4 billion.
topic: Food and environment
short: FAOSTAT food balances and trade matrix, checked in dbt and shown in Metabase and Power BI.
date: 2026-12-14
tools: Python, Postgres, dbt, Metabase, Power BI
image: /assets/img/kenya-food-balance/import_share.png
repo: https://github.com/isaactony/kenya-food-balance
---

Most of what gets said about food in Kenya is about maize, the rains and the price of unga. That makes sense, because maize is still the biggest single source of calories in the country. But when I looked at what Kenyans actually eat, a growing part of it is food the country doesn't grow at all. Bread, chapati and mandazi are made from wheat, most of the rice comes from India and Pakistan, and cooking oil is refined from palm oil shipped in from Malaysia. So I wanted to find out how much of Kenya's food is imported, how that has changed since 2010, and where it comes from.

The answer from FAO's figures is that 27.6% of the calories available to each Kenyan in 2024 came from imported food, up from 22.0% in 2010. In the drought year of 2017 it reached 41%. In 2024 Tanzania, Ethiopia and Uganda were all between 10% and 16%.

<figure>
  <img src="/assets/img/kenya-food-balance/import_share.png" alt="Line chart of the share of calories per person that came from imported food from 2010 to 2024, with Kenya rising from 22% to 28% and peaking at 41% in 2017, a shaded band above Kenya's line reaching 34% in 2024 when oil refined from imported crude palm oil is counted as imported, and lighter lines for Africa at 29%, the world at 26%, Rwanda at 25%, Eastern Africa at 21%, Uganda at 16%, Ethiopia at 14% and Tanzania at 10%">
</figure>

## Where the numbers come from

Everything here comes from FAOSTAT, the statistics service of the Food and Agriculture Organization, which publishes its data under a CC BY 4.0 licence. The main source is the [food balance sheets](https://www.fao.org/faostat/en/#data/FBS), which give every country's production, imports, exports, stock changes and uses of about a hundred foods each year, and the calories, protein and fat per person they add up to. FAO builds them from what each government reports and fills the gaps with its own estimates. The current series starts in 2010 and runs to 2024.

To see where the imports come from I used the [detailed trade matrix](https://www.fao.org/faostat/en/#data/TM), which has every country's imports and exports of each commodity by partner, both as the importer reported them and as each exporter did. I took the [suite of food security indicators](https://www.fao.org/faostat/en/#data/FS) for hunger and nutrition, the [consumer price indices](https://www.fao.org/faostat/en/#data/CP), which for Kenya come from the Kenya National Bureau of Statistics, and [FAO's population estimates](https://www.fao.org/faostat/en/#data/OA) to check the per person figures. I downloaded the five bulk files from FAOSTAT and kept the SHA-256 hash of each in the repository. Alongside Kenya I kept Uganda, Tanzania, Ethiopia and Rwanda, and FAO's totals for Eastern Africa, Africa and the world.

An import dependency in this article is imports divided by production plus imports less exports, which is how FAO defines it. I worked it out myself for every food, country and year, and for cereals my figure matched the one FAO publishes in all 15 years to within two percentage points. To get the calories that came from imports I multiplied each food's calories by its import dependency, capped at one, and added them up.

## What Kenyans eat

FAO puts the food available to each Kenyan at 2,190 calories a day in 2024, almost exactly what it was in 2010. That is less than in any of the neighbours I looked at. Tanzania had 2,533, Ethiopia 2,538 and the world as a whole 3,024. Maize gives 513 of those calories, about 23%, and most of it is grown in Kenya. Sugar, wheat, milk, vegetable oils and rice come next, each with between 180 and 270 calories, and it is in wheat and rice that the imports are concentrated. Of 209 calories a day from wheat, 198 were imported, and of 181 from rice, 152 were.

<figure>
  <img src="/assets/img/kenya-food-balance/calorie_sources.png" alt="Horizontal stacked bars of calories per person per day in 2024 by food group, split into grown in Kenya and imported, led by maize at 513 with a small imported part, then sugar at 270, wheat at 209 almost all imported, milk and dairy at 204 almost none imported, vegetable oils at 202, rice at 181 mostly imported, and pulses, fruit and vegetables, roots and tubers, meat and fish and smaller groups, with a marker on each bar for its 2010 level">
</figure>

What has changed is the mix. I compared the average of 2010 to 2012 with the average of 2022 to 2024, to smooth out single bad harvests. Maize fell from 81 kg per person a year to 59 kg, potatoes from 54 kg to 29 kg and wheat from 37 kg to 28 kg. Rice went the other way, from 16 kg to 28 kg, and sugar went from 15 kg to 21 kg and vegetable oil from 5.8 kg to 9.1 kg. Kenya's population grew from 41.6 million to 56.4 million over the same years, so even where the amount per person held steady the country needed a lot more of it.

<figure>
  <img src="/assets/img/kenya-food-balance/diet_shift.png" alt="Dumbbell chart of food per person per year, the average of 2010 to 2012 against 2022 to 2024, with falls for potatoes of 25.1 kg, maize of 22.5 kg and wheat of 9.1 kg, and rises for rice of 12.3 kg, sugar of 5.9 kg, milk of 3.9 kg, bananas of 3.7 kg, vegetable oils of 3.3 kg and beans of 3.2 kg">
</figure>

## Wheat, rice and cooking oil

Wheat is where the change is clearest. Kenya grew 512 thousand tonnes in 2010 and imported 968 thousand, so about two thirds of its supply was imported. In 2024 it grew 312 thousand tonnes and imported 2.59 million, and the import dependency was 95%. It went as high as 99% in 2017, when the harvest was 166 thousand tonnes. Wheat per person has fallen since 2010, so the extra imports aren't explained by Kenyans eating more bread. They are what it takes to feed 15 million more people while the country grows less wheat than it did.

<figure>
  <img src="/assets/img/kenya-food-balance/wheat.png" alt="Stacked bars of wheat grown in Kenya and imported from 2010 to 2024, with imports rising from under a million tonnes to 2.6 million while production falls from 512 thousand to 312 thousand tonnes, and import dependency above each bar rising from 66% to 95%">
</figure>

Rice imports went from 448 thousand tonnes in 2010 to 1.46 million in 2024. These are FAO's balance sheet figures, which hold rice as unmilled paddy, so they are larger than the milled tonnes that cross the border. Production rose too, from 86 thousand to 282 thousand tonnes, but it hasn't kept up, and the share imported has stayed between 84% and 92% every year.

<figure>
  <img src="/assets/img/kenya-food-balance/rice.png" alt="Stacked bars of rice grown in Kenya and imported from 2010 to 2024 in paddy equivalent, rising from 534 thousand tonnes in all to 1.74 million, with import dependency between 84% and 92% above each bar">
</figure>

Cooking oil is harder to pin down, and it took me a while to understand why. FAO's balance sheet for vegetable oils shows Kenya importing 927 thousand tonnes in 2024 and producing 464 thousand, which makes it 75% imported. But most of what Kenya produces is oil refined in Kenyan factories from imported crude palm oil, which FAO books as domestic production under "other oilcrops oil". Counted that way only 65 of the 202 calories a day from vegetable oil were imported. If the refined palm oil is counted as imported, which is closer to where it actually comes from, it is 196. That is why the first chart shows a band for Kenya rather than a single line, and why I give 27.6% as the lower figure.

<figure>
  <img src="/assets/img/kenya-food-balance/oils.png" alt="Stacked bars of vegetable oils made in Kenya and imported from 2010 to 2024, with imports between 194 thousand and 1.2 million tonnes a year and import dependency mostly between 70% and 80%">
</figure>

Maize and sugar behave differently. Most years Kenya grows most of what it eats, and then a failed season sends imports up. Maize imports were 269 thousand tonnes in 2010 and 656 thousand in 2024, but 1.47 million in 2011, 1.60 million in 2017 and 1.12 million in 2022, which were all drought years in the north and east. Sugar imports reached 1.09 million tonnes in 2017, when the dependency went to 71%, and fell back to 381 thousand tonnes in 2024. I looked at the maize side of this in more detail in my [project on drought and maize](/projects/kenya-maize-drought/).

<figure>
  <img src="/assets/img/kenya-food-balance/dependency.png" alt="Line chart of import dependency from 2010 to 2024 for wheat rising from 66% to 95%, rice between 84% and 92%, vegetable oils around 75%, sugar swinging between 21% and 71%, and maize between 5% and 33%">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/drought_years.png" alt="Two panels of production as a line and imports as bars from 2010 to 2024, maize imports peaking at 1,598 thousand tonnes in 2017 while production stays between 3.1 and 4.3 million tonnes, and sugar imports peaking at 1,087 thousand tonnes in 2017">
</figure>

## Where the imports come from

The trade matrix shows how few countries Kenya depends on for each staple. In 2023 Russia supplied 71% of the 2.04 million tonnes of wheat Kenya recorded importing. India supplied 68% of the rice and Pakistan 28%. Malaysia supplied 73% of the palm oil and Indonesia 19%. Maize is more regional, with Tanzania at 43% and South Africa at 31%, and sugar is the most spread out, led by Brazil at 40%.

<figure>
  <img src="/assets/img/kenya-food-balance/suppliers_2023.png" alt="Three panels of Kenya's 2023 imports by supplying country by weight, wheat 2.04 million tonnes with Russia at 71%, rice 936 thousand tonnes milled with India at 68% and Pakistan at 28%, and palm oil 848 thousand tonnes with Malaysia at 73% and Indonesia at 19%">
</figure>

Wheat has moved between suppliers more than I expected. In 2010 Ukraine supplied 43% and Russia 28%. By 2022 Argentina was the largest at 35%, with Russia at 24% and Australia at 22%, and then in 2023 Russia took 71% on its own. The gaps in the chart are years when Kenya filed no trade report with FAO at all. That happened in 2011, 2012, 2014 and 2015, and the trade matrix doesn't have 2024 for anyone yet.

<figure>
  <img src="/assets/img/kenya-food-balance/wheat_suppliers.png" alt="Stacked bars of wheat imports by supplying country from 2010 to 2023 as Kenya reported them, with Ukraine and Russia leading early on, Argentina and Australia growing from 2017, Russia at 71% in 2023, and gaps labelled no report from Kenya in 2011, 2012, 2014 and 2015">
</figure>

The bill for the five staples I followed, wheat, rice, palm oil, maize and sugar, went from US$1.01 billion in 2010 to US$2.45 billion in 2022 and US$2.44 billion in 2023, in Kenya's own import records. Palm oil alone cost US$1.08 billion in 2022, when world prices peaked. FAO's food security suite puts all of Kenya's food imports at 31% of what it earned from merchandise exports in 2009 to 2011 and 43% in 2022 to 2024.

<figure>
  <img src="/assets/img/kenya-food-balance/import_spend.png" alt="Stacked bars of Kenya's spending on imports of wheat, rice, palm oil, maize and sugar from 2010 to 2023 in US dollars, rising from 1.0 billion in 2010 to 2.2 billion in 2017 and 2.45 billion in 2022, with gaps in the years Kenya filed no trade report">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/import_bill.png" alt="Area chart of the value of Kenya's food imports as a share of its merchandise exports, three-year averages from 2010 to 2023, rising from 31% to a peak of 44% and ending at 43%">
</figure>

Every trade flow appears twice in the matrix, once from the importer and once from the exporter, so I compared the two. For wheat they tracked each other closely until 2021. In 2023 Kenya recorded 2.04 million tonnes of wheat imports, but its suppliers recorded exporting only 564 thousand tonnes to Kenya. The difference is Russia, which reported 513 thousand tonnes to Kenya in 2019, 602 thousand in 2020 and 386 thousand in 2021, and has no export records for Kenya at all after that. Anyone using the supplier side to fill in Kenya's missing years should know it no longer covers the largest supplier.

<figure>
  <img src="/assets/img/kenya-food-balance/records_gap.png" alt="Clustered bars of wheat imports by Kenya's records and wheat exports to Kenya by its suppliers' records from 2010 to 2024, close to each other until 2021 and then far apart, with Kenya at 2.04 million tonnes in 2023 against 564 thousand from suppliers">
</figure>

## Kenya against its neighbours

Wheat dependency alone doesn't set Kenya apart, since Uganda, Tanzania and Rwanda import most of their wheat too. What does is how much of Kenya's diet depends on imported cereals in all. In 2024 Kenya imported 51% of its cereal supply, against 34% for Rwanda, 24% for Uganda, 10% for Tanzania and 8% for Ethiopia, and 37% for Africa as a whole. In 2010 Kenya's figure was 31%.

<figure>
  <img src="/assets/img/kenya-food-balance/neighbours.png" alt="Two panels of import dependency in 2024, cereals with Kenya highest at 51% ahead of Africa at 37%, Rwanda at 34%, Uganda at 24%, the world at 23%, Eastern Africa at 23%, Tanzania at 10% and Ethiopia at 8%, and vegetable oils with Rwanda at 97%, Ethiopia at 86%, Eastern Africa at 75% and Kenya at 75%">
</figure>

## Prices and hunger

Food prices in Kenya were 4.36 times their January 2010 level by June 2026, while prices of everything together were 2.89 times. Food inflation over twelve months peaked at 26.2% in late 2011 and reached 21.5% again in May 2017, and in June 2026 it was 8.6%, against 6.4% for all prices. FAO's price index comes from KNBS, so this is the same series behind the monthly inflation figures.

<figure>
  <img src="/assets/img/kenya-food-balance/food_prices.png" alt="Line chart of Kenya's consumer price indices from January 2010 to June 2026 with January 2010 set to 100, food rising to 436 and all prices to 289">
</figure>

FAO's hunger figures for Kenya have moved the wrong way since the middle of the 2010s. The prevalence of undernourishment, its estimate of people who don't get enough calories to live a normal active life, fell from 22.3% in 2009 to 2011 to 19.4% in 2013 to 2015 and then rose to 36.4% in 2022 to 2024, the highest of any country or region I compared. That is 19.7 million people in 2023 to 2025, against 9.3 million at the start. The survey based measure of moderate or severe food insecurity, which begins in 2014 to 2016, went from 51% to 72%. Stunting among children under five went the other way, from 31.9% in 2010 to 17.9% in 2024.

<figure>
  <img src="/assets/img/kenya-food-balance/hunger.png" alt="Line chart of three-year averages for Kenya, moderate or severe food insecurity rising from 51% to 72%, undernourishment falling to 19% in the mid 2010s and rising to 35%, and severe food insecurity rising from 15% to 27%">
</figure>

None of this says imports cause hunger. A country can import a lot of its food and eat well, and Kenya's imports rise fastest in exactly the years its own harvest fails. What the figures do show is that the share of Kenyans without enough to eat went up over the same years that more of their food came from abroad and food prices rose faster than everything else, which leaves households more exposed to world prices and the shilling than they were in 2010.

## Checking FAO's figures

Before I trusted the balance sheets I checked that they add up. For Kenya and the four neighbours I checked every food and year on the supply side, where production plus imports less exports and stock changes should give domestic supply, and on the use side, where food, feed, seed, losses, processing and other uses should give the same total. I also checked that the food groups add up to FAO's grand total, that the food per person matches the population, that the cereal dependency matches FAO's own, and that the balance sheet's palm oil and rice imports match Kenya's trade records. That last check is how I found out the rice figures are in paddy, since they match the trade matrix only after dividing the milled tonnes by 0.63.

That came to 17,977 checks. 17,942 passed, 35 didn't but have a cause written down, and none failed without one. 31 of the 35 are on the use side, 29 of them for Rwanda and Uganda from 2010 to 2015 and two for Kenyan beans in 2021 and 2022, where FAO's published domestic supply leaves out a feed, losses or processing figure that the uses include. The other four are Kenyan imports in 2016 to 2018, three for rice and one for palm oil, where the balance sheet doesn't match Kenya's trade report and the files don't say what FAO used instead. Kenya filed no trade report for 2014 and 2015, so FAO may have estimated those years and not revised them.

<figure>
  <img src="/assets/img/kenya-food-balance/dashboard-checks.png" alt="Metabase dashboard with 17,977 checks run, 17,942 passed and 35 failed with a known cause, bars of checks by kind, explained gaps by area and a table of every check that did not pass with the reason">
</figure>

## How I built it

The pipeline is Python, Postgres 16 and dbt. A Python script extracts the rows I need from the five FAOSTAT zip files and loads them into a raw schema, and dbt does the rest, with 15 models, three seed files and 32 tests. The staging models clean each dataset, an intermediate model pivots the balance sheets so each food, area and year is one row with production, imports, exports and every use as columns, and the marts hold the balances, calorie sources, import shares, staples, trade partners, prices, food security indicators and checks. The seeds map FAO's foods to the groups in the charts, pick out the trade items behind each staple and hold the explanation for every check that doesn't pass.

The calorie model is where the palm oil problem is handled. It works out the imported calories twice, once as FAO books them and once counting oil refined in Kenya as imported.

{% raw %}
```sql
select
    area, year, group_name,
    sum(kcal_per_person) as kcal_per_person,
    sum(kcal_per_person * least(coalesce(import_dependency, 0), 1)) as imported_kcal_low,
    sum(kcal_per_person * case when item = 'Oilcrops Oil, Other' then 1
                               else least(coalesce(import_dependency, 0), 1) end) as imported_kcal_high
from detail
group by area, year, group_name
```
{% endraw %}

The dependency is capped at one because a country that exports more of a food than it grows, as Kenya does with palm oil it re-exports, can show a ratio above one. The tests check that every downloaded file is recorded with a unique hash, that the main tables have at least the rows expected, that no food, indicator, month or supplier appears twice for the same area and year, that the imported calories never come to more than the total, that every import share lies between zero and one, and that every check either passes or has an explanation.

## The dashboards

There are six dashboards in Metabase, defined in a YAML file in the repository and deployed through the API. They cover what Kenya eats, the imported staples, Kenya against its neighbours, where the imports come from, hunger and food prices, and the checks.

<figure>
  <img src="/assets/img/kenya-food-balance/dashboard-diet.png" alt="Metabase dashboard with 2,190 calories per person a day in 2024, 27.6% of calories imported in 2024 against 22.0% in 2010 and 23% from maize, calories by food group split into grown and imported, calories grown and imported each year, food per person in the early 2010s and early 2020s, and a table of calories by food group in 2010, 2017 and 2024">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/dashboard-staples.png" alt="Metabase dashboard with 2024 import dependency of 95% for wheat, 84% for rice, 75% for vegetable oils and 14% for maize, production and imports of wheat, its import dependency, dependency of five staples, self-sufficiency in 2024 from milk at 98% to wheat at 16%, and a table of staples year by year">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/dashboard-neighbours.png" alt="Metabase dashboard comparing Kenya with Uganda, Tanzania, Ethiopia, Rwanda, Eastern Africa, Africa and the world, with the share of calories from imported food, calories per person in 2024, cereal and vegetable oil import dependency in 2024, wheat per person and a table of every area">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/dashboard-suppliers.png" alt="Metabase dashboard with an import bill of US$2.44 billion in 2023, 71% of wheat from Russia, 68% of rice from India and 73% of palm oil from Malaysia, wheat by supplier each year, suppliers in 2023, the import bill by staple, Kenya's records against its suppliers' records and a table of suppliers in 2023">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/dashboard-hunger.png" alt="Metabase dashboard with 34.9% undernourished and 71.7% food insecure in 2023 to 2025, food prices 4.36 times their 2010 level, food inflation of 8.6% in June 2026, food and all prices since 2010, twelve month food inflation, hunger indicators, stunting, obesity and anaemia, food imports as a share of exports and undernourishment in the region">
</figure>

I also built a report in Power BI from the same marts. A script writes the tables it needs into an Excel workbook in the repository, and Power BI reads that file from GitHub, so refreshing the report picks up whatever the pipeline last produced. It has three pages, one for the staples with a food filter, one for the suppliers with a commodity filter that also compares Kenya's records with its suppliers', and one for the neighbours, prices and hunger with an indicator filter.

<figure>
  <img src="/assets/img/kenya-food-balance/powerbi-staples.png" alt="Power BI page with wheat selected, showing wheat grown in Kenya and imported each year from 2010 to 2024, the share of supply imported rising from 66% to 95%, calories per person a day from wheat and wheat per person in kilograms a year">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/powerbi-suppliers.png" alt="Power BI page with wheat selected, showing tonnes imported by Kenya's records and by its suppliers' records from 2010 to 2024, tonnes by supplier led by Russia, Argentina and Ukraine, and the import bill by commodity rising to about US$2.45 billion in 2022 and 2023">
</figure>

<figure>
  <img src="/assets/img/kenya-food-balance/powerbi-neighbours.png" alt="Power BI page with the share of calories imported for Kenya and its neighbours, Kenya's consumer prices with food reaching about 436 and all prices about 289 against January 2010, and undernourishment by area with Kenya rising to about 36%">
</figure>

The thing that would help most with all of this is Kenya filing its trade returns with FAO every year. Four of the fourteen years from 2010 to 2023 have no Kenyan report, the supplier side no longer covers Russia, and FAO's balance sheet for those years has to rest on estimates that the trade data can't check.

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [food_balances.csv](/assets/data/kenya-food-balance/food_balances.csv) | 14,476 | Every food in FAO's balance sheets for Kenya, its four neighbours, Eastern Africa, Africa and the world from 2010 to 2024, with production, trade, every use, per person figures and import dependency |
| [calorie_sources.csv](/assets/data/kenya-food-balance/calorie_sources.csv) | 1,560 | Calories and protein per person by food group, area and year, with the imported calories counted both ways |
| [import_share.csv](/assets/data/kenya-food-balance/import_share.csv) | 120 | Calories per person and the share imported, both ways, by area and year |
| [trade_partners.csv](/assets/data/kenya-food-balance/trade_partners.csv) | 4,296 | Kenya's imports of wheat, rice, palm oil, maize and sugar by supplier and year, in tonnes and US$ thousand as Kenya reported them, and in tonnes as each supplier reported its exports |
| [food_prices.csv](/assets/data/kenya-food-balance/food_prices.csv) | 1,590 | Monthly food and all items price indices and inflation for each country |
| [food_security.csv](/assets/data/kenya-food-balance/food_security.csv) | 1,960 | FAO's hunger, nutrition and food import indicators by area and period |
| [checks.csv](/assets/data/kenya-food-balance/checks.csv) | 17,977 | Every check with the expected and actual figures, its status and, where it didn't pass, the cause |
