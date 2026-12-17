# Text Tools

[All tools](README.md) · [Docs hub](../index.md)

- [Case Converter](#case-converter)
- [Word and Character Counter](#word-and-character-counter)
- [Remove Duplicate Lines](#remove-duplicate-lines)
- [Diff Checker](#diff-checker)
- [Markdown Editor](#markdown-editor)
- [Sort and Clean Lines](#sort-and-clean-lines)

## Case Converter

Convert text or identifiers between camelCase, PascalCase, snake_case, kebab-case, constant and title case.

**Open it:** https://www.devconsole.org/tools/case-converter

Conventions worth following: camelCase for JavaScript and Java variables, PascalCase for classes and React components, snake_case for Python and database columns, kebab-case for URLs and CSS classes, and UPPER_CASE for constants and environment variables.

**What happens to acronyms?** They are treated as one word, so `parseHTTPResponse` becomes `parse_http_response`.

**Does Title Case follow style guide rules?** No. It capitalises every word, including small ones such as "of" and "the".

## Word and Character Counter

Count words, characters, sentences, lines and paragraphs, with estimated reading time.

**Open it:** https://www.devconsole.org/tools/word-counter

Words are separated by whitespace, so `state-of-the-art` counts as one. Sentences are counted at full stops, question marks and exclamation marks, which means abbreviations such as "e.g." inflate that number. Languages written without spaces cannot be counted reliably this way.

**How long should a meta description be?** About 150–160 characters before search engines tend to cut it off.

**Is my text saved?** No. It stays in the page and is gone when you close it.

## Remove Duplicate Lines

Delete repeated lines from a list, keeping the first of each, with case and whitespace options.

**Open it:** https://www.devconsole.org/tools/remove-duplicate-lines

Turn off case sensitivity to treat `Ann@example.com` and `ann@example.com` as the same. Trim whitespace ignores stray spaces at the ends when comparing. The result can then be sorted A to Z, Z to A or by length.

**How do I do this in a terminal?** `awk '!seen[$0]++' file.txt` keeps the order; `sort -u file.txt` sorts as it removes.

**Can it count how often each line appears?** Not here. `sort file.txt | uniq -c` does that.

## Diff Checker

Compare two versions of text or code line by line and see what was added, removed and changed.

**Open it:** https://www.devconsole.org/tools/diff-checker

The comparison is exact and works on whole lines: trailing spaces and letter case count, and individual words inside a changed line are not highlighted. Both texts stay in your browser.

**Share:** the Share button copies a link with both texts. They go after the `#` in the address, so opening the link sends them to no server, but anyone you give it to can read them.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `open_in_diff_checker` gives you a link to this page with both versions filled in.

**Two lines look identical but are marked as changed. Why?** Usually a tab against spaces, a trailing space or a different kind of quote mark.

**How do I compare two files in Git?** `git diff --no-index first.txt second.txt` works even outside a repository.

## Markdown Editor

Write Markdown and see it rendered as you type, including code blocks, tables and links.

**Open it:** https://www.devconsole.org/tools/markdown-editor

Raw HTML is shown as text rather than rendered. Your writing is not saved, so copy it somewhere before closing the tab. To publish it for others, use the Blogs tab of DevConsole.

**How do I start a new paragraph?** Leave a blank line. A single line break inside a paragraph is usually treated as a space.

**How do I highlight code?** Start the fence with the language name, for example three backticks followed by `js` or `python`.

## Sort and Clean Lines

Sort, deduplicate, trim, reverse, shuffle or number lines, and extract URLs and emails from text.

**Open it:** https://www.devconsole.org/tools/sort-lines

Extract pulls URLs, email addresses, hashtags, mentions, IPv4 addresses or numbers out of any block of text, optionally listing each only once. The result updates as you type and nothing is uploaded.

**Why does 10 sort before 9?** Alphabetical order compares character by character. Choose Numeric or Natural.

**Is the shuffle suitable for a prize draw?** It is fine for casual use. For anything with money at stake, use a method participants can verify.
