# Getting started

Open https://www.devconsole.org. There is nothing to install and no account to create.

## Paste to detect

The search box on the home page recognises what you paste. Press Enter and the matching tool opens with your input already filled in.

| Paste | Opens |
|---|---|
| A JWT (`eyJ…`) | JWT Decoder |
| JSON | JSON Formatter |
| A Unix timestamp or date | Timestamp Converter |
| A cron expression | Cron Parser |
| SQL, XML or a URL | The matching formatter or URL tool |
| A cURL command | API Studio |

You can also just type a tool's name.

## Finding your way

- The tabs across the top are separate pages, so you can bookmark them and use Back and Forward.
- Every utility has its own address, such as `https://www.devconsole.org/tools/regex-tester`. Send that link to a colleague to open the same tool.
- [Dev Tools](https://www.devconsole.org/dev-tools) lists all utilities with search and category filters.

## Favorites and collections

On the Dev Tools page, the star on a card marks a favorite. Favorites come first in the list and appear on the home page next to your recently used tools. **Collections** lets you group tools, for example per project: name a collection, then add tools to it with **Add a tool**, and open them from the Quick Access panel. **Export** saves favorites and collections to a file, and **Import** adds that file's favorites and collections to the ones you have. A file that isn't a Dev Tools export is refused and changes nothing.

## Where your data is kept

Favorites, saved API requests, environment variables, your diagram and the icons you add to it, Coder AI history, settings and blog drafts are stored in your browser. That means:

- they don't follow you to another computer or browser;
- clearing site data deletes them;
- use the export options (Settings, Dev Tools, API Studio, Coder AI) or a diagram's **Save** button to keep a copy;
- Coder AI keeps only your 20 newest chats, each for 7 days after its last message.

## Share links

Many tools have a Share button that copies a link with your input and settings, for example the Regex Tester, JavaScript Playground, Diff Checker, JSON Formatter, OAuth 2.0 tester and [Diagrams](diagrams.md). They go after the `#` in the address, so opening the link sends them to no server, DevConsole's included, but anyone with the link can read them. Check a link for tokens and passwords before you send it. OAuth 2.0 tester links never include the client secret, password, codes or tokens.

Coder AI's Share button works differently: it saves an encrypted copy of the chat on DevConsole's Coder AI service for 7 days, and the key stays after the `#`. See [Sharing a chat](coder-ai.md#sharing-a-chat).

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `?` | Show shortcuts |
| Ctrl/Cmd + K | Open the command palette |
| Ctrl/Cmd + 1 … 9 | Open the tabs from Home to Blogs |

Some browsers keep Ctrl/Cmd + number for switching browser tabs.

## Common tasks

**Debug an API response.** Paste it into the [JSON Formatter](https://www.devconsole.org/tools/json-formatter). Use the JSONPath view to pull out fields, and the TypeScript view to generate types.

**A login token isn't accepted.** Paste it into the [JWT Decoder](https://www.devconsole.org/tools/jwt-decoder) and check the `exp`, `aud` and `iss` claims. Then verify the signature with the secret or public key.

**Share a log without leaking secrets.** Run it through the [Text Redactor](https://www.devconsole.org/tools/text-redactor) first, and read the result before sending it.

**Get a spreadsheet out of JSON.** Use [JSON to CSV](https://www.devconsole.org/tools/json-to-csv).

**Check when a certificate expires.** Paste the PEM block into the [Certificate Decoder](https://www.devconsole.org/tools/certificate-decoder).
