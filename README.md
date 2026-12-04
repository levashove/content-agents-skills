# Скиллы content-agents для claude.ai

Готовые личные скиллы для [claude.ai/customize/skills](https://claude.ai/customize/skills):
папка на скилл (внутри `SKILL.md`, справочники и README с описанием и
источниками) + готовый к загрузке архив в `zips/`.

**Репозиторий — производная витрина.** Собирается автоматически из основного
репозитория `content-agents` (выборочно, по манифесту `config/skills-mirror.yaml`);
руками не редактируется — правки перетираются следующим синком. Править скилл —
значит править его источники в основном репозитории.

## Установка

1. Скачайте архив скилла из [`zips/`](zips/) (один скилл = один `.zip`,
   `SKILL.md` — в корне архива).
2. Загрузите на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива после очередного синка.

## Состав (17 скиллов)

| Скилл | О чём | Архив |
|-------|-------|-------|
| [`vk-tech-telegram-posts`](vk-tech-telegram-posts/) | Посты для 13 каналов VK Tech: @vk_cloud_news, @k8s_vk, @sterodata, @tarantool_news, @vk_digital_tech, @vk_workspace_official, @vkhrtek, @vkfinop, @sandyq_orda «Цифровая Орда» (Каз… | [`zips/vk-tech-telegram-posts.zip`](zips/vk-tech-telegram-posts.zip) |
| [`seo-article-writing`](seo-article-writing/) | Полный процесс написания SEO-статьи по редполитике репозитория в чате, без агентного рантайма: от фактуры и выбора угла до самопроверки и trust-блоков для AI-выдачи. | [`zips/seo-article-writing.zip`](zips/seo-article-writing.zip) |
| [`vk-tech-press-release`](vk-tech-press-release/) | Пресс-релизы VK Tech в чате по канону структуры 2026: курсивный лид с выгодой, релиз 250–400 слов, тело сплошным текстом, цитата с тезиса и одной аналитической цифрой максимум, фи… | [`zips/vk-tech-press-release.zip`](zips/vk-tech-press-release.zip) |
| [`article-translation`](article-translation/) | Перевод технической статьи EN/DE → RU в чате: блок-к-блоку с сохранением структуры, лида, картинок и сносок; политика терминов «три исхода» (русское слово / оригинал / сноска-опре… | [`zips/article-translation.zip`](zips/article-translation.zip) |
| [`aeo-trust-blocks`](aeo-trust-blocks/) | AEO (Answer Engine Optimization): как попасть в ответы ChatGPT, Perplexity и Google AI Overviews. | [`zips/aeo-trust-blocks.zip`](zips/aeo-trust-blocks.zip) |
| [`clean-ai-patterns`](clean-ai-patterns/) | Чистка русскоязычного текста от маркеров машинной генерации: канцелярит, пустые связки, параллелизмы и триады ради ритма, псевдоискренность, самокомментирование аргумента, техниче… | [`zips/clean-ai-patterns.zip`](zips/clean-ai-patterns.zip) |
| [`editorial-policy`](editorial-policy/) | Редполитика для любого текста компании одним скиллом: инфостиль и стоп-слова, редстандарт (словарь, типографика, названия продуктов), грамматика и выбор знака, англицизмы, читаемо… | [`zips/editorial-policy.zip`](zips/editorial-policy.zip) |
| [`seo-optimization`](seo-optimization/) | SEO-оптимизация готового текста под Яндекс и Google: аудит и правка без переписывания статьи. | [`zips/seo-optimization.zip`](zips/seo-optimization.zip) |
| [`geo-optimization`](geo-optimization/) | GEO (Generative Engine Optimization): как сделать, чтобы статью находили и цитировали ChatGPT, Perplexity, Google AI Overviews и Яндекс Нейро. | [`zips/geo-optimization.zip`](zips/geo-optimization.zip) |
| [`vk-tech-media-articles`](vk-tech-media-articles/) | Колонки, интервью и статьи VK Tech для внешних площадок: деловые и отраслевые СМИ, Хабр, Дзен, VC.ru. | [`zips/vk-tech-media-articles.zip`](zips/vk-tech-media-articles.zip) |
| [`vk-tech-landings`](vk-tech-landings/) | Контент лендингов VK Cloud и VK Tech: создание и обновление. | [`zips/vk-tech-landings.zip`](zips/vk-tech-landings.zip) |
| [`vk-tech-mailings`](vk-tech-mailings/) | Редакционные email-рассылки VK Cloud и VK Tech: акции, уведомления, триггерные, ивенты, дайджесты, продуктовые письма. | [`zips/vk-tech-mailings.zip`](zips/vk-tech-mailings.zip) |
| [`vk-tech-event-pages`](vk-tech-event-pages/) | Страницы мероприятий VK Tech и VK Cloud: вебинар, конференция, митап, воркшоп, хакатон, демо-день. | [`zips/vk-tech-event-pages.zip`](zips/vk-tech-event-pages.zip) |
| [`vk-tech-case-studies`](vk-tech-case-studies/) | Клиентские кейсы VK Cloud для блога: шапка-карточки, блок результатов с цифрами, триплет «задача → решение → результат», справка о компании, развёрнутый нарратив с цитатами клиент… | [`zips/vk-tech-case-studies.zip`](zips/vk-tech-case-studies.zip) |
| [`vk-tech-docs-articles`](vk-tech-docs-articles/) | Технические статьи по документации продуктов VK Cloud и VK Tech: туториалы и разборы сервисов для блога. | [`zips/vk-tech-docs-articles.zip`](zips/vk-tech-docs-articles.zip) |
| [`vk-tech-digests`](vk-tech-digests/) | Новостные дайджесты за период по направлениям ИИ, инструменты ИИ, Kubernetes, данные, цифровизация Казахстана. | [`zips/vk-tech-digests.zip`](zips/vk-tech-digests.zip) |
| [`vk-tech-incident-comms`](vk-tech-incident-comms/) | Коммуникации об инцидентах и плановых работах для статус-страницы, рассылки и блога: статус инцидента (обнаружен, обновление, решён), анонс технических работ (запланировано, продл… | [`zips/vk-tech-incident-comms.zip`](zips/vk-tech-incident-comms.zip) |

Полное описание, источники правды и состав каждого скилла — в README его папки.

## Версия для ChatGPT

Для части скиллов есть GPT-пак в [`gpt-packs/`](gpt-packs/): [`vk-tech-telegram-posts`](gpt-packs/vk-tech-telegram-posts/), [`seo-article-writing`](gpt-packs/seo-article-writing/), [`vk-tech-press-release`](gpt-packs/vk-tech-press-release/), [`article-translation`](gpt-packs/article-translation/), [`aeo-trust-blocks`](gpt-packs/aeo-trust-blocks/), [`clean-ai-patterns`](gpt-packs/clean-ai-patterns/), [`editorial-policy`](gpt-packs/editorial-policy/), [`seo-optimization`](gpt-packs/seo-optimization/), [`geo-optimization`](gpt-packs/geo-optimization/), [`vk-tech-media-articles`](gpt-packs/vk-tech-media-articles/), [`vk-tech-landings`](gpt-packs/vk-tech-landings/), [`vk-tech-mailings`](gpt-packs/vk-tech-mailings/), [`vk-tech-event-pages`](gpt-packs/vk-tech-event-pages/), [`vk-tech-case-studies`](gpt-packs/vk-tech-case-studies/), [`vk-tech-docs-articles`](gpt-packs/vk-tech-docs-articles/), [`vk-tech-digests`](gpt-packs/vk-tech-digests/), [`vk-tech-incident-comms`](gpt-packs/vk-tech-incident-comms/) — маршрутизатор под поле Instructions кастомного GPT + справочники файлами под Knowledge; инструкция сборки — в README пака.

## Standalone-промты (любой чат-бот)

Версия без механики скиллов и Knowledge — [`prompts/`](prompts/): [`telegram-post-vk-cloud-news.md`](prompts/telegram-post-vk-cloud-news.md), [`telegram-post-k8s.md`](prompts/telegram-post-k8s.md), [`telegram-post-data.md`](prompts/telegram-post-data.md), [`telegram-post-tarantool.md`](prompts/telegram-post-tarantool.md), [`telegram-post-vk-tech.md`](prompts/telegram-post-vk-tech.md), [`telegram-post-vk-workspace.md`](prompts/telegram-post-vk-workspace.md), [`telegram-post-vk-hr-tek.md`](prompts/telegram-post-vk-hr-tek.md), [`telegram-post-vk-finop.md`](prompts/telegram-post-vk-finop.md), [`telegram-post-sandyq-orda.md`](prompts/telegram-post-sandyq-orda.md), [`telegram-post-styatyugin-ai.md`](prompts/telegram-post-styatyugin-ai.md), [`max-post-vk-tech-cipr.md`](prompts/max-post-vk-tech-cipr.md), [`linkedin-post-vk-workspace-kz.md`](prompts/linkedin-post-vk-workspace-kz.md), [`habr-post-vk-tech.md`](prompts/habr-post-vk-tech.md), [`seo-article-writing.md`](prompts/seo-article-writing.md), [`vk-tech-press-release.md`](prompts/vk-tech-press-release.md), [`article-translation.md`](prompts/article-translation.md), [`aeo-trust-blocks.md`](prompts/aeo-trust-blocks.md), [`clean-ai-patterns.md`](prompts/clean-ai-patterns.md), [`editorial-policy.md`](prompts/editorial-policy.md), [`seo-optimization.md`](prompts/seo-optimization.md), [`geo-optimization.md`](prompts/geo-optimization.md), [`vk-tech-media-articles.md`](prompts/vk-tech-media-articles.md), [`vk-tech-landings.md`](prompts/vk-tech-landings.md), [`vk-tech-mailings.md`](prompts/vk-tech-mailings.md), [`vk-tech-event-pages.md`](prompts/vk-tech-event-pages.md), [`vk-tech-case-studies.md`](prompts/vk-tech-case-studies.md), [`vk-tech-docs-articles.md`](prompts/vk-tech-docs-articles.md), [`vk-tech-digests.md`](prompts/vk-tech-digests.md), [`vk-tech-incident-comms.md`](prompts/vk-tech-incident-comms.md). Сокращённый промт (правила + процесс + нужный справочник инлайном): скопируйте файл целиком первым сообщением в чат и следом напишите задачу. Для Telegram — по промту на каждый канал.

## Отдельные репозитории

У части скиллов есть собственный репозиторий с той же сборкой: [`clean-ai-patterns`](https://github.com/levashove/clean-ai-patterns), [`aeo-trust-blocks`](https://github.com/levashove/aeo-trust-blocks). Содержимое идентично папке здесь; отдельный репозиторий удобнее клонировать как папку скилла или ставить звёзды.
