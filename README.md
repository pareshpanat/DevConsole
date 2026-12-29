# DevConsole

![Status](https://img.shields.io/badge/Status-Live-success) ![Tools](https://img.shields.io/badge/Utilities-70-2563eb) ![Site](https://img.shields.io/badge/Web-www.devconsole.org-0ea5e9)

DevConsole is a free developer workspace that runs in your browser: 70 utilities, an AI coding assistant, API Studio for testing APIs, a mock server for live mock APIs, a diagram editor, one-time secret sharing and an MCP server for AI assistants. No sign-up.

**Live app:** https://www.devconsole.org

## What do you want to do?

| I want to… | Start here | Guide |
|---|---|---|
| Format or check JSON, SQL, XML, HTML or GraphQL | [JSON Formatter](https://www.devconsole.org/tools/json-formatter) | [Formatters](docs/tools/formatters.md) |
| Read a JWT and check its signature | [JWT Decoder](https://www.devconsole.org/tools/jwt-decoder) | [Security tools](docs/tools/security.md) |
| Convert between JSON, CSV, YAML and XML | [JSON to CSV](https://www.devconsole.org/tools/json-to-csv) | [Converters](docs/tools/converters.md) |
| Call a REST or GraphQL API | [API Studio](https://www.devconsole.org/api-testing) | [API Studio](docs/api-tester.md) |
| Make a mock API my app can call | [Mock Server](https://www.devconsole.org/mock-server) | [Mock Server](docs/mock-server.md) |
| Draw a flowchart, architecture or database diagram | [Diagrams](https://www.devconsole.org/diagrams) | [Diagrams](docs/diagrams.md) |
| Send someone a password safely | [One-Time Secrets](https://www.devconsole.org/one-time-secrets) | [One-Time Secrets](docs/one-time-secrets.md) |
| Get help with code | [Coder AI](https://www.devconsole.org/coder-ai) | [Coder AI](docs/coder-ai.md) |
| Build a database query | [Query Builder](https://www.devconsole.org/tools/database-query-builder) | [Query Builder](docs/query-builder.md) |
| Check DNS, email records, CORS or redirects | [DNS Lookup](https://www.devconsole.org/tools/dns-lookup) | [Development tools](docs/tools/development.md) |
| Let my AI assistant call APIs and run checks | [MCP Server](https://www.devconsole.org/mcp-server) | [MCP server](docs/mcp-server.md) |
| Publish a technical post | [Blogs](https://www.devconsole.org/blogs) | [Blogs](docs/blogs.md) |

**Quick tip:** you don't have to pick a tool first. Paste a token, some JSON, a timestamp or a cURL command into the search box on the home page and press Enter. More in [Getting started](docs/getting-started.md).

## Documentation

- [Docs hub](docs/index.md): every guide in one place
- [Getting started](docs/getting-started.md)
- [Tool reference](docs/tools/README.md): all 70 utilities, how they behave and their limits
- [Mock Server](docs/mock-server.md): make a live mock API, import OpenAPI or Postman, placeholders and limits
- [Diagrams](docs/diagrams.md): shapes, AWS and Azure icons, import, share and download
- [MCP server](docs/mcp-server.md): connect an AI assistant and see what each tool sends
- [FAQ and troubleshooting](docs/faq.md)
- [Privacy and data](docs/privacy.md)

## Privacy in short

The utility tools (formatters, encoders, generators, converters and so on) process your input in your browser. Coder AI, API Studio, the OAuth tester, the OpenAPI viewer, DNS Lookup, the Email Domain Checker, the Meta Tag Checker, the CORS Checker, the URL Inspector, one-time secrets and blogs need the network. The Mock Server saves your mocks on DevConsole's mock server, where anyone with a mock's address can call it, so keep real data out of them. Diagrams and the icons you add to them stay in your browser. A Coder AI chat you share is encrypted in your browser and kept on DevConsole's Coder AI service for 7 days. API Studio's proxy is **on by default** and only reaches public addresses. The MCP server is separate from the site's tools and has its own privacy rules. Google Analytics runs only if you allow it. Details: [Privacy and data](docs/privacy.md).

## Related apps

- **Security Scanner:** https://secscan.devconsole.org/
- **AI DevConsole:** https://ai.devconsole.org/
- **WebBuilder DevConsole:** https://builder.devconsole.org/

## Contact

contact@devconsole.org, for questions, bug reports and requests to change or remove a blog post.
