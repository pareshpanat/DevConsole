# Menus and Navigation

![Navigation](https://img.shields.io/badge/Navigation-8%20Primary%20Tabs-blue)

## Main tabs

| # | Tab | Link | Shortcut |
|---|---|---|---|
| 1 | Home | `/` | Ctrl/Cmd + 1 |
| 2 | Dev Tools | `/dev-tools` | Ctrl/Cmd + 2 |
| 3 | Coder AI | `/coder-ai` | Ctrl/Cmd + 3 |
| 4 | API Studio | `/api-testing` | Ctrl/Cmd + 4 |
| 5 | Mock Server | `/mock-server` | Ctrl/Cmd + 5 |
| 6 | MCP | `/mcp-server` | Ctrl/Cmd + 6 |
| 7 | Secrets | `/one-time-secrets` | Ctrl/Cmd + 7 |
| 8 | Blogs | `/blogs` | Ctrl/Cmd + 8 |

Some browsers reserve Ctrl/Cmd + number for switching browser tabs.

## Dev Tools subtabs

1. Utilities (`/dev-tools`)
2. Text Compare (`/dev-tools/compare`)
3. Docs (`/dev-tools/docs`)

Every utility has its own page at `/tools/<name>`, for example https://www.devconsole.org/tools/jwt-decoder. Common conversions have one too, such as https://www.devconsole.org/tools/json-to-csv.

Older addresses such as `?tab=api-testing` redirect to the new pages. The Query Builder used to be tab 5 at `/query-builder`; it is now a Data Tools page at https://www.devconsole.org/tools/database-query-builder, and the old address redirects there.

## Finding tools

- Search or paste on the home page
- Command palette: Ctrl/Cmd + K, from any page
- In Utilities: search, filter by category, mark favorites, organize collections, and export or import them

## Header

- Keyboard shortcuts (desktop; press `?`)
- Full screen: hides the header and footer so the page has the whole window. Press Esc or the button in the top right corner to leave it. Coder AI and API Studio have their own Full screen button in their toolbar.
- About
- Settings: theme, editor font size, animations, and export, import or clear your data
- Apps menu
- Light and dark theme toggle

## Apps menu

- **Security Scanner:** https://secscan.devconsole.org/
- **AI DevConsole:** https://ai.devconsole.org/
- **WebBuilder DevConsole:** https://builder.devconsole.org/

## Other pages

- About and Privacy: https://www.devconsole.org/about
- Writing guidelines: https://www.devconsole.org/writing-guidelines
- A mock's API docs: `/mock-server/docs?id=<id>` (from the API docs button on a saved mock)
- A mock itself: `https://mock.devconsole.org/m/<id>/<path>`
- A blog post: `/blog/<name-of-the-post>`
- Viewing a one-time secret: `/secret` (opened from the link you receive)

## Footer

About, Writing guidelines, MCP server, Privacy and Contact (contact@devconsole.org).
