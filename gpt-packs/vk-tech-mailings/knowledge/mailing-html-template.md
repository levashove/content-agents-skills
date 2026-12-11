---
name: mailing-html-template
description: Общий (продукт-нейтральный) HTML-скелет рассылок + таблица CTA по типам. Бренд (цвет, логотип, подвал, домен) подставляется из бренд-пака продукта по параметру product. Дефолт — флагман (`brand.yaml → flagship_product`).
---

# HTML-скелет рассылок и справочники

Скелет **общий для всех продуктов**: вёрстка, переменные и CTA-таблица не зависят от продукта.
Брендовые значения (акцентный цвет, логотип, подпись, соцсети, политика, домен) приходят
**бренд-паком продукта** — раздел «Email brand pack» в «product» (внутренний материал системы, в эту выгрузку не входит) (инъекция по
параметру `product`, §4.6). Дефолт, если продукт не задан, — флагман (`brand.yaml → flagship_product`).

---

## 1. Продукты для упоминания в рассылках

Каталог сервисов, ценности и терминология — **в продуктовом скилле**, не здесь (чтобы не
дублировать и не расходиться): «product» (внутренний материал системы, в эту выгрузку не входит).
Имена продуктов — строго по «brand-terminology» (внутренний материал системы, в эту выгрузку не входит). Этот скилл отвечает только за
**вёрстку и бренд-обёртку**, не за продуктовую фактуру.

---

## 2. Сводная таблица CTA по типам

| Тип рассылки | Типичные CTA |
|---|---|
| Акции и офферы | Тестировать, Получить бонусы, Запросить демонстрацию, Активировать промокод, Применить промокод |
| Уведомления | Инструкция по обновлению, Пополнить баланс (или без CTA) |
| Триггерные | Привязать карту, Перейти в личный кабинет, Пополнить баланс, Воспользоваться бонусами, Создать ВМ |
| Ивенты | Зарегистрироваться, Подписаться, Памятка участника |
| Дайджесты | Подробнее, Читать, Пройти квиз |
| Продуктовые | Читать подробнее, Создать бэкап, Пройти опрос, Читать статью |

---

## 3. HTML-шаблон

### Базовый скелет HTML-письма (продукт-нейтральный)

Брендовые места помечены переменными `{BRAND_*}` — заполняются из бренд-пака продукта
(«product» (внутренний материал системы, в эту выгрузку не входит) → «Email brand pack»). Скелет, ширина 580px, Roboto, VML-кнопка,
mobile media query и имена переменных контента — общие, по продуктам не дублируются.

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>{SUBJECT}</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700;900&display=swap" rel="stylesheet" />
  <style>
    body { margin: 0; padding: 0; background-color: #e8edf4; }
    a { color: {BRAND_ACCENT}; text-decoration: none; }
    @media only screen and (max-width: 600px) {
      .container { width: 100% !important; }
      .content-block { padding: 24px 16px !important; }
      .cta-button { width: 100% !important; }
      h2 { font-size: 24px !important; }
    }
  </style>
</head>
<body style="margin:0; padding:0; background-color:#e8edf4;">
  <!-- Preheader -->
  <div style="display:none; max-height:0; overflow:hidden;">
    {PREHEADER}&#847;&#847;&#847;&#847;&#847;
  </div>

  <table role="presentation" width="100%" cellpadding="0" cellspacing="0" style="background-color:#e8edf4;">
    <tr><td align="center" style="padding: 20px 0;">
      <table role="presentation" class="container" width="580" cellpadding="0" cellspacing="0">

        <!-- ЛОГОТИП -->
        <tr><td align="center" style="padding-bottom: 20px;">
          <a href="{BRAND_SITE_URL}?utm_source=email&utm_medium=email&utm_campaign={UTM_CAMPAIGN}">
            <img src="{LOGO_URL}" alt="{BRAND_LOGO_ALT}" width="200" style="display:block;" />
          </a>
        </td></tr>

        <!-- HERO-БАННЕР -->
        <tr><td>
          <table role="presentation" width="100%" cellpadding="0" cellspacing="0"
            style="background-color:#FFFFFF; border-radius:20px 20px 0 0;">
            <tr><td>
              <img src="{HERO_IMAGE_URL}" alt="{SUBJECT}" width="580"
                style="display:block; width:100%; border-radius:20px 20px 0 0;" />
            </td></tr>
          </table>
        </td></tr>

        <!-- ОСНОВНОЙ КОНТЕНТ -->
        <tr><td>
          <table role="presentation" width="100%" cellpadding="0" cellspacing="0"
            style="background-color:#FFFFFF;">
            <tr><td class="content-block" style="padding: 40px 40px 20px 40px;
              font-family: Roboto, Arial, Helvetica, sans-serif;
              font-size: 20px; line-height: 28px; color: #111111;">

              {CONTENT}

            </td></tr>
          </table>
        </td></tr>

        <!-- CTA -->
        <tr><td>
          <table role="presentation" width="100%" cellpadding="0" cellspacing="0"
            style="background-color:#FFFFFF;">
            <tr><td align="center" style="padding: 20px 40px 40px 40px;">
              <table role="presentation" cellpadding="0" cellspacing="0">
                <tr><td align="center" style="background-color:{BRAND_ACCENT}; border-radius:12px;">
                  <!--[if mso]>
                  <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" href="{CTA_URL}" style="height:50px;v-text-anchor:middle;width:440px;" arcsize="24%" fillcolor="{BRAND_ACCENT}" strokecolor="{BRAND_ACCENT}">
                  <center style="color:#ffffff;font-family:Roboto,Arial,sans-serif;font-size:18px;font-weight:bold;">{CTA_TEXT}</center>
                  </v:roundrect>
                  <![endif]-->
                  <!--[if !mso]><!-->
                  <a href="{CTA_URL}" class="cta-button" style="display:inline-block;
                    background-color:{BRAND_ACCENT}; color:#ffffff; font-family:Roboto,Arial,sans-serif;
                    font-size:18px; font-weight:bold; text-decoration:none;
                    padding:15px 40px; border-radius:12px; width:440px;
                    text-align:center; box-sizing:border-box;">
                    {CTA_TEXT}
                  </a>
                  <!--<![endif]-->
                </td></tr>
              </table>
            </td></tr>
          </table>
        </td></tr>

        <!-- СПЕЙСЕР -->
        <tr><td style="height:20px;"></td></tr>

        <!-- ПОДВАЛ -->
        <tr><td>
          <table role="presentation" width="100%" cellpadding="0" cellspacing="0"
            style="background-color:#FFFFFF; border-radius: 0 0 20px 20px;">
            <tr><td class="content-block" style="padding: 40px;
              font-family: Roboto, Arial, Helvetica, sans-serif;
              font-size: 16px; line-height: 24px; color: #111111; text-align:center;">

              <p style="margin:0 0 16px 0; font-weight:bold;">{BRAND_SIGNATURE}</p>

              <!-- Соцсети (блок из бренд-пака продукта) -->
              <p style="margin:0 0 16px 0;">
                {BRAND_SOCIAL}
              </p>

              <!-- Логотип вендора (общий) -->
              <p style="margin:0 0 16px 0;">
                <img src="{BRAND_LOGO_URL}" alt="{BRAND_NAME}" width="125" style="display:inline-block;" />
              </p>

              <p style="margin:0 0 8px 0; font-size:14px; color:#666666;">
                <a href="{BRAND_PRIVACY_URL}" style="color:#666666;">
                  Политика конфиденциальности
                </a>
              </p>

              <p style="margin:0 0 8px 0; font-size:14px; color:#666666;">
                {BRAND_UNSUB_COPY}
              </p>

              <p style="margin:0; font-size:14px;">
                <a href="{{UnsubscribeUrl}}" style="color:{BRAND_ACCENT};">Отписаться</a>
              </p>

            </td></tr>
          </table>
        </td></tr>

      </table>
    </td></tr>
  </table>
</body>
</html>
```

### Переменные шаблона

**Переменные кампании** (заполняет отправитель под конкретное письмо):

| Переменная | Описание |
|---|---|
| `{SUBJECT}` | Тема письма |
| `{PREHEADER}` | Прехедер (превью) |
| `{UTM_CAMPAIGN}` | Slug кампании для UTM |
| `{LOGO_URL}` | URL логотипа продукта (ассет) |
| `{HERO_IMAGE_URL}` | URL hero-баннера |
| `{CONTENT}` | Основной HTML-контент |
| `{CTA_TEXT}` | Текст кнопки CTA |
| `{CTA_URL}` | Ссылка CTA с UTM |
| `{BRAND_LOGO_URL}` | URL логотипа бренда (вендор; из бренд-пака продукта / brand.yaml) |
| `{BRAND_NAME}` | Имя вендора для alt-текста (brand.yaml → name) |
| `{{UnsubscribeUrl}}` | Шаблонная переменная ESP для отписки |

**Переменные бренда** (`{BRAND_*}` — из бренд-пака продукта, «product» (внутренний материал системы, в эту выгрузку не входит) →
«Email brand pack»; дефолт — флагман):

| Переменная | Описание |
|---|---|
| `{BRAND_ACCENT}` | Акцентный цвет (кнопка, ссылки) — hex |
| `{BRAND_SITE_URL}` | Сайт продукта (ссылка с логотипа, база UTM) |
| `{BRAND_LOGO_ALT}` | Alt-текст логотипа продукта |
| `{BRAND_SIGNATURE}` | Подпись в подвале («Команда …») |
| `{BRAND_SOCIAL}` | Блок ссылок на соцсети (готовый HTML `<a>…</a>`) |
| `{BRAND_PRIVACY_URL}` | Ссылка на политику конфиденциальности |
| `{BRAND_UNSUB_COPY}` | Текст «почему вы получили это письмо» |

> Брендовые переменные **не зашиваются** в скелет — изоляция по продукту, как в `vk-workspace-style`
> и движке лимитов. Чужой продукт не должен протаскивать чужой бренд (проверяет гард-тест).
