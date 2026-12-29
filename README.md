# clickhouse

English | [简体中文](README.zh-CN.md)

Lightweight pure-Lin ClickHouse HTTP & Native TCP protocol client built on `grove.http` and `gzip` for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **ClickHouse Native TCP Wire Codec**: Pure Sans-IO LEB128 varint, `ClientHello` / `ServerHello`, `ClientQuery`, columnar `Data` blocks (`UInt64`, `Int64`, `Float64`, `String`), `Progress`, `Exception`, `Pong`, and `EndOfStream` with strict pre-allocation caps (`NativeCodecLimits`).
- **Streaming `StreamRows` Cursor**: Incremental chunk-safe `JSONEachRow` and `TabSeparatedWithNamesAndTypes` line parser with bounded line buffer and callback early termination.
- **Multi-Endpoint `ClusterClient` & `EndpointPool`**: Thread-safe (`std.sync.RwLock`) round-robin load balancing with unhealthy-node cooldown and automatic failover on transport/timeout/5xx errors.
- **Parameterized Queries**: Binds typed placeholders using validated `?param_<name>=<url-encoded>` query parameters (`[A-Za-z_][A-Za-z0-9_]{0,63}`) with zero SQL string interpolation.
- **Bounded Format Parsers**: Strict `JSONEachRow` (`maxDepth = 128`, duplicate key rejection via `std.json`) and `TabSeparatedWithNamesAndTypes` (`ChResult { columns, types, rowsJson }`) parsers enforcing byte, row, and column budgets.
- **Gzip Batch Inserts**: `InsertJsonEachRow` validates every row as single-line JSON (rejecting embedded `\r`/`\n`/`\0`) and compresses payloads with RFC 1952 `gzip` when `useGzip = true`.
- **Session & Security Hardening**: Strictly restricts `baseUrl` to `http://` or `https://` (no userinfo, query string, fragment, or control bytes), validates `table` identifiers (`[A-Za-z_][A-Za-z0-9_.]{0,127}` without `..`/trailing `.`), sends `X-ClickHouse-Database`/`User`/`Key` headers, supports `readonly=1` mode, and disables HTTP redirects (`followRedirects = false`).
- **Offline CI & Cross-Target Ready**: Transport code in `src/client.lin` is isolated behind `@file:When(BuildTarget.HAS_NET)`. All tests use an ephemeral loopback (`:0`) mock HTTP server with zero external network dependency.

## Installation

```toml
[dependencies]
"lin-community/clickhouse" = "0.1.3"
```

Requires Lin `>=0.22.0`. Dependencies: `lin-community/grove >= 0.7.0` (`features = ["http"]`), `lin-community/gzip >= 0.3.0`.

## Quick Start

```lin
import clickhouse

pub fun Main() -> I64 {
	let cfg = clickhouse.ClickHouseConfig{
		baseUrl: "http://127.0.0.1:8123"
		database: "default"
		user: "default"
		password: ""
		useGzip: true
		timeoutMs: 15000
		maxResponseBytes: 33554432
		readonly: false
	}
	let cli = match clickhouse.ClickHouseClient.New(cfg) {
		.Ok(c) => c
		.Err(_) => return 1
	}
	defer { cli.Close() }

	match cli.Ping() {
		.Ok(_) => .()
		.Err(_) => return 2
	}

	var params = Map[String, String].New()
	params.Set("tag", "alpha")
	match cli.QueryJsonEachRow("SELECT id, name FROM events WHERE tag = {tag:String}", params) {
		.Ok(rows) => {
			Println("rows: " + rows.Len().ToString())
		}
		.Err(_) => return 3
	}

	let batch: List[String] = ["{\"id\":1,\"name\":\"lin\"}"]
	match cli.InsertJsonEachRow("default.events", batch) {
		.Ok(_) => 0
		.Err(_) => 4
	}
}
```

## Public API

- Errors: `ClickHouseErrorKind` (`InvalidConfig`, `Http`, `Query`, `Parse`, `LimitExceeded`, `Timeout`, `Io`), `ClickHouseError` (`kind`, `code`, `status`, `message`, `KindName()`, `ToString()`)
- Types: `ClickHouseConfig`, `ChResult`
- Client (`HAS_NET`): `ClickHouseClient.New(cfg)`, `Ping(self)`, `QueryJsonEachRow(self, sql, params)`, `QueryTsv(self, sql, params)`, `InsertJsonEachRow(self, table, rowsJson)`, `Close(self)`
- Cluster failover: `DEFAULT_FAILOVER_COOLDOWN_MS`, `EndpointPool` (`New`, `Endpoints`, `HealthyCountAt`, `SelectNextAt`, `MarkFailureAt`, `MarkSuccess`), `IsClusterFailoverError`, `ClusterClient` (`New`, `HealthyCount`, `Ping`, `QueryJsonEachRow`, `QueryTsv`, `InsertJsonEachRow`, `Close`)
- Streaming cursor (Sans-IO): `StreamFormat` (`JsonEachRow`, `TabSeparatedWithNamesAndTypes`), `StreamRows` (`New`, `Columns`, `Types`, `RowsDelivered`, `IsStopped`, `Feed`, `Finish`)
- Native TCP wire codec (Sans-IO): `NativeCodecLimits`, `EncodeUvarint`, `DecodeUvarint`, `WriteChString`, `ReadChString`, `ClientHello`, `ServerHello`, `EncodeClientHello`, `DecodeClientHelloBody`, `EncodeServerHello`, `DecodeServerHelloBody`, `ClientQuery`, `EncodeClientQuery`, `DecodeClientQueryBody`, `NativeColumn`, `NamedNativeColumn`, `NativeBlock`, `EncodeNativeBlockPacket`, `DecodeNativeBlockBody`, `ServerProgress`, `ServerException`, `ServerPacket`, `EncodeServerProgress`, `EncodeServerException`, `EncodeServerEndOfStream`, `DecodeServerPacket`
- Helpers (Sans-IO): `ValidateBaseUrl`, `ValidateConfig`, `ValidateTableName`, `ValidateParamName`, `ValidateHeaderSafe`, `NormalizeBaseUrl`, `UrlEncodeComponent`, `BuildQueryUrl`, `BuildInsertUrl`, `BuildPingUrl`, `EnsureFormat`, `ParseClickHouseError`, `ParseJsonEachRow`, `ParseTsvWithNamesAndTypes`, `EncodeJsonEachRowBatch`

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` (`lin 0.20.2`, `aarch64-macos`):

| Benchmark | Median | +/- | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseJsonEachRow1k` | `7.9 ms` | `10.3%` | `6.8 MB/s` | `844.5 KB` | `5010` |
| `BenchParseTsv1k` | `10.0 ms` | `11.3%` | `1.6 MB/s` | `357.9 KB` | `10925` |
| `BenchEncodeGzipBatch1k` | `11.0 ms` | `17.8%` | `4.9 MB/s` | `1.6 MB` | `5036` |
| `BenchBuildParamUrl` | `17.4 us` | `0.8%` | `-` | `1.0 KB` | `20` |

## Testing

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

Verified on `lin 0.20.2`: `7 passed` (`7.67s`) and `--race -v` `7 passed` (`7.98s`).

## Known Limitations

- Native TCP support provides pure Sans-IO wire codecs (`src/native_protocol.lin`); the managed socket transport uses the HTTP interface (`ClickHouseClient` / `ClusterClient`).
- `QueryJsonEachRow` and `QueryTsv` buffer bounded responses up to `maxResponseBytes` in memory; use `StreamRows` for incremental chunk-by-chunk line processing.
- In `src/client.lin`, `grove.http` is imported with alias `gh` to avoid module short-name collision with transitive `std.http`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
