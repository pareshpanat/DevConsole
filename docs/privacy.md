# Privacy and data

The full statement is on the site: https://www.devconsole.org/about#privacy

## Stays in your browser

The utility tools (formatters, encoders, generators, converters, validators and so on) and Text Compare process your input on your device. So do [Diagrams](diagrams.md#privacy): the canvas, imports, images and your own icons stay in your browser, and a share link holds the diagram after the `#`.

## Leaves your browser

| Feature | What is sent |
|---|---|
| One-Time Secrets | Only the encrypted secret. The key stays in the link's `#` part |
| Coder AI | Your prompts, to an AI service. A chat you **share** is encrypted in your browser, and only the encrypted text is kept on DevConsole's Coder AI service (genai.devconsole.org) for 7 days. The key stays in the link's `#` part. A code made from your IP address limits how many chats one address shares a day; the address itself isn't saved. Details: [Sharing a chat](coder-ai.md#sharing-a-chat) |
| API Studio | Your request, to the target API. **With the proxy on (the default)** it passes through DevConsole, including credentials. The proxy only reaches public addresses; requests to `localhost` and private addresses go straight from your browser |
| OpenAPI viewer, OAuth 2.0 tester | The requests you make, to the endpoints you enter. OAuth tester share links never include the client secret, password, codes or tokens |
| DNS Lookup, Email Domain Checker | The domain you enter, straight from your browser to Cloudflare's public DNS resolver (1.1.1.1). DevConsole's server isn't involved |
| Meta Tag Checker, CORS Checker, URL Inspector | The address you enter, to DevConsole's server, which fetches it for you. Public addresses only, no cookies or credentials, and only GET, HEAD and the OPTIONS preflight. The CORS Checker sends header names, never their values. Nothing is stored or logged |
| Mock Server | The routes you save, with their headers and bodies, are kept on DevConsole's mock server until the mock expires, and anyone with its address can call it. Imports and downloads stay in your browser. The edit key stays in the link's `#` part, and only its hash is kept. A code made from your IP address and the date limits how many mocks one address creates; the address itself isn't saved. Details: [Mock Server privacy](mock-server.md#privacy) |
| Blogs | Posts, your name, photo and LinkedIn link are public. An email address, if you give one, is used to verify it and to tell you about your post, and isn't shown |
| Page analytics | Nothing unless you allow it. If you do, Google Analytics counts page views and sets cookies; it never receives what you type into a tool. Change your choice with **Cookie settings** at the bottom of any page |
| Footer badges | The badge images load from the sites they belong to, which receive your IP address and browser details, as with any image |
| Visit count | One visit per browser session is counted, with a random visitor ID kept in your browser. Clearing site data removes it. See below |

## MCP server

The [MCP server](mcp-server.md) is separate from the tools on the site, so the table above doesn't apply to it. When you connect an AI assistant, the assistant sends the server what it builds. `send_api_request` sends the whole request, headers such as Authorization and the body included, from DevConsole's server to the API, and passes the response back. `create_mock_api` saves the mock your assistant describes on DevConsole's mock server, as the Mock Server page does, and an OpenAPI or Postman file it sends is read on the server and not kept. The other tools send only a domain to the DNS resolver, fetch a public page or API without cookies or credentials, or turn their input into a link without sending anything. Apart from the mock, requests and responses are handled in memory and aren't stored or logged. Details: [What each tool sends](mcp-server.md#what-each-tool-sends).

## Visit count

DevConsole counts visits to show how many people use the site. On your first visit it saves a random visitor ID in
your browser and sends it with each visit, so returning visitors can be told apart from new ones across days. The ID
holds nothing about you, and clearing DevConsole's site data removes it. If your browser doesn't keep the ID, a code
made from your IP address and browser is used instead, which changes every day. The IP address itself is never
saved, and no cookies are set for this.

For each visitor there is one record a day, holding:

- The first page you opened that day, the page that linked you there and any utm campaign tags (nothing else after a `?` or `#`)
- Which DevConsole site was visited, and the time of the first and last visit that day
- Rough location from Cloudflare: continent, country, region and city, never an exact location or postal code
- Browser, operating system, device type and preferred language
- The network provider, whether the visit looks like a bot, and which Cloudflare data center handled it

Only the site owner can see these records. If your browser sends Do Not Track or Global Privacy Control, no ID is
made and no record is saved, though the visit still adds to the total.

## Stored in your browser

Favorites, collections, recently used tools, the visit count's visitor ID, saved API requests and environment variables, your diagram and the icons you add to it, your analytics choice, Coder AI history (the 20 newest chats, each for 7 days after its last message), settings and blog drafts. Clearing the site's data removes them.

Anything saved there can be read by someone else using the same browser profile. Don't keep production credentials in environment variables on a shared computer.

## Removing your data

For blog posts and author details, write to contact@devconsole.org.
