# Validators

[All tools](README.md) · [Docs hub](../index.md)

- [Email Validator](#email-validator)
- [JSON Schema Validator and Generator](#json-schema-validator-and-generator)
- [Email Domain Checker (MX, SPF, DKIM, DMARC)](#email-domain-checker-mx-spf-dkim-dmarc)

## Email Validator

Check that an email address is written in a valid form. The address stays in your browser.

**Open it:** https://www.devconsole.org/tools/email-validator

This is a format check only. It does not ask the mail server whether the mailbox exists, and it cannot spot a plausible typo such as `gmial.com`. The only proof that an address works is sending a message to it and having the person confirm.

**Why not use a stricter pattern?** Valid addresses are far more varied than most patterns allow. Strict rules reject real people, so a simple check plus a confirmation email works better.

**Is a plus sign allowed?** Yes. `name+news@example.com` is valid, and many providers deliver it to `name@example.com`.

## JSON Schema Validator and Generator

Check JSON against a JSON Schema and see every error with its path, or generate a schema from sample JSON. Supports drafts 4 to 2020-12.

**Open it:** https://www.devconsole.org/tools/json-schema-validator

Formats such as `email`, `date-time`, `uuid`, `ipv4` and `uri` are checked by default; switch that off to treat them as notes, which is what the 2020-12 spec does unless you ask for checks. References to other files or URLs aren't downloaded, so the parts of a schema behind them are skipped with a warning rather than guessed at.

Generate a schema works the other way: paste an example response and get a schema that matches it. Objects inside an array are merged, so a property missing from some of them becomes optional, and dates, emails and URLs get a `format`. Treat the result as a first draft and tighten it with limits such as `minimum`, `maxLength` or `enum`.

**Which draft should I use?** 2020-12 for anything new. OpenAPI 3.1 uses it too. Draft 7 is still common in older tools and configs; there `items` with an array means a tuple and `$ref` ignores the keywords beside it.

**Why does invalid data pass when I expected an error?** Usually a typo in a keyword: JSON Schema ignores keywords it doesn't know, so `require` or `maxlength` silently does nothing. Also check `type`: without it, `minimum` doesn't stop a string and `properties` doesn't stop an array.

**Is my data sent anywhere?** No. The schema and the data are checked in your browser.

## Email Domain Checker (MX, SPF, DKIM, DMARC)

Check a domain's email setup: MX records, SPF with its 10-lookup limit, DMARC policy, DKIM keys, MTA-STS and TLS reporting, with what to fix.

**Open it:** https://www.devconsole.org/tools/email-domain-checker

SPF records are followed through every `include:` and `redirect=`, and the DNS lookups are counted: more than 10 makes receivers fail SPF outright, which is one of the most common causes of mail suddenly going to spam after a new service is added. Two SPF records, an include that no longer exists, `+all` and a missing `all` are caught too. For DMARC, a subdomain without its own record is checked against its parent domain's, as receivers do.

DKIM keys can only be found by their selector name, which each sending service chooses. The checker tries the common ones (Google Workspace, Microsoft 365, Mailchimp, SendGrid and most hosting panels); for any other, open a message from the domain, find `s=` in its `DKIM-Signature` header and enter that selector. RSA keys shorter than 2048 bits are flagged.

**DKIM keys:** a record with an empty key (`p=`) means the key was revoked, so active and revoked keys are counted apart. When every selector returns the same record, the checker tries a made-up selector too, to tell one wildcard record from real keys.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `check_email_domain` runs the same checks and returns what to fix.

**Which DMARC policy should I use?** Start with `p=none` and an `rua=` address so you get reports without affecting delivery. Once the reports show that all your own services pass, move to `p=quarantine` and then `p=reject`. Gmail and Yahoo require a DMARC record from anyone who sends them bulk mail.

**Should SPF end in ~all or -all?** Either works with DMARC, which makes the final decision. `~all` (soft fail) is the safer choice while you're still finding every service that sends for you; `-all` is stricter. Never use `+all`, which lets anyone send as your domain.

**Does it send an email or contact my mail server?** No. It only reads public DNS records. Your browser asks Cloudflare's public DNS resolver over HTTPS, and DevConsole's server isn't involved.
