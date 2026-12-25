[Оглавление](../autonomous-exploratory-qa-guide.md) · [← Проблемы и как их решать](01-problemy.md) · [Как пользоваться →](03-kak-polzovatsya.md)

# Установка и настройка

Нужны Node.js 20 или новее и агент, который умеет вызывать инструменты или выполнять команды. Официальные требования: [установка Playwright MCP](https://playwright.dev/mcp/installation), [установка Playwright CLI](https://playwright.dev/agent-cli/installation).

Проверка Node.js:

```bash
node --version
```

Если Node.js нет, его ставят с [nodejs.org](https://nodejs.org/).

## Что выбрать

| Задача | Инструмент | Почему |
| --- | --- | --- |
| Долгое исследование страницы, агент ходит по интерфейсу и рассуждает о структуре | Playwright MCP | Microsoft рекомендует MCP для exploratory automation и длинных автономных сессий. [Источник](https://playwright.dev/mcp/introduction) |
| Агент уже работает в терминале и параллельно читает код | Playwright CLI | Команды короче, схемы инструментов не занимают контекст. [Источник](https://playwright.dev/docs/getting-started-cli) |

Для первой QA-сессии достаточно одного из двух. Имеет смысл поставить оба и сравнить на одном и том же демо.

## Playwright MCP

Сервер не ставят отдельно «в систему» как обычную программу. Его подключают в клиент агента. Стандартная конфигурация из [документации](https://playwright.dev/mcp/installation):

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Куда именно вставить этот блок, зависит от клиента. Готовые команды есть в [инструкции по клиентам](https://playwright.dev/docs/getting-started-mcp):

- VS Code: `code --add-mcp '{"name":"playwright","command":"npx","args":["@playwright/mcp@latest"]}'`
- Claude Code: `claude mcp add playwright npx @playwright/mcp@latest`
- Cursor: Settings → MCP → Add new MCP Server, команда `npx @playwright/mcp@latest`

Пакет: [@playwright/mcp](https://www.npmjs.com/package/@playwright/mcp). Исходники: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp).

Браузер скачивается при первом запуске. По умолчанию окно видно, чтобы можно было смотреть сессию. Режим без окна включается флагом `--headless`. См. [конфигурацию](https://playwright.dev/mcp/configuration/options).

Полезные флаги для тестирования, из [README проекта](https://github.com/microsoft/playwright-mcp):

```text
--isolated              отдельный профиль в памяти
--storage-state auth.json   заранее сохранённый вход
--caps=testing,devtools проверки, trace и видео
--output-dir artifacts  куда складывать файлы
```

Пароль в промпт не кладут. Вход сохраняют отдельно и подставляют через storage state.

## Playwright CLI

Глобальная установка из [официальной инструкции](https://playwright.dev/agent-cli/installation):

```bash
npm install -g @playwright/cli@latest
playwright-cli --help
```

Если в проекте уже есть Playwright 1.59 или новее:

```bash
npx playwright cli --help
```

Подготовка рабочей папки и браузера:

```bash
playwright-cli install
playwright-cli install-browser
```

Для агентов вроде Claude Code или GitHub Copilot можно поставить skill:

```bash
playwright-cli install --skills
```

Skill не обязателен. Агенту можно просто сказать пользоваться `playwright-cli` и смотреть `playwright-cli --help`. См. [coding agents](https://playwright.dev/docs/getting-started-cli).

CLI по умолчанию запускает браузер без видимого окна. Чтобы смотреть сессию:

```bash
playwright-cli open https://demo.playwright.dev/todomvc/ --headed
```

## Проверка, что установка живая

Попросите агента:

```text
Открой https://demo.playwright.dev/todomvc и добавь задачу "Buy groceries".
```

Если агент открыл страницу, добавил задачу и вернул состояние списка, инструмент подключён. Этот пример взят из [первого запуска MCP](https://playwright.dev/mcp/installation) и [быстрого старта CLI](https://playwright.dev/agent-cli/quick-start).

Если страница не открылась, сначала проверьте Node.js, доступ агента к инструментам или терминалу и повторный запуск клиента. Не начинайте тестирование приложения, пока демо не проходит.

---

[Оглавление](../autonomous-exploratory-qa-guide.md) · [← Проблемы и как их решать](01-problemy.md) · [Как пользоваться →](03-kak-polzovatsya.md)
