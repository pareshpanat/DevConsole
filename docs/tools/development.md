# Development

[All tools](README.md) · [Docs hub](../index.md)

- [Regex Tester](#regex-tester)
- [Cron Expression Parser](#cron-expression-parser)
- [cURL Command Builder](#curl-command-builder)
- [Code Minifier for JavaScript, CSS and HTML](#code-minifier-for-javascript-css-and-html)
- [HTTP Status Codes](#http-status-codes)
- [HTTP Headers Analyzer](#http-headers-analyzer)
- [DNS Lookup](#dns-lookup)
- [Meta Tag Checker (Open Graph, Twitter Card)](#meta-tag-checker-open-graph-twitter-card)
- [CORS Checker](#cors-checker)
- [URL Inspector (Redirects, Headers, Caching)](#url-inspector-redirects-headers-caching)
- [JavaScript Playground](#javascript-playground)
- [.gitignore Generator](#gitignore-generator)

## Regex Tester

Test regular expressions with live highlighting, capture groups, replacement preview and a plain English explanation.

**Open it:** https://www.devconsole.org/tools/regex-tester

The engine is your browser's JavaScript one, with the flags `g`, `i`, `m`, `s` and `u`. Most syntax is shared with other languages, but features such as possessive quantifiers or `\A` anchors from PCRE are not available. A library of common patterns, such as email, UUID or IPv4, gives you a starting point. The first 1,000 matches are shown.

**Share:** the Share button copies a link with the pattern, flags, test text and replacement. They go after the `#` in the address, so opening the link sends them to no server, but anyone you give it to can read them.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `open_in_regex_tester` gives you a link to this page with its pattern and test text filled in. Nothing is matched on the server.

**Why does my pattern only match once?** Without the global flag `g`, matching stops at the first result.

**Why is my browser freezing on a pattern?** Nested quantifiers such as `(a+)+$` can take exponential time on input that almost matches. Rewrite the pattern so each character can be matched only one way.

## Cron Expression Parser

Translate a cron expression into plain English and see the next five times it will run.

**Open it:** https://www.devconsole.org/tools/cron-expression-parser

The parser also accepts month and day names, `7` for Sunday, shortcuts such as `@daily` and `@weekly`, and a sixth leading field for seconds as used by some libraries. Invalid values are reported with the field they are in. Next runs are calculated in your computer's time zone.

**What happens if I set both day of month and day of week?** Cron runs when either one matches. `0 0 13 * 5` runs on the 13th of each month and also on every Friday.

**Which time zone does my server use?** Usually the server's own, and many hosted schedulers use UTC. Check before relying on the hour.

## cURL Command Builder

Build a curl command from a method, URL, headers and body, correctly quoted for the shell.

**Open it:** https://www.devconsole.org/tools/curl-command-builder

Every value is wrapped in single quotes, so `$`, `!` and backticks are not expanded, and an apostrophe inside your data is escaped properly. The quoting is for bash, zsh and similar shells. Windows Command Prompt quotes differently; use Git Bash or WSL there.

**Does this send the request?** No. It only writes the command. To send requests from the browser, use the API testing tab of DevConsole.

**How do I see the response headers?** Add `-i` to include them in the output, or `-v` to see the whole exchange.

## Code Minifier for JavaScript, CSS and HTML

Remove comments and spare whitespace from JavaScript, CSS or HTML without altering strings or behaviour.

**Open it:** https://www.devconsole.org/tools/code-minifier

This is a cautious minifier. In JavaScript it keeps strings, template literals and regular expressions exactly, and keeps a line break wherever removing it could change the meaning through automatic semicolon insertion. It does not rename variables or rewrite expressions. For a production web app, the minifier built into your bundler will get files smaller.

**Will minified code still work?** It should behave the same, since only comments and whitespace are removed. Test it anyway, as you would after any build step.

**Is compression not enough?** Gzip or Brotli on your server matters more. Minifying first still helps a little on top.

## HTTP Status Codes

Every HTTP status code from 1xx to 5xx explained, with common causes and fixes for errors such as 404, 429 and 503.

**Open it:** https://www.devconsole.org/tools/http-status-codes

The codes people run into most come with their usual causes and what to do about them. Type a code, a class such as `5xx` or a word such as `timeout` in the box to jump to the right entry. Every code has its own link, such as `/tools/http-status-codes#429`, and the API Tester links each response's status here.

**What is the difference between 401 and 403?** 401 means the server doesn't know who you are: the credentials are missing, wrong or expired, and sending valid ones may work. 403 means it knows, or doesn't care, and still says no, so logging in again won't help.

**Why does my request show status 0?** Status 0 isn't an HTTP code. A browser reports it when it got no response it is allowed to read: the request was blocked by CORS, cancelled, refused as mixed content, or failed at the network level before any reply arrived.

**Which status codes is it safe to retry?** 408, 429, 502, 503 and 504 are usually temporary, so retrying after a pause, with exponential backoff and the `Retry-After` header when it is sent, is reasonable. Retrying any other 4xx sends the same broken request again, and retrying a POST can create something twice unless the API supports idempotency keys.

## HTTP Headers Analyzer

Paste HTTP headers to see what each one does, which security headers are present and what gives away your stack.

**Open it:** https://www.devconsole.org/tools/http-headers-analyzer

The analysis is about which headers appear. It does not grade their values, so a very permissive policy is still shown as present, and it does not tell you which ones are missing.

**Which security headers should I add first?** HSTS and `X-Content-Type-Options: nosniff` are safe for almost any HTTPS site. A content security policy gives the most protection and needs testing.

**Can it fetch the headers for me?** No. It reads what you paste, so nothing is requested from your site. To check an API's CORS headers from its live answer, use the CORS Checker, and to see any URL's live headers, redirects and caching, use the URL Inspector.

## DNS Lookup

Look up a domain's DNS records (A, AAAA, CNAME, MX, TXT, NS, SOA, CAA, SRV) or an IP address's reverse DNS, with TTLs and DNSSEC status.

**Open it:** https://www.devconsole.org/tools/dns-lookup

Answers come from Cloudflare's public resolver (1.1.1.1) over HTTPS, so you see what most of the internet sees right now, not what your own computer has cached. Each record shows its TTL, the time resolvers may keep it before asking again, and a badge shows when the answer was validated with DNSSEC. An alias is shown with the record it points to, so you can follow a `CNAME` chain to the final address.

The page's address updates with each lookup, so you can copy it to share or to repeat the same lookup later.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `dns_lookup` runs the same lookup and returns the records to your assistant.

**Why don't I see the change I just made?** Resolvers keep a record until its TTL runs out, so a change can take that long to show everywhere. Lower the TTL a day before a planned change. A new record that shows here but not on your computer is usually still cached by your own resolver or browser.

**What does NXDOMAIN mean?** The name doesn't exist at all. Check the spelling, and for a new domain, check that the registrar lists the right name servers. A name can exist and still have no records of one type, which is shown as no records instead.

**Where does the lookup go?** Your browser sends the name straight to Cloudflare's public DNS resolver over HTTPS. DevConsole's server isn't involved and doesn't see what you look up.

## Meta Tag Checker (Open Graph, Twitter Card)

Check a page's title, meta description, canonical, robots, Open Graph and Twitter/X card tags, see how a shared link will look, and test that og:image loads.

**Open it:** https://www.devconsole.org/tools/meta-tag-checker

Each check says pass, warning or problem in plain words: a title search results will cut, a missing `og:image`, a relative image address that Facebook and LinkedIn can't use, a `noindex` that keeps the page out of search, or a picture that doesn't load. The picture is asked for separately, so a broken `og:image` shows up even when the tag is there.

DevConsole's server fetches the page for you, because a browser page can't read another site. It follows up to five redirects and reads the first megabyte, only reaches public addresses, and sends no cookies, so pages behind a sign-in can't be checked. The page's address updates with each check, so you can share it.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `check_meta_tags` runs the same check from your assistant.

**Why does an app still show my old preview?** Facebook, LinkedIn, Slack and X keep a copy of each link's preview for days. After you fix the tags, ask the app to read the page again: Facebook's Sharing Debugger and LinkedIn's Post Inspector have a button for it, and adding a query string such as `?v=2` makes a new link.

**What size should og:image be?** 1200 by 630 pixels works almost everywhere, as a JPEG or PNG under 5 MB. Use a full `https://` address, and add `og:image:width` and `og:image:height` so apps don't have to download the picture before showing the card.

**Does the checker see my site's cookies?** No. DevConsole's server fetches the page without cookies or sign-in, as a link preview bot would, and nothing is stored or logged.

## CORS Checker

Check whether a browser would let a page on one origin call your API: sends the OPTIONS preflight, checks Access-Control-Allow-Origin, methods, headers and credentials, and shows the headers to add.

**Open it:** https://www.devconsole.org/tools/cors-checker

When the browser would send a preflight (a `PUT`, `PATCH` or `DELETE`, or headers such as `Authorization` or a JSON `Content-Type`), the checker sends the same `OPTIONS` request with `Origin`, `Access-Control-Request-Method` and `Access-Control-Request-Headers`, then checks the status, `Access-Control-Allow-Origin`, `-Methods`, `-Headers` and `-Credentials` the way the browser does, including the rules that `*` doesn't count when cookies are sent and never covers `Authorization`. A redirected preflight, a missing `Vary: Origin` and the preflight cache time are reported too.

To keep your data safe, the request itself is sent only for `GET` and `HEAD`. For `POST`, `PUT`, `PATCH` and `DELETE` only the preflight is checked, so nothing on the server is created, changed or deleted. DevConsole's server makes the requests without cookies, to public addresses only, so an API on localhost or a private network can't be checked here.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `check_cors` runs the same check from your assistant.

**Why does it work in curl or Postman but not in the browser?** CORS is enforced by the browser alone. curl, Postman and server code never send a preflight and read any answer, so they work even when the API sends no CORS headers. A page on another origin needs the API to allow it.

**Can I use Access-Control-Allow-Origin: * with cookies?** No. When the page sends cookies or HTTP auth (`credentials: "include"`), browsers need the exact origin in `Access-Control-Allow-Origin`, plus `Access-Control-Allow-Credentials: true`. Send `Vary: Origin` as well when the value depends on the caller.

**Is my API called with my token?** No. Only header names are sent, in the preflight, never values, and no cookies. Because nothing is signed in, an endpoint that needs a sign-in may answer 401; its CORS headers should still be on that answer and on the OPTIONS one, or the browser hides the error from your page.

## URL Inspector (Redirects, Headers, Caching)

Follow a URL's redirect chain and see its status, response headers, Cache-Control, ETag, CDN cache status, Brotli or gzip compression, size and timing, with what to fix.

**Open it:** https://www.devconsole.org/tools/url-inspector

For the final answer you get every response header with a copy button, plus plain checks: whether `Cache-Control` lets browsers and CDNs keep it and for how long, whether `ETag` or `Last-Modified` allow a short `304`, what the CDN says (`cf-cache-status`, `x-cache`, `age`), whether text is compressed with Brotli or gzip, the content type and charset, the size and the time taken. Cookies are counted, but their values aren't shown.

DevConsole's server makes the request, with `GET` by default or `HEAD` for headers only, without your cookies and to public addresses only. Each redirect is checked before it is followed, so one that points to localhost or a private network is refused. Security headers and the TLS certificate are graded on SecScan, which the result links to with the address filled in.

**Cloudflare's own headers:** DevConsole's server runs on Cloudflare, which adds `cf-ray` and `cf-cache-status` to every response it fetches and sets `Server: cloudflare`. For a site that isn't on Cloudflare, those are left out with a note, so the headers you see are the site's own; its real `Server` header can't be seen from here. For a site on Cloudflare they're kept, and the CDN line says Cloudflare.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `inspect_url` runs the same inspection from your assistant.

**301 or 302: which redirect should I use?** Use `301` (or `308`, which keeps the method) when the move is permanent, such as `http` to `https` or one domain to another, so browsers and search engines remember it. Use `302` or `307` only for a move you'll undo.

**Why are my times different from the browser's?** The request comes from DevConsole's server on Cloudflare's network, not from your computer, so distance, your connection and the CDN location you hit all differ. Use the times to compare redirects and answers, not as your visitors' load time.

**Does it check security headers?** Not here. SecScan grades `Strict-Transport-Security`, `Content-Security-Policy` and the other security headers, plus the TLS certificate; the result has a button that opens it with the address filled in.

## JavaScript Playground

Write and run JavaScript in a sandbox and read the console output, without setting anything up.

**Open it:** https://www.devconsole.org/tools/javascript-playground

Code runs in a hidden sandboxed frame that cannot read DevConsole's page or storage. It is plain browser JavaScript: there is no Node.js, no `require` and no npm packages.

**Share:** the Share button copies a link with your code. It goes after the `#` in the address, so opening the link sends it to no server, but anyone you give it to can read it.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `open_in_javascript_playground` gives you a link to this page with its code filled in. The code runs only when you press Run.

**Can I use await at the top level?** Not directly. Wrap the code in an async function and call it: `(async () => { ... })()`.

**What if my loop never ends?** An endless loop can freeze the tab. Close it and open the page again, and add a limit to the loop.

## .gitignore Generator

Combine ready made ignore rules for Node, React, Python, Java, editors and environment files.

**Open it:** https://www.devconsole.org/tools/gitignore-generator

Ignoring a file only affects files Git is not already tracking. If something was committed earlier, run `git rm --cached <file>` and commit; the file stays on your disk.

**I committed a secret. Is ignoring it enough?** No. It is still in the history. Change the secret first, then remove it from history if you need to.

**Should lock files be ignored?** Generally not. Committing them gives everyone the same dependency versions.
