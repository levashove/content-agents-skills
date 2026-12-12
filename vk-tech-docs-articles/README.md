# vk-tech-docs-articles

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Технические статьи по документации продуктов VK Cloud и VK Tech: туториалы и разборы сервисов для блога. Документация как первоисточник, обязательные секции (предпосылки, шаги с проверяемым результатом, проверка, типовые проблемы), команды и код только из документации, без цен в тексте, региональность и актуальность версий. Использовать при запросе написать туториал, инструкцию или статью о сервисе по документации либо проверить такую статью.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-docs-articles.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/docs/vk-tech-docs-articles/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/docs/documentation-standards.md` → `references/documentation-standards.md`
- `rules/docs/blog-publication.md` → `references/docs-blog-publication.md`
- `agents/media-writer/.claude/skills/technical-writing-standards/SKILL.md` → `references/technical-writing-standards.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-docs-articles/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-docs-articles.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/docs-blog-publication.md`
- `references/documentation-standards.md`
- `references/technical-writing-standards.md`
