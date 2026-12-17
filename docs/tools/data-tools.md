# Data Tools

[All tools](README.md) · [Docs hub](../index.md)

- [Database Query Builder](#database-query-builder)
- [Data Cleaner](#data-cleaner)
- [Data Profiler](#data-profiler)
- [Markdown, HTML and CSV Table Generator](#markdown-html-and-csv-table-generator)
- [Database Schema Designer](#database-schema-designer)
- [CSV, JSON and XML Converter](#csv-json-and-xml-converter)

## Database Query Builder

Build SQL, MongoDB, Redis, Cassandra and Elasticsearch queries visually and copy the code.

**Open it:** https://www.devconsole.org/tools/database-query-builder

Export Code wraps the query in a program for JavaScript, Python, PHP, Java or Go, using the native driver or an ORM such as Prisma, Sequelize, Mongoose, SQLAlchemy or GORM where one fits. The other tabs convert queries between SQL and MongoDB, generate batches of INSERT statements with test data, and turn CSV rows into INSERT statements.

**Full guide:** [Database Query Builder](../query-builder.md).

**Does it connect to my database?** No. It only writes the query and the code around it. Nothing is sent anywhere, and you run the result against your own database.

**Are the generated queries safe to use with user input?** Treat them as a starting point. Before using one in an application, pass user-supplied values as parameters rather than pasting them into the query text, to avoid SQL injection.

## Data Cleaner

Trim lines, remove blanks and duplicates, collapse spaces and strip characters from pasted data.

**Open it:** https://www.devconsole.org/tools/data-cleaner

Removing special characters keeps only English letters, digits and whitespace, so it deletes accented letters and punctuation, including the `@` and dots in email addresses. Leave it off unless that is what you want.

**In what order are the steps applied?** Trimming, empty lines, duplicates, spaces, special characters, lowercase, then numbers.

**Can it clean a CSV file?** It treats data as lines of text, not as columns. Use the CSV converter if you need to work with fields.

## Data Profiler

See row and column counts, data types, unique and missing values and numeric ranges for CSV or JSON.

**Open it:** https://www.devconsole.org/tools/data-profiler

A column counts as numeric when more than 80% of its filled values are numbers, which makes stray text easy to spot. Columns are taken from the first record. The data stays in your browser; very large files are better handled by a script or a database.

**How do I find a key column?** Look for one with as many unique values as there are rows and no empty values.

**Does it find outliers?** Not directly, but a minimum or maximum far from the average is a good hint.

## Markdown, HTML and CSV Table Generator

Create an empty table with your own column names in Markdown, HTML or CSV.

**Open it:** https://www.devconsole.org/tools/table-generator

A Markdown table needs a header row followed by a line of dashes. Colons in that line set alignment: `:---` left, `:---:` centre and `---:` right.

**How do I put a pipe inside a Markdown cell?** Escape it with a backslash: `\|`.

**Can I import existing data?** Not here. Convert it with the CSV and JSON tools.

## Database Schema Designer

Define a table's fields once and generate a CREATE TABLE statement, a JSON definition or a TypeScript interface.

**Open it:** https://www.devconsole.org/tools/database-schema-designer

The SQL uses common types such as `VARCHAR(255)`, `INTEGER`, `TIMESTAMP` and `TEXT`. It does not add a primary key, foreign keys, defaults or indexes, so add those before running it, and check type names against your database.

**How do I make id the primary key?** Add `PRIMARY KEY` after the column in the generated SQL, and use your database's auto increment or identity syntax.

**Is the schema saved?** No. Copy the output before leaving the page.

## CSV, JSON and XML Converter

Convert data between CSV, JSON and XML in any direction, in your browser.

**Open it:** https://www.devconsole.org/tools/csv-json-xml-converter

**Direct pages:** [XML to JSON Converter](https://www.devconsole.org/tools/xml-to-json) · [JSON to XML Converter](https://www.devconsole.org/tools/json-to-xml) · [XML to CSV Converter](https://www.devconsole.org/tools/xml-to-csv)

The formats don't match perfectly. CSV is flat, so nested values are written as JSON inside a cell. CSV and XML carry no types, so numbers come out as strings. XML allows mixed text and elements that have no neat JSON equivalent, so check converted documents that are more than plain data.

**Why is there a root element I didn't have?** An XML document needs exactly one root, so arrays and objects with several keys are wrapped in `<root>`.

**Are keys with spaces allowed in XML?** No. Characters that are not legal in element names are replaced with underscores.
