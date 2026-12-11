# geo-optimization — версия для ChatGPT (Custom GPT)

Тот же скилл, что `dist/claude-skills/geo-optimization/`, переупакованный под механику
ChatGPT: маршрутизатор — в поле Instructions, справочники — файлами в
Knowledge (retrieval). Папка производная, собрана `make skills-export`;
источники правды те же, что у скилла claude.ai (см. README скилла).

## Как собрать Custom GPT

1. [chatgpt.com](https://chatgpt.com) → My GPTs → **Create a GPT** →
   вкладка **Configure**.
2. **Name** — например, «geo-optimization». **Description** — можно взять первое
   предложение описания ниже.
3. **Instructions** — вставьте содержимое `instructions.txt` целиком
   (5557 символов из ~8000 лимита).
4. **Knowledge** — загрузите все файлы из `knowledge/`:
- `knowledge/ai-crawler-access.md`
- `knowledge/agent-citability.md`
- `knowledge/experiment-findings.md`
- `knowledge/aeo-methodology.md`
- `knowledge/eeat-signals.md`
- `knowledge/source-attribution.md`
- `knowledge/freshness-check.md`
- `knowledge/yandex-specifics.md`
- `knowledge/seo-baseline.md`
- `knowledge/final-trust-editing.md`
5. Сохраните (Only me — для личного использования).

Альтернатива без Custom GPT: Project в ChatGPT — те же instructions + файлы.

## Отличия от claude.ai-версии

- GPT не подхватывается автоматически по теме запроса — его нужно открыть.
- Knowledge работает через поиск по фрагментам (retrieval), а не чтение файла
  целиком: критичный минимум продублирован в Instructions, но детали
  справочников могут подтягиваться выборочно — при сомнении попросите GPT
  свериться с конкретным файлом.

## Описание скилла

GEO (Generative Engine Optimization): как сделать, чтобы статью находили и цитировали ChatGPT, Perplexity, Google AI Overviews и Яндекс Нейро. Полный аудит по четырём слоям: доступ ИИ-краулеров, упаковка (Title и Description, по которым агент выбирает источник), извлекаемые блоки тела с оценкой Cite-Safety 0–10, сигналы доверия (авторство, источники, даты). Возвращает карту видимости, переработанные блоки, варианты упаковки и задачи техкоманде. Использовать при запросе «GEO-оптимизация», «попасть в ответы нейросетей», «оптимизируй под Нейро». Классическое SEO — скилл seo-optimization.
