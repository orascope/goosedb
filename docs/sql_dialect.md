# SQL dialect

SQL rules of this server - what PostgreSQL syntax works, what fails and what to write instead.

## When to use

Before writing anything beyond a simple SELECT, or when a statement that is valid PostgreSQL was rejected.

## Recipes

Write PostgreSQL. Casts with ::, ILIKE, ~, DISTINCT ON, string_agg, array_agg(x ORDER BY y), generate_series, to_char, date_trunc, LATERAL, recursive CTEs, JSON -> and ->>, RETURNING, information_schema and pg_catalog all work. In plain PostgreSQL statements integer division truncates (7 / 2 is 3) and numeric division keeps 20 decimals; see Pitfalls for the exception.

Analytic extensions work as well: GROUP BY ALL, QUALIFY, SELECT * EXCLUDE (col), FROM-first queries, list and struct values.

```sql
SELECT TRY_CAST(raw_value AS INTEGER) AS n FROM staging.input WHERE TRY_CAST(raw_value AS INTEGER) IS NOT NULL;
```

TRY_CAST returns NULL where a plain cast would fail the whole statement.

```sql
SELECT stddev(amount::DOUBLE PRECISION), sqrt(total::DOUBLE PRECISION) FROM sales.summary;
```

sqrt, exp, ln, power, stddev and variance reject NUMERIC arguments (SQLSTATE 0A000): cast to DOUBLE PRECISION first. sum, avg, min and max take NUMERIC as is.

```sql
SELECT list_transform([1, 2, 3], lambda x: x + 1);
```

Lambdas are written lambda x: expr. The arrow form x -> expr is rejected.

## Pitfalls

- A statement that uses GROUP BY ALL, ORDER BY ALL, QUALIFY, SELECT * EXCLUDE or REPLACE, FROM-first, [..] or {..} values, TRY_CAST, INTERVAL 1 DAY or CREATE MACRO is computed with the engine rules, without a warning. For PostgreSQL results put the calculation in a plain view and query that view, or leave these out. What differs: 7 / 2 is 3.5, round(2.5::float8) is 3, a negative start in substr counts from the end, and text = integer compares instead of failing. CREATE TABLE AS and INSERT store these values.
- Strings take single quotes. "north" is a column name, so WHERE region = "north" fails with SQLSTATE 42703.
- Identifiers are not case-sensitive, even when quoted. Text compares by code point: 'B' sorts before 'a'. Use lower(a) = lower(b) or ILIKE to ignore case.
- PIVOT is rejected (SQLSTATE 42501). Write one sum(x) FILTER (WHERE key = 'value') per output column instead.
- format() is the PostgreSQL one: format('%s-%s', a, b). For number formatting use to_char, round or printf.
- INSERT, UPDATE or DELETE inside WITH is rejected. Run the write on its own with RETURNING, then use the values in the next call.
- SELECT ... INTO is rejected, and CREATE TEMP TABLE and TRUNCATE count as DDL.
- ON CONFLICT needs a primary key or unique constraint on the target columns.
- Reading files (read_csv, a quoted path in FROM) is rejected for ordinary accounts.
- PostgreSQL storage functions such as pg_total_relation_size do not exist. A missing function is SQLSTATE 42883.
- 'name'::regclass needs the schema: 'sales.orders'::regclass.

## Next

- [analytics](analytics.md)
- [errors](errors.md)
- [overview](overview.md)
