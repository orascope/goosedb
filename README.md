# GooseDB

**GooseDB** is an analytical database server that speaks the PostgreSQL wire
protocol. One server gives you SQL analytics, vector search, queries over other
databases, and a built-in MCP endpoint for AI agents.

Official website: **[www.goosedb.net](https://www.goosedb.net)** · [한국어](README.ko.md)

> **Status: no public download yet.**
> The first public binary release is expected in 2027 and will appear under
> [Releases](../../releases). Until then this repository holds documentation
> and the issue tracker. It does not contain source code and never will.

## What it does

- **PostgreSQL compatible access** — connect with `psql` and PostgreSQL drivers.
- **Analytics** — window functions, `SUMMARIZE`, `QUALIFY`, time buckets,
  date-partitioned tables. See [analytics](docs/analytics.md).
- **Other databases** — query PostgreSQL, MySQL, Oracle, SQL Server, SQLite,
  SAP HANA, ClickHouse and Trino, and join the result with local tables.
  See [federation](docs/federation.md).
- **Vector and keyword search** — in SQL, next to your other data.
  See [vector](docs/vector.md).
- **AI functions** — text-to-SQL, summaries and embeddings with a model you
  configure. See [ai](docs/ai.md).
- **MCP server built in** — agents list tables, run queries and read the same
  guides as in [`docs/`](docs/overview.md).

## Planned editions

One binary per platform serves both editions. Without a license key it runs as
GooseDB Free; with a key it runs as GooseDB Enterprise.

| | GooseDB Free | GooseDB Enterprise |
|---|---|---|
| Features | all | all |
| Commercial production use | yes | yes |
| Sessions per instance | 10 client + 2 admin/MCP | as licensed |
| Technical support | no | yes |
| License key | not needed | required |

## Planned terms of GooseDB Free

GooseDB is proprietary software. GooseDB Free costs nothing within the limit
below, but it is not open source and the source code is not published.

- Free for any use, including commercial production and embedding in products
  you sell.
- All features included. No time, data-size or company-size limit. No sign-up
  and no license key.
- Each instance accepts 10 client sessions plus 2 admin/MCP sessions. The
  software enforces the limit. Connection pooling is allowed.
- The unmodified binary may be redistributed together with its notices.
- A separate agreement is needed to offer GooseDB itself as a hosted database
  or to resell it as a standalone database.

**This is a summary of a plan, not a license.** The terms may change before
the first release. The `LICENSE` file shipped with the first public release
will be the only binding text.

## Planned platforms

macOS (Apple Silicon), Linux x86_64 and Linux arm64.

## Documentation

| Topic | |
|---|---|
| [overview](docs/overview.md) | What the server offers and where to start |
| [sql_dialect](docs/sql_dialect.md) | Which PostgreSQL syntax works and what to write instead |
| [analytics](docs/analytics.md) | Aggregation, window functions, time buckets, partitions |
| [federation](docs/federation.md) | Querying other databases |
| [vector](docs/vector.md) | Similarity and keyword search |
| [ai](docs/ai.md) | Built-in AI functions |
| [errors](docs/errors.md) | Which errors to fix and which to report |

AI agents: start with [AGENTS.md](AGENTS.md) or [llms.txt](llms.txt).

## Privacy

GooseDB does not send telemetry and does not contact a license server.

## Contact

- Questions and bug reports: [Issues](../../issues)
- Security reports: see [SECURITY.md](SECURITY.md), not public issues
- Licensing and OEM: [www.goosedb.net](https://www.goosedb.net)

Copyright © Orascope Co., Ltd. All rights reserved.
