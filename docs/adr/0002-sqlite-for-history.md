# SQLite for the history, not DuckDB

The history is about 0.5 numeric rows per second per UPS plus rollups, and the release matrix is
`CGO_ENABLED=0` for linux/amd64 + linux/arm64 exactly like ProxDnx. We decided on SQLite through
`modernc.org/sqlite` (pure Go) and rejected DuckDB: `duckdb-go/v2` needs CGO, a C++ cross-toolchain
per target and a 127 MB static archive for arm64, in exchange for analytical features this size
never uses.

## Consequences

- On Go 1.24 the driver is pinned to `modernc.org/sqlite` v1.46.1 (the last tag built for 1.24);
  CI runs with `GOTOOLCHAIN=local` so a stray bump fails loudly instead of silently pulling Go 1.25+.
- v1.46.1 bundles SQLite 3.51.2, which carries the WAL-reset bug fixed in 3.51.3 →
  `db.SetMaxOpenConns(1)` until the pin moves.
- Storage is the one dependency that is expensive to reverse: the store module is written against
  SQL. Everything else (`yaml.v3`, vendored uPlot) is drop-in replaceable.
