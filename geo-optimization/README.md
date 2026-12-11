# geo-optimization

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

GEO (Generative Engine Optimization): как сделать, чтобы статью находили и цитировали ChatGPT, Perplexity, Google AI Overviews и Яндекс Нейро. Полный аудит по четырём слоям: доступ ИИ-краулеров, упаковка (Title и Description, по которым агент выбирает источник), извлекаемые блоки тела с оценкой Cite-Safety 0–10, сигналы доверия (авторство, источники, даты). Возвращает карту видимости, переработанные блоки, варианты упаковки и задачи техкоманде. Использовать при запросе «GEO-оптимизация», «попасть в ответы нейросетей», «оптимизируй под Нейро». Классическое SEO — скилл seo-optimization.

## Установка

1. Возьмите готовый архив `dist/skill-zips/geo-optimization.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `skills/optimization/geo-optimization/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/seo/ai-crawler-access.md` → `references/ai-crawler-access.md`
- `rules/seo/agent-citability.md` → `references/agent-citability.md`
- `skills/optimization/agent-citability/references/experiment-findings.md` → `references/experiment-findings.md`
- `skills/optimization/seo-trust-optimization.md` → `references/aeo-methodology.md`
- `rules/seo/eeat-signals.md` → `references/eeat-signals.md`
- `rules/common/source-attribution.md` → `references/source-attribution.md`
- `rules/common/freshness-check.md` → `references/freshness-check.md`
- `rules/seo/yandex-specifics.md` → `references/yandex-specifics.md`
- `rules/seo/seo-baseline.md` → `references/seo-baseline.md`
- `rules/common/final-trust-editing.md` → `references/final-trust-editing.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/geo-optimization/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/geo-optimization.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/aeo-methodology.md`
- `references/agent-citability.md`
- `references/ai-crawler-access.md`
- `references/eeat-signals.md`
- `references/experiment-findings.md`
- `references/final-trust-editing.md`
- `references/freshness-check.md`
- `references/seo-baseline.md`
- `references/source-attribution.md`
- `references/yandex-specifics.md`
