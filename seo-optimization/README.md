# seo-optimization

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

SEO-оптимизация готового текста под Яндекс и Google: аудит и правка без переписывания статьи. Проверяет ключи и плотность, H1 и структуру H2/H3, Title и Description, лид, FAQ под реальные запросы, внутренние ссылки, сигналы E-E-A-T, риск переоптимизации (Баден-Баден) и массовой генерации, специфику Яндекса. Возвращает таблицу замечаний по приоритету, правки и отдельный список задач техкоманде. Использовать при запросе «оптимизируй под поиск», «SEO-аудит статьи», «проверь мета-теги и ключи». Написать статью с нуля — скилл seo-article-writing, попасть в ответы нейросетей — geo-optimization.

## Установка

1. Возьмите готовый архив `dist/skill-zips/seo-optimization.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `skills/seo/seo-optimization/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/seo/seo-baseline.md` → `references/seo-baseline.md`
- `rules/seo/content-quality.md` → `references/seo-content-quality.md`
- `skills/style/longread-structure-templates/SKILL.md` → `references/longread-skeletons.md`
- `rules/seo/eeat-signals.md` → `references/eeat-signals.md`
- `rules/seo/source-standards.md` → `references/source-standards.md`
- `rules/seo/yandex-specifics.md` → `references/yandex-specifics.md`
- `rules/seo/expert-writing.md` → `references/expert-writing.md`
- `rules/seo/comparison-data.md` → `references/comparison-data.md`
- `rules/seo/regulatory-claims.md` → `references/regulatory-claims.md`
- `rules/common/content-quality.md` → `references/common-content-quality.md`
- `rules/common/ai-pattern-cleanup.md` → `references/ai-pattern-cleanup.md`
- `rules/common/final-trust-editing.md` → `references/final-trust-editing.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/seo-optimization/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/seo-optimization.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/ai-pattern-cleanup.md`
- `references/common-content-quality.md`
- `references/comparison-data.md`
- `references/eeat-signals.md`
- `references/expert-writing.md`
- `references/final-trust-editing.md`
- `references/longread-skeletons.md`
- `references/regulatory-claims.md`
- `references/seo-baseline.md`
- `references/seo-content-quality.md`
- `references/source-standards.md`
- `references/yandex-specifics.md`
