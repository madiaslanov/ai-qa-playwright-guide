[Оглавление](../autonomous-exploratory-qa-guide.md) · [← Playwright MCP](04-playwright-mcp.md) · [Что проверять →](06-chto-proveryat.md)

# Playwright CLI

Playwright CLI (`playwright-cli`) — командная оболочка для того же браузерного движка. Агент не вызывает MCP-инструменты, а выполняет команды в терминале. Ответ короткий: статус страницы и snapshot со ссылками на элементы. Источник: [Playwright CLI](https://playwright.dev/agent-cli/introduction).

## Когда брать CLI

Берите CLI, если агент уже работает в терминале, рядом лежит большой код и важно не тратить контекст на схемы инструментов. Microsoft прямо пишет, что CLI удобнее coding agents, а MCP — длинному исследованию интерфейса. См. [сравнение](https://playwright.dev/docs/getting-started-cli) и [README Playwright MCP](https://github.com/microsoft/playwright-mcp).

Для QA это полезно так:

- можно быстро открыть страницу и снять snapshot;
- можно повторить один и тот же шаг руками, если агент ошибся;
- можно держать несколько сессий с разными именами.

## Базовые команды

Полный список: [Command Reference](https://playwright.dev/agent-cli/capabilities). Для первой сессии достаточно этих:

```bash
playwright-cli open https://demo.playwright.dev/todomvc/ --headed
playwright-cli snapshot
playwright-cli find "What needs to be done?"
playwright-cli fill e5 "Buy groceries" --submit
playwright-cli screenshot
playwright-cli console
playwright-cli requests
playwright-cli close
```

Ссылки вроде `e5` берутся из последнего snapshot. После действия snapshot обновляется, старые ссылки могут стать недействительными. Этот цикл описан в [Quick Start](https://playwright.dev/agent-cli/quick-start).

## Сессии

По умолчанию браузер живёт в рамках сессии CLI. Несколько независимых браузеров открываются по имени:

```bash
playwright-cli -s=user-a open https://example.com --headed
playwright-cli -s=user-b open https://example.com --headed
playwright-cli list
```

Так можно сравнить две роли, не смешивая cookies. См. раздел Sessions в [документации для coding agents](https://playwright.dev/docs/getting-started-cli).

Состояние входа можно сохранить и загрузить:

```bash
playwright-cli state-save auth.json
playwright-cli state-load auth.json
```

## Как просить агента пользоваться CLI

```text
Проверь страницу https://demo.playwright.dev/todomvc/ через playwright-cli.
Сначала выполни playwright-cli --help.
Открой страницу с --headed, сними snapshot, добавь одну задачу и проверь, что она появилась в списке.
Сохрани скриншот.
В отчёте перечисли команды и что изменилось на странице.
```

Если skill установлен, агент может опереться на него. Если нет, достаточно `--help`. Оба варианта описаны в [установке CLI](https://playwright.dev/agent-cli/installation).

## Ограничения

CLI не делает тестирование сам. Он только даёт агенту руки в браузере. Цель, запреты и формат отчёта по-прежнему задаёт человек.

Как и MCP, CLI видит в основном accessibility tree. Визуальные дефекты нужно подтверждать скриншотом. Когда важна картинка страницы, snapshot дополняют скриншотом. См. [Snapshots](https://playwright.dev/mcp/snapshots).

---

[Оглавление](../autonomous-exploratory-qa-guide.md) · [← Playwright MCP](04-playwright-mcp.md) · [Что проверять →](06-chto-proveryat.md)
