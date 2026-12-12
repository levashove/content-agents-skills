# vk-tech-media-articles

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Колонки, интервью и статьи VK Tech для внешних площадок: деловые и отраслевые СМИ, Хабр, Дзен, VC.ru. Режим упоминания компании по площадке и модели размещения, голос спикера, нарративы компании, бриф и чек-лист Хабра, голоса площадок, питчинг и работа с редакцией. Использовать при запросе написать или проверить колонку, статью для СМИ, интервью, материал для Хабра, Дзена или VC.ru. Комментарии журналистам — скилл vk-tech-media-comments.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-media-articles.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/media/vk-tech-media-articles/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/media/media-editorial-standards.md` → `references/media-editorial-standards.md`
- `rules/common/public-mentions.md` → `references/public-mentions.md`
- `company/rules/media/narratives.md` → `references/company-narratives.md`
- `rules/media/habr-checklist.md` → `references/habr-checklist.md`
- `company/style/vk-tech-habr-voice.md` → `references/vk-tech-habr-voice.md`
- `company/style/vk-tech-dzen-voice.md` → `references/vk-tech-dzen-voice.md`
- `company/style/vk-tech-vc-ru-voice.md` → `references/vk-tech-vc-ru-voice.md`
- `skills/style/enterprise-storytelling/SKILL.md` → `references/enterprise-storytelling.md`
- `agents/media-writer/.claude/skills/media-publishing-guidelines/SKILL.md` → `references/media-publishing-guidelines.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-media-articles/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-media-articles.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/company-narratives.md`
- `references/enterprise-storytelling.md`
- `references/habr-checklist.md`
- `references/media-editorial-standards.md`
- `references/media-publishing-guidelines.md`
- `references/public-mentions.md`
- `references/vk-tech-dzen-voice.md`
- `references/vk-tech-habr-voice.md`
- `references/vk-tech-vc-ru-voice.md`
