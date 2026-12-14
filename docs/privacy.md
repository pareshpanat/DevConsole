# Privacy and data

The full statement is on the site: https://www.devconsole.org/about#privacy

## Stays in your browser

The utility tools (formatters, encoders, generators, converters, validators and so on) and Text Compare process your input on your device.

## Leaves your browser

| Feature | What is sent |
|---|---|
| One-Time Secrets | Only the encrypted secret. The key stays in the link's `#` part |
| Coder AI | Your prompts, to an AI service |
| API Tester | Your request, to the target API. **With the proxy on (the default)** it passes through DevConsole, including credentials |
| OpenAPI viewer, OAuth 2.0 tester | The requests you make, to the endpoints you enter |
| Blogs | Posts and author details you publish are public |
| Page analytics | Google Analytics counts page views and sets cookies. A content blocker turns it off |
| Visit count | One visit per browser session is counted, with a random visitor ID kept in your browser. Clearing site data removes it. See below |

## Visit count

DevConsole counts visits to show how many people use the site. On your first visit it saves a random visitor ID in
your browser and sends it with each visit, so returning visitors can be told apart from new ones across days. The ID
holds nothing about you, and clearing DevConsole's site data removes it. If your browser doesn't keep the ID, a code
made from your IP address and browser is used instead, which changes every day. The IP address itself is never
saved, and no cookies are set for this.

For each visitor there is one record a day, holding:

- Which DevConsole site was visited, and the time of the first and last visit that day
- Rough location from Cloudflare: continent, country, region and city, never an exact location or postal code
- Browser, operating system, device type and preferred language
- The network provider, whether the visit looks like a bot, and which Cloudflare data center handled it

Only the site owner can see these records. If your browser sends Do Not Track or Global Privacy Control, no ID is
made and no record is saved, though the visit still adds to the total.

## Stored in your browser

Favorites, collections, recently used tools, the visit count's visitor ID, saved API requests and environment variables, Coder AI history, settings and blog drafts. Clearing the site's data removes them.

Anything saved there can be read by someone else using the same browser profile. Don't keep production credentials in environment variables on a shared computer.

## Removing your data

For blog posts and author details, write to contact@devconsole.org.
