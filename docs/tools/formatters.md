# Formatters

[All tools](README.md) · [Docs hub](../index.md)

- [JSON Formatter and Validator](#json-formatter-and-validator)
- [HTML Formatter and Minifier](#html-formatter-and-minifier)
- [SQL Formatter](#sql-formatter)
- [GraphQL Formatter](#graphql-formatter)
- [XML Formatter and Validator](#xml-formatter-and-validator)

## JSON Formatter and Validator

Format, validate and minify JSON in your browser, explore it as a tree, query it with JSONPath and turn it into TypeScript types.

**Open it:** https://www.devconsole.org/tools/json-formatter

Beyond formatting, the result has three more views. Tree View lets you fold objects and arrays to find your way around a large response. JSONPath pulls values out with expressions such as `$..id` or `$.items[?(@.price < 10)]`. TypeScript writes interfaces (or type aliases) that match the data, marking fields that are missing from some array items as optional.

The usual reasons JSON is rejected: a trailing comma after the last item, single quotes instead of double quotes, keys without quotes, comments, and values such as `NaN` or `undefined`. All of these are fine in JavaScript and none of them are allowed in JSON.

**Is my JSON uploaded anywhere?** No. Parsing and formatting happen in your browser, so it is safe to paste responses that contain private data.

**Why did a large number change?** JSON numbers are read as JavaScript numbers, which are exact only up to 9,007,199,254,740,991. Larger IDs lose digits, so APIs that use them should send them as strings.

## HTML Formatter and Minifier

Indent messy HTML so you can read it, or minify it. Text, attributes and pre, script and style blocks are left as written.

**Open it:** https://www.devconsole.org/tools/html-formatter

The formatter changes only the whitespace between pieces of markup. The contents of `<pre>`, `<textarea>`, `<script>` and `<style>` are copied exactly, because spaces inside them matter. Unclosed `<li>`, `<p>` and table cells are recognised so they don't push the rest of the document further and further to the right.

Minify removes comments and collapses runs of whitespace to one space. It deliberately keeps that one space: deleting it would glue words or inline elements together. Preview renders the result in a sandboxed frame.

**Does it fix broken HTML?** No. It indents what you give it and does not add missing closing tags or move elements the way a browser's parser would.

**Can the preview run scripts in my HTML?** Scripts run inside a sandboxed frame that has no access to DevConsole, its storage or your other tabs.

## SQL Formatter

Turn a one-line SQL query into readable, indented SQL with uppercase keywords. Strings and comments are never changed.

**Open it:** https://www.devconsole.org/tools/sql-formatter

It works on tokens, so a keyword or comma inside a quoted string is left alone, and a `--` comment keeps its own line instead of swallowing the SQL that followed it. It recognises the common syntax shared by PostgreSQL, MySQL, SQL Server and SQLite, including quoted identifiers in double quotes, backticks and square brackets.

**Does it check that the query is valid?** No. It only rearranges whitespace and keyword case; your database is the judge of whether the query runs.

**Is it safe to paste production queries?** The formatting happens in your browser and nothing is sent to a server. Remove real customer values anyway if you plan to share the result.

## GraphQL Formatter

Indent GraphQL queries, mutations and schema definitions, or minify them for requests. Runs in your browser.

**Open it:** https://www.devconsole.org/tools/graphql-formatter

Minify produces the smallest equivalent document: comments and insignificant commas are removed and spaces are kept only where two names would otherwise run together. String arguments, including block strings in triple quotes, are copied exactly.

**Does it validate against my schema?** No. It does not know your schema, so it cannot tell you about unknown fields or wrong argument types.

**Why did my commas disappear?** Outside parentheses and brackets, commas have no meaning in GraphQL, so the formatter drops them.

## XML Formatter and Validator

Check that XML is well formed, indent or minify it, and browse it as a tree, all in your browser.

**Open it:** https://www.devconsole.org/tools/xml-formatter

Being well formed is different from being valid against a schema: this tool checks the first and does not read DTD or XSD files. The formatted view is built from elements, attributes and text, so comments and the XML declaration are left out of it. Use Minify if you need to keep them.

**Which characters must be escaped in XML?** `&` and `<` must always be written as `&amp;` and `&lt;` in text. Inside attribute values, the quote character that surrounds the value must be escaped too.

**Can I convert XML to JSON?** Yes, use the XML to JSON converter on this site.
