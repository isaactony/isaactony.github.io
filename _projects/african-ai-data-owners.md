---
title: African organisations hold fewer than a quarter of the African-language datasets on Hugging Face
summary: I collected every dataset and model on the Hugging Face Hub tagged with an African language and classified who holds them. Of the 2,666 datasets whose languages are mostly African, African organisations, pan-African networks and their members hold 23%. Organisations abroad hold 2%. The rest belong to individuals with no visible link to an African organisation and to organisations that do not say where they are based.
topic: Data infrastructure
short: Hugging Face Hub API, Glottolog and Wikidata for 2,273 African language tags, modelled in dbt on DuckDB and shown in Streamlit.
date: 2026-12-20
tools: Python, DuckDB, dbt, Streamlit
image: /assets/img/african-ai-data-owners/holders.png
repo: https://github.com/isaactony/african-ai-data-owners
---

My last two studies looked at where Africa's data can physically be kept and whether the grid can power the buildings that keep it. This one looks at a different kind of tenancy. The datasets and models that teach AI systems to read, hear and speak African languages mostly live on one platform, the Hugging Face Hub, run by a company based outside the continent. I wanted to know who holds those repositories there, and whether the holders are African institutions or someone else.

The short answer is that identifiable African holders are a minority. Of the 2,666 datasets whose declared languages are at least half African, African organisations, pan-African networks and the individual members of those organisations hold 23%. Organisations based outside Africa hold only 2%, and big tech almost nothing. The largest share, 51%, belongs to individual accounts with no visible link to an African organisation, and another 25% to organisations that do not say where they are based. For the 7,619 models the African share is 16%.

<figure>
  <img src="/assets/img/african-ai-data-owners/holders.png" alt="Two bar charts of African-focused repositories by holder. Datasets: African organisation or network 8% (219), member of an African organisation 15% (390), organisation abroad 2% (43), organisation that does not say 25% (663), individual with no African organisation 51% (1,351). Models: 11% (852), 5% (399), 3% (215), 40% (3,070) and 40% (3,083)">
</figure>

## Where the numbers come from

The Hub has a public API that lists datasets and models by language tag, along with each organisation's description and each user's organisation memberships. I first needed a list of African language codes. I took every language in the Africa macroarea of Glottolog, added the macrolanguages whose member languages are all African using Wikidata, and added the two-letter codes Wikidata records for those languages. Arabic is left out because it is spoken across Africa and Asia. That gave 2,273 tags, and the Hub returned 4,036 datasets and 12,092 models carrying at least one of them.

The Hub has no location field for users and no link to their GitHub profiles, so I could not place individual people, and I chose not to guess by matching usernames across sites. Instead I classified organisations by hand and kept individuals as totals. An individual counts as a member of an African organisation when they belong, on the Hub, to an organisation I classified as based in Africa or as a pan-African network.

## Two traps in the language tags

The first version of the count said there were 37,332 African-focused models, with Google, a protein-modelling lab and a pathology lab near the top. The cause was the way the Hub tags models. On datasets, a language tag carries a prefix, as in `language:yo`. On models it is a bare tag, and the Hub also adds the architecture name as a bare tag. The tag `vit`, which the Hub adds to Vision Transformer models, sat on more than 16,000 models, and it is also the ISO code of Viti, a language of Nigeria. `esm` protein models, `rag` retrieval systems and FineWeb-Edu runs tagged `fwe` collided in the same way. A blocklist kept missing cases, so I listed the models again with their card metadata and counted a model for a language only if its card declares that language. That brought the models down to 7,619.

The second trap was `aa`, the code for Afar. It is the first entry in the Hub's language picker, and a random sample of the repositories carrying it was mostly test uploads and chatbot fine-tunes rather than Afar. I dropped it from both datasets and models and recorded the reason in a seed file.

## Building the warehouse

Everything loads into DuckDB and is modelled with dbt. A repository counts as African-focused when at least half of its declared languages are African. That keeps a Hausa sentiment corpus and drops a 1,000-language Bible collection that happens to include Hausa. Of the 16,128 repositories, 10,285 pass.

{% raw %}
```sql
with rl as (
    select rl.* from {{ source('raw', 'hub_repo_languages') }} rl
    where not exists (select 1 from {{ ref('excluded_tags') }} x
                      where x.tag = rl.tag and x.kind in ('all', rl.kind))
),
l as (
    select kind, repo_id, count(*) as language_tags, count(a.tag) as african_tags
    from rl left join {{ source('raw', 'african_codes') }} a using (tag)
    group by 1, 2
)
select *, african_tags / language_tags >= {{ var('focus_share') }} as african_focused
from l where african_tags > 0
```
{% endraw %}

The organisation seed holds 107 organisations, covering the largest holders by repositories and by downloads. For each one I recorded a base, a country where it is known, a sector and the evidence. The base comes from the organisation's own description on the Hub or from a well-documented public fact, such as the University of Pretoria behind the Data Science for Social Impact group or Sunbird AI in Kampala. A focus on a country is not a base. An account that describes itself as "making AI accessible for Ghana" without saying where it works from stays unclassified. That rule left 61 of the 107 unclassified, against 29 based in Africa or pan-African and 17 based abroad.

A checks mart compares observed against expected figures. Every repository resolves to an account on the Hub, none is counted twice, every seeded organisation exists, and the holder shares add to one for both datasets and models. One check is explained rather than passed: 30 of the 50 largest organisational holders do not say where they are based. All 39 dbt tests pass.

## Few large holders say where they are

Among organisations, the two largest identifiable African holders are Masakhane, the pan-African research network, with 355 African-focused repositories, and the University of Pretoria group with 289. Masakhane is also the most downloaded holder of all, with 69,084 downloads of its African-focused repositories in the last 30 days. Above them sit four organisations that give no base and publish models in bulk: alphaedge-ai, OpenVoiceOS Model Exports, WindstormLabs and WindyWord. Twelve of the fifteen largest organisational holders do not say where they are based.

<figure>
  <img src="/assets/img/african-ai-data-owners/top_orgs.png" alt="Bar chart of the 15 organisations with the most African-focused repositories. alphaedge-ai 520, OpenVoiceOS-Model-Exports 457, WindstormLabs 425 and WindyWord 392 do not say where they are based. Masakhane 355 and dsfsi 289 are African. ai4good-labyrinth 49 is based abroad. The other eight do not say">
</figure>

Big tech's direct holding is small. Meta holds 1 African-focused dataset and 7 models, NVIDIA 3 models, and Google 1 dataset, WaxalNLP, which alone had 27,678 downloads in the month. Large multilingual models from these companies cover African languages too, but they are not counted here because African languages make up a small part of their language lists.

## The Hub filled up in 2026

Of the 10,285 African-focused repositories, 6,674 are dated 2026. The Hub dates every repository that existed before March 2022 to that month, so the first column covers everything older too. Among those older repositories, African holders had 63%. Among the 2026 ones they had 12%. The four bulk publishers account for 1,706 of the 2026 models, and individual accounts with no African organisation add another 2,724 repositories.

<figure>
  <img src="/assets/img/african-ai-data-owners/growth.png" alt="Stacked bar chart of African-focused repositories by year and holder. 576 dated 2022 or earlier, 278 in 2023, 1,005 in 2024, 1,752 in 2025 and 6,674 in 2026. African holders had 63% of the first column and 12% of 2026, where organisations that do not say and individuals make up most of the bar">
</figure>

## Language by language

The pattern holds for every large language. Among the 20 languages with the most African-focused repositories, African holders have under a third in 16 and a majority in none. Swahili has 1,388 repositories and 19% are held in Africa. Afrikaans has the lowest share in the group at 15%, and Tswana the highest at 43%. A multilingual repository counts once for each of its languages here. Outside the top 20, Bambara is an exception, with 53% of its 350 repositories held in Africa, and RobotsMali and Djelia, both in Mali, are its largest organisational holders.

<figure>
  <img src="/assets/img/african-ai-data-owners/languages.png" alt="Stacked bars for the 20 African languages with the most African-focused repositories, showing the share held by African organisations or their members, organisations abroad, organisations that do not say and individuals. The African share ranges from 15% for Afrikaans and 18% for Somali and Malagasy to 43% for Tswana">
</figure>

## Data named after a country

Language is one way a repository can represent Africa. The other is its subject, so I also searched the Hub for every African country name and kept repositories whose name contains the country as a whole word, so that Niger does not match Nigeria and Sudan does not match South Sudan. That found 20,087 repositories. One account, Electric Sheep Africa, holds 18,415 of them, 92%, and all are datasets. Judging by their names, they are public statistical and humanitarian tables republished one to a repository, such as World Bank indicators, school enrolment figures and COVID-19 case counts. Its description says it builds AI and datasets for the African continent but does not say where it is based.

<figure>
  <img src="/assets/img/african-ai-data-owners/countries.png" alt="Bar chart of holders of repositories named after an African country. electricsheepafrica 18,415 (92%), all individual accounts together 1,098 (5%), ghanaopenai 119, justicedao 66, ghananlpcommunity 62, THULab 61 and everyone else 266">
</figure>

## What I take from it

The African-language data on the Hub is not held by foreign companies. It is held by a large number of individuals and small organisations, most of whom cannot be placed, and a handful of African institutions that are clearly identifiable. For data tenancy this matters in a specific way. When a dataset belongs to Masakhane or Sunbird AI there is an institution that answers for how it was collected, licensed and kept. When it belongs to an anonymous account, nobody on the continent can say who controls it or whether it will still be there next year, and the 2026 surge has made that the common case. Asking organisations to state a base on their Hub profiles would be a cheap first step, and it would let this count be redone with far fewer unknowns.

## The app

The Streamlit app lets you switch between repositories and downloads, filter organisations by base, and pick languages to compare.

<figure>
  <img src="/assets/img/african-ai-data-owners/app_holders.png" alt="Who holds them tab of the app with headline figures of 2,666 datasets and 7,619 models, 23% of datasets and 16% of models held in Africa, and bars by holder for datasets and models">
</figure>

<figure>
  <img src="/assets/img/african-ai-data-owners/app_orgs.png" alt="Organisations tab of the app with a base filter, a slider for how many to show, bars for the 25 largest organisational holders coloured by base, and a table with each organisation's base, country, sector, repositories, downloads and evidence">
</figure>

<figure>
  <img src="/assets/img/african-ai-data-owners/app_languages.png" alt="Languages tab of the app with 15 selected languages from Swahili to Nigerian Pidgin, each shown as a stacked bar of the share held by each holder group">
</figure>

## Download the data

| File | Rows | What it holds |
| --- | --- | --- |
| [holders.csv](/assets/data/african-ai-data-owners/holders.csv) | 10 | African-focused repositories, accounts and downloads by kind and holder group, with shares |
| [holder_growth.csv](/assets/data/african-ai-data-owners/holder_growth.csv) | 25 | African-focused repositories by the year the Hub dates them and holder group |
| [organisations.csv](/assets/data/african-ai-data-owners/organisations.csv) | 386 | Every organisation holding an African-focused repository, with its counts, downloads and, where classified, base, country, sector and evidence |
| [languages.csv](/assets/data/african-ai-data-owners/languages.csv) | 2,105 | Each African language with its African-focused datasets and models and the share held by each group |
| [country_holders.csv](/assets/data/african-ai-data-owners/country_holders.csv) | 84 | Holders of repositories named after an African country, with individuals as one total |
| [checks.csv](/assets/data/african-ai-data-owners/checks.csv) | 6 | Every check with the observed and expected figures, its status and, where it didn't match, the cause |

Repository and organisation data is from the [Hugging Face Hub API](https://huggingface.co/docs/hub/api), collected on 19 and 20 December 2026, with downloads counted over the previous 30 days. Language classification uses [Glottolog](https://glottolog.org), CC BY 4.0, and [Wikidata](https://www.wikidata.org), CC0. Individual users are never named in the exports.
