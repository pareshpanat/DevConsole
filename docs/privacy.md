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
| Visit count | One visit per browser session is counted, and a few details of the visit are saved. See below |

## Visit count

DevConsole counts visits to show how many people use the site. For each visitor it also keeps one record per day,
so the site owner can see where visitors come from and which browsers to support.

**What the record holds:**

- A visitor code made by hashing the IP address together with the browser details and the date. The IP address
  itself is not saved, and the code changes every day, so visits on different days can't be linked
- Which DevConsole site sent the visit, and the time of the first and last visit that day
- Continent, country, region and city, worked out by Cloudflare. No exact location or postal code
- Browser and operating system, device type and preferred language
- The network provider, whether the visit looks like it came from a bot or a cloud server, and which Cloudflare
  data center handled it

**Do Not Track and Global Privacy Control:** if your browser sends either signal, the visit is still added to the
total, but no record is saved.

No cookies are set for this. Only the site owner can see these records.

## Stored in your browser

Favorites, collections, recently used tools, saved API requests and environment variables, Coder AI history, settings and blog drafts. Clearing the site's data removes them.

Anything saved there can be read by someone else using the same browser profile. Don't keep production credentials in environment variables on a shared computer.

## Removing your data

For blog posts and author details, write to contact@devconsole.org.
