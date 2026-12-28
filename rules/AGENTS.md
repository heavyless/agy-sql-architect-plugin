# AGY SQL Architect Rules

- Always use parameterized queries; never interpolate user values into SQL strings.
- Prefer explicit column lists over `SELECT *` in application code.
- For production tables, avoid long table locks: use `CREATE INDEX CONCURRENTLY` and expand-and-contract migrations.
