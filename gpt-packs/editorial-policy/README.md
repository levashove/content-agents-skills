# editorial-policy — версия для ChatGPT (Custom GPT)

Тот же скилл, что `dist/claude-skills/editorial-policy/`, переупакованный под механику
ChatGPT: маршрутизатор — в поле Instructions, справочники — файлами в
Knowledge (retrieval). Папка производная, собрана `make skills-export`;
источники правды те же, что у скилла claude.ai (см. README скилла).

## Как собрать Custom GPT

1. [chatgpt.com](https://chatgpt.com) → My GPTs → **Create a GPT** →
   вкладка **Configure**.
2. **Name** — например, «editorial-policy». **Description** — можно взять первое
   предложение описания ниже.
3. **Instructions** — вставьте содержимое `instructions.txt` целиком
   (5953 символов из ~8000 лимита).
4. **Knowledge** — загрузите все файлы из `knowledge/`:
- `knowledge/content-quality.md`
- `knowledge/redstandard.md`
- `knowledge/brand-terminology.md`
- `knowledge/russian-grammar.md`
- `knowledge/technical-punctuation.md`
- `knowledge/english-terms.md`
- `knowledge/readability-metrics.md`
- `knowledge/text-accessibility.md`
- `knowledge/ai-pattern-cleanup.md`
- `knowledge/source-attribution.md`
- `knowledge/freshness-check.md`
- `knowledge/input-material-trust.md`
- `knowledge/company-input-material-trust.md`
- `knowledge/final-trust-editing.md`
- `knowledge/adaptation-fidelity.md`
- `knowledge/editorial-angle.md`
- `knowledge/channel-style-drift.md`
- `knowledge/public-mentions.md`
5. Сохраните (Only me — для личного использования).

Альтернатива без Custom GPT: Project в ChatGPT — те же instructions + файлы.

## Отличия от claude.ai-версии

- GPT не подхватывается автоматически по теме запроса — его нужно открыть.
- Knowledge работает через поиск по фрагментам (retrieval), а не чтение файла
  целиком: критичный минимум продублирован в Instructions, но детали
  справочников могут подтягиваться выборочно — при сомнении попросите GPT
  свериться с конкретным файлом.

## Описание скилла

Редполитика для любого текста компании одним скиллом: инфостиль и стоп-слова, редстандарт (словарь, типографика, названия продуктов), грамматика и выбор знака, англицизмы, читаемость, доступность, атрибуция и свежесть цифр, доверие к входному материалу, чистка ИИ-маркеров, защита фактуры при редактуре. Режимы: проверка с таблицей правок, правка, написание с нуля. Использовать при запросе «проверь по редполитике», «отредактируй по редстандарту», «напиши по нашим правилам». Стандарты жанров — отдельные скиллы по жанрам.
