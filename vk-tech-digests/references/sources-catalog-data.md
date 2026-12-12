---
name: sources-catalog-data
description: "Каталог источников дайджеста по направлению Data: data engineering, базы данных, аналитика данных, стриминг и data-платформы."
---

# Каталог источников: Data

Источники для дайджестов по data engineering, базам данных, аналитике данных, стримингу и data-платформам.

Обновлён: 2026-09-17 (ревизия дайджестов, см. секцию «Ревизия 2026-09-17» в конце файла; предыдущая пометка — март 2026).

## Тег и подтеги

Основной тег: `data` — используется для фильтрации в оркестраторе дайджестов.

| Подтег | Описание |
|--------|----------|
| `data-eng` | Data Engineering: ETL/ELT, пайплайны, оркестрация (Airflow, Dagster, dbt) |
| `databases` | Базы данных: PostgreSQL, ClickHouse, DuckDB, MySQL, MongoDB, OLAP/OLTP |
| `analytics` | Аналитика данных, BI, визуализация, data science, data quality |
| `data-platform` | Data-платформы: Snowflake, Databricks, lakehouse, data mesh, data fabric |
| `streaming` | Стриминг данных: Kafka, Flink, real-time processing |

## Приоритеты

| Приоритет | Описание | Частота проверки |
|-----------|----------|------------------|
| **P1** | Ключевые — всегда в дайджесте | Каждый выпуск |
| **P2** | Важные — проверять регулярно | Каждый выпуск |
| **P3** | Дополнительные — по необходимости | Выборочно |

---

# Англоязычные источники

## Рассылки / Newsletters

| Название | URL | Частота | Фокус | Теги | P |
|---|---|---|---|---|---|
| Data Engineering Weekly | https://www.dataengineeringweekly.com/ | Еженедельно | Кураторская подборка лучших статей по DE. 36K+ подписчиков. Автор: Ananth Packkildurai | `data`, `data-eng` | P1 |
| DataExpert.io Newsletter | https://blog.dataexpert.io/ | Еженедельно | DE, AI, data science тренды. 171K+ подписчиков. Автор: Zach Wilson (ex-Airbnb, Netflix) | `data`, `data-eng`, `data-platform` | P1 |
| Data Eng Weekly | https://dataengweekly.com/ | Еженедельно | Batch, stream, distributed systems — дайджест по экосистеме DE. Автор: Joe Crobak | `data`, `data-eng`, `streaming` | P1 |
| Data Engineer Things | https://dataengineerthings.substack.com/ | Еженедельно | Глобальное DE-сообщество: тренды, события, интервью | `data`, `data-eng` | P1 |
| Postgres Weekly | https://postgresweekly.com/ | Еженедельно | PostgreSQL-новости, статьи, релизы. Cooper Press, с 2013 | `data`, `databases` | P1 |
| DB Weekly | https://dbweekly.com/ | Еженедельно | Все базы данных: SQL, NoSQL, NewSQL, графовые. Cooper Press | `data`, `databases` | P1 |
| Data Elixir | https://dataelixir.com/ | Еженедельно | ML, аналитика, визуализация данных. 29K+ подписчиков. Автор: Lon Reisberg | `data`, `analytics`, `data-eng` | P1 |
| The Analytics Engineering Roundup | https://roundup.getdbt.com/ | Еженедельно | #1 рассылка по analytics engineering и dbt-экосистеме. Автор: Tristan Handy (CEO dbt Labs) | `data`, `analytics`, `data-eng` | P1 |
| TLDR Data | https://tldr.tech/data | Ежедневно | 5-минутная сводка по data engineering, ML, analytics | `data`, `data-eng`, `analytics` | P1 |
| SeattleDataGuy's Newsletter | https://seattledataguy.substack.com/ | Еженедельно | DE, MLOps, data science — техника + процессы. Автор: Ben Rogojan | `data`, `data-eng`, `data-platform` | P1 |
| Data Engineering Central | https://dataengineeringcentral.substack.com/ | Еженедельно | Инсайты по профессии DE, инструменты, карьера. Автор: Daniel Beach | `data`, `data-eng` | P2 |
| Metadata Weekly | https://metadataweekly.blog/ | Еженедельно | Data catalogs, governance, metadata. Автор: Prukalpa (Atlan) | `data`, `data-platform`, `analytics` | P2 |
| Data News (blef.fr) | https://www.blef.fr/ | Еженедельно | DE-новости, must-read статьи, события. Автор: Christophe Blefari | `data`, `data-eng`, `data-platform` | P2 |
| Practical Data Engineering | https://www.pracdata.io/ | Еженедельно | Навыки DE: инструменты, best practices. Автор: Alireza Sadeghi | `data`, `data-eng` | P2 |
| Ju Data Engineering Newsletter | https://juhache.substack.com/ | Еженедельно | Инструменты и best practices для data-платформ. Автор: Julien Hurault | `data`, `data-eng`, `data-platform` | P2 |
| pganalyze Newsletter | https://pganalyze.com/newsletter | Ежемесячно | PostgreSQL performance, новости. 30K+ подписчиков | `data`, `databases` | P2 |
| MotherDuck DuckDB Ecosystem | https://motherduck.com/duckdb-news/ | Ежемесячно | DuckDB-экосистема: расширения, кейсы, релизы | `data`, `databases` | P2 |
| Data Lakehouse Hub | https://datalakehousehub.com/ | Нерегулярно | Apache Iceberg, Polaris, Parquet, Arrow — экосистема open table formats | `data`, `data-platform` | P2 |
| pgMustard Newsletter | https://www.pgmustard.com/newsletter | Ежемесячно | Лучшие статьи по PostgreSQL performance | `data`, `databases` | P3 |

## Substack / Экспертные блоги

| Название | URL | Автор | Фокус | Теги | P |
|---|---|---|---|---|---|
| Joe Reis | https://joereis.substack.com/ | Joe Reis | Автор «Fundamentals of Data Engineering» (O'Reilly), DE-тренды | `data`, `data-eng` | P1 |
| Benn Stancil | https://benn.substack.com/ | Benn Stancil (ThoughtSpot) | Modern data stack, провокационные эссе о data-индустрии | `data`, `data-platform`, `analytics` | P1 |
| Kai Waehner's Blog | https://www.kai-waehner.de/blog/ | Kai Waehner (ex-Confluent) | Data streaming: Kafka, Flink, real-time архитектуры | `data`, `streaming`, `data-platform` | P1 |
| Simon Willison's Weblog | https://simonwillison.net/ | Simon Willison | SQLite, Datasette, LLM-эксперименты с данными | `data`, `databases`, `analytics` | P1 |
| Small Big Data | https://smallbigdata.substack.com/ | — | Глубокие обзоры трендов DE, архитектура, стек | `data`, `data-eng`, `data-platform` | P2 |
| Data Lakehouse Hub | https://datalakehousehub.com/ | Alex Merced (Dremio) | Apache Iceberg, lakehouse, open table formats | `data`, `data-platform` | P2 |
| DataOps Leadership | https://dataopsleadership.substack.com/ | — | DataOps, data engineering leadership, cloud analytics | `data`, `data-eng`, `data-platform` | P2 |
| Towards Data Science | https://towardsdatascience.com/ | Community (Medium) | Статьи от data-практиков: ML, analytics, engineering | `data`, `analytics`, `data-eng` | P2 |
| Chip Huyen's Blog | https://huyenchip.com/blog/ | Chip Huyen | ML-системы в продакшне, data/ML engineering | `data`, `data-eng`, `analytics` | P3 |

## Крупные технологические СМИ (data-фокус)

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| The New Stack (Data) | https://thenewstack.io/data/ | Data management, DE, data-платформы, базы данных | `data`, `data-eng`, `databases`, `data-platform` | P1 |
| InfoQ (AI, ML & Data Engineering) | https://www.infoq.com/ai-ml-data-eng/ | Архитектура данных, ML, data engineering | `data`, `data-eng`, `analytics` | P1 |
| KDnuggets | https://www.kdnuggets.com/ | AI/ML/Data Science. 500K+ уник./мес. | `data`, `analytics` | P2 |
| DB-Engines | https://db-engines.com/ | Рейтинги СУБД, тренды, сравнения | `data`, `databases` | P2 |
| DataCamp Blog | https://www.datacamp.com/blog | Туториалы, обзоры инструментов, карьера в data | `data`, `analytics`, `data-eng` | P2 |

## Вендорские и исследовательские блоги

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| Databricks Engineering Blog | https://www.databricks.com/blog/category/engineering | Spark, Delta Lake, Unity Catalog, Lakeflow, Lakebase | `data`, `data-platform`, `data-eng` | P1 |
| Snowflake Engineering Blog | https://www.snowflake.com/en/engineering-blog/ | Snowflake internals, Snowpark, Cortex, Iceberg | `data`, `data-platform` | P1 |
| dbt Labs Blog | https://www.getdbt.com/blog | dbt, MetricFlow, Semantic Layer, analytics engineering | `data`, `data-eng`, `analytics` | P1 |
| Confluent Blog | https://www.confluent.io/blog/ | Apache Kafka, Flink, data streaming, Tableflow | `data`, `streaming`, `data-eng` | P1 |
| ClickHouse Blog | https://clickhouse.com/blog | ClickHouse internals, бенчмарки, кейсы | `data`, `databases` | P1 |
| DuckDB News | https://duckdb.org/news/ | Релизы DuckDB, расширения, DuckLake | `data`, `databases` | P1 |
| PostgreSQL Official News | https://www.postgresql.org/about/newsarchive/ | Релизы PostgreSQL, security updates | `data`, `databases` | P1 |
| Apache Flink Blog | https://flink.apache.org/posts/ | Релизы Flink, stream processing | `data`, `streaming`, `data-eng` | P1 |
| Apache Kafka Blog | https://kafka.apache.org/blog | Релизы Kafka, KRaft, KIP | `data`, `streaming` | P2 |
| Apache Iceberg (community) | https://iceberg.apache.org/blogs/ | Open table format: спецификация, интеграции | `data`, `data-platform` | P2 |
| MotherDuck Blog | https://motherduck.com/blog/ | DuckDB в облаке, аналитика, кейсы | `data`, `databases`, `analytics` | P2 |
| Airbyte Blog | https://airbyte.com/blog | Data integration, ELT, Iceberg, Agent Connectors | `data`, `data-eng`, `data-platform` | P2 |
| Fivetran Blog | https://www.fivetran.com/blog | Data integration, ETL, DuckDB engine, data lakes | `data`, `data-eng`, `data-platform` | P2 |
| Snowflake Blog | https://www.snowflake.com/en/blog/ | Продуктовые анонсы, кейсы клиентов | `data`, `data-platform` | P2 |
| Tinybird Blog | https://www.tinybird.co/blog | Real-time analytics, ClickHouse-based, API-first | `data`, `databases`, `analytics` | P2 |
| Dremio Blog | https://www.dremio.com/blog/ | Lakehouse, Apache Iceberg, data lake engine | `data`, `data-platform` | P3 |
| Starburst Blog | https://www.starburst.io/blog/ | Trino, distributed SQL, data mesh | `data`, `data-platform`, `analytics` | P3 |
| Decodable Blog | https://www.decodable.co/blog | Real-time data engineering, Flink-as-a-service | `data`, `streaming`, `data-eng` | P3 |
| Ververica Blog (Flink) | https://www.ververica.com/blog | Apache Flink, stream processing, real-time analytics | `data`, `streaming` | P3 |
| AWS Big Data Blog | https://aws.amazon.com/blogs/big-data/ | Glue, Redshift, EMR, Iceberg на AWS — эталонные архитектуры | `data`, `data-eng`, `data-platform` | P1 |
| Apache Airflow Blog | https://airflow.apache.org/blog/ | Релизы Airflow, AIP, кейсы | `data`, `data-eng` | P2 |
| Dagster Blog | https://dagster.io/blog | Оркестрация, data assets, сравнения инструментов | `data`, `data-eng` | P2 |
| Apache Spark News | https://spark.apache.org/news/ | Релизы Spark | `data`, `data-eng` | P2 |
| Trino Blog | https://trino.io/blog/ | Релизы Trino, федеративные запросы, lakehouse | `data`, `data-platform` | P3 |
| Redpanda Blog | https://www.redpanda.com/blog | Стриминг, Kafka-совместимость, производительность | `data`, `streaming` | P2 |
| RisingWave Blog | https://risingwave.com/blog/ | Streaming SQL, потоковые базы | `data`, `streaming` | P3 |
| Crunchy Data Blog | https://www.crunchydata.com/blog | PostgreSQL: внутренности, производительность, Kubernetes-оператор | `data`, `databases` | P1 |
| Percona Blog | https://www.percona.com/blog/ | MySQL, PostgreSQL, MongoDB — эксплуатация и бенчмарки | `data`, `databases` | P1 |
| Neon Blog | https://neon.com/blog | Serverless Postgres, ветвление БД | `data`, `databases` | P2 |
| Supabase Blog | https://supabase.com/blog | Postgres-платформа, релизы | `data`, `databases` | P3 |
| TigerData (Timescale) Blog | https://www.tigerdata.com/blog | Time-series на Postgres, бенчмарки | `data`, `databases` | P2 |
| CockroachDB Blog | https://www.cockroachlabs.com/blog/ | Распределённый SQL | `data`, `databases` | P3 |
| Redis Blog | https://redis.io/blog/ | Релизы Redis, in-memory, векторный поиск | `data`, `databases` | P2 |
| Monte Carlo Blog | https://www.montecarlodata.com/blog/ | Data quality и observability | `data`, `analytics`, `data-eng` | P2 |
| Netflix Tech Blog (Data) | https://netflixtechblog.com/tagged/data-engineering | Flink, Iceberg, платформа данных в масштабе | `data`, `data-eng`, `streaming` | P1 |
| LinkedIn Engineering | https://www.linkedin.com/blog/engineering | Kafka, платформа данных, инфраструктура | `data`, `data-eng`, `streaming` | P3 |
| Pinterest Engineering | https://medium.com/pinterest-engineering | Data-платформа, ML-инфраструктура | `data`, `data-eng` | P3 |

## Подкасты и YouTube

| Название | URL | Частота | Фокус | Теги | P |
|---|---|---|---|---|---|
| Data Engineering Podcast | https://www.dataengineeringpodcast.com/ | Еженедельно | DE-инструменты, архитектуры, интервью. Ведущий: Tobias Macey | `data`, `data-eng` | P1 |
| The Data Engineering Show | https://podcasts.fame.so/the-data-engineering-show | Раз в 2 нед. | Практичные кейсы DE, интервью. Firebolt | `data`, `data-eng`, `data-platform` | P1 |
| Seattle Data Guy (YouTube) | https://www.youtube.com/@SeattleDataGuy | Еженедельно | DE-инструменты, архитектуры, карьера. Ben Rogojan | `data`, `data-eng` | P1 |
| DataTalksClub (YouTube) | https://www.youtube.com/@DataTalksClub | Еженедельно | Бесплатные курсы по DE, ML. Alexey Grigorev | `data`, `data-eng`, `analytics` | P2 |
| Catalog & Cocktails | https://data.world/resources/catalog-cocktails/ | Раз в 2 нед. | Data governance, metadata, архитектура. Juan Sequeda, Tim Gasper | `data`, `data-platform`, `analytics` | P2 |
| Streaming Audio (Confluent) | https://developer.confluent.io/podcast/ | Раз в 2 нед. | Apache Kafka, Flink, data streaming | `data`, `streaming` | P2 |
| Data Brew by Databricks | https://www.databricks.com/discover/data-brew | Нерегулярно | DE-тренды, lakehouse, Databricks ecosystem | `data`, `data-platform`, `data-eng` | P2 |
| DataFramed (DataCamp) | https://www.datacamp.com/podcast | Еженедельно | Data science, AI, analytics — интервью с лидерами | `data`, `analytics` | P2 |
| The Data Exchange | https://thedataexchange.media/ | Еженедельно | Big data, data science, AI — интервью. Ведущий: Ben Lorica | `data`, `analytics`, `data-eng` | P2 |
| Learn Data Engineering (YouTube) | https://www.youtube.com/@LearnDataEngineering | Нерегулярно | Реальные архитектуры, продакшн-пайплайны. Andreas Kretz | `data`, `data-eng` | P2 |
| Kahan Data Solutions (YouTube) | https://www.youtube.com/@KahanDataSolutions | Нерегулярно | Data modeling, DWH-паттерны. Michael Kahan | `data`, `data-eng`, `databases` | P2 |
| Data with Zach (YouTube) | https://www.youtube.com/@EcZachly | Нерегулярно | Проектное обучение: Airflow, data lakes, scheduling | `data`, `data-eng` | P2 |
| The Data Flowcast (Astronomer) | https://www.astronomer.io/podcast/ | Раз в 2 нед. | Apache Airflow, оркестрация, пайплайны | `data`, `data-eng` | P3 |
| Data Skeptic | https://dataskeptic.com/ | Еженедельно | Data science, скептический подход. Kyle Polich | `data`, `analytics` | P3 |

## Агрегаторы и справочники

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| DB-Engines | https://db-engines.com/ | Рейтинги 400+ СУБД, тренды, сравнения | `data`, `databases` | P2 |
| Engineering Blogs (xyz) | https://engineeringblogs.xyz/ | Агрегатор 368 инженерных блогов, обновляется ежечасно | `data`, `data-eng` | P3 |
| dataengineers.pro | https://www.dataengineers.pro/ | Каталог ресурсов для дата-инженеров | `data`, `data-eng` | P3 |

---

# Русскоязычные источники

## Деловые и технологические СМИ

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| Хабр (хаб Data Engineering) | https://habr.com/ru/hubs/data_engineering/ | DE-инструменты, ETL, оркестрация | `data`, `data-eng` | P1 |
| Хабр (хаб Big Data) | https://habr.com/ru/hubs/bigdata/ | Большие данные, пайплайны, архитектура | `data`, `data-eng`, `data-platform` | P1 |
| Хабр (хаб PostgreSQL) | https://habr.com/ru/hubs/postgresql/ | PostgreSQL: оптимизация, кейсы, расширения | `data`, `databases` | P1 |
| Хабр (хаб ClickHouse) | https://habr.com/ru/hubs/clickhouse/ | ClickHouse: MergeTree, миграции, бенчмарки | `data`, `databases` | P1 |
| Хабр (хаб Базы данных) | https://habr.com/ru/hubs/db_admins/ | СУБД общее: MySQL, Mongo, Redis, архитектура | `data`, `databases` | P1 |
| Хабр (хаб Хранилища данных) | https://habr.com/ru/hubs/dwh/ | DWH, архитектура хранилищ, Data Lake, Data Vault | `data`, `data-platform` | P1 |
| Хабр (хаб SQL) | https://habr.com/ru/hubs/sql/ | Язык SQL, запросы, оптимизация | `data`, `databases` | P2 |
| Хабр (хаб Бизнес-аналитика) | https://habr.com/ru/hubs/bi/ | BI, дашборды, визуализация | `data`, `analytics` | P2 |
| Хабр (хаб Data Science) | https://habr.com/ru/hubs/data_science/ | ML, анализ данных, статистика | `data`, `analytics` | P2 |
| Open Data Science (ODS.ai) | https://ods.ai/ | DS-сообщество, 50K+ участников | `data`, `analytics` | P1 |
| RuPostgres.org | https://rupostgres.org/ | PostgreSQL-сообщество в России: доклады, видео | `data`, `databases` | P2 |

## Корпоративные блоги на Хабр

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| Postgres Professional | https://habr.com/ru/companies/postgrespro/ | PostgreSQL: ядро, расширения, Postgres Pro | `data`, `databases` | P1 |
| Arenadata | https://habr.com/ru/companies/arenadata/ | MPP-СУБД, Data Governance, платформа данных | `data`, `data-platform`, `databases` | P1 |
| Яндекс | https://habr.com/ru/companies/yandex/ | YDB, ClickHouse в Яндексе, DataLens, ML | `data`, `databases`, `data-platform` | P1 |
| Yandex Cloud | https://habr.com/ru/companies/yandex_cloud_and_infra/ | Managed ClickHouse, DataLens, managed-сервисы данных | `data`, `databases`, `data-platform` | P1 |
| ClickHouse Inc. | https://habr.com/ru/companies/clickhouse/ | ClickHouse: обновления, кейсы | `data`, `databases` | P2 |
| VK | https://habr.com/ru/companies/vk/ | VK data-инфраструктура, ClickHouse, ML | `data`, `data-eng`, `databases` | P2 |
| VK Cloud | https://habr.com/ru/companies/vk_cloud/ | Managed-БД, облачная инфра для данных | `data`, `databases`, `data-platform` | P2 |
| Ozon Tech | https://habr.com/ru/companies/ozontech/ | Data-платформа Ozon, аналитика, ClickHouse | `data`, `data-eng`, `data-platform` | P2 |
| Т-Банк | https://habr.com/ru/companies/tbank/ | Data engineering, ClickHouse, Airflow | `data`, `data-eng`, `databases` | P2 |
| Авито | https://habr.com/ru/companies/avito/ | Data-платформа, аналитика, DE | `data`, `data-eng`, `analytics` | P2 |
| Сбер | https://habr.com/ru/companies/sberbank/ | Data-платформа, аналитика, ML | `data`, `analytics`, `data-platform` | P2 |
| Neoflex | https://habr.com/ru/companies/neoflex/ | DWH на ClickHouse, синтетические данные | `data`, `databases`, `data-platform` | P3 |
| Ростелеком | https://habr.com/ru/companies/rostelecom/ | DWH, управление данными, DataTalks | `data`, `data-platform` | P3 |
| X5 Tech | https://habr.com/ru/companies/X5Tech/ | Data-платформа ритейла, DWH, аналитика | `data`, `data-eng`, `data-platform` | P2 |
| Wildberries Tech | https://habr.com/ru/companies/wildberries/ | Highload, данные, стриминг | `data`, `data-eng` | P3 |
| Lamoda Tech | https://habr.com/ru/companies/lamoda/ | Data-платформа, аналитика | `data`, `analytics` | P3 |
| МТС Digital | https://habr.com/ru/companies/ru_mts/ | Big Data, ML-платформа | `data`, `data-platform` | P3 |

## Telegram-каналы

### Data Engineering

| Название | Handle | Фокус | Теги | P |
|---|---|---|---|---|
| Инжиниринг Данных | @rockyourdata | DWH, ETL, BI, Hadoop, Spark, облачные решения. 15 лет опыта, ex-FAANG | `data`, `data-eng` | P1 |
| Труба данных | @ohmydataengineer | Data engineering, хранение, обработка, визуализация. Автор: Симон Осипов | `data`, `data-eng` | P1 |
| Data Engineering / Инженерия данных | @data_engineer_path | DWH, SQL, Airflow, Python, ETL, dbt, Spark, Data Vault. Автор: @iv_shamaev | `data`, `data-eng` | P1 |
| DataEng | @dataeng | Data Engineering & Distributed Systems: хранение, обработка, анализ данных | `data`, `data-eng`, `data-platform` | P1 |
| Школа Больших Данных | @BigDataSchool_ru | Hadoop, Kafka, Spark, Airflow, NoSQL, Python, ML | `data`, `data-eng`, `streaming` | P1 |
| Data Learn | @data_learn | Бесплатные курсы по аналитике и DE. Дмитрий Аношин | `data`, `data-eng`, `analytics` | P2 |
| Big Data & Machine Learning | @bigdata_ru | Большие данные, обработка, ML | `data`, `data-eng`, `analytics` | P2 |

### Базы данных

| Название | Handle | Фокус | Теги | P |
|---|---|---|---|---|
| Postgres Professional | @postgres_pro | Экосистема PostgreSQL, Postgres Pro, курсы, книги. Российский лидер | `data`, `databases` | P1 |
| pgsql — PostgreSQL | @pgsql | Русскоязычный чат PostgreSQL, ~14K участников | `data`, `databases` | P1 |
| ClickHouse не тормозит | @clickhouse_ru | Русскоязычный чат по ClickHouse, технические вопросы | `data`, `databases` | P1 |
| SQLpedia / Базы данных | @sql_wiki | SQL, PostgreSQL, MySQL, Oracle, SQL Server — для начинающих и опытных | `data`, `databases` | P2 |
| DBA чат | @dba_ru | Базы данных: администрирование, оптимизация | `data`, `databases` | P2 |

### Аналитика данных

| Название | Handle | Фокус | Теги | P |
|---|---|---|---|---|
| Клуб анонимных аналитиков | @analyst_club | Визуализация данных, Excel, Power BI. ~34K подписчиков. Автор: Алексей Колоколов | `data`, `analytics` | P1 |
| Data Science by ODS.ai | @ods_ai | DS-сообщество: ресёрч, ML, аналитика | `data`, `analytics` | P1 |
| Это разве аналитика? | @eto_analytica | Python, SQL, Tableau, Knime, DataLens. Автор: Андрей (@ab0xa) | `data`, `analytics` | P2 |
| Machinelearning | @ai_machinelearning_big_data | AI/ML/DL-новости, релизы, 93K+ подписчиков | `data`, `analytics` | P2 |
| LEFT JOIN (Николай Валиотти) | @leftjoin | Аналитика, BI, SQL, карьера аналитика | `data`, `analytics` | P1 |

### Data Science / Big Data

| Название | Handle | Фокус | Теги | P |
|---|---|---|---|---|
| Искусственный интеллект | @vistehno | Наука, технологии, AI-новости | `data`, `analytics` | P2 |
| Data Science и всё такое | @just_data_science | Data Science, практика | `data`, `analytics` | P2 |

## Конференции

### Международные

| Название | URL | Период | Фокус | Теги | P |
|---|---|---|---|---|---|
| Data + AI Summit (Databricks) | https://www.databricks.com/dataaisummit | Июнь, Сан-Франциско | 800+ сессий: Spark, Delta Lake, lakehouse, AI. Крупнейшая data/AI-конференция | `data`, `data-platform`, `data-eng` | P1 |
| dbt Summit (ex-Coalesce) | https://www.getdbt.com/dbt-summit | Сентябрь, Лас-Вегас | Analytics engineering, dbt, Semantic Layer | `data`, `data-eng`, `analytics` | P1 |
| Current (ex-Kafka Summit) | https://current.confluent.io/ | Весна, SF + Лондон | Data streaming: Kafka, Flink, Tableflow | `data`, `streaming`, `data-eng` | P1 |
| Data Council AI | https://www.datacouncil.ai/ | Май, Сан-Франциско | Инженерная конференция: data + AI, 2000+ участников | `data`, `data-eng`, `data-platform` | P1 |
| PGConf.dev | https://2026.pgconf.dev/ | Ежегодно | Конференция разработчиков PostgreSQL | `data`, `databases` | P2 |
| IEEE ICDE | https://icde2026.github.io/ | Май, Монреаль | Академическая конференция по data engineering | `data`, `data-eng`, `databases` | P2 |

### Российские

| Название | URL | Период | Фокус | Теги | P |
|---|---|---|---|---|---|
| PGConf.Russia | https://pgconf.ru/ | Март–Апрель, Москва | Крупнейшая PostgreSQL-конференция в России. 2000+ участников, 60+ докладов | `data`, `databases` | P1 |
| HighLoad++ | https://highload.ru/ | Москва (осень) + СПб (лето) | Высоконагруженные системы: архитектура, БД, масштабирование | `data`, `databases`, `data-eng` | P1 |
| SmartData | https://smartdataconf.ru/ | Ежегодно | Единственная специализированная DE-конференция в России: DWH, streaming, DataOps | `data`, `data-eng`, `analytics` | P1 |
| Data Fusion | https://data-fusion.ru/ | Апрель, Москва | Экономика данных, AI, 250+ спикеров, хакатон ML. Бесплатно | `data`, `analytics`, `data-platform` | P1 |
| Analyst Days | https://analystdays.ru/ | Май, СПб | Системный и бизнес-анализ, требования | `data`, `analytics` | P2 |
| Data Fest (ODS) | https://ods.ai/ | Ежегодно | Data Science, ML, аналитика. Сообщество ODS | `data`, `analytics` | P2 |

---

# Поисковые запросы по тегам

## Тег `data` (общий)
- `"data engineering" "new" OR "release" OR "announce" "{month} {year}"` — DE-анонсы
- `"database" "release" OR "benchmark" OR "comparison" "{month} {year}"` — базы данных
- `site:habr.com "data engineering" OR "ETL" OR "пайплайн данных"` — русские DE-материалы
- `site:habr.com "PostgreSQL" OR "ClickHouse" OR "DuckDB"` — русские DB-материалы

## Подтег `data-eng`
- `"Apache Airflow" OR "Dagster" OR "Prefect" "release" OR "update"` — оркестраторы
- `"dbt" "release" OR "update" OR "feature"` — dbt-экосистема
- `"ETL" OR "ELT" "pipeline" "best practice" OR "architecture"` — пайплайны
- `"data engineering" "trend" OR "state of" "{year}"` — обзоры индустрии

## Подтег `databases`
- `"PostgreSQL" "release" OR "update" OR "performance"` — PostgreSQL
- `"ClickHouse" "release" OR "benchmark" OR "migration"` — ClickHouse
- `"DuckDB" "release" OR "extension" OR "benchmark"` — DuckDB
- `"database" "benchmark" OR "comparison" OR "trend" "{year}"` — тренды СУБД

## Подтег `data-platform`
- `"Snowflake" OR "Databricks" "release" OR "announce" OR "feature"` — cloud DWH
- `"Apache Iceberg" OR "Delta Lake" "release" OR "update"` — open table formats
- `"data lakehouse" OR "data mesh" OR "data fabric"` — архитектурные паттерны
- `"data platform" "architecture" OR "design" OR "case study"` — кейсы

## Подтег `streaming`
- `"Apache Kafka" "release" OR "KIP" OR "update"` — Kafka
- `"Apache Flink" "release" OR "update" OR "feature"` — Flink
- `"data streaming" "real-time" OR "event-driven"` — стриминг
- `"Confluent" "announce" OR "release" OR "feature"` — Confluent-экосистема

## Подтег `analytics`
- `"analytics engineering" OR "BI" OR "business intelligence"` — аналитика
- `"data visualization" OR "Tableau" OR "Superset" OR "Metabase"` — визуализация
- `"data quality" OR "data observability" OR "data governance"` — качество данных

---

# Ревизия 2026-09-17

Источники ниже добавлены при ревью модуля дайджестов (CHANGELOG 5.31.0) по известным изданиям и блогам, **без проверки сетью** (среда сборки за прокси): адреса и живость подтверждаются первым живым прогоном «fetch_feeds» (внутренняя автопроверка репозитория, в чате недоступна — проверь этот пункт вручную) и квартальной ревизией (ROADMAP R-140, R-141). Фиды P1/P2 из этого списка занесены в `feeds.yaml` со `status: unverified`.

- AWS Big Data Blog
- Apache Airflow Blog
- Dagster Blog
- Apache Spark News
- Trino Blog
- Redpanda Blog
- RisingWave Blog
- Crunchy Data Blog
- Percona Blog
- Neon Blog
- Supabase Blog
- TigerData (Timescale) Blog
- CockroachDB Blog
- Redis Blog
- Monte Carlo Blog
- Netflix Tech Blog (Data)
- LinkedIn Engineering
- Pinterest Engineering
- X5 Tech
- Wildberries Tech
- Lamoda Tech
- МТС Digital
- LEFT JOIN (Николай Валиотти)
