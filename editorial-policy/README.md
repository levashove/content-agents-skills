# editorial-policy

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Редполитика для любого текста компании одним скиллом: инфостиль и стоп-слова, редстандарт (словарь, типографика, названия продуктов), грамматика и выбор знака, англицизмы, читаемость, доступность, атрибуция и свежесть цифр, доверие к входному материалу, чистка ИИ-маркеров, защита фактуры при редактуре. Режимы: проверка с таблицей правок, правка, написание с нуля. Использовать при запросе «проверь по редполитике», «отредактируй по редстандарту», «напиши по нашим правилам». Стандарты жанров — отдельные скиллы по жанрам.

## Установка

1. Возьмите готовый архив `dist/skill-zips/editorial-policy.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `skills/style/editorial-policy/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/common/content-quality.md` → `references/content-quality.md`
- `company/style/vk-tech-redstandards.md` → `references/redstandard.md`
- `rules/common/brand-terminology.md` → `references/brand-terminology.md`
- `rules/common/russian-grammar.md` → `references/russian-grammar.md`
- `rules/common/technical-punctuation.md` → `references/technical-punctuation.md`
- `rules/common/english-terms.md` → `references/english-terms.md`
- `rules/common/readability-metrics.md` → `references/readability-metrics.md`
- `rules/common/text-accessibility.md` → `references/text-accessibility.md`
- `rules/common/ai-pattern-cleanup.md` → `references/ai-pattern-cleanup.md`
- `rules/common/source-attribution.md` → `references/source-attribution.md`
- `rules/common/freshness-check.md` → `references/freshness-check.md`
- `rules/common/input-material-trust.md` → `references/input-material-trust.md`
- `company/rules/common/input-material-trust.md` → `references/company-input-material-trust.md`
- `rules/common/final-trust-editing.md` → `references/final-trust-editing.md`
- `rules/common/adaptation-fidelity.md` → `references/adaptation-fidelity.md`
- `rules/common/editorial-angle.md` → `references/editorial-angle.md`
- `rules/common/channel-style-drift.md` → `references/channel-style-drift.md`
- `rules/common/public-mentions.md` → `references/public-mentions.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/editorial-policy/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/editorial-policy.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/adaptation-fidelity.md`
- `references/ai-pattern-cleanup.md`
- `references/brand-terminology.md`
- `references/channel-style-drift.md`
- `references/company-input-material-trust.md`
- `references/content-quality.md`
- `references/editorial-angle.md`
- `references/english-terms.md`
- `references/final-trust-editing.md`
- `references/freshness-check.md`
- `references/input-material-trust.md`
- `references/public-mentions.md`
- `references/readability-metrics.md`
- `references/redstandard.md`
- `references/russian-grammar.md`
- `references/source-attribution.md`
- `references/technical-punctuation.md`
- `references/text-accessibility.md`
