# Federation

Querying other databases registered on this server, joining them with local tables, result cache.

## When to use

The user names a registered external server (an alias), or the data lives in another database such as PostgreSQL, MySQL, Oracle or SQL Server.

## Recipes

An administrator registers each external database under an alias. You cannot list the aliases: ask the user for the alias name and the kind of database. The function name starts with the driver prefix:

- pgs PostgreSQL, mys MySQL, ora Oracle, mss SQL Server, sqt SQLite, hna SAP HANA, chs ClickHouse
- trn Trino

The call is prefix_query(alias, remote SQL, bind values...), always in FROM. The remote SQL is written in the dialect of the remote database and must be a SELECT.

```sql
SELECT * FROM pgs_query('crm', 'SELECT id, name FROM customers WHERE segment = $1', 'gold');
```

Bind placeholders follow the remote driver: $1 for PostgreSQL, :1 for Oracle, ? for the others. Bind values must be literals.

Join remote rows with local tables. Filter inside the remote SQL so that few rows travel:

```sql
SELECT c.name, sum(o.amount) AS total FROM pgs_query('crm', 'SELECT id, name FROM customers WHERE segment = $1', 'gold') c JOIN sales.orders o ON o.customer_id = c.id GROUP BY c.name ORDER BY total DESC;
```

For slow remote data that changes rarely, the cached form takes a lifetime in seconds as the third argument:

```sql
SELECT * FROM pgs_querycache('crm', 'SELECT id, name FROM regions', 300);
```

## Pitfalls

- The prefix must match the registered driver. The error "alias is bound to driver ..." names the function to use instead.
- "ext db alias ... not attached" means no such alias on this server. Do not try to register it: CREATE SERVER is for administrators. Tell the user.
- The alias and the remote SQL are string literals: double every single quote inside the remote SQL. A subquery or expression as a bind value is rejected (SQLSTATE 22023).
- prefix_query in the SELECT list is rejected. Write SELECT * FROM prefix_query(...).
- prefix_querycache works only as a plain SELECT * FROM prefix_querycache(...). With WHERE, JOIN or LIMIT around it the call is rejected (SQLSTATE 0A000): put the filter inside the remote SQL, or use prefix_query.
- An error that starts with the function name and the alias comes from the remote database. Fix the remote SQL in the remote dialect.
- A remote table is not visible in list_tables or DESCRIBE. Ask the remote database for its own catalog through the same function.

## Next

- [sql_dialect](sql_dialect.md)
- [errors](errors.md)
