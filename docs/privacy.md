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

## Stored in your browser

Favorites, collections, recently used tools, saved API requests and environment variables, Coder AI history, settings and blog drafts. Clearing the site's data removes them.

Anything saved there can be read by someone else using the same browser profile. Don't keep production credentials in environment variables on a shared computer.

## Removing your data

For blog posts and author details, write to contact@devconsole.org.
