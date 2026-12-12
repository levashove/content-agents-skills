# vk-tech-digests

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Новостные дайджесты за период по направлениям ИИ, инструменты ИИ, Kubernetes, данные, цифровизация Казахстана. Четыре формата с каноном чисел (от 5–7 новостей до лонгрида), подтверждение даты каждой новости, шкала источников, атрибуции дословно, дедупликация с прошлыми выпусками, ранжирование. Внутри каталоги источников по направлениям. Использовать при запросе собрать дайджест за неделю или месяц, обзор новостей отрасли либо проверить готовый выпуск.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-digests.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/digest/vk-tech-digests/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/digest/digest-standards.md` → `references/digest-standards.md`
- `company/content-knowledge/digest/sources-catalog.md` → `references/sources-catalog.md`
- `company/content-knowledge/digest/sources-catalog-data.md` → `references/sources-catalog-data.md`
- `company/content-knowledge/digest/sources-catalog-kz.md` → `references/sources-catalog-kz.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-digests/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-digests.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/digest-standards.md`
- `references/sources-catalog-data.md`
- `references/sources-catalog-kz.md`
- `references/sources-catalog.md`
