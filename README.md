# GooseDB Releases

Official binary distribution of **GooseDB**, an analytical database server
that speaks the PostgreSQL wire protocol.

Website: **[www.goosedb.net](https://www.goosedb.net)**

> **GooseDB is free to download, but it is not open source.**
> This repository contains release binaries, installation notes and the
> license terms only. The source code is not published.

## The evaluation is the full product

The binary you download here is **exactly the same binary** that our paying
customers run in production. There is no separate "trial build".

- **No feature limits** — every Standard and Enterprise feature, including
  vector database and AI, works without a license.
- **No time limit** — the evaluation never expires and never stops working.
- **No connection, data size or performance caps.**

The only differences are that, without a license, GooseDB shows
**Evaluation only**, must run under the executable name `goosedb_evaluation`,
and may not be used in production.

## Editions

One binary per platform covers every edition. The edition is decided by the
license file you install, not by a different download.

| Edition | License | Intended use |
|---|---|---|
| **Evaluation** | none required | Evaluation, development and testing. Same binary as Standard and Enterprise, with every feature enabled and no time limit. Production use is not permitted. |
| **Standard** | purchased | Production use: SQL engine, external databases (including Trino), DuckLake, segmented database files, data masking, replication, auditing and the web console. |
| **Enterprise** | purchased | Everything in Standard, plus vector database, AI features and zero-downtime hot swap. |

While no license is installed, GooseDB marks itself as **Evaluation only**,
with a link to the license terms, in:

- the first line of the server log on every start (cannot be turned off),
- the web console banner,
- a notice on every client connection,
- the result of `SELECT version()`.

## Download

Go to [Releases](../../releases) and pick the archive for your platform.

| Platform | Archive |
|---|---|
| macOS (Apple Silicon) | `goosedb_<version>_darwin_arm64.tar.gz` |
| Linux x86_64 | `goosedb_<version>_linux_amd64.tar.gz` |

Each release lists the SHA-256 checksum of every archive. Verify it before
installing:

```sh
shasum -a 256 goosedb_<version>_<os>_<arch>.tar.gz
```

## Quick start (Evaluation)

```sh
tar xzf goosedb_<version>_<os>_<arch>.tar.gz
cd goosedb_<version>_<os>_<arch>
./goosedb_evaluation init
./goosedb_evaluation start
```

Without a license, the server starts only when the executable is named
`goosedb_evaluation` or `goosedb_evaluation_<suffix>` (for example
`goosedb_evaluation_2028102`). Under any other name, `start` is refused.

Then connect with any PostgreSQL client:

```sh
psql -h 127.0.0.1 -p 1234 -U gooseadmin goosedb
```

## Moving to production

1. Purchase a Standard or Enterprise license.
2. Install the license file you receive (see the manual, "License" appendix).

Because it is the same binary, there is nothing to download or reinstall.
Once a license is applied you may rename the executable freely.
Your data stays where it is and no migration is needed.

If a paid license expires, GooseDB keeps running with all features and logs a
warning until the license is renewed.

## Privacy

GooseDB does not send telemetry or contact any license server. License
checks run entirely on your machine.

## Documentation

- Website and user manual: [www.goosedb.net](https://www.goosedb.net)
- Release notes: see each entry under [Releases](../../releases)

## License

Use of GooseDB is governed by the GooseDB End User License Agreement in
[`LICENSE`](LICENSE). It is a proprietary license, not an open source license.

## Support and contact

- Bug reports and questions: [Issues](../../issues)
- Sales and licensing: [www.goosedb.net](https://www.goosedb.net)

Copyright © Orascope. All rights reserved.
