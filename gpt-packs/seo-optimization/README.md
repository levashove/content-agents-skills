# seo-optimization — версия для ChatGPT (Custom GPT)

Тот же скилл, что `dist/claude-skills/seo-optimization/`, переупакованный под механику
ChatGPT: маршрутизатор — в поле Instructions, справочники — файлами в
Knowledge (retrieval). Папка производная, собрана `make skills-export`;
источники правды те же, что у скилла claude.ai (см. README скилла).

## Как собрать Custom GPT

1. [chatgpt.com](https://chatgpt.com) → My GPTs → **Create a GPT** →
   вкладка **Configure**.
2. **Name** — например, «seo-optimization». **Description** — можно взять первое
   предложение описания ниже.
3. **Instructions** — вставьте содержимое `instructions.txt` целиком
   (5293 символов из ~8000 лимита).
4. **Knowledge** — загрузите все файлы из `knowledge/`:
- `knowledge/seo-baseline.md`
- `knowledge/seo-content-quality.md`
- `knowledge/longread-skeletons.md`
- `knowledge/eeat-signals.md`
- `knowledge/source-standards.md`
- `knowledge/yandex-specifics.md`
- `knowledge/expert-writing.md`
- `knowledge/comparison-data.md`
- `knowledge/regulatory-claims.md`
- `knowledge/common-content-quality.md`
- `knowledge/ai-pattern-cleanup.md`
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

SEO-оптимизация готового текста под Яндекс и Google: аудит и правка без переписывания статьи. Проверяет ключи и плотность, H1 и структуру H2/H3, Title и Description, лид, FAQ под реальные запросы, внутренние ссылки, сигналы E-E-A-T, риск переоптимизации (Баден-Баден) и массовой генерации, специфику Яндекса. Возвращает таблицу замечаний по приоритету, правки и отдельный список задач техкоманде. Использовать при запросе «оптимизируй под поиск», «SEO-аудит статьи», «проверь мета-теги и ключи». Написать статью с нуля — скилл seo-article-writing, попасть в ответы нейросетей — geo-optimization.
