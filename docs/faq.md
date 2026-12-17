# FAQ and troubleshooting

## General

**Is it free?** Yes, without sign-up.

**Does it work offline?** The pages load from the internet. Features that call a server need a connection.

**I had a bookmark like `?tab=api-testing`.** Old addresses redirect to the new pages, so bookmarks keep working.

**Where did the Query Builder tab go?** It is now one of the Data Tools, at https://www.devconsole.org/tools/database-query-builder. The old `/query-builder` address redirects there, and tab 5 is now MCP.

## My saved things

**My favorites or history disappeared.** They live in your browser's storage. Private windows, another browser or clearing site data start empty. Export what you want to keep.

**How do I move to another computer?** Export from Dev Tools (favorites and collections), Settings, the API Tester or Coder AI, and import or keep the files there.

## Tools

**The YAML converter rejects my file.** It doesn't support anchors, aliases, tags, several documents in one file, or plain values wrapped over several lines. The error gives the line number.

**CSV values come out as strings.** CSV has no types. Converting them would damage values such as postcodes with leading zeros.

**Text I encrypted earlier with the AES tool won't decrypt.** The tool now uses AES-256-GCM and its output starts with `aes1:`. Text produced by the earlier demonstration version isn't readable by it.

**A copy button does nothing.** The browser may be blocking clipboard access. Select the text and copy it by hand.

**My JavaScript loop froze the page.** Close the tab and reopen it; the playground has no time limit.

## MCP server

**My assistant doesn't use DevConsole.** Mention DevConsole in your request, or name the tool, such as `send_api_request` or `dns_lookup`. See [If the assistant doesn't use it](mcp-server.md#if-the-assistant-doesnt-use-it).

**It can't reach my local API.** The server only reaches public addresses. Ask for an API Tester link instead (`open_in_api_tester`); the API Tester sends requests to `localhost` from your browser.

## API Tester

See [the troubleshooting table](api-tester.md#troubleshooting).

## Still stuck?

Write to contact@devconsole.org with the page address, what you did, what you expected and what happened. Don't include passwords or keys.
