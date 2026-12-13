# DevConsole

![Status](https://img.shields.io/badge/Status-Live-success) ![Tools](https://img.shields.io/badge/Utilities-58-2563eb) ![Site](https://img.shields.io/badge/Web-www.devconsole.org-0ea5e9)

DevConsole is a free, browser-based developer workspace: 58 utilities, an AI coding assistant, an API tester, a database query builder and one-time secret sharing. No sign-up needed.

**Live app:** https://www.devconsole.org

## Highlights

- **58 utilities** in 10 categories, including design tools for CSS, color and contrast
- **Paste to detect:** paste a JWT, JSON, timestamp, SQL or cURL command on the home page and open the right tool with it filled in
- **API Tester** for REST and GraphQL, with authentication, environment variables, tests, performance mode and code snippets
- **Coder AI** chat for coding help, with conversation history and export
- **Query Builder** for SQL, MongoDB, Redis, Cassandra and Elasticsearch
- **One-Time Secrets**, encrypted in your browser and deleted after one view
- **Docs tools:** OpenAPI viewer and API documentation generator
- **Blogs** with a Markdown post editor and live preview

## Documentation

- [Docs Hub](docs/index.md)
- [Feature Overview](docs/features.md)
- [Menus and Navigation](docs/menus-and-navigation.md)

## Privacy

The utility tools (formatters, encoders, generators, converters and so on) process your input in your browser. Some features need the network:

| Feature | What leaves your browser |
|---|---|
| One-Time Secrets | Only the encrypted secret. The key stays in the link's `#` part, which browsers do not send to servers |
| Coder AI | Your prompts, which go to an AI service |
| API Tester | Your request, which goes to the target API. **The CORS proxy is on by default**, so requests, including any credentials in them, pass through DevConsole's proxy. Turn it off to send them directly |
| OpenAPI Viewer and OAuth 2.0 Tester | Requests you make from them go to the endpoints you enter |
| Blogs | Posts and the author details you publish are public |
| Analytics | Google Analytics counts page views and sets cookies. A content blocker turns it off |

Favorites, collections, saved API requests, settings and blog drafts are stored in your own browser.

The app's own summary: https://www.devconsole.org/about#privacy

## Ecosystem

- **Security Scanner:** https://secscan.devconsole.org/
- **AI DevConsole:** https://ai.devconsole.org/
- **WebBuilder DevConsole:** https://builder.devconsole.org/

## Contact

contact@devconsole.org
