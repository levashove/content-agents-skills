# vk-tech-media-articles — версия для ChatGPT (Custom GPT)

Тот же скилл, что `dist/claude-skills/vk-tech-media-articles/`, переупакованный под механику
ChatGPT: маршрутизатор — в поле Instructions, справочники — файлами в
Knowledge (retrieval). Папка производная, собрана `make skills-export`;
источники правды те же, что у скилла claude.ai (см. README скилла).

## Как собрать Custom GPT

1. [chatgpt.com](https://chatgpt.com) → My GPTs → **Create a GPT** →
   вкладка **Configure**.
2. **Name** — например, «vk-tech-media-articles». **Description** — можно взять первое
   предложение описания ниже.
3. **Instructions** — вставьте содержимое `instructions.txt` целиком
   (4431 символов из ~8000 лимита).
4. **Knowledge** — загрузите все файлы из `knowledge/`:
- `knowledge/media-editorial-standards.md`
- `knowledge/public-mentions.md`
- `knowledge/company-narratives.md`
- `knowledge/habr-checklist.md`
- `knowledge/vk-tech-habr-voice.md`
- `knowledge/vk-tech-dzen-voice.md`
- `knowledge/vk-tech-vc-ru-voice.md`
- `knowledge/enterprise-storytelling.md`
- `knowledge/media-publishing-guidelines.md`
5. Сохраните (Only me — для личного использования).

Альтернатива без Custom GPT: Project в ChatGPT — те же instructions + файлы.

## Отличия от claude.ai-версии

- GPT не подхватывается автоматически по теме запроса — его нужно открыть.
- Knowledge работает через поиск по фрагментам (retrieval), а не чтение файла
  целиком: критичный минимум продублирован в Instructions, но детали
  справочников могут подтягиваться выборочно — при сомнении попросите GPT
  свериться с конкретным файлом.

## Описание скилла

Колонки, интервью и статьи VK Tech для внешних площадок: деловые и отраслевые СМИ, Хабр, Дзен, VC.ru. Режим упоминания компании по площадке и модели размещения, голос спикера, нарративы компании, бриф и чек-лист Хабра, голоса площадок, питчинг и работа с редакцией. Использовать при запросе написать или проверить колонку, статью для СМИ, интервью, материал для Хабра, Дзена или VC.ru. Комментарии журналистам — скилл vk-tech-media-comments.
