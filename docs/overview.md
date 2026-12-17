# Overview

What this server offers beyond plain SQL, and which tool to use for each job.

## When to use

Read this once at the start of a session, before the first query.

## Recipes

Find the data first. list_tables and list_columns return table and column comments; the comments say what the data means. Then profile a table before you aggregate it:

```sql
SUMMARIZE sales.orders;
```

```sql
DESCRIBE sales.orders;
```

Prefer a dedicated tool when tools/list has one for the job (listing, search); use execute_query for everything else. Features that are specific to this server each have a guide topic, listed under Next. Read the topic before the first use: the feature functions are not listed in the engine's function catalog, so searching the catalog for them finds nothing even though they can be called.

Changing rows is ordinary SQL, one statement per call:

```sql
INSERT INTO sales.orders (order_id, region, amount) VALUES (1001, 'APAC', 120.50);
```

## Pitfalls

- One statement per call. Every call is a new session: SET, temporary tables and transactions do not carry over to the next call.
- Error results carry error_type and sqlstate. SQLSTATE 42501 means the account is not allowed to run the statement: do not retry it, tell the user. The errors guide names the one exception.
- Read-write accounts can change rows but cannot run CREATE, ALTER or DROP. Those need a developer account.
- A result is cut at the row and byte limits ("truncated": true). Aggregate or add LIMIT instead of reading whole tables.

## Next

- [sql_dialect](sql_dialect.md)
- [analytics](analytics.md)
- [federation](federation.md)
- [vector](vector.md)
- [ai](ai.md)
- [errors](errors.md)
