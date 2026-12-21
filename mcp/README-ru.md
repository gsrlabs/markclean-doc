# MarkClean MCP

MarkClean предоставляет удалённый сервер [Model Context Protocol (MCP)](https://modelcontextprotocol.io/). Он позволяет AI-ассистентам и кодинг-агентам загружать веб-страницы и конвертировать их в чистый Markdown.

## Параметры подключения

| Параметр | Значение |
|----------|----------|
| MCP-эндпоинт | `https://markclean.online/api/mcp` |
| Транспорт | Streamable HTTP |
| Аутентификация | API-ключ |
| Заголовок аутентификации | `Authorization: Bearer YOUR_API_KEY` |
| Инструмент | `convert_url_to_markdown` |

MCP-сервер использует тот же сервис конвертации MarkClean, кредиты, кэширование и лимиты, что и REST API.

## Доступный инструмент

### `convert_url_to_markdown`

Загружает веб-страницу и конвертирует её в чистый Markdown, оптимизированный для AI-агентов.

| Параметр | Тип | Обязательный | По умолчанию | Описание |
|----------|-----|:------------:|:------------:|----------|
| `url` | string | Да | — | URL веб-страницы для конвертации |
| `include_title` | boolean | Нет | `true` | Добавить заголовок страницы как H1 |
| `include_frontmatter` | boolean | Нет | `true` | Добавить YAML frontmatter с метаданными |
| `strip_images` | boolean | Нет | `true` | Удалить изображения из результата |
| `strip_links` | boolean | Нет | `false` | Удалить ссылки, сохранив их текст |
| `include_toc` | boolean | Нет | `false` | Сгенерировать оглавление |
| `no_filter` | boolean | Нет | `false` | Отключить фильтрацию основного контента |

Инструмент возвращает конвертированный Markdown как MCP text content.

## Аутентификация

Каждый MCP-запрос должен содержать действительный API-ключ MarkClean.

```
Authorization: Bearer YOUR_API_KEY
```

Также сервер принимает:

```
X-API-Key: YOUR_API_KEY
```

Создайте API-ключ в аккаунте MarkClean:

1. Откройте [MarkClean](https://markclean.online/).
2. Перейдите в раздел **API Keys**.
3. Создайте новый ключ.
4. Скопируйте и надёжно сохраните его.

> **Важно:** API-ключи показываются только один раз. Не коммитьте ключи в Git-репозитории и не публикуйте их.

## Руководства по настройке клиентов

- [DeepSeek Harness](deepseek-harness.md)
- [Claude Desktop](claude-desktop.md)
- [Cursor](cursor.md)
- [OpenCode](opencode.md)

## REST API vs MCP

Используйте REST API (`/api/convert`), когда нужна прямая HTTP-интеграция из вашего приложения.

Используйте MCP, когда AI-ассистент или кодинг-агент должен автоматически обнаруживать и вызывать инструменты MarkClean.

| Возможность | REST API | MCP |
|---|---|---|
| Прямая HTTP-интеграция | ✅ | ❌ |
| Автоматическое обнаружение инструментов AI-агентами | ❌ | ✅ |
| Валидация по JSON Schema | ❌ | ✅ |
| Пакетная обработка из скриптов | ✅ | ❌ |
| Интеграция с AI кодинг-ассистентами | ❌ | ✅ |

## Безопасность

MarkClean проверяет целевые URL перед загрузкой страниц. Запросы к localhost, приватным, link-local и unspecified IP-адресам блокируются для снижения SSRF-рисков.

- Все MCP-запросы требуют действительный API-ключ (как и REST API)
- Кредиты списываются так же, как при использовании `/api/convert`
- Кэширование работает: повторные конвертации того же URL не требуют списания кредитов

## Ссылки

- [MarkClean](https://markclean.online/)
- [Документация MarkClean API](../markclean-api-ru.md)
- [Model Context Protocol](https://modelcontextprotocol.io/)