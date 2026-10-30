# GooseDB Releases

Official binary distribution of **GooseDB**, an analytical database server
that speaks the PostgreSQL wire protocol.

> **GooseDB is free to download, but it is not open source.**
> This repository contains release binaries, installation notes and the
> license terms only. The source code is not published.

## Editions

One binary per platform covers every edition. The edition is decided by the
license file you install, not by a different download.

| Edition | License | Intended use |
|---|---|---|
| **Evaluation** | none required | Evaluation, development and testing. All features are enabled and there is no time limit. Production use is not permitted. |
| **Standard** | purchased | Production use: SQL engine, external databases (including Trino), DuckLake, segmented database files, data masking, replication, auditing and the web console. |
| **Enterprise** | purchased | Everything in Standard, plus vector database, AI features and zero-downtime hot swap. |

While no license is installed, GooseDB marks itself as **Evaluation only** in
the startup log, the web console, client connection notices and `version()`.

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

The evaluation binary must be named `goosedb_evaluation`, optionally followed
by a suffix such as `goosedb_evaluation_20281025`. Under any other name the
server refuses to start without a license.

```sh
tar xzf goosedb_<version>_<os>_<arch>.tar.gz
cd goosedb_<version>_<os>_<arch>
./goosedb_evaluation init
./goosedb_evaluation start
```

Then connect with any PostgreSQL client:

```sh
psql -h 127.0.0.1 -p 1234 -U gooseadmin goosedb
```

## Moving to production

1. Purchase a Standard or Enterprise license.
2. Install the license file you receive (see the manual, "License" appendix).
3. Optionally rename the binary — licensed installations may use any name;
   `goosedb_std` or `goosedb_ent` are suggested.

Your data stays where it is. No reinstall or data migration is needed.

If a paid license expires, GooseDB keeps running with all features and logs a
warning until the license is renewed.

## Privacy

GooseDB does not send telemetry or contact any license server. License
checks run entirely on your machine.

## Documentation

- User manual: _to be published_
- Release notes: see each entry under [Releases](../../releases)

## License

Use of GooseDB is governed by the GooseDB End User License Agreement in
[`LICENSE`](LICENSE). It is a proprietary license, not an open source license.

## Support and contact

- Bug reports and questions: [Issues](../../issues)
- Sales and licensing: _contact to be announced_

Copyright © Orascope. All rights reserved.
