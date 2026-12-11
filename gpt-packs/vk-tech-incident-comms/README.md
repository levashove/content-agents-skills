# vk-tech-incident-comms — версия для ChatGPT (Custom GPT)

Тот же скилл, что `dist/claude-skills/vk-tech-incident-comms/`, переупакованный под механику
ChatGPT: маршрутизатор — в поле Instructions, справочники — файлами в
Knowledge (retrieval). Папка производная, собрана `make skills-export`;
источники правды те же, что у скилла claude.ai (см. README скилла).

## Как собрать Custom GPT

1. [chatgpt.com](https://chatgpt.com) → My GPTs → **Create a GPT** →
   вкладка **Configure**.
2. **Name** — например, «vk-tech-incident-comms». **Description** — можно взять первое
   предложение описания ниже.
3. **Instructions** — вставьте содержимое `instructions.txt` целиком
   (3947 символов из ~8000 лимита).
4. **Knowledge** — загрузите все файлы из `knowledge/`:
- `knowledge/incident-status-standards.md`
- `knowledge/maintenance-notice-standards.md`
- `knowledge/postmortem-standards.md`
- `knowledge/incident-communication.md`
- `knowledge/vk-cloud-incident-voice.md`
5. Сохраните (Only me — для личного использования).

Альтернатива без Custom GPT: Project в ChatGPT — те же instructions + файлы.

## Отличия от claude.ai-версии

- GPT не подхватывается автоматически по теме запроса — его нужно открыть.
- Knowledge работает через поиск по фрагментам (retrieval), а не чтение файла
  целиком: критичный минимум продублирован в Instructions, но детали
  справочников могут подтягиваться выборочно — при сомнении попросите GPT
  свериться с конкретным файлом.

## Описание скилла

Коммуникации об инцидентах и плановых работах для статус-страницы, рассылки и блога: статус инцидента (обнаружен, обновление, решён), анонс технических работ (запланировано, продлено, завершено), публичный постмортем из семи разделов. Симптом на языке клиента, компонент каноническим именем, время с часовым поясом, что делать клиенту, одно извинение, безобвинительный разбор, меры со сроками. Внутри методика и голос статус-страницы VK Cloud. Использовать при запросе написать статус, анонс работ или постмортем.
