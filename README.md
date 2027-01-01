# Kosmodrom plugin for Kimi Code

Connects Kimi Code to [Kosmodrom](https://www.kosmodrom.ai/en/), a task tracker for product teams, through the Kosmodrom MCP server. The agent can read and update projects, features, tasks and bugs, work with team chats, worklogs and agent memory, and read the code of product repositories connected to Kosmodrom - on behalf of the signed-in user and within their existing permissions.

## Servers

| Server | Address | Sign-in |
| --- | --- | --- |
| `kosmodrom` | `https://mcp.kosmodrom.ai` | OAuth (default, no token required) |
| `kosmodrom-token` | `https://mcp-pat.kosmodrom.ai` | Personal access token in the `KOSMODROM_TOKEN` environment variable (disabled by default) |

A personal token is issued in your Kosmodrom profile under **AI agents**. Tokens have the `read` scope and, optionally, `write`; a token can be revoked in the profile at any time.

## Install

Install the plugin from GitHub and reload (or open a new session):

```sh
/plugins install https://github.com/Kosmodrom-ai/plugin-kimi-code
/reload
/plugins info kosmodrom
```

Then connect the `kosmodrom` server and sign in to Kosmodrom via OAuth (no token is required). On Windows, if the auto-opened browser tab shows `invalid_request` (missing `client_id` / `redirect_uri`), open the full URL printed in the terminal instead.

To use a personal access token instead:
1. Set the `KOSMODROM_TOKEN` environment variable.
2. Enable the `kosmodrom-token` server in `/plugins`.
3. Run `/reload` (or open a new session).

## What the agent gets

- Tools to search and read tasks, features and products, create and update them, move tasks through their stages, read and write chat messages, and read code of connected product repositories.
- Workspace conventions and team notes delivered by the server in session and product context.

Deleting data and releasing versions happen only at the user's explicit request.

## Other Kosmodrom plugins

- [Grok Build (formerly Cursor)](https://github.com/Kosmodrom-ai/plugin-cursor)
- [VS Code & GitHub Copilot CLI](https://github.com/Kosmodrom-ai/plugin-vscode)
- [Claude Code](https://github.com/Kosmodrom-ai/plugin-claude-code)
- [Google Antigravity](https://github.com/Kosmodrom-ai/plugin-antigravity)
- [ChatGPT and Codex](https://github.com/Kosmodrom-ai/plugin-chatgpt)

## License

[MIT](LICENSE)

---

## Кратко по-русски

Плагин Космодрома для Kimi Code (`kimi.plugin.json` в корне репозитория). Установка из GitHub:

```sh
/plugins install https://github.com/Kosmodrom-ai/plugin-kimi-code
/reload
/plugins info kosmodrom
```

Для входа через OAuth подключите сервер `kosmodrom` (`https://mcp.kosmodrom.ai`), токен не нужен. На Windows, если автоматически открытая вкладка показывает `invalid_request`, откройте полную ссылку из терминала вручную. Для входа по персональному токену задайте переменную окружения `KOSMODROM_TOKEN` (токен из профиля Космодрома, вкладка «AI Агенты»), включите сервер `kosmodrom-token` (`https://mcp-pat.kosmodrom.ai`) в `/plugins` и выполните `/reload`. По умолчанию `kosmodrom-token` выключен и не мешает OAuth.
