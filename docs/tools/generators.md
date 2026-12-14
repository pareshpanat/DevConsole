# Generators

[All tools](README.md) · [Docs hub](../index.md)

- [UUID, ULID and Nano ID Generator](#uuid-ulid-and-nano-id-generator)
- [QR Code Generator](#qr-code-generator)
- [URL Slug Generator](#url-slug-generator)
- [Mock Data Generator](#mock-data-generator)
- [Lorem Ipsum Generator](#lorem-ipsum-generator)
- [Email Template Generator](#email-template-generator)

## UUID, ULID and Nano ID Generator

Generate up to 500 UUID v4, UUID v7, ULID or Nano ID identifiers at once, using a secure random source.

**Open it:** https://www.devconsole.org/tools/uuid-generator

All of them come from `crypto.getRandomValues`. UUIDs can be written in upper case or without hyphens.

**Can two UUIDs collide?** In theory, but with 122 random bits you would need to generate billions per second for decades before it became likely.

**Can a UUID be used as a secret?** Random v4 values are hard to guess, but v7 and ULID reveal when they were made. For secrets, use a longer random token.

## QR Code Generator

Make a QR code for a link or any text. It is drawn in your browser, so the content is never sent anywhere.

**Open it:** https://www.devconsole.org/tools/qr-code-generator

Shorter text gives a simpler pattern that scans more easily from a distance. When printing, keep the quiet white border around the code, make it at least 2 cm wide, and keep it dark on a light background.

**Do these codes expire?** No. There is no service in between, so there is nothing to expire.

**Can I change where a printed code goes?** Not the code itself. Point it at an address you control and change the redirect there.

## URL Slug Generator

Turn a title into a clean, lowercase, hyphenated URL slug, with accents removed.

**Open it:** https://www.devconsole.org/tools/slug-generator

Good slugs are short, say what the page is about and don't change. If you rename a published page, redirect the old address to the new one.

**Hyphens or underscores?** Hyphens. Search engines treat them as word separators.

**Should I remove words like "the" and "a"?** It is optional. Trim them when they make the address long without adding meaning.

## Mock Data Generator

Generate up to 100 fake users, names, emails, phone numbers or addresses as JSON for testing.

**Open it:** https://www.devconsole.org/tools/mock-data-generator

The data is deliberately fake: email addresses use the reserved `example.com`, `.org` and `.net` domains, and phone numbers use the 555-01xx range set aside for fiction, so test messages cannot reach a real person. Names are drawn from short lists, so expect repeats in large batches.

**Why not use real looking data from production?** Copies of real customer data in test systems are a common source of leaks.

**Are the values the same every run?** No, they are random. Save the output if a test needs stable fixtures.

## Lorem Ipsum Generator

Generate placeholder paragraphs, sentences or words for layouts and mockups.

**Open it:** https://www.devconsole.org/tools/lorem-ipsum-generator

Lorem ipsum comes from a scrambled passage of Cicero and has been used by typesetters for a long time. Because it means nothing, reviewers look at the design instead of reading the text. Test with real content too before shipping: real headlines and names are often much longer than expected.

**Should placeholder text reach a live site?** No. Search for "lorem" before publishing.

**Is it good for testing other languages?** No. Use sample text in the target language, since line lengths and scripts differ a lot.

## Email Template Generator

Build a basic HTML email with a header, message, footer, logo and colors, with a live preview.

**Open it:** https://www.devconsole.org/tools/email-template-generator

Email programs are far stricter than browsers. They remove scripts, many ignore external stylesheets and some strip `<style>` blocks, so move important styles inline and send yourself a test in the clients your readers use. Host the logo at a full `https` address.

**Will custom scripts run for recipients?** No. Email clients block JavaScript; the field only affects the page as a web document.

**Does this send email?** No. Paste the HTML into your email service or application.
