# FAQ and troubleshooting

## General

**Is it free?** Yes, without sign-up.

**Does it work offline?** The pages load from the internet. Features that call a server need a connection.

**I had a bookmark like `?tab=api-testing`.** Old addresses redirect to the new pages, so bookmarks keep working.

**Where did the Query Builder tab go?** It is now one of the Data Tools, at https://www.devconsole.org/tools/database-query-builder. The old `/query-builder` address redirects there. Tab 5 is now Mock Server, MCP is tab 6 and Diagrams is tab 7.

## My saved things

**My favorites or history disappeared.** They live in your browser's storage. Private windows, another browser or clearing site data start empty. Export what you want to keep.

**My older Coder AI chats are gone.** Coder AI keeps your 20 newest chats, each for 7 days after its last message. Export a chat to keep it longer.

**How do I move to another computer?** Export from Dev Tools (favorites and collections), Settings, API Studio or Coder AI, and import or keep the files there.

## Tools

**The YAML converter rejects my file.** It doesn't support anchors, aliases, tags, several documents in one file, or plain values wrapped over several lines. The error gives the line number.

**CSV values come out as strings.** CSV has no types. Converting them would damage values such as postcodes with leading zeros.

**Text I encrypted earlier with the AES tool won't decrypt.** The tool now uses AES-256-GCM and its output starts with `aes1:`. Text produced by the earlier demonstration version isn't readable by it.

**A copy button does nothing.** The browser may be blocking clipboard access. Select the text and copy it by hand.

**My JavaScript loop froze the page.** Close the tab and reopen it; the playground has no time limit.

## Mock Server

**Can a mock remember a POST?** No. Each route always gives the answer you set. Add a route for each answer you want to see.

**My mock answers 429.** It reached 5,000 calls today, or all mocks reached their shared daily limit. It resets at midnight UTC.

**I lost the edit link.** It can't be shown again, because DevConsole keeps only a hash of its key. Make a new mock; the old one is deleted when it expires.

**Can I keep a mock longer than 30 days?** No. Download it as OpenAPI JSON or a Postman collection and import it into a new mock when you need it again. More in [Mock Server](mock-server.md#troubleshooting).

## Diagrams

**Is my diagram uploaded?** No. It's drawn and saved in your browser.

**Can my team edit one diagram together?** Not at the same time. Share a link or a saved file, and each person works on their own copy.

**Where are the Google Cloud icons?** They aren't built in. Add the official files under **My icons**. More in [Diagrams](diagrams.md#your-own-icons).

## MCP server

**My assistant doesn't use DevConsole.** Mention DevConsole in your request, or name the tool, such as `send_api_request` or `dns_lookup`. See [If the assistant doesn't use it](mcp-server.md#if-the-assistant-doesnt-use-it).

**It can't reach my local API.** The server only reaches public addresses. Ask for an API Studio link instead (`open_in_api_tester`); API Studio sends requests to `localhost` from your browser.

## API Studio

See [the troubleshooting table](api-tester.md#troubleshooting).

## Still stuck?

Write to contact@devconsole.org with the page address, what you did, what you expected and what happened. Don't include passwords or keys.
