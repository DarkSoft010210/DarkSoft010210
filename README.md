# Сайты, боты и автоматизация

**[Открыть 13 демо](https://darksoft010210.github.io/)** · [English gallery](https://darksoft010210.github.io/?lang=en) · [Для сервисов](https://darksoft010210.github.io/programs.html) · [Задать вопрос](https://github.com/DarkSoft010210/DarkSoft010210/issues/new?template=demo-question.yml)

[![Каталог света, сверка прайсов, запись в фотостудию, магазин кофе и конструктор стеллажей](examples.png)](https://darksoft010210.github.io/)

Разрабатываю на Python и C++. Связываю сайты и ботов с таблицами, CRM и платёжными сервисами. В витрине можно пройти путь покупателя и проверить, что увидит менеджер, если изменится цена или заявка придёт дважды.

## Что попробовать

[**Каталог с загрузкой Excel**](https://darksoft010210.github.io/lighting-catalog-xlsx/?list=T01:2,P02:1) — закройте подборку, нажмите «Прайс» и примените пример. Стоимость изменится с 43 700 до 42 500 ₽. Сформируйте заявку и дважды загрузите файл JSON в [журнал CRM](https://darksoft010210.github.io/n8n-crm-sheets-sync-templates/). Повтор не создаст новую сделку.

[**Запись в фотостудию**](https://darksoft010210.github.io/studio-booking-calendar/?room=sun) — выберите два часа, поделитесь ссылкой на время и подтвердите бронь. Перенесите съёмку и скачайте обновлённое событие для календаря.

[**Магазин в Telegram Mini App**](https://darksoft010210.github.io/telegram-shop-yookassa-bot/?mini=1&sku=brazil&qty=2) — откройте ответ бота, подтвердите заказ в демо и повторите отправку. В CSV останется одна строка на 1 780 ₽.

Для проверки не нужны Excel, Telegram или доступ к CRM. Данные вымышлены. Списаний, отправки сообщений и реальных броней нет. В каждом репозитории есть инструкция по запуску.

<details>
<summary>Как проверить прайс, повторы в CRM и отмену заказа</summary>

**[Каталог света](https://darksoft010210.github.io/lighting-catalog-xlsx/?list=T01:2,P02:1)** · [FastAPI и SQLite](https://github.com/DarkSoft010210/lighting-catalog-xlsx)

Закройте подборку и выберите «Прайс» → «Проверить пример» → «Применить изменения». Снова откройте подборку. Те же три светильника теперь стоят 42 500 ₽ вместо 43 700 ₽. Нажмите «Сформировать заявку» → «Скачать заявку в JSON».

**[Журнал CRM](https://darksoft010210.github.io/n8n-crm-sheets-sync-templates/)** · [Сценарий n8n и Python](https://github.com/DarkSoft010210/n8n-crm-sheets-sync-templates)

Откройте журнал в новой вкладке. Нажмите «Повторить пакет» и скачайте CSV. В нём две заявки на 73 400 ₽. В разделе «Проверить» сравните изменённую заявку с исходной. Через «Загрузить JSON» выберите файл из каталога дважды. Сначала появится «Готово», затем «Повтор». Итого три заявки на 115 900 ₽.

**[Заказы в магазине](https://darksoft010210.github.io/telegram-shop-yookassa-bot/)** · [aiogram и SQLite](https://github.com/DarkSoft010210/telegram-shop-yookassa-bot)

Оформите заказ на две упаковки кофе «Кения» и нажмите «Повторить отправку». В журнале останется один заказ на 2 300 ₽. Отмените его. Сумма активных заказов станет нулевой, а в CSV сохранится строка со статусом `cancelled`.

</details>

## Подборки по задачам

[Каталог, прайс и CRM](https://darksoft010210.github.io/?pick=lighting,pricebook,intake) · [Вебхуки и дубли в CRM](https://darksoft010210.github.io/?pick=intake,webhooks) · [Сбор цен и закупка](https://darksoft010210.github.io/?pick=collector,suppliers) · [Сайты и расчёт стоимости](https://darksoft010210.github.io/?pick=booking,shelf) · [Поддержка и обработка заявок](https://darksoft010210.github.io/?pick=support,inbox,discord) · [Заказы и резервные копии](https://darksoft010210.github.io/?pick=coffee,restore)

## Открытые инструменты под MIT

[Pricebook Diff](https://github.com/DarkSoft010210/pricebook-diff) сравнивает два CSV в браузере или командной строке. [Посмотрите спорные строки](https://darksoft010210.github.io/pricebook-diff/?filter=review) или [скачайте выпуск 1.0.0](https://github.com/DarkSoft010210/pricebook-diff/releases/tag/v1.0.0). Файлы обрабатываются локально.

[DeliveryDiff](https://github.com/DarkSoft010210/deliverydiff) находит расхождения в повторных вебхуках. В [примере с заказом](https://darksoft010210.github.io/deliverydiff/) сумма выросла с 2 490 до 2 790 ₽, хотя номер события остался прежним. [Выпуск 1.0.1](https://github.com/DarkSoft010210/deliverydiff/releases/tag/v1.0.1) включает автономную страницу и библиотеку JavaScript с типами для TypeScript.

## Предложения сервисов · Developer programs

Интересуют проверки на телефонах, тестовая CRM, хранилище S3 и площадка для [демо API справочной](https://github.com/DarkSoft010210/ai-rag-telegram-assistant/blob/main/examples/support.openapi.json). [Три сценария интеграции](https://darksoft010210.github.io/programs.html) и [форма предложения](https://github.com/DarkSoft010210/DarkSoft010210/issues/new?template=developer-program.yml). Укажите официальные условия, лимит, срок и доступность в России. Обсуждение публичное. Не публикуйте ключи и данные клиентов.

**English.** [Browse the demos](https://darksoft010210.github.io/?lang=en) or [compare two price lists](https://darksoft010210.github.io/pricebook-diff/?lang=en&filter=review) in your browser. See how a [spreadsheet update affects a quote](https://github.com/DarkSoft010210/lighting-catalog-xlsx#english), how [five submissions produce two CRM drafts](https://github.com/DarkSoft010210/n8n-crm-sheets-sync-templates#english), or how [the shop handles a duplicate order](https://github.com/DarkSoft010210/telegram-shop-yookassa-bot#english). All examples use fictional data.

[DeliveryDiff](https://darksoft010210.github.io/deliverydiff/?lang=en) checks webhook retries locally. I’m also looking for a place to host the [standalone support API](https://github.com/DarkSoft010210/ai-rag-telegram-assistant/blob/main/src/support_api.py) with synthetic data. If you run a developer program, [see three test cases](https://darksoft010210.github.io/programs-en.html) and [suggest an integration](https://github.com/DarkSoft010210/DarkSoft010210/issues/new?template=developer-program.yml). GitHub issues are public.

<details>
<summary>Технологии по направлениям · Technology stack</summary>

| Направление | Инструменты |
|---|---|
| Серверная часть | Python, C++17/20, FastAPI, Flask, REST APIs, webhooks |
| Боты и мини-приложения | aiogram, pyTelegramBotAPI, Telethon, discord.py, Telegram Mini Apps, HTML, CSS, JavaScript, React |
| Поиск и работа с текстом | OpenAI, Gemini и Claude APIs, RAG, векторные базы данных (vector databases) |
| Парсинг и автоматизация | Playwright, Selenium, BeautifulSoup, Scrapy, httpx, n8n, Make |
| Базы данных | SQLite, PostgreSQL, Redis |
| Таблицы и CRM | Google Sheets, Excel/CSV, Notion, Airtable, AmoCRM, Bitrix24 |
| Платёжные интеграции | YooKassa, СБП (SBP), Crypto payment gateways |
| Развёртывание | Linux, VPS, Docker, Nginx, SSL, cron, Git |

Конкретный набор зависит от задачи, условий сервиса и региона. Для каждого демо в README указано, что можно запустить локально и что потребует отдельного подключения.

</details>
