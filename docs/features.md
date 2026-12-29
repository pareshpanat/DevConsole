# Feature Overview

![DevConsole](https://img.shields.io/badge/DevConsole-Developer%20Toolkit-111827) ![Tools](https://img.shields.io/badge/Utilities-70-2563eb) ![Free](https://img.shields.io/badge/Pricing-Free-16a34a)

**Main URL:** https://www.devconsole.org
**Last updated:** December 29, 2026

## Home

- Search all tools, or paste a value (JWT, JSON, timestamp, date, color, UUID, cron, SQL, HTML, XML, URL, Base64 or cURL) and press Enter to open the matching tool
- Popular tools, recently used tools and favorites

## API Studio

https://www.devconsole.org/api-testing

- REST and GraphQL requests
- Authentication: Bearer, Basic or API key
- Query parameters, headers, cookies and several body types
- Environment variables with `{{NAME}}` placeholders
- Saved requests in collections
- Response tests (status, time, body, header, JSON field) and performance mode
- Import from Postman, cURL or OpenAPI; export as a Postman collection
- Code snippets in JavaScript, Node.js, Python, cURL, PHP, Java, Go, C# and Ruby
- Optional CORS proxy, **on by default**, public addresses only; `localhost` and private addresses go straight from your browser (see [Privacy](privacy.md))

## Mock Server

https://www.devconsole.org/mock-server

- Live mock REST APIs at `https://mock.devconsole.org/m/<id>`, free and with no sign-in
- Each route sets its method, path (with `:name` parts and `*`), status, headers, JSON or text body and delay
- Import OpenAPI 3, Swagger 2 or Postman collections; download a mock as OpenAPI JSON or a Postman collection
- Placeholders for path and query values, fake data and repeated lists
- An API docs page for each mock with Swagger UI (Try it out) and Redoc
- A secret edit link instead of an account; mocks are kept 1 to 30 days and answer 5,000 calls a day. Guide: [Mock Server](mock-server.md)

## Diagrams

https://www.devconsole.org/diagrams

- Shape sets for flowcharts, architecture, UML, ERD, BPMN with swimlanes, networks and cloud services
- Official AWS and Azure architecture icons built in, and your own SVG or PNG icons
- Seven templates, undo and redo, full screen
- Import Mermaid (flowchart, ER, class), SQL `CREATE TABLE` or draw.io
- Share by link, download SVG or PNG, or save a diagram file. Guide: [Diagrams](diagrams.md)

## MCP Server

https://www.devconsole.org/mcp-server

- An [MCP](https://modelcontextprotocol.io) server at `https://www.devconsole.org/mcp` that AI assistants and editors connect to, free and with no sign-in
- 13 tools: send API requests, create live mock APIs, draw diagrams, look up DNS, check a domain's email setup, meta tags, CORS and a URL's redirects and caching, and open API Studio, OAuth 2.0 tester, Regex Tester, JavaScript Playground and Diff Checker filled in
- Setup steps for Claude, Claude Code, VS Code, GitHub Copilot, Codex, ChatGPT, Cursor, Windsurf, Zed, Gemini CLI and Cline
- Reaches public addresses only. Guide: [MCP server](mcp-server.md)

## Coder AI

https://www.devconsole.org/coder-ai

- Chat for code, debugging and ideas, with starter prompts
- Conversation history with search: the 20 newest chats, each kept for 7 days after its last message
- Share a chat by an encrypted link that expires after 7 days, with a warning when the chat looks like it holds a secret
- Stop, retry, regenerate and edit messages
- Highlighted code blocks with a copy button
- Export a conversation as Markdown or JSON

## Database Query Builder

https://www.devconsole.org/tools/database-query-builder (it moved from `/query-builder`, which still redirects)

- Builders for SQL, MongoDB, Redis, Cassandra and Elasticsearch
- Highlighted output next to the form
- Export code in JavaScript, Python, PHP, Java or Go
- Query conversion, batch operations and CSV import

## One-Time Secrets

https://www.devconsole.org/one-time-secrets

- The secret is encrypted in your browser with AES-256-GCM before it is sent
- The decryption key is in the link's `#` part, so the server stores only ciphertext
- The recipient clicks to reveal it, so link previews do not use it up
- It is deleted after one view
- A built-in password generator

Send the **complete** link. Without the part after `#`, the secret cannot be decrypted.

## Text Compare and Docs

- **Smart Text and JSON Compare:** https://www.devconsole.org/dev-tools/compare
- **Documentation Tools:** https://www.devconsole.org/dev-tools/docs
  - OpenAPI / Swagger viewer
  - API documentation generator with Markdown and HTML download

## Blogs

https://www.devconsole.org/blogs

- Search and read posts
- Write posts in a Markdown editor with a toolbar, shortcuts, focus mode, and Write, Split or Preview views
- Drafts save automatically in your browser
- Each post has its own address and link preview
- Authors who verify their email get a badge next to their name

## Tool catalog (72 links)

For how each tool behaves and its limits, see the [tool reference](tools/README.md).

70 utilities plus Text Compare and Documentation Tools (listed above).

[Security](#security-11) · [Formatters](#formatters-5) · [Converters](#converters-13) · [Encoders](#encoders-3) · [Generators](#generators-6) · [Text Tools](#text-tools-6) · [Development](#development-12) · [Design](#design-5) · [Data Tools](#data-tools-6) · [Validators](#validators-3)

### Security (11)

| Tool | What it does |
|---|---|
| [AES Encryption](https://www.devconsole.org/tools/aes-encryption) | Encrypt and decrypt text with AES-256-GCM |
| [Basic Auth Generator](https://www.devconsole.org/tools/basic-auth-header-generator) | Generate Basic Auth headers |
| [Certificate Decoder](https://www.devconsole.org/tools/certificate-decoder) | Decode SSL/TLS certificates |
| [Certificate Generator](https://www.devconsole.org/tools/certificate-generator) | Make key pairs, self-signed certificates and signing requests |
| [Hash Generator](https://www.devconsole.org/tools/hash-generator) | Generate MD5, SHA-1, SHA-256, SHA-512 hashes |
| [JWT Decoder](https://www.devconsole.org/tools/jwt-decoder) | Decode and inspect JSON Web Tokens |
| [JWT Generator](https://www.devconsole.org/tools/jwt-generator) | Generate signed JSON Web Tokens |
| [OAuth 2.0 Tester](https://www.devconsole.org/tools/oauth-2-tester) | Test OAuth 2.0 flows, with PKCE and share links |
| [Password Generator](https://www.devconsole.org/tools/password-generator) | Generate secure random passwords |
| [Password Strength Meter](https://www.devconsole.org/tools/password-strength-checker) | Analyze password strength and security |
| [Text Redactor](https://www.devconsole.org/tools/text-redactor) | Mask emails, keys, tokens and PII in logs before sharing |

### Formatters (5)

| Tool | What it does |
|---|---|
| [GraphQL Formatter](https://www.devconsole.org/tools/graphql-formatter) | Format and minify GraphQL queries |
| [HTML Formatter](https://www.devconsole.org/tools/html-formatter) | Format, minify and preview HTML code |
| [JSON Formatter](https://www.devconsole.org/tools/json-formatter) | Format and validate JSON data |
| [SQL Formatter](https://www.devconsole.org/tools/sql-formatter) | Format and beautify SQL queries |
| [XML Formatter](https://www.devconsole.org/tools/xml-formatter) | Format and validate XML with tree view |

### Converters (13)

| Tool | What it does |
|---|---|
| [Binary/Text Converter](https://www.devconsole.org/tools/text-to-binary-converter) | Convert between Binary and Text |
| [Color Converter](https://www.devconsole.org/tools/color-converter) | Convert between HEX, RGB, HSL color formats |
| [CSV ↔ JSON Converter](https://www.devconsole.org/tools/csv-json-converter) | Convert between CSV and JSON formats |
| [cURL to Code](https://www.devconsole.org/tools/curl-to-code) | Turn a cURL command into Python, fetch, Axios, Go and other languages |
| [File Size Converter](https://www.devconsole.org/tools/file-size-converter) | Convert between bytes, KB, MB, GB, TB |
| [Hex/ASCII Converter](https://www.devconsole.org/tools/hex-to-ascii-converter) | Convert between Hex and ASCII |
| [Image Compressor](https://www.devconsole.org/tools/image-compressor) | Compress images with quality control |
| [Image to Base64](https://www.devconsole.org/tools/image-to-base64) | Convert images to Base64 strings |
| [JSON to Code](https://www.devconsole.org/tools/json-to-code) | Generate types from JSON in TypeScript, Go, Python, Zod and more |
| [Number Base Converter](https://www.devconsole.org/tools/number-base-converter) | Convert between decimal, binary, octal, hex |
| [SQL to MongoDB](https://www.devconsole.org/tools/sql-to-mongodb) | Convert SQL statements into MongoDB queries |
| [Timestamp Converter](https://www.devconsole.org/tools/unix-timestamp-converter) | Convert between timestamps and dates |
| [YAML Converter](https://www.devconsole.org/tools/yaml-json-converter) | Convert between YAML and JSON |

### Encoders (3)

| Tool | What it does |
|---|---|
| [Base64 Tool](https://www.devconsole.org/tools/base64-encoder-decoder) | Encode and decode Base64 strings |
| [HTML Entity Tool](https://www.devconsole.org/tools/html-entity-encoder) | Encode and decode HTML entities |
| [URL Tool](https://www.devconsole.org/tools/url-encoder-decoder) | Encode and decode URLs |

### Generators (6)

| Tool | What it does |
|---|---|
| [Email Template Generator](https://www.devconsole.org/tools/email-template-generator) | Create HTML email templates visually |
| [Lorem Ipsum Generator](https://www.devconsole.org/tools/lorem-ipsum-generator) | Generate placeholder text for designs |
| [Mock Data Generator](https://www.devconsole.org/tools/mock-data-generator) | Generate fake data for testing |
| [QR Code Generator](https://www.devconsole.org/tools/qr-code-generator) | Generate QR codes from text |
| [Slug Generator](https://www.devconsole.org/tools/slug-generator) | Generate URL-friendly slugs |
| [UUID Generator](https://www.devconsole.org/tools/uuid-generator) | Generate unique identifiers |

### Text Tools (6)

| Tool | What it does |
|---|---|
| [Case Converter](https://www.devconsole.org/tools/case-converter) | Convert text case formats |
| [Diff Viewer](https://www.devconsole.org/tools/diff-checker) | Compare text with side-by-side diff view |
| [Duplicate Remover](https://www.devconsole.org/tools/remove-duplicate-lines) | Remove duplicate lines from text |
| [Line Tools](https://www.devconsole.org/tools/sort-lines) | Sort, dedupe, clean, reverse, number lines and extract URLs or emails |
| [Markdown Editor](https://www.devconsole.org/tools/markdown-editor) | Edit Markdown with live preview |
| [Text Statistics](https://www.devconsole.org/tools/word-counter) | Analyze text and get detailed statistics |

### Development (12)

| Tool | What it does |
|---|---|
| [.gitignore Generator](https://www.devconsole.org/tools/gitignore-generator) | Generate .gitignore files for projects |
| [Code Minifier](https://www.devconsole.org/tools/code-minifier) | Minify HTML, CSS, and JavaScript |
| [Code Playground](https://www.devconsole.org/tools/javascript-playground) | JavaScript REPL with console output |
| [CORS Checker](https://www.devconsole.org/tools/cors-checker) | Check whether a browser may call your API, and which headers to add |
| [Cron Parser](https://www.devconsole.org/tools/cron-expression-parser) | Parse and explain cron expressions |
| [cURL Builder](https://www.devconsole.org/tools/curl-command-builder) | Build cURL commands easily |
| [DNS Lookup](https://www.devconsole.org/tools/dns-lookup) | Look up DNS records and reverse DNS |
| [HTTP Headers Analyzer](https://www.devconsole.org/tools/http-headers-analyzer) | Analyze and explain HTTP headers |
| [HTTP Status Codes](https://www.devconsole.org/tools/http-status-codes) | Every status code explained, with causes and fixes |
| [Meta Tag Checker](https://www.devconsole.org/tools/meta-tag-checker) | Check title, Open Graph and Twitter card tags and preview a shared link |
| [Regex Tester](https://www.devconsole.org/tools/regex-tester) | Test regular expressions |
| [URL Inspector](https://www.devconsole.org/tools/url-inspector) | Follow redirects and check headers, caching and compression |

### Design (5)

| Tool | What it does |
|---|---|
| [Border Radius Generator](https://www.devconsole.org/tools/border-radius-generator) | Set each corner visually and copy the CSS |
| [Box Shadow Generator](https://www.devconsole.org/tools/box-shadow-generator) | Layered CSS box-shadows with presets and live preview |
| [Color Palette Generator](https://www.devconsole.org/tools/color-palette-generator) | Shades, tints and harmonies, exported as CSS, Tailwind or JSON |
| [Contrast Checker](https://www.devconsole.org/tools/contrast-checker) | WCAG contrast ratio with AA/AAA checks and auto-fix |
| [CSS Gradient Generator](https://www.devconsole.org/tools/css-gradient-generator) | Build linear, radial and conic gradients with live CSS |

### Data Tools (6)

| Tool | What it does |
|---|---|
| [CSV/JSON/XML Converter](https://www.devconsole.org/tools/csv-json-xml-converter) | Convert between data formats with preview |
| [Data Cleaner](https://www.devconsole.org/tools/data-cleaner) | Clean and normalize data with various options |
| [Data Profiler](https://www.devconsole.org/tools/data-profiler) | Analyze and get statistics about datasets |
| [Data Table Generator](https://www.devconsole.org/tools/table-generator) | Generate tables in Markdown, HTML, or CSV |
| [Database Query Builder](https://www.devconsole.org/tools/database-query-builder) | Build SQL, MongoDB, Redis, Cassandra and Elasticsearch queries |
| [Schema Designer](https://www.devconsole.org/tools/database-schema-designer) | Design database schemas visually |

### Validators (3)

| Tool | What it does |
|---|---|
| [Email Domain Checker](https://www.devconsole.org/tools/email-domain-checker) | Check MX, SPF, DKIM, DMARC, MTA-STS and TLS reporting records |
| [Email Validator](https://www.devconsole.org/tools/email-validator) | Validate email addresses |
| [JSON Schema Validator](https://www.devconsole.org/tools/json-schema-validator) | Validate JSON against a schema, or generate one from sample JSON |

## Ecosystem apps

- **Security Scanner:** https://secscan.devconsole.org/
- **AI DevConsole:** https://ai.devconsole.org/
- **WebBuilder DevConsole:** https://builder.devconsole.org/
