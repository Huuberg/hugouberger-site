# hugouberger.com — CLAUDE.md

Сайт-хаб бренда HUU: главная «Gate Access Terminal», лендинги приложений `/apps/{navisign,mediup,timespender}`, `/webapps/`, `app-ads.txt` для AdMob. Статический HTML/CSS/JS, GitHub Pages (CNAME `hugouberger.com`), публикация — push в `main` (появляется через 1–2 мин; при проверке — Ctrl+F5).

Локальная папка у Hugo: `C:\Users\marsi\Desktop\HUUDEV\SITES\HU-Site\hugouberger-site`.

## Как работаем (для Claude Code и Claude Chat)

- **Общий список задач Hugo** (все проекты): база Notion «HUU — задачи» — https://app.notion.com/p/442a8bf637f481358f41f386954222bf (data source `collection://442a8bf6-37f4-8172-9136-000bdf460c74`; поля: Задача, Проект, Приоритет, Статус, Кто, Срок, Заметки). Закончил задачу — поставь «Готово»; появилась новая — добавь. Если у тебя нет доступа к Notion (MCP не подключён), отметь сделанное в `STATUS.md`, Claude Chat перенесёт.
- Этот файл и `STATUS.md` — единый источник правды. Начало сессии — прочитай `STATUS.md`; конец каждой задачи — обнови `STATUS.md` и закоммить вместе с правками.
- Общение по-русски; commit-сообщения по-английски (conventional commits).
- Push в `main` = публикация на живой сайт: перед этим показать Hugo результат (скриншоты десктоп/планшет/телефон) и получить «ок».
- Проверять страницы визуально на трёх ширинах: ~1280, ~800, ~390 px.

## Правила
- **Не вкладывать `<a>` в `<a>`.** Карточка приложения — `<div class="app-card">` с overlay-ссылкой `.card-link`, бейдж Play `.gplay` поверх (z-index 2).
- `apps/index.html` хранится с CRLF — сохранять CRLF.
- Package ID: NAVISIGN `com.navisign.app`, MEDIUP `com.huudev.mediup`, TIME SPENDER `com.timespender.time_spender`. Названия на сайте — заглавными: NAVISIGN, MEDIUP, TIME SPENDER.
- Цены PRO захардкожены в HTML — при изменении цен в Play Console править вручную.
- Бренд HUU: янтарный #F2B33D, тёмный #0F1218, точка #F3F0E8 (`assets/brand/huu-logo.svg`, исходник `HUUDEV/HUU MEDIA/TT/LOGO`). Старый жёлтый #EFE04A не использовать.
