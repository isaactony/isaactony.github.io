---
title: Africa's share of AI research hasn't moved in ten years, while the rest of its science has
summary: I counted 23,183 AI papers with an African author from 2015 to 2025 and set them against the world. Africa's share was 2.6% at the start and 2.6% at the end, while its share of all research rose from 3.5% to 5.3%. Its most cited work has gained ground, sub-Saharan Africa is catching up with the north, and African researchers now come first on fewer of the papers they share with partners abroad.
topic: Data infrastructure
short: 23,183 African AI papers and samples from six other regions, collected from OpenAlex, modelled in dbt on DuckDB and tested under several definitions.
date: 2026-12-28
tools: Python, DuckDB, dbt
image: /assets/img/africa-ai-research/share.png
repo: https://github.com/isaactony/africa-ai-research
---

People often say that Africa is falling behind in artificial intelligence. It usually comes up beside figures on computing power or investment, where the gap is enormous and easy to see. Research is harder to judge. African universities publish far more AI papers than they did ten years ago, and so does everyone else. I wanted to know which of those two things is happening faster, and who is in charge of the work when Africans publish with partners elsewhere.

The short answer depends on what you hold Africa up against. Against the world, its share of AI papers is where it was in 2015, at 2.6%. Against its own progress in other subjects, AI is lagging badly, because Africa's share of all research rose over the same years from 3.5% to 5.3%. And counted per person, the distance to the rest of the world has grown.

<figure>
  <img src="/assets/img/africa-ai-research/share.png" alt="Line chart from 2015 to 2025 of Africa's share of the world's papers. All research rises from 3.5% to 5.3%. AI research starts at 2.6%, dips to 2.3% in 2021 and ends at 2.6%. The most cited tenth of AI research rises from 1.0% to 2.2%">
</figure>

## Six times as many papers, and the same share

In 2015 there were 820 AI papers with at least one author at an African institution. In 2025 there were 4,851. That is a sixfold rise, and it is exactly what the world as a whole did, going from 31,109 papers to 186,334. The share dipped to 2.3% in 2020 and 2021 and then recovered.

Population makes the picture less comfortable. Africa published 0.7 AI papers for every million people in 2015 and 3.1 in 2025. The world went from 4.2 to 22.7. Because Africa's population is growing faster than anyone else's, the world's rate was about six times Africa's in 2015 and is about seven times it now.

The comparison with other subjects is the one that surprised me. If Africa's share of AI had grown in step with its share of all research, it would be close to 4% by now. My first thought was that this came from the database adding African journals in medicine, agriculture and the social sciences over the years. So I repeated it using only the journals and proceedings that OpenAlex classes as core. Africa's share of all research still rises, from 3.5% to 5.0%, and its share of AI barely changes, from 2.8% to 3.1%. Computing as a whole behaves like AI, edging up from 2.9% to 3.2%. Whatever has lifted African science in the last decade has reached computing much less.

## The most cited work is doing better

Volume isn't everything, and on influence the direction is clearer. Among the tenth of AI papers most cited for their field, type and year, the African share doubled, from 1.0% to 2.2%. In 2015, 6% of African AI papers were in that group. Since 2019 it has been about 10%, which is the average the measure is built around.

Most of that comes from work done with others. From 2023 to 2025, 6% of the papers written entirely within Africa reached the top tenth, against 12% of those with partners abroad and an African first author, and 24% of those with partners abroad and a first author from elsewhere. That order doesn't show that foreign partners make a paper better. They may choose the strongest African groups, and papers with authors in several countries are read and cited in all of them.

## The balance is moving south

The flat total hides two lines moving in opposite directions. North Africa's share of the world's AI papers fell from 2.1% to 1.6%. Sub-Saharan Africa's doubled, from 0.5% to 1.1%, and its yearly output rose from 156 papers to 1,961.

<figure>
  <img src="/assets/img/africa-ai-research/areas.png" alt="Line chart of the share of the world's AI papers. North Africa falls from 2.1% in 2015 to 1.6% in 2025, and sub-Saharan Africa rises from 0.5% to 1.1%">
</figure>

Nigeria accounts for much of the change. It went from 41 papers in 2015 to 740 in 2025 and has passed Algeria, Tunisia and South Africa. Even so, the research is concentrated. Six countries, Egypt, Morocco, Nigeria, South Africa, Algeria and Tunisia, account for four fifths of the total. Half of Africa's 54 countries had fewer than ten AI papers in 2025. Tunisia is the exception in the other direction, with 38 papers per million people, well above the world average of 23.

<figure>
  <img src="/assets/img/africa-ai-research/countries.png" alt="Two bar charts of the twelve African countries with the most AI papers. In 2025 Egypt had 1,083, Morocco 816, Nigeria 740, South Africa 530, Algeria 502, Tunisia 464, Ethiopia 165, Kenya 99, Libya 91, Ghana 87, Uganda 67 and Sudan 47. Per million people, Tunisia with 37.6 is above the world average of 22.7, Morocco is at 21.2 and the rest are at 12.2 or less">
</figure>

## Partners are mostly outside Africa

In 2025, 36% of African AI papers had a partner outside the continent. Only 4% had authors in two or more African countries. That second figure was under 1% in 2015, so it is growing, but an African AI paper is still about nine times as likely to have a partner outside the continent as one in another African country.

The partners have changed as well. From 2015 to 2017 France was well ahead, on 334 papers, with Saudi Arabia second on 130. From 2023 to 2025 Saudi Arabia led with about 1,000, followed by the United States, France, India and the United Kingdom.

## Who leads

In computing, the first author has usually done most of the work and the last is often the senior researcher behind it. The convention isn't universal, and some mathematical fields list names alphabetically, but across thousands of papers it gives a fair idea of who is leading. I found studies of this for African research in health and other fields, and none for AI as a whole.

From 2015 to 2017, Africans were first author on 76% of the AI papers they wrote with partners abroad. From 2023 to 2025 it was 54%. Their place as last author held steady, going from 45% to 48%.

<figure>
  <img src="/assets/img/africa-ai-research/first_author.png" alt="Two charts. African first authorship on AI papers with partners abroad falls from about 75% in 2015 to 54% in 2025, while last authorship stays between 43% and 50%. On papers with two countries, African first authorship falls from 80% to 63%, with three countries from 62% to 46%, and with four or more it is about 30% in both periods">
</figure>

Part of this is arithmetic. More countries now take part in each paper, so each has less chance of coming first. If partnerships had stayed as small as they were, African first authorship would still have fallen to 59%, so larger teams explain about a quarter of the drop. On papers with just two countries it went from 80% to 63%.

I wouldn't call that being pushed aside, at least not from these figures. To see what is normal, I drew random samples of AI papers from six other regions and measured them in the same way. Researchers in the European Union come first on 49% of the papers they share with outsiders, those in Southeast Asia on 43% and those in the United States on 36%. Africa's 54% sits in the middle. What has gone is an unusually high figure from a time when there were fewer partnerships and most were led from Africa. The Chinese figure, 77%, shows that a region can take part in a great deal of joint work and still lead most of it.

<figure>
  <img src="/assets/img/africa-ai-research/leadership.png" alt="Dot chart of the share of internationally shared AI papers with a first and last author from each region, 2023 to 2025. First author: China 77%, India 66%, Latin America 59%, Africa 54%, European Union 49%, Southeast Asia 43% and United States 36%. Last author ranges from 42% to 54%, with Africa at 48%">
</figure>

The average also covers very different relationships. Africans come first on 73% of the papers they share with France, which may reflect doctoral students working between two universities, and on only a quarter of those shared with India or China. The Indian case is odd in another way, because Africans are the last author on 57% of the same papers. Ethiopia stands out, with an Ethiopian or other African last author on 71% of its papers with India and an African first author on 19%. I can describe that pattern but not explain it, and it would be worth someone looking at closely.

<figure>
  <img src="/assets/img/africa-ai-research/partners.png" alt="Bar chart of the ten countries that appear most often on African AI papers from 2023 to 2025, led by Saudi Arabia with 1,003, the United States with 786 and France with 594, beside a dot chart of African first and last authorship for each. First authorship ranges from 24% with India and 25% with China to 73% with France">
</figure>

## How this was measured

The papers come from OpenAlex, an open catalogue of research. It suits this question because it reaches beyond the journals that the commercial databases favour. Alonso-Álvarez and van Eck found that it holds 97% of the African publications in Scopus and Web of Science that have a DOI, and 98% of those in African Journals Online. They also found its records of affiliations less complete than those of Scopus and Web of Science, which matters here.

OpenAlex sorts papers into topics, and its own label for artificial intelligence is loose. It takes in earthquake studies and electronic voting and leaves out computer vision. I chose 42 topics instead, covering learning methods, language and speech, vision, medical images, and the effects of AI on society. To test the list, 120 African papers were drawn at random and their titles read. 112 were clearly about AI, six were borderline and two were not. I counted journal articles, reviews and conference papers from 2015 to 2025, and left out retracted papers and preprints, since a preprint is often the same work as a later paper. A paper counts for Africa if any author lists an African institution, whatever their nationality, so Africans working abroad aren't included.

The largest trap was missing information. In 2015, 24% of the world's AI papers in OpenAlex had no known country for any author. By 2025 that was down to 10%. Dividing by all papers would make every region seem to rise as the gaps were filled, so the shares here are of papers with at least one known country. China needed care too, because Zheng and colleagues have shown that its coverage in OpenAlex swelled and shrank between 2011 and 2016. That is one reason I start in 2015, and why I also ran the main result without any paper involving China.

<figure>
  <img src="/assets/img/africa-ai-research/robust.png" alt="Line chart of Africa's share of the world's AI papers from 2015 to 2025 under five definitions. The study's own measure ends at 2.6%, OpenAlex's label at 3.1%, core journals and proceedings at 3.1%, credit split between authors at 2.1%, and leaving out papers with China at 3.9%. All dip around 2020 and 2021 and none rises or falls by more than about half a point overall">
</figure>

The level depends on the definition and the trend hardly does. Splitting each paper's credit between its authors gives 2.2% in 2015 and 2.1% in 2025. OpenAlex's own label gives 3.0% and 3.1%. Leaving out China gives 3.4% and 3.9%, the only version with a noticeable rise, which says that Africa has gained a little on the rest of the world apart from China.

The nearest published figure is in Stanford's AI Index for 2026, which puts sub-Saharan Africa at 0.83% of AI publications in 2024. In that report 37% of papers have no known region and stay in the total. Without them its figure would be about 1.3%, against 1.0% here. The two studies pick out AI papers in different ways and Stanford's covers only computer science, so I take them as agreeing on the size of the share and not on its exact value.

The figures for other regions come from random samples of 2,000 papers each, and the chart shows their margins of error. Africa's are a full count of what OpenAlex holds. Its errors are of another kind, papers and affiliations that are missing or wrong, and no margin captures those. Work in Arabic, French or Portuguese is the most likely to be missing, since 98% of the African papers here are in English. Most of the leading AI conferences are also covered unevenly, so I haven't tried to say how often Africans publish in them.

Two things I can't show are why AI lags behind other African research and whether the change in first authorship was wanted. The first might be computing power, or money, or where the jobs are. The second would mean asking the people who wrote the papers.

## Repeating it

The topic list, the kinds of paper and the ways of counting were fixed before I calculated any of the results above. The comparisons with core journals in all subjects and with computing as a whole came afterwards, as tests of what I had found. Both lists, the 42 topics and the 54 countries, are in the repository. The models are in dbt on DuckDB. One test checks that every year's papers match OpenAlex's own count, another that no paper appears twice, and a third that no names of people were collected.

This is how an author with more than one affiliation is counted. Someone who lists a university in Cairo and one in Jeddah counts as half African when credit is split, and as African when asking who came first.

{% raw %}
```sql
select a.work_id, a.position, len(a.countries) > 0 as has_country,
       case when len(a.countries) > 0
            then len(list_filter(a.countries, lambda c: list_contains(h.codes, c)))::double
                 / len(a.countries) end as home_share
from {{ source('raw', 'authorships') }} a
join home h on h.sample = a.sample and h.region is not distinct from a.region
```
{% endraw %}

Counting such an author as African is generous. If the first author must list only African institutions, the share with an African first author from 2023 to 2025 falls from 54% to 40%, and the share from 2015 to 2017 falls in the same way, from 76% to 54%.

## Download the data

The full list of papers is here with OpenAlex IDs and DOIs, so any of it can be checked or corrected.

| File | Rows | What it holds |
| --- | --- | --- |
| [papers.csv](/assets/data/africa-ai-research/papers.csv) | 23,183 | Every African AI paper, with its countries, who led it and whether it is highly cited |
| [share.csv](/assets/data/africa-ai-research/share.csv) | 88 | Africa's share by year under eight definitions |
| [countries.csv](/assets/data/africa-ai-research/countries.csv) | 594 | AI papers, all papers and population by African country and year |
| [areas.csv](/assets/data/africa-ai-research/areas.csv) | 11 | North and sub-Saharan Africa by year |
| [per_person.csv](/assets/data/africa-ai-research/per_person.csv) | 11 | Papers per million people, Africa and the world |
| [leadership.csv](/assets/data/africa-ai-research/leadership.csv) | 18 | First and last authorship on shared papers, by region and by year for Africa |
| [team_size.csv](/assets/data/africa-ai-research/team_size.csv) | 8 | African first authorship by number of countries |
| [partnerships.csv](/assets/data/africa-ai-research/partnerships.csv) | 11 | Papers written alone, across Africa and with partners abroad |
| [partners.csv](/assets/data/africa-ai-research/partners.csv) | 166 | Partner countries, early and late, and who led |
| [regions.csv](/assets/data/africa-ai-research/regions.csv) | 7 | International collaboration and highly cited papers by region |
| [impact.csv](/assets/data/africa-ai-research/impact.csv) | 11 | Highly cited African papers by year and kind of partnership |
| [topics.csv](/assets/data/africa-ai-research/topics.csv) | 42 | The topics counted as AI |
| [validation.csv](/assets/data/africa-ai-research/validation.csv) | 120 | The titles read to test that list, with each judgement |
| [checks.csv](/assets/data/africa-ai-research/checks.csv) | 8 | What was checked and what it found |

The data was collected from [OpenAlex](https://openalex.org/), CC0, on 28 December 2026, and papers from 2025 are still being added. Population is from the [World Bank](https://data.worldbank.org/indicator/SP.POP.TOTL). The studies mentioned are Patricia Alonso-Álvarez and Nees Jan van Eck, [Coverage and metadata completeness and accuracy of African research publications in OpenAlex](https://doi.org/10.1162/QSS.a.396), Quantitative Science Studies, 2025. Mengxue Zheng, Lili Miao, Yi Bu and Vincent Larivière, [Understanding discrepancies in the coverage of OpenAlex: the case of China](https://doi.org/10.1002/asi.70013), Journal of the Association for Information Science and Technology, 2025. Stanford Institute for Human-Centered AI, [AI Index Report 2026](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_1_research_development.pdf), chapter 1, figure 1.6.7.
