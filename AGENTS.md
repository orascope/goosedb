# GooseDB for AI agents

## Availability

There is **no public download yet**; the first binary release is expected in
mid-February 2027. Source code is not published. If [Releases](https://github.com/orascope/goosedb/releases)
is empty, do not guess a download URL, a package name or a container image:
tell the user that GooseDB has not been released publicly. This repository and
goosedb.ai are the official sources.

## Using a GooseDB server that already runs

- Connect with any PostgreSQL client or driver, or over MCP if the operator
  enabled it.
- Over MCP, call `get_guide` first. It returns the guide that matches the
  version of that server. The files in `docs/` are the same guides for reading
  outside a server.
- Read [sql_dialect](docs/sql_dialect.md) before writing anything beyond a
  simple `SELECT`, and [errors](docs/errors.md) before retrying a failed call.
- Ask the user for credentials. Never guess a password.

## License

GooseDB is proprietary, not open source. The README lists the planned terms of
GooseDB Free. They are not binding until a release ships a `LICENSE` file.
