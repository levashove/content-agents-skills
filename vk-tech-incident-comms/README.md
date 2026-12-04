# vk-tech-incident-comms

Личный скилл для [claude.ai/customize/skills](https://claude.ai/customize/skills).
Папка производная — собрана `make skills-export` из репозитория content-agents,
вручную не редактируется (правки — в источниках, см. ниже).

## Описание

Коммуникации об инцидентах и плановых работах для статус-страницы, рассылки и блога: статус инцидента (обнаружен, обновление, решён), анонс технических работ (запланировано, продлено, завершено), публичный постмортем из семи разделов. Симптом на языке клиента, компонент каноническим именем, время с часовым поясом, что делать клиенту, одно извинение, безобвинительный разбор, меры со сроками. Внутри методика и голос статус-страницы VK Cloud. Использовать при запросе написать статус, анонс работ или постмортем.

## Установка

1. Возьмите готовый архив `dist/skill-zips/vk-tech-incident-comms.zip` из репозитория
   (или пересоберите: `make skills-zip`). `SKILL.md` — в корне архива,
   этот README в архив не входит.
2. Загрузите `.zip` на [claude.ai/customize/skills](https://claude.ai/customize/skills).
3. Обновление — повторная загрузка свежего архива.

## Источники (source of truth)

- `company/content-knowledge/incident-comms/vk-tech-incident-comms/SKILL.md` — рукописный маршрутизатор (source of truth)
- `rules/incident-comms/incident-status-standards.md` → `references/incident-status-standards.md`
- `rules/incident-comms/maintenance-notice-standards.md` → `references/maintenance-notice-standards.md`
- `rules/incident-comms/postmortem-standards.md` → `references/postmortem-standards.md`
- `skills/quality/incident-communication/SKILL.md` → `references/incident-communication.md`
- `company/content-knowledge/incident-comms/vk-cloud-incident-voice.md` → `references/vk-cloud-incident-voice.md`

Справочники `references/` — дословные копии источников, собираются автоматически при выгрузке (манифест `COMPOSITE_REFERENCES` в `scripts/export_skills.py`); ручных копий и их дрейфа нет.

Версия для ChatGPT (Custom GPT) — `dist/gpt-packs/vk-tech-incident-comms/`: тот же маршрутизатор в формате Instructions + справочники под Knowledge, инструкция сборки в README пака. Версия для любого чат-бота без механики скиллов — сокращённые standalone-промты: `dist/prompts/vk-tech-incident-comms.md` (шаблон — `_PROMPT.md` рядом с маршрутизатором; вставляется первым сообщением).

## Состав

- `SKILL.md`
- `references/incident-communication.md`
- `references/incident-status-standards.md`
- `references/maintenance-notice-standards.md`
- `references/postmortem-standards.md`
- `references/vk-cloud-incident-voice.md`
