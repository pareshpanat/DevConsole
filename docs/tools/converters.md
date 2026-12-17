# Converters

[All tools](README.md) · [Docs hub](../index.md)

- [cURL to Code Converter](#curl-to-code-converter)
- [SQL to MongoDB Converter](#sql-to-mongodb-converter)
- [Text to Binary Converter](#text-to-binary-converter)
- [Color Converter: HEX, RGB and HSL](#color-converter-hex-rgb-and-hsl)
- [Hex to ASCII Converter](#hex-to-ascii-converter)
- [Image to Base64 Converter](#image-to-base64-converter)
- [Number Base Converter](#number-base-converter)
- [File Size Converter](#file-size-converter)
- [Unix Timestamp Converter](#unix-timestamp-converter)
- [YAML and JSON Converter](#yaml-and-json-converter)
- [CSV and JSON Converter](#csv-and-json-converter)
- [JSON to Code Generator](#json-to-code-generator)
- [Image Compressor](#image-compressor)

## cURL to Code Converter

Paste a cURL command and get the same request as Python, fetch, Axios, Go, PHP, Java, C# or Ruby code.

**Open it:** https://www.devconsole.org/tools/curl-to-code

The command is read the way a shell reads it, so single and double quotes, `$'...'` strings and lines ending in a backslash all work. `-u user:password` becomes the language's own basic authentication where it has one, a JSON body stays JSON, and `-d 'a=1&b=2'` becomes form data. Every string in the code is escaped for that language, so quotes, backslashes and `$` signs in your data arrive unchanged.

**Which curl options are converted?** The method (`-X`), the URL, headers (`-H`), data (`-d`, `--data-raw`, `--data-binary`, `--data-urlencode` and `--json`), `-u` for basic authentication, `-A`, `-e`, `-b` for cookies, and `-G`, which moves the data into the query string. Options the code can't reproduce, such as `-F` file uploads, `-x` proxies or `-k`, are listed under the result so you know what to add.

**Is my command sent anywhere?** No. It's converted in your browser. A copied command often holds a token, a cookie or a password, so nothing leaves the page.

## SQL to MongoDB Converter

Turn SQL SELECT, INSERT, UPDATE and DELETE statements into MongoDB shell queries with find and aggregate.

**Open it:** https://www.devconsole.org/tools/sql-to-mongodb

WHERE conditions map to MongoDB operators: `=` to a plain match, `!=` to `$ne`, comparisons to `$gt`, `$gte`, `$lt` and `$lte`, IN to `$in`, BETWEEN to a range, LIKE to a regular expression and IS NULL to `null`. AND, OR and NOT become a combined filter, `$or` and `$nor`. Numbers, strings, TRUE, FALSE and NULL keep their types.

**Can it convert JOINs?** No. MongoDB joins collections with the `$lookup` aggregation stage, and the right pipeline depends on how your documents are shaped, so the converter tells you instead of guessing. Subqueries and functions other than COUNT, SUM, AVG, MIN and MAX aren't converted either.

**Does IS NULL match missing fields?** Yes. In MongoDB, `{ field: null }` matches documents where the field is null or doesn't exist at all. Use `{ field: { $exists: false } }` when you want only the documents without the field.

## Text to Binary Converter

Convert text to 8-bit binary and binary back to text, using UTF-8 so every character works.

**Open it:** https://www.devconsole.org/tools/text-to-binary-converter

**Direct pages:** [Binary to Text Converter](https://www.devconsole.org/tools/binary-to-text)

When converting back, spaces and line breaks are ignored but the number of bits has to be a multiple of eight. Anything other than 0 and 1 is reported as invalid.

**Why do upper and lower case letters differ by one bit?** ASCII was designed that way: the sixth bit from the right adds 32, which turns `A` (65) into `a` (97).

**Is binary a way to hide a message?** No. It is just another way to write the same bytes and anyone can convert it back.

## Color Converter: HEX, RGB and HSL

Pick a color or type a HEX or RGB value and see it in HEX, RGB and HSL with a live preview.

**Open it:** https://www.devconsole.org/tools/color-converter

Use the picker, type a six digit HEX value, or change the red, green and blue fields: the other formats follow. HSL is shown for reading and copying into CSS.

**How do I add transparency?** In CSS, write `rgb(59 130 246 / 50%)`, or add two hex digits to the HEX value, such as `#3b82f680`. This converter works with opaque colors.

**Which format should I use in CSS?** They render identically. Pick the one your team reads most easily; HSL is convenient for theme variables.

## Hex to ASCII Converter

Turn text into hex bytes or decode hex back into text. Accepts spaces, colons, commas and 0x prefixes.

**Open it:** https://www.devconsole.org/tools/hex-to-ascii-converter

Decoding accepts the separators different tools use: `48656c6c6f`, `48:65:6c`, `0x48, 0x65` all work. Bytes are read as UTF-8, of which ASCII is the first 128 values, so non-English text round trips correctly too.

**Why is my input reported as invalid?** There must be an even number of hex digits, since each byte needs two, and only 0–9 and A–F are allowed.

**What are the printable ASCII values?** `20` (space) through `7e` (tilde). Lower values are control characters such as tab `09` and newline `0a`.

## Image to Base64 Converter

Turn a PNG, JPG, SVG or GIF into a Base64 data URL you can paste into HTML, CSS or JSON.

**Open it:** https://www.devconsole.org/tools/image-to-base64

Embedding saves a request, which suits tiny icons and single file documents. For anything larger it usually costs more than it saves: the text is about 33% bigger than the file, it cannot be cached separately, and it makes HTML and CSS slower to parse.

**How large an image is reasonable to embed?** A few kilobytes is a good upper limit for web pages. Keep photos as normal files.

**Does it change the image?** No. The exact bytes of your file are encoded, including any metadata it contains.

## Number Base Converter

Type a number in decimal, binary, octal or hexadecimal and see it in all four at once.

**Open it:** https://www.devconsole.org/tools/number-base-converter

The converter is for whole numbers. Results are exact up to 9,007,199,254,740,991 (2⁵³ − 1), the largest integer a JavaScript number holds precisely.

**How do I write these in code?** Most languages use `0b1010` for binary, `0o12` for octal and `0xA` for hex.

**What about negative numbers?** Negative values are shown with a minus sign, not in two's complement form.

## File Size Converter

Convert between bytes, kilobytes, megabytes, gigabytes and terabytes using 1024-based units.

**Open it:** https://www.devconsole.org/tools/file-size-converter

Drive and network vendors usually use steps of 1000. That is why a disk sold as 1 TB shows up as about 931 GB: both numbers count the same bytes.

**Why do I see 0.00?** Results are rounded to two decimal places, so a few bytes expressed in terabytes rounds to zero.

**Is a megabit the same as a megabyte?** No. A byte is eight bits, so a 100 Mbit/s connection moves at most 12.5 MB per second.

## Unix Timestamp Converter

Convert epoch timestamps to dates and back in any time zone. Detects seconds, milliseconds, microseconds and nanoseconds.

**Open it:** https://www.devconsole.org/tools/unix-timestamp-converter

Paste a number and the unit is worked out from its size, so 10 digit seconds and 13 digit milliseconds both work, as do date strings like `2024-05-01T10:00:00Z`. You get UTC, ISO 8601, RFC 2822, your chosen time zone and a relative description such as "3 days ago". The second form goes the other way, from a wall clock time in a zone to a timestamp, and a world clock shows the instant in several cities.

**What is the year 2038 problem?** A signed 32 bit integer can count seconds only until 19 January 2038. Systems that store time that way need 64 bit values.

**How do I get the current timestamp in code?** `Math.floor(Date.now() / 1000)` in JavaScript, `int(time.time())` in Python and `date +%s` in a shell.

## YAML and JSON Converter

Convert configuration files between YAML and JSON. Unsupported syntax is reported rather than guessed.

**Open it:** https://www.devconsole.org/tools/yaml-json-converter

**Direct pages:** [YAML to JSON Converter](https://www.devconsole.org/tools/yaml-to-json) · [JSON to YAML Converter](https://www.devconsole.org/tools/json-to-yaml)

The converter handles nested maps and lists, inline `[...]` and `{...}` forms, quoted strings, `|` and `>` blocks and comments. It follows YAML 1.2, so `yes`, `no`, `on` and `off` stay as text. Anchors, aliases, tags, multiple documents and plain values wrapped over several lines are not supported, and you get an error with the line number instead of a wrong result.

**Are comments kept?** No. JSON has no comments, so they are lost when converting from YAML.

**Why did my version number need quotes?** Unquoted, `1.20` is a number and becomes `1.2`. Write `"1.20"` to keep it as text.

## CSV and JSON Converter

Convert CSV to a JSON array of objects and back, with correct handling of quoted fields.

**Open it:** https://www.devconsole.org/tools/csv-json-converter

**Direct pages:** [JSON to CSV Converter](https://www.devconsole.org/tools/json-to-csv) · [CSV to JSON Converter](https://www.devconsole.org/tools/csv-to-json)

Quoting follows RFC 4180, so a field like `"Doe, Jane"` stays one value, quotes are written as two quotes, and line breaks inside a quoted field are preserved.

**Why are my numbers in quotes?** CSV has no types: everything is text. Converting guesswork could damage values such as postcodes with leading zeros, so they are left as strings.

**What about semicolon separated files?** This converter expects commas. Change the separator in your spreadsheet's export settings first.

## JSON to Code Generator

Paste JSON and get matching types in TypeScript, Go, Python (Pydantic), Zod, Java, C#, Rust or Kotlin. Runs in your browser.

**Open it:** https://www.devconsole.org/tools/json-to-code

When the JSON is an array of objects, the fields are merged across all of them. A field missing from some items is marked optional, and a field that is sometimes `null` becomes nullable. Whole numbers become integer types (`int64`, `long`, `i64`) in the typed languages, and a field that mixes whole and decimal numbers becomes a float.

Field names follow each language's style (`firstName` in Java and Kotlin, `first_name` in Python and Rust, `FirstName` in Go and C#), and the original JSON key is kept with a struct tag, an alias or an attribute wherever the two differ, so the types read and write the same JSON.

**Which libraries does the output use?** Go uses `encoding/json` tags, Python uses Pydantic models, Java uses records with Jackson's `@JsonProperty`, C# uses `System.Text.Json` attributes and `required` (.NET 7 or later), Rust uses serde, and Kotlin uses kotlinx.serialization.

**Why is a field typed as any, Object or Value?** The sample had different kinds of value in that field, for example a number in one item and a string in another, or only `null`. Give a sample with a real value, or change the type by hand.

## Image Compressor

Shrink a photo by re-saving it as JPEG at the quality you choose. The image is never uploaded.

**Open it:** https://www.devconsole.org/tools/image-compressor

The result is always a JPEG with the same width and height. JPEG is very good for photographs. For logos, screenshots and flat illustrations a PNG is often smaller and sharper. JPEG has no transparency, so transparent areas are filled with white.

**Which quality setting should I use?** Around 75–85 is usually indistinguishable from the original for photos while cutting the size a lot.

**Is location data removed?** Yes. Re-encoding through a canvas drops the metadata, including camera and GPS information.
