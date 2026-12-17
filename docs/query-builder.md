# Database Query Builder

https://www.devconsole.org/tools/database-query-builder

It is one of the Data Tools now. The old address, `/query-builder`, redirects here.

Fill in a form and get the query, for SQL, MongoDB, Redis, Cassandra and Elasticsearch. It writes queries only; it never connects to a database.

## SQL

Choose SELECT, INSERT, UPDATE or DELETE, then fill in the table, columns, WHERE conditions, JOIN, GROUP BY, ORDER BY and LIMIT. The query is shown beside the form as you go.

## Other databases

- **MongoDB:** find, aggregate, update and delete, with query conditions, projection, sort and limit
- **Redis:** commands for key-value operations
- **Cassandra:** CQL statements
- **Elasticsearch:** REST API queries

## Extras

- Export the query as code in JavaScript, Python, PHP, Java or Go
- Convert between SQL and MongoDB
- Generate batches of INSERT statements with test data
- Turn CSV rows into INSERT statements

## Before you run anything

The builder puts the values you type into the query text. Read it before running it, especially `UPDATE` and `DELETE` (check the WHERE clause). In application code, pass user input as query parameters rather than pasting it into a string.
