# DarkSoft010210

Разрабатываю ботов и веб-приложения на Python и C++. Связываю каталоги, таблицы и CRM. Ниже можно проверить, как программа обрабатывает изменившийся прайс, повторную заявку или отмену заказа.

## Примеры в браузере

Для проверки не нужны Excel, Telegram или доступ к CRM. Демо используют вымышленные данные, не отправляют сообщения и не принимают платежи. Боты и серверные части запускаются отдельно по инструкциям в репозиториях.

**[Каталог света из Excel](https://darksoft010210.github.io/lighting-catalog-xlsx/?list=T01:2,P02:1)** · [Код: FastAPI и SQLite](https://github.com/DarkSoft010210/lighting-catalog-xlsx)

Закройте подборку и нажмите «Прайс» → «Проверить пример» → «Применить изменения». Снова откройте подборку. Те же три светильника теперь стоят **42 500 ₽ вместо 43 700 ₽**.

**[Проверка заявок для CRM](https://darksoft010210.github.io/n8n-crm-sheets-sync-templates/)** · [Сценарий n8n и код на Python](https://github.com/DarkSoft010210/n8n-crm-sheets-sync-templates)

Нажмите «Повторить пакет» и скачайте CSV. В файле **две заявки на общую сумму 73 400 ₽**, без дублей. В разделе «Проверить» откройте конфликт и сравните изменённую заявку с исходной.

**Из каталога в CRM.** В подборке нажмите «Сформировать заявку» → «Скачать заявку в JSON». В журнале заявок нажмите «Загрузить JSON» и выберите файл. Повторите с тем же файлом. Сначала появится «Готово», затем «Повтор». Сумма увеличится только один раз.

**[Заказы в Telegram-магазине](https://darksoft010210.github.io/telegram-shop-yookassa-bot/)** · [Код бота: aiogram и SQLite](https://github.com/DarkSoft010210/telegram-shop-yookassa-bot)

Оформите заказ на две упаковки кофе «Кения» и нажмите «Повторить отправку». В журнале останется **один заказ на 2 300 ₽**. Отмените его: сумма активных заказов станет нулевой, а в CSV сохранится строка со статусом `cancelled`.

Другие направления — [поддержка по базе знаний](https://github.com/DarkSoft010210/ai-rag-telegram-assistant), [Discord](https://github.com/DarkSoft010210/discord-community-moderation-bot), [сравнение цен](https://github.com/DarkSoft010210/price-monitor-automation), [автоматизация браузера](https://github.com/DarkSoft010210/browser-automation-playwright-kit), [лендинги](https://github.com/DarkSoft010210/turnkey-landing-mvp-starter), [учёт заявок](https://github.com/DarkSoft010210/telegram-lead-monitor-crm) и [резервные копии](https://github.com/DarkSoft010210/vps-docker-devops-toolkit).

## Предложения сервисов · Developer programs

[Предложить интеграцию](https://github.com/DarkSoft010210/DarkSoft010210/issues/new?template=developer-program.yml) · [Задать вопрос по демо](https://github.com/DarkSoft010210/DarkSoft010210/issues/new?template=demo-question.yml)

Интересны тестовые среды для API, облачные ресурсы для запуска примеров и проверка интерфейсов на разных устройствах. Укажите проект, ссылку на официальные условия, лимиты и доступность в России. Обсуждение публичное. Пожалуйста, не присылайте ключи и данные клиентов.

**English.** I build bots, web apps and data integrations. See how a [spreadsheet update affects a quote](https://github.com/DarkSoft010210/lighting-catalog-xlsx#english), how [five submissions produce two CRM drafts](https://github.com/DarkSoft010210/n8n-crm-sheets-sync-templates#english), or how [the shop handles a duplicate order submission](https://github.com/DarkSoft010210/telegram-shop-yookassa-bot#english). The browser demos use fictional data.

If you run a developer program, [suggest a concrete integration](https://github.com/DarkSoft010210/DarkSoft010210/issues/new?template=developer-program.yml) with a link to the official terms, supported regions and free quota. The thread is public.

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
