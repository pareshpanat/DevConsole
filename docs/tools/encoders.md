# Encoders

[All tools](README.md) · [Docs hub](../index.md)

- [Base64 Encoder and Decoder](#base64-encoder-and-decoder)
- [URL Encoder and Decoder](#url-encoder-and-decoder)
- [HTML Entity Encoder and Decoder](#html-entity-encoder-and-decoder)

## Base64 Encoder and Decoder

Encode text to Base64 or decode it back, with full Unicode support. Nothing leaves your browser.

**Open it:** https://www.devconsole.org/tools/base64-encoder-decoder

Text is converted to UTF-8 before encoding, so accented letters and emoji come back exactly as they were. Decoding also accepts the URL-safe alphabet (`-` and `_`) used in JWTs and links, with or without padding.

**Is Base64 encryption?** No. Anyone can decode it, no key involved. Never treat a Base64 string as protected; use real encryption for secrets.

**Why does decoding show unreadable characters?** The data is probably not text, for example an image or a compressed file. Base64 will decode it, but the bytes won't make sense on screen.

## URL Encoder and Decoder

Percent-encode text for query strings and paths, or decode an encoded URL back into readable text.

**Open it:** https://www.devconsole.org/tools/url-encoder-decoder

Encoding here works like JavaScript's `encodeURIComponent`: it is meant for one value, such as a search term or a redirect address that goes inside another URL. It also encodes `/`, `?`, `:` and `=`, so don't run a complete URL through it unless you want it to become a single parameter.

**Why is my space a + in some URLs?** Form submissions use `application/x-www-form-urlencoded`, where `+` means space. This decoder follows URL component rules and leaves `+` as it is.

**What does "Invalid URL encoded string" mean?** A `%` is not followed by two hex digits, or the bytes don't form valid UTF-8, often because the string was cut off.

## HTML Entity Encoder and Decoder

Escape <, >, &, and quotes as HTML entities, or decode named and numeric entities back into characters.

**Open it:** https://www.devconsole.org/tools/html-entity-encoder

Decode understands every named entity your browser knows, such as `&copy;`, `&nbsp;` or `&hellip;`, as well as numeric forms like `&#8364;` and `&#x20AC;`.

**Does encoding protect against cross-site scripting?** Encoding those characters is the right defence when putting text between tags or inside quoted attributes. It is not enough inside scripts, styles or URLs, and in an application your template engine should do it for you.

**Do I need to encode accented letters?** No. A page served as UTF-8 can contain them directly.
