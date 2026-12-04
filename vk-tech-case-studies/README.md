# vk-tech-case-studies

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Клиентские кейсы VK Cloud для блога: шапка-карточки, блок результатов с цифрами, триплет «задача → решение → результат», справка о компании, развёрнутый нарратив с цитатами клиента. Кейс — факты клиента, а не маркетинг: внутренние цифры только из данных клиента, цитаты только реальные, приоритет источников при конфликте данных. Внутри каталог опубликованных кейсов с эталонами. Использовать при запросе написать кейс, историю внедрения или проверить готовый кейс.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-case-studies.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/case-study/vk-tech-case-studies/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/case-study/case-study-standards.md` → `references/case-study-standards.md`
- `rules/case-study/case-structure.md` → `references/case-structure.md`
- `rules/case-study/blog-publication.md` → `references/case-blog-publication.md`
- `company/case-catalogs/vk-cloud-cases/SKILL.md` → `references/case-catalog.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-case-studies/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-case-studies.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/case-blog-publication.md`
- `references/case-catalog.md`
- `references/case-structure.md`
- `references/case-study-standards.md`
