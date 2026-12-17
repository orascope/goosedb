# Errors

How to react to an error result - which errors to fix and retry and which to report.

## When to use

A tool call returned an error and it is not obvious what to change.

## Recipes

An error result has three fields: error (the message), error_type and sqlstate. Decide by error_type first:

- SQLError: the engine refused or failed the statement. Use the sqlstate list below.
- Rejected: the call broke a rule of this server before anything ran, for example two statements in one call, an empty statement or a bad tool argument. Change the call.
- NotFound: the schema, table or topic named in a tool argument does not exist. List what exists, do not guess a second name.
- Timeout: the statement ran out of time. Do not send it again unchanged: filter, aggregate or add LIMIT.

Fix and retry, at most twice per statement:

- 42601 syntax error. The message points at the token.
- 42703 unknown column, 42P01 unknown table, 3F000 unknown schema. Look the name up with list_tables and list_columns.

```sql
SELECT table_schema, table_name FROM information_schema.tables WHERE table_name ILIKE '%order%';
```

- 42883 unknown function, or no version of it for these argument types. Add a cast, or read the guide topic of the feature.
- 53400 a query over an external database needs more memory than the server allows. Fetch fewer rows or columns in the remote SQL.
- 42803 a column is neither grouped nor aggregated. 42702 a column name is ambiguous: qualify it with the table alias.
- 22P02 a value does not parse as the target type: use TRY_CAST. 22012 division by zero: divide by NULLIF(x, 0). 22003 number out of range. 22008 date out of range.
- 22023 an argument has the wrong form. The message says which one.
- 0A000 the statement is valid but not supported here. The message usually names the replacement: follow it.

Do not retry, tell the user:

- 42501 the account is not allowed to do this. Another spelling of the same statement will be refused too. One exception: when the message says a name "expands to restricted file scan", the server read that table name as a file, and the statement may just be in the wrong form for that kind of table. If a guide covers that kind of table (get_guide with no arguments lists the guides), read it and fix the statement once. If none does, treat it as any other 42501.
- 23514 or 23505 the data breaks a constraint of the table.
- XX000 an internal error. Retry once at most.
- 08006 an external database could not be reached.

## Pitfalls

- Read the whole message before changing anything: it often contains the fix ("use: SELECT * FROM ...", "cast the arguments to double precision").
- Do not repeat a failed call unchanged, and do not loop on variations of a 42501.
- An empty result is not an error. Zero rows with no error means the filter matched nothing.
- "truncated": true is not an error either: the result was cut at the row or byte limit. Narrow the query instead of reading the rest.

## Next

- [sql_dialect](sql_dialect.md)
- [overview](overview.md)
