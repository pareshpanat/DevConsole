# Validators

[All tools](README.md) · [Docs hub](../index.md)

- [Email Validator](#email-validator)

## Email Validator

Check that an email address is written in a valid form. The address stays in your browser.

**Open it:** https://www.devconsole.org/tools/email-validator

This is a format check only. It does not ask the mail server whether the mailbox exists, and it cannot spot a plausible typo such as `gmial.com`. The only proof that an address works is sending a message to it and having the person confirm.

**Why not use a stricter pattern?** Valid addresses are far more varied than most patterns allow. Strict rules reject real people, so a simple check plus a confirmation email works better.

**Is a plus sign allowed?** Yes. `name+news@example.com` is valid, and many providers deliver it to `name@example.com`.
