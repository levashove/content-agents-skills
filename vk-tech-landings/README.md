# vk-tech-landings

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Контент лендингов VK Cloud и VK Tech: создание и обновление. Типовые блоки от Hero до FAQ, заголовки с активным глаголом, призывы к действию на каждом экране, цифра в каждом блоке, микрокопи кнопок и форм, SEO лендинга, анонимизация конкурентов, сохранение структуры при обновлении. Внутри база знаний о структуре и стиле лендингов и эталонные продуктовые страницы. Использовать при запросе написать лендинг, обновить блоки страницы или проверить текст лендинга.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-landings.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/landing/vk-tech-landings/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/landing/landing-standards.md` → `references/landing-standards.md`
- `company/content-knowledge/landing/landing-knowledge.md` → `references/landing-knowledge.md`
- `company/content-knowledge/landing/vk-cloud-product-pages.md` → `references/vk-cloud-product-pages.md`
- `rules/common/text-accessibility.md` → `references/text-accessibility.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-landings/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-landings.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/landing-knowledge.md`
- `references/landing-standards.md`
- `references/text-accessibility.md`
- `references/vk-cloud-product-pages.md`
