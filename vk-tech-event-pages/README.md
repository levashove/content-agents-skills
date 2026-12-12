# vk-tech-event-pages

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Страницы мероприятий VK Tech и VK Cloud: вебинар, конференция, митап, воркшоп, хакатон, демо-день. Обязательные блоки от шапки до регистрации, формат даты и времени, оформление спикеров, программа с таймингом для очных форматов, два стиля страниц вебинара, партнёры и бойлерплейт. Внутри шаблоны страниц и стили площадок компании. Использовать при запросе написать анонс или страницу вебинара, конференции, митапа либо проверить готовую страницу.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-event-pages.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/events/vk-tech-event-pages/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/events/event-standards.md` → `references/event-standards.md`
- `company/rules/events/page-styles.md` → `references/company-page-styles.md`
- `company/content-knowledge/events/event-templates.md` → `references/event-templates.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-event-pages/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-event-pages.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/company-page-styles.md`
- `references/event-standards.md`
- `references/event-templates.md`
