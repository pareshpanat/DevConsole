# Development

[All tools](README.md) · [Docs hub](../index.md)

- [Regex Tester](#regex-tester)
- [Cron Expression Parser](#cron-expression-parser)
- [cURL Command Builder](#curl-command-builder)
- [Code Minifier for JavaScript, CSS and HTML](#code-minifier-for-javascript-css-and-html)
- [HTTP Headers Analyzer](#http-headers-analyzer)
- [JavaScript Playground](#javascript-playground)
- [.gitignore Generator](#gitignore-generator)

## Regex Tester

Test regular expressions with live highlighting, capture groups, replacement preview and a plain English explanation.

**Open it:** https://www.devconsole.org/tools/regex-tester

The engine is your browser's JavaScript one, with the flags `g`, `i`, `m`, `s` and `u`. Most syntax is shared with other languages, but features such as possessive quantifiers or `\A` anchors from PCRE are not available. A library of common patterns, such as email, UUID or IPv4, gives you a starting point. The first 1,000 matches are shown.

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

## HTTP Headers Analyzer

Paste HTTP headers to see what each one does, which security headers are present and what gives away your stack.

**Open it:** https://www.devconsole.org/tools/http-headers-analyzer

The analysis is about which headers appear. It does not grade their values, so a very permissive policy is still shown as present, and it does not tell you which ones are missing.

**Which security headers should I add first?** HSTS and `X-Content-Type-Options: nosniff` are safe for almost any HTTPS site. A content security policy gives the most protection and needs testing.

**Can it fetch the headers for me?** No. It reads what you paste, so nothing is requested from your site.

## JavaScript Playground

Write and run JavaScript in a sandbox and read the console output, without setting anything up.

**Open it:** https://www.devconsole.org/tools/javascript-playground

Code runs in a hidden sandboxed frame that cannot read DevConsole's page or storage. It is plain browser JavaScript: there is no Node.js, no `require` and no npm packages.

**Can I use await at the top level?** Not directly. Wrap the code in an async function and call it: `(async () => { ... })()`.

**What if my loop never ends?** An endless loop can freeze the tab. Close it and open the page again, and add a limit to the loop.

## .gitignore Generator

Combine ready made ignore rules for Node, React, Python, Java, editors and environment files.

**Open it:** https://www.devconsole.org/tools/gitignore-generator

Ignoring a file only affects files Git is not already tracking. If something was committed earlier, run `git rm --cached <file>` and commit; the file stays on your disk.

**I committed a secret. Is ignoring it enough?** No. It is still in the history. Change the secret first, then remove it from history if you need to.

**Should lock files be ignored?** Generally not. Committing them gives everyone the same dependency versions.
