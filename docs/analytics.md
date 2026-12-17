# Analytics

Profiling, aggregation, window functions, time buckets and date-partitioned tables.

## When to use

The task asks for totals, rankings, trends, distributions, or "what is in this table".

## Recipes

Profile before you aggregate. SUMMARIZE returns one row per column: type, min, max, approximate distinct count, average, quartiles, row count and NULL percentage. It also takes a query.

```sql
SUMMARIZE SELECT region, amount FROM sales.orders WHERE day >= DATE '2026-01-01';
```

Top row per group, without a subquery:

```sql
SELECT region, day, amount FROM sales.orders QUALIFY row_number() OVER (PARTITION BY region ORDER BY amount DESC, id) = 1 ORDER BY region;
```

Running total by month:

```sql
SELECT date_trunc('month', day) AS month, sum(amount) AS total, sum(sum(amount)) OVER (ORDER BY date_trunc('month', day)) AS running FROM sales.orders GROUP BY 1 ORDER BY 1;
```

A cross-tab, one output column per value:

```sql
SELECT product, sum(amount) FILTER (WHERE region = 'north') AS north, sum(amount) FILTER (WHERE region = 'south') AS south FROM sales.orders GROUP BY product ORDER BY product;
```

Distribution and "the row where":

```sql
SELECT region, median(amount) AS median, quantile_cont(amount, 0.9) AS p90, arg_max(day, amount) AS best_day FROM sales.orders GROUP BY region ORDER BY region;
```

Also available: GROUP BY ROLLUP (a, b), time_bucket(INTERVAL '7 days', day), moving windows with RANGE BETWEEN INTERVAL '7 days' PRECEDING AND CURRENT ROW, ASOF JOIN for "latest row at or before", histogram(col), and USING SAMPLE 100 ROWS for a quick look.

Date-partitioned tables are named like events__pm (monthly) or events__pd (daily). Read the parent name and filter on the date key; only the matching periods are scanned.

```sql
SELECT count(*) FROM logs.events__pm WHERE ts >= DATE '2026-02-01' AND ts < DATE '2026-03-01';
```

A partitioned parent takes INSERT ... VALUES only, and all rows of one statement must fall in the same period. UPDATE and DELETE go to the child table of the period:

```sql
UPDATE logs.events__pm_202602 SET note = 'checked' WHERE id = 2;
```

## Pitfalls

- With QUALIFY, GROUP BY ALL or ORDER BY ALL in the statement, 7 / 2 is 3.5, not 3. Put the calculation in a plain view to get 3. See sql_dialect.
- PIVOT is rejected. Use the FILTER form above.
- stddev and variance reject NUMERIC columns: write stddev(amount::DOUBLE PRECISION).
- A column that is neither grouped nor aggregated fails with SQLSTATE 42803. GROUP BY ALL groups by every non-aggregated column.
- Aggregate on the server. Do not read rows and add them up yourself: results are cut at the row limit.
- date_trunc returns a timestamp. Cast with ::DATE when you need a date.
- The tables events__pm_202601, events__pm_202602 and so on are the periods of events__pm, not separate data sets. Do not sum the parent and its periods together.

## Next

- [sql_dialect](sql_dialect.md)
- [errors](errors.md)
