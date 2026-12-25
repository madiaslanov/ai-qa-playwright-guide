[Оглавление](../autonomous-exploratory-qa-guide.md) · [← Как пользоваться](03-kak-polzovatsya.md) · [Playwright CLI →](05-playwright-cli.md)

# Playwright MCP

Playwright MCP — сервер, через который агент управляет браузером. Он отдаёт страницу как accessibility snapshot: роли, имена элементов и ссылки вида `e5`. Агент читает snapshot и передаёт ссылку в следующее действие. Скриншот для клика не обязателен. Источник: [Playwright MCP](https://playwright.dev/mcp/introduction).

Протокол, через который клиент подключает такой сервер: [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro).

## Когда брать MCP

Берите MCP, если агент должен долго исследовать интерфейс, помнить состояние сессии и раз за разом читать структуру страницы. Так Microsoft описывает сильную сторону MCP по сравнению с CLI: [MCP и CLI](https://playwright.dev/docs/getting-started-mcp).

## Как агент работает со страницей

1. Вызывает инструмент, например `browser_navigate` или `browser_click`.
2. Получает snapshot.
3. Выбирает элемент по `ref`.
4. После действия получает обновлённый snapshot.

На большой странице дешевле искать текст через `browser_find`, чем каждый раз читать всё дерево. Список инструментов: [введение в MCP](https://playwright.dev/mcp/introduction).

Для обычной QA-сессии чаще всего нужны:

| Инструмент | Зачем |
| --- | --- |
| `browser_navigate` | Открыть URL |
| `browser_snapshot`, `browser_find` | Прочитать страницу и найти элемент |
| `browser_click`, `browser_type`, `browser_fill_form` | Пройти форму и кнопки |
| `browser_wait_for` | Не принять медленную загрузку за отсутствие элемента |
| `browser_take_screenshot` | Сохранить доказательство |
| `browser_console_messages` | Увидеть ошибки консоли |
| `browser_network_requests` | Увидеть неуспешный запрос |

Дополнительные группы инструментов включаются флагом `--caps`: проверки, сеть, storage, tracing, клики по координатам. См. [Capabilities](https://playwright.dev/mcp/capabilities).

## Ограничения

Snapshot — это дерево доступности, а не картинка. Когда важны вёрстка, обрезанный текст, наложение, canvas или график, Playwright советует снимать snapshot вместе со скриншотом. См. [Snapshots](https://playwright.dev/mcp/snapshots).

MCP не знает бизнес-правил приложения, пока их не передали в промпте. Он также не заменяет обычные автотесты: найденный сценарий потом лучше закрепить в [Playwright Test](https://playwright.dev/docs/intro).

Агент с доступом к браузеру может сделать всё, что может эта учётная запись. Поэтому сессию запускают на тестовых данных.

---

[Оглавление](../autonomous-exploratory-qa-guide.md) · [← Как пользоваться](03-kak-polzovatsya.md) · [Playwright CLI →](05-playwright-cli.md)
