# vk-tech-mailings

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Редакционные email-рассылки VK Cloud и VK Tech: акции, уведомления, триггерные, ивенты, дайджесты, продуктовые письма. Тема до 60 символов и прехедер до 100, длина по типу письма, призыв глаголом, «вы» со строчной, запрет спам-формул, HTML-спецификация письма на 580 px с UTM-метками и отпиской. Внутри 25 эталонных рассылок и HTML-скелет. Использовать при запросе написать рассылку, письмо клиентам, анонс по почте или проверить текст и вёрстку письма.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-mailings.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/communications/vk-tech-mailings/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/mailing/mailing-standards.md` → `references/mailing-standards.md`
- `company/content-knowledge/communications/mailing-examples.md` → `references/mailing-examples.md`
- `agents/communications-wizard/.claude/skills/mailing-html-template.md` → `references/mailing-html-template.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-mailings/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-mailings.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/mailing-examples.md`
- `references/mailing-html-template.md`
- `references/mailing-standards.md`
