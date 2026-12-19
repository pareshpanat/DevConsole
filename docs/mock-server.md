# Mock Server

https://www.devconsole.org/mock-server

Make a live mock REST API in a minute. Set what each route answers, or import an OpenAPI spec or Postman collection, and you get an address that your app, `curl`, a phone or a CI job can call. It's free and needs no account. [Docs hub](index.md)

- [Create a mock](#create-a-mock)
- [Paths](#paths)
- [Import an OpenAPI spec or Postman collection](#import-an-openapi-spec-or-postman-collection)
- [Placeholders](#placeholders)
- [API docs, Swagger UI and Redoc](#api-docs-swagger-ui-and-redoc)
- [Download as OpenAPI or Postman](#download-as-openapi-or-postman)
- [Edit or delete a mock](#edit-or-delete-a-mock)
- [How a mock answers](#how-a-mock-answers)
- [Limits](#limits)
- [Privacy](#privacy)
- [From your AI assistant](#from-your-ai-assistant)
- [Troubleshooting](#troubleshooting)

## Create a mock

1. Open https://www.devconsole.org/mock-server.
2. Give the mock a name if you like, and choose how long to keep it: 1, 3, 7, 14 or 30 days. It's 7 by default.
3. For each route, set the method, the path, the status code, the content type, any headers, the body and an optional delay. **Add route** adds another.
4. Press **Create mock**.

You get a base address such as `https://mock.devconsole.org/m/k3f9x2a7q1zp`, with each route's path after it:

```bash
curl https://mock.devconsole.org/m/k3f9x2a7q1zp/users/42
```

Each route also has an **Open in API Studio** button that opens the request in the [API Studio](api-tester.md).

You also get an **edit link**. Keep it somewhere safe, because it can't be shown again. See [Edit or delete a mock](#edit-or-delete-a-mock).

| Field | What you can set |
|---|---|
| Method | GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, or ANY to answer every method |
| Path | Starts with `/`, up to 200 characters. See [Paths](#paths) |
| Status | 200 to 599. A 3xx needs a `Location` header that points inside the same mock |
| Content type | `application/json`, `text/plain` or `text/csv`. HTML, XML and JavaScript aren't allowed |
| Headers | Up to 20 of your own, such as `X-Request-Id`. DevConsole sets `Content-Type`, `Set-Cookie`, CORS, caching and security headers itself, so those can't be changed |
| Body | JSON or text, up to 100 KB. It can use [placeholders](#placeholders) |
| Delay | 0 to 10,000 milliseconds before the answer, to test loading states and timeouts |

The **Full screen** button in the Mock Server bar at the top of the page gives the editor the whole window. Press Esc or the same button to go back.

## Paths

- A plain path such as `/users` matches only `/users`.
- A `:name` part matches any one segment. `/users/:id` answers `/users/42` and `/users/abc`.
- A path ending in `*` matches everything below it. `/files/*` answers `/files/a.txt` and `/files/2026/report.csv`.

A request that matches no route gets a 404 with a JSON list of the mock's routes, so a typo is easy to spot.

## Import an OpenAPI spec or Postman collection

Open **Import an OpenAPI spec or Postman collection**, then paste the file or choose it. These work:

- OpenAPI 3.0 and 3.1, and Swagger 2.0, as JSON or YAML
- Postman collections v2.0 and v2.1

Each path and method becomes a route. A route answers with the lowest 2xx response in the spec, using its example, or a sample built from its schema, and its response headers. A Postman request answers with its saved example response.

The file is read in your browser, up to 5 MB, and nothing is saved until you press **Create mock**. Anything the mock server can't serve, such as an XML or file response, is listed after the import so you can fix it.

## Placeholders

A body can change on every call. Placeholders go in double braces:

| Placeholder | Gives |
|---|---|
| `{{params.id}}` | The `:id` part of the path. For a `*` path, `{{params.*}}` is everything after it |
| `{{query.page}}` | The `page` value from the query string. `{{query.page\|1}}` gives 1 when it's missing |
| `{{name}}`, `{{firstName}}`, `{{lastName}}` | A fake full, first or last name |
| `{{email}}` | A fake address on example.com, example.org or example.net |
| `{{phone}}` | A fake phone number in the 555-0100 to 555-0199 range |
| `{{street}}`, `{{city}}`, `{{state}}`, `{{zip}}`, `{{address}}` | Parts of a fake US address, or the whole address |
| `{{company}}`, `{{word}}` | A company name, or one word |
| `{{uuid}}` | A random UUID |
| `{{number}}`, `{{number 1 50}}` | A whole number, 1 to 1000 or between the two numbers you give |
| `{{boolean}}` | `true` or `false` |
| `{{date}}`, `{{now}}` | A date in the past year, such as `2026-05-14`, or the current time in ISO 8601 |
| `{{repeat 10}}...{{/repeat}}` | The part between them 10 times, 0 to 100. `{{repeat query.limit\|10}}` repeats as many times as `?limit=` says |
| `{{index}}` | 1, 2, 3 and so on inside a repeat |

In a JSON body, a placeholder inside quotes is written as part of the string. One outside quotes becomes a JSON value, so numbers and `true` or `false` stay bare. Repeated JSON blocks are joined with commas. For example, this route on `GET /users/:id`:

```json
{"id": "{{params.id}}", "name": "{{name}}", "email": "{{email}}", "age": {{number 18 80}}}
```

answers `GET /users/42` with something like:

```json
{"id": "42", "name": "Maria Lopez", "email": "maria.lopez512@example.org", "age": 37}
```

And this body gives a list of users, five unless the call asks for another number with `?limit=`:

```json
[{{repeat query.limit|5}}{"id": {{index}}, "name": "{{name}}"}{{/repeat}}]
```

The page lists every placeholder, and the mock server checks them when you save, so a misspelled one is caught before anyone calls the mock.

## API docs, Swagger UI and Redoc

Once a mock is saved, **API docs** opens its docs page at `https://www.devconsole.org/mock-server/docs?id=<id>`. It has two views of the mock's OpenAPI file:

- **Swagger UI**, where **Try it out** sends real requests to the live mock and shows the answer.
- **Redoc**, a reference you can read and share.

The docs page is safe to share: it can't change the mock. The OpenAPI file itself is at `https://mock.devconsole.org/api/mocks/<id>/openapi.json`.

## Download as OpenAPI or Postman

On a saved mock, **OpenAPI JSON** downloads an OpenAPI 3 file, and **Postman collection** downloads a collection with each route's answer saved as an example. You can import either file again later to start a new mock, or open the collection in Postman or the [API Studio](api-tester.md).

The docs page and the downloads show the mock as it was last saved, so press **Save changes** first if you've edited it.

## Edit or delete a mock

There are no accounts. Instead, creating a mock gives you an edit link with a secret key after the `#`. Open it to change the routes, then press **Save changes**, and the new answers work at once on the same address. **Delete mock** removes it, and its address stops answering.

- Anyone with the edit link can change or delete the mock. Share the base address or the docs page instead.
- DevConsole keeps only a hash of the key, so a lost edit link can't be shown again. Make a new mock; the old one is deleted when it expires.
- How long a mock is kept is set when you create it and can't be changed later.

## How a mock answers

- Every answer has `Access-Control-Allow-Origin: *`, so a browser app on any site can call it without credentials. CORS preflight requests get a 204.
- Bodies are data only: JSON, plain text or CSV. The mock never sends HTML, cookies or redirects to other sites, and sends headers that stop browsers from running anything in an answer.
- Each route always gives the answer you set. A POST doesn't change what a later GET returns.

## Limits

| Limit | Value |
|---|---|
| Routes per mock | 50 |
| Body size | 100 KB per route, 1 MB per mock |
| Headers per route | 20 |
| Delay | Up to 10 seconds |
| How long a mock is kept | 1 to 30 days, 7 by default |
| Calls per mock | 5,000 a day. Then it answers 429 with a JSON body that says it resets at midnight UTC |
| Calls across all mocks | All mocks share a daily limit, so a very busy day can stop them a little earlier |
| New mocks | 20 a day from one address |
| Repeats | Up to 100 times each, 500 placeholders and 1 MB per answer |

Swagger UI's Try it out calls the mock itself, so each try counts toward its daily calls.

## Privacy

- **A mock is public.** The routes you enter, with their status codes, headers and bodies, are saved on DevConsole's mock server (mock.devconsole.org) until the mock expires. Anyone with its address can call it and read its answers. Don't put real customer data, passwords, API keys or tokens in a mock.
- **The edit key stays with you.** It's after the `#` in the edit link, and DevConsole keeps only its hash.
- **Imports and downloads stay in your browser.** An imported file is read in your browser, and only the routes you then save are sent. Downloads are made in your browser too.
- **A code, not your IP address.** To limit how many mocks one address creates each day, the mock server saves with each mock a code made from your IP address and that day's date. The IP address itself isn't saved.
- **The docs page.** Swagger UI and Redoc are served from devconsole.org and read the mock's OpenAPI file from mock.devconsole.org. Redoc's sidebar shows a small Redocly logo, which your browser loads from Redocly's server (cdn.redoc.ly).
- **Logs.** Cloudflare keeps the mock server's request logs for a few days so problems can be fixed. They can include the address called and your IP address, and only the site owner can see them.

More in [Privacy and data](privacy.md).

## From your AI assistant

The [MCP server](mcp-server.md) has a `create_mock_api` tool. Connect your assistant and ask, for example:

> Make me a DevConsole mock of GET /users and GET /users/:id with a few fake users, so my frontend can call it.

The assistant creates the mock from routes, or from an OpenAPI or Postman file, and gives you the base address, one address per route, the docs page and the edit link. The edit link is yours: your assistant is told to give it only to you. Mocks made this way follow the same rules and limits as the ones you make on the page.

## Troubleshooting

| Problem | Cause |
|---|---|
| 404 with a list of routes | No route matches the method and path. Check the method and the path, such as a missing `:name` part |
| 429 | The mock reached 5,000 calls today, or all mocks reached the shared daily limit. It resets at midnight UTC |
| The mock's address answers 404 for everything | The mock expired or was deleted |
| A placeholder is rejected when you save | It's misspelled or not in the list above. The message names it |
| A header is rejected | DevConsole sets that header itself, such as `Content-Type`, `Set-Cookie` or a CORS header |
| Imported routes are missing | The spec's answer was XML, a file or another type the mock can't serve. The import lists what it left out |
| I lost the edit link | It can't be shown again. Make a new mock |
