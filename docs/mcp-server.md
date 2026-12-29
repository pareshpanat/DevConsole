# MCP server

https://www.devconsole.org/mcp-server

DevConsole has an [MCP](https://modelcontextprotocol.io) server that AI assistants and code editors can connect to. Once it's connected, your assistant can send API requests and read the responses, create live mock APIs, look up DNS records, check a domain's email setup, a page's meta tags, an API's CORS headers and a URL's redirects and caching, and hand you links that open API Studio, OAuth 2.0 tester, Regex Tester, JavaScript Playground, Diff Checker or the diagram editor with everything filled in.

It's free and needs no account or API key. [Docs hub](index.md)

- [Address](#address)
- [Connect your assistant](#connect-your-assistant)
- [The 13 tools](#the-13-tools)
- [What to expect](#what-to-expect)
- [What each tool sends](#what-each-tool-sends)
- [Things to ask](#things-to-ask)
- [If the assistant doesn't use it](#if-the-assistant-doesnt-use-it)
- [For site operators](#for-site-operators)

## Address

```text
https://www.devconsole.org/mcp
```

The server uses the Streamable HTTP transport (sometimes called just HTTP) and needs no sign-in. It doesn't offer the older SSE transport.

## Connect your assistant

The steps below follow each product's own documentation as of December 2026. Every example names the server `devconsole`. The [MCP server page](https://www.devconsole.org/mcp-server) has the same steps with copy buttons.

### Claude

On claude.ai or in the Claude desktop app, open Customize, then Connectors, and choose Add custom connector.

Name it DevConsole, paste the address below as the server URL, and choose No sign-in if you're asked how to authenticate. Then select Add.

Server URL:

```text
https://www.devconsole.org/mcp
```

The Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds it under Organization settings, then Connectors, and members connect from Customize, then Connectors.

### Claude Code

Run this in a terminal. Add --scope user to use it in every project, or --scope project to share it with your team through .mcp.json.

Command:

```bash
claude mcp add --transport http devconsole https://www.devconsole.org/mcp
```

### VS Code

For GitHub Copilot in agent mode. Open the Command Palette, run MCP: Add Server, choose HTTP, paste the address and name it devconsole.

Or add the server to .mcp.json at the root of your workspace:

`.mcp.json`:

```json
{
  "mcpServers": {
    "devconsole": {
      "type": "http",
      "url": "https://www.devconsole.org/mcp"
    }
  }
}
```

Older VS Code releases read .vscode/mcp.json instead, where the top-level key is servers rather than mcpServers.

### Copilot in other IDEs

For GitHub Copilot in JetBrains IDEs, Visual Studio, Eclipse and Xcode. Open Copilot Chat in Agent mode and select the tools icon to add or configure MCP servers. That opens mcp.json, or in Visual Studio a form where you choose HTTP and paste the address.

Add this entry and save:

`mcp.json`:

```json
{
  "servers": {
    "devconsole": {
      "type": "http",
      "url": "https://www.devconsole.org/mcp"
    }
  }
}
```

### Copilot CLI

Run this in a terminal, or type /mcp add inside Copilot CLI, choose HTTP and paste the address.

Command:

```bash
copilot mcp add --transport http devconsole https://www.devconsole.org/mcp
```

### Copilot coding agent

On GitHub, open your repository's Settings, then Copilot, then MCP servers. Paste this under MCP configuration and select Save MCP configuration.

MCP configuration:

```json
{
  "mcpServers": {
    "devconsole": {
      "type": "http",
      "url": "https://www.devconsole.org/mcp",
      "tools": [
        "send_api_request",
        "open_in_api_tester",
        "dns_lookup",
        "check_email_domain",
        "check_meta_tags",
        "check_cors",
        "inspect_url",
        "open_in_oauth_tester",
        "open_in_regex_tester",
        "open_in_javascript_playground",
        "open_in_diff_checker",
        "open_in_diagram_editor",
        "create_mock_api"
      ]
    }
  }
}
```

The coding agent works on its own in a pull request. It can send requests to public APIs to check its work, and put API Studio links in its comments, though no one opens those while it works.

### Codex

Run this in a terminal. The Codex CLI, the Codex IDE extension and the ChatGPT desktop app share the same MCP settings, so one step covers all three.

Command:

```bash
codex mcp add devconsole --url https://www.devconsole.org/mcp
```

Or add this to ~/.codex/config.toml:

```toml
[mcp_servers.devconsole]
url = "https://www.devconsole.org/mcp"
```

### ChatGPT

On chatgpt.com, open Plugins, select the plus button and choose Add custom MCP server. Your plan and workspace settings decide whether this option appears.

Name it DevConsole, paste the address as the Server URL, choose No authentication, accept the warning and select Create as a plugin. Then install the plugin so you can use it in chats.

Server URL:

```text
https://www.devconsole.org/mcp
```

### Cursor

Add this to .cursor/mcp.json in your project, or to ~/.cursor/mcp.json for every project:

`mcp.json`:

```json
{
  "mcpServers": {
    "devconsole": {
      "url": "https://www.devconsole.org/mcp"
    }
  }
}
```

### Windsurf

In Cascade, open the MCP settings and choose to open the MCP config file (mcp_config.json). Add this entry, save, and refresh the server list:

`mcp_config.json`:

```json
{
  "mcpServers": {
    "devconsole": {
      "serverUrl": "https://www.devconsole.org/mcp"
    }
  }
}
```

### Zed

Open your Zed settings.json and add this under context_servers:

`settings.json`:

```json
{
  "context_servers": {
    "devconsole": {
      "url": "https://www.devconsole.org/mcp"
    }
  }
}
```

### Gemini CLI

Run this in a terminal. Add --scope user to use it in every project.

Command:

```bash
gemini mcp add --transport http devconsole https://www.devconsole.org/mcp
```

Or add this to .gemini/settings.json:

```json
{
  "mcpServers": {
    "devconsole": {
      "httpUrl": "https://www.devconsole.org/mcp"
    }
  }
}
```

### Cline

In the Cline panel, select the MCP Servers icon and open Remote Servers. Enter devconsole as the name, paste the address, set the transport to Streamable HTTP and select Add Server.

Or add this in Configure MCP Servers:

`cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "devconsole": {
      "type": "streamableHttp",
      "url": "https://www.devconsole.org/mcp"
    }
  }
}
```

Set type to streamableHttp. Without it, Cline uses the older SSE transport, which this server doesn't offer.

### Other clients

Any MCP client that connects to remote servers works. Use the address below, choose the Streamable HTTP transport (sometimes called just HTTP), and choose no authentication.

If your client only runs local servers, the open-source mcp-remote bridge connects it. It needs Node.js and runs on your computer:

Server URL:

```text
https://www.devconsole.org/mcp
```

Local bridge (mcpServers entry):

```json
{
  "mcpServers": {
    "devconsole": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://www.devconsole.org/mcp"
      ]
    }
  }
}
```
## The 13 tools

| Tool | What it does | Sends a request from DevConsole's server? |
|---|---|---|
| `send_api_request` | Sends an HTTP request to a public address and returns the status, headers, time taken and body, so your assistant can check an endpoint or work out why a call fails. | Yes, the whole request |
| `open_in_api_tester` | Gives you a link that opens the [API Studio](api-tester.md) with the method, URL, headers, query parameters and body filled in. You check it and press Send. Use it for APIs on `localhost` or your own network. | No |
| `dns_lookup` | Looks up a domain's DNS records, or the reverse DNS of an IP address. Same as [DNS Lookup](tools/development.md#dns-lookup). | Only the domain, to Cloudflare's public DNS resolver |
| `check_email_domain` | Checks a domain's MX, SPF, DKIM, DMARC, MTA-STS and TLS reporting records and says what to fix when mail bounces or lands in spam. Same as the [Email Domain Checker](tools/validators.md#email-domain-checker-mx-spf-dkim-dmarc). | Only the domain, to Cloudflare's public DNS resolver |
| `check_meta_tags` | Fetches a page and checks its title, description, canonical, robots, Open Graph and Twitter card tags, and that `og:image` loads. Same as the [Meta Tag Checker](tools/development.md#meta-tag-checker-open-graph-twitter-card). | Yes, GET or HEAD only, no cookies |
| `check_cors` | Sends the preflight a browser would and says whether a page on your origin may call the API, with the Access-Control headers to add. Same as the [CORS Checker](tools/development.md#cors-checker). | Yes, OPTIONS and GET or HEAD only, header names but never their values |
| `inspect_url` | Follows a URL's redirects and reports each hop, the response headers, caching, compression and timing, with a link to [SecScan](https://secscan.devconsole.org/) for security headers. Same as the [URL Inspector](tools/development.md#url-inspector-redirects-headers-caching). | Yes, GET or HEAD only |
| `create_mock_api` | Creates a live mock API on the [Mock Server](mock-server.md) from a list of routes, or from an OpenAPI 3, Swagger 2 or Postman v2.1 file, and gives you its base address, one address per route, its API docs page and an edit link that's for you only. | Saves the mock on DevConsole's mock server |
| `open_in_oauth_tester` | Gives you a link to the [OAuth 2.0 tester](tools/security.md#oauth-20-tester) with your provider's endpoints, client ID, scope and PKCE filled in. | No |
| `open_in_regex_tester` | Gives you a link to the [Regex Tester](tools/development.md#regex-tester) with a pattern, flags, test text and replacement filled in. | No |
| `open_in_javascript_playground` | Gives you a link to the [JavaScript Playground](tools/development.md#javascript-playground) with code filled in. | No |
| `open_in_diff_checker` | Gives you a link to the [Diff Checker](tools/text-tools.md#diff-checker) with two versions of a text side by side. | No |
| `open_in_diagram_editor` | Gives you a link that opens the [diagram editor](diagrams.md) with a Mermaid flowchart, ER or class diagram, or SQL `CREATE TABLE` statements, drawn and ready to edit. | No |

Two tools can change something: `send_api_request`, because it can send POST, PUT, PATCH and DELETE requests, and `create_mock_api`, because it saves a mock. The other eleven only read or make links.

## What to expect

- **Your assistant gets the response.** With `send_api_request`, bodies longer than 30,000 characters are cut off, binary bodies such as images aren't shown, and `Set-Cookie` values are hidden.
- **Public addresses only.** `send_api_request`, `check_meta_tags`, `check_cors` and `inspect_url` check every address before sending, and check every redirect again. A private or local address, or a public one that redirects to one, is refused. For an API on `localhost` or a home or office network, your assistant gives you an API Studio link instead, and API Studio sends the request from your browser.
- **Requests are really sent.** A POST, PUT, PATCH or DELETE through `send_api_request` changes data on the API, just as if you sent it yourself. If your assistant asks before it uses a tool, check the method and address first.
- **Secrets in links stay blank.** API Studio links leave out the values of the Authorization, Proxy-Authorization, Cookie, X-API-Key and X-Auth-Token headers; you fill them in on the Headers or Auth tab. `open_in_oauth_tester` never takes a client secret, password or token: you type those on the page.
- **Limits.** URLs can be up to 2,048 characters, bodies up to 100 KB, and headers and query parameters up to 50 each. `send_api_request` waits up to 20 seconds for an answer and follows up to 5 redirects. `inspect_url` follows up to 10. Some chat apps cut long links short, so for a big body copy the whole link.
- **Cloudflare's own headers.** DevConsole runs on Cloudflare, which adds `cf-ray` and `cf-cache-status` and sets `Server: cloudflare` on every request DevConsole's server sends. `send_api_request` and `inspect_url` leave those out for sites that aren't on Cloudflare, and say so, so the headers you see are the site's own. The site's real `Server` header can't be seen in that case.
- **DNS answers from 1.1.1.1.** `dns_lookup` and `check_email_domain` ask Cloudflare's public DNS resolver, so they see what most of the internet sees, not your local network's DNS. They only read records. DKIM keys with an empty key are reported as revoked, apart from active ones, and one wildcard record that answers every selector is reported as one record.
- **Mock APIs are saved and public.** `create_mock_api` keeps the mock on DevConsole's mock server for 7 days, or up to 30 if your assistant asks, and anyone with its address can call it. Don't let your assistant put real customer data, passwords or keys in one. Bodies are JSON or plain text, never HTML, up to 100 KB each, with up to 50 routes and 5,000 calls a day per mock, and one address can create 20 mocks a day. A spec can be up to 200,000 characters.
- **The edit link is yours.** The mock's edit link has its key after the `#`, so only someone with the link can change or delete the mock, and it can't be shown again. Your assistant is told to give it only to you. Keep it out of code, commits and shared chats; share the base address or the docs page instead. The tool can't change a mock after creating it: open the edit link for that.
- **Regex and code run in your browser.** The link tools run nothing on the server: the regex is matched and the code runs in your browser, and code only runs when you press Run. A link carries what your assistant put in it, so check it before you share it.

## What each tool sends

The tools on the site run in your browser. The MCP server is different: your assistant sends it what it builds.

- `send_api_request`: the whole request, headers such as Authorization and the body included, passes through DevConsole's server on its way to the API, and the response passes back through it. The API sees the request coming from DevConsole's server, not from you.
- `open_in_api_tester`, `open_in_oauth_tester`, `open_in_regex_tester`, `open_in_javascript_playground`, `open_in_diff_checker` and `open_in_diagram_editor`: the server only turns the input into a link and sends nothing. For a diagram it first reads the text to check that it can be drawn, and keeps nothing. The input goes after the `#` in the link, so opening it sends nothing to any server.
- `dns_lookup` and `check_email_domain`: the server sends only the domain name to Cloudflare's public DNS resolver.
- `create_mock_api`: the routes your assistant sends, with their headers and bodies, are saved on DevConsole's mock server until the mock expires, and anyone with its address can call it. An OpenAPI or Postman file is turned into routes on DevConsole's server and isn't kept. To limit how many mocks one address creates each day, the mock server saves a code made from your IP address and the date, never the address itself. See [Mock Server privacy](mock-server.md#privacy).
- `check_meta_tags`, `check_cors` and `inspect_url`: the server fetches the address your assistant names, without cookies or credentials. `check_cors` sends header names but never their values, and `inspect_url` leaves `Set-Cookie` values out.

Apart from the mock that `create_mock_api` saves, requests and responses are handled in memory, and DevConsole doesn't store or log them. See also [Privacy and data](privacy.md).

## Things to ask

| Ask your assistant | What you get |
|---|---|
| Use DevConsole to call https://api.github.com/repos/vercel/next.js and tell me how many stars it has. | Your assistant sends the GET from DevConsole's server, reads the JSON that comes back and answers from it. |
| POST {"name": "Ada"} to https://api.example.com/users with DevConsole and tell me why it fails. | The status, headers and body of the response, so your assistant can explain the error and suggest a fix. |
| My API runs on http://localhost:3000. Give me a DevConsole link for GET /health. | A link, because DevConsole's server can't reach your computer. It opens API Studio, which sends the request from your browser. |
| Use DevConsole to check why mail from example.com lands in spam. | Your assistant checks the domain's MX, SPF, DMARC and DKIM records and tells you which one to fix, with the record to publish. |
| Did my DNS change go live? Look up the A and CNAME records of www.example.com with DevConsole. | The records Cloudflare's public resolver returns right now, with their TTLs, and a link to the same lookup on DevConsole. |
| Why does my blog post show no picture when I share it? Check https://example.com/blog/launch with DevConsole. | Your assistant reads the page's Open Graph and Twitter card tags, checks that og:image loads and says which tag to add or fix, with a link to a preview. |
| My app on https://app.example.com gets a CORS error calling PUT https://api.example.com/v1/profile with an Authorization header. Check it with DevConsole. | Your assistant sends the preflight the browser would, says which Access-Control header is missing and gives you the exact headers to add. |
| Why is http://example.com slow to load the first time? Use DevConsole to check its redirects and caching. | Your assistant follows every redirect, shows each hop with its status and time, checks the caching and compression headers and links to SecScan for a security check. |
| Make me a DevConsole mock of GET /users and GET /users/:id with a few fake users, so my frontend can call it. | A live mock with both routes, fake names and emails that change on each call, its API docs page and an edit link for you. |
| Here's my openapi.yaml. Turn it into a DevConsole mock API. | A mock with one route per operation, answering with the spec's examples, and a note of anything it couldn't serve. |
| Set up DevConsole's OAuth tester for Google sign-in with my client ID 123.apps.googleusercontent.com and redirect https://localhost:3000/callback. | A link to the OAuth 2.0 tester with Google's endpoints and PKCE filled in. You sign in, paste back the redirect and get the tokens in your browser. |
| Write a regex for US ZIP codes and open it in DevConsole's Regex Tester with a few test lines. | A link to the Regex Tester with the pattern, flags and your test lines filled in, the matches highlighted and the pattern explained token by token. |
| Show me your fix next to my original in DevConsole's Diff Checker. | A link to the Diff Checker with both versions side by side and every added, removed and changed line marked. |
| Give me that debounce function as a DevConsole Playground link so I can run it. | A link to the JavaScript Playground with the code filled in. It runs in a sandbox in your browser when you press Run. |
| Draw a DevConsole diagram of a web app that calls an API, which reads a database. | A link that opens the diagram in the editor, where you can move and rename shapes and download it. |
| Turn this cURL command into a DevConsole API Studio link: curl -H "Accept: application/json" https://api.github.com/repos/vercel/next.js | The same request in API Studio, with the header and URL split into their own fields. |
| Give me a GET for https://api.example.com/orders with status=open and limit=20 as query parameters. | A link with each query parameter on its own row, ready to change before you send. |
| Use {{BASE_URL}}/health so I can run it against my staging environment. | A link that keeps the {{BASE_URL}} variable, which API Studio fills in from your environment variables. |
## If the assistant doesn't use it

Mention DevConsole in your request, or name the tool: `send_api_request` to get the response, `open_in_api_tester` to get a link, `dns_lookup` or `check_email_domain` for a domain, `check_meta_tags` for a link preview, `check_cors` for a CORS error, `inspect_url` for redirects or caching, `open_in_oauth_tester` for an OAuth sign-in, `create_mock_api` for a mock API, `open_in_diagram_editor` for a diagram, or `open_in_regex_tester`, `open_in_javascript_playground` or `open_in_diff_checker` for a link to that tool. Some apps also ask you to allow a tool the first time it runs.

## For site operators

- **Turning `send_api_request` off:** set the environment variable `MCP_SEND_API_REQUEST` to `off` in the Cloudflare Pages project (Settings, then Variables and Secrets) and redeploy. The other twelve tools keep working.
- **Turning `create_mock_api` off:** set `MCP_CREATE_MOCK` to `off` the same way. The Mock Server page keeps working.
- **Rate limit:** `/mcp`, `/api/meta-tags`, `/api/cors-check` and `/api/url-inspect` are meant to share one Cloudflare WAF rate limiting rule with API Studio proxy (`/api/cors-proxy` and `/api/proxy-pass`). The steps are in `CLOUDFLARE-PAGES-SETUP.md` in the app's repository. The same rule can also cover the mock server at `mock.devconsole.org`, which `create_mock_api` calls; that file shows how.
