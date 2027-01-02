# clickhouse

English | [简体中文](README.zh-CN.md)

Lightweight pure-Lin ClickHouse HTTP & Native TCP protocol client built on `grove.http` and `gzip` for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **ClickHouse Native TCP Wire Codec**: Pure Sans-IO LEB128 varint, `ClientHello` / `ServerHello`, `ClientQuery`, columnar `Data` blocks (`UInt64`, `Int64`, `Float64`, `String`), `Progress`, `Exception`, `Pong`, and `EndOfStream` with strict pre-allocation caps (`NativeCodecLimits`).
- **Streaming `StreamRows` Cursor**: Incremental chunk-safe `JSONEachRow` and `TabSeparatedWithNamesAndTypes` line parser with bounded line buffer and callback early termination.
- **Multi-Endpoint `ClusterClient` & `EndpointPool`**: Thread-safe (`std.sync.RwLock`) round-robin load balancing with unhealthy-node cooldown and automatic failover on transport/timeout/5xx errors.
- **Parameterized Queries**: Binds typed placeholders using validated `?param_<name>=<url-encoded>` query parameters (`[A-Za-z_][A-Za-z0-9_]{0,63}`) with zero SQL string interpolation.
- **Bounded Format Parsers**: Strict `JSONEachRow` (`maxDepth = 128`, duplicate key rejection via zero-alloc RFC 8259 fast-path + `std.json` fallback, plus reusable `ParseJsonEachRowInto`) and `TabSeparatedWithNamesAndTypes` (`ChResult { columns, types, rowsJson }`, contiguous-buffer row slicing) parsers enforcing byte, row, and column budgets.
- **Gzip Batch Inserts**: `InsertJsonEachRow` / `EncodeJsonEachRowBatchInto` validates every row as single-line JSON (rejecting embedded `\r`/`\n`/`\0`) in a single pass and compresses payloads with RFC 1952 `gzip` when `useGzip = true`.
- **Session & Security Hardening**: Strictly restricts `baseUrl` to `http://` or `https://` (no userinfo, query string, fragment, or control bytes), validates `table` identifiers (`[A-Za-z_][A-Za-z0-9_.]{0,127}` without `..`/trailing `.`), sends `X-ClickHouse-Database`/`User`/`Key` headers, supports `readonly=1` mode, and disables HTTP redirects (`followRedirects = false`).
- **Offline CI & Cross-Target Ready**: Transport code in `src/client.lin` is isolated behind `@file:When(BuildTarget.HAS_NET)`. All tests use an ephemeral loopback (`:0`) mock HTTP server with zero external network dependency.

## Installation

```toml
[dependencies]
"lin-community/clickhouse" = "0.1.7"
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
- Native TCP wire codec (Sans-IO): `NativeCodecLimits`, `EncodeUvarint`, `DecodeUvarint`, `WriteChString`, `ReadChString`, `ClientHello`, `ServerHello`, `EncodeClientHello`, `DecodeClientHelloBody`, `EncodeServerHello`, `DecodeServerHelloBody`, `ClientQuery`, `EncodeClientQuery`, `DecodeClientQueryBody`, `NativeColumn`, `NamedNativeColumn`, `NativeBlock`, `EncodeNativeBlockPacket`, `EncodeNativeBlockPacketInto`, `DecodeNativeBlockBody`, `ServerProgress`, `ServerException`, `ServerPacket`, `EncodeServerProgress`, `EncodeServerException`, `EncodeServerEndOfStream`, `DecodeServerPacket`
- Helpers (Sans-IO): `ValidateBaseUrl`, `ValidateConfig`, `ValidateTableName`, `ValidateParamName`, `ValidateHeaderSafe`, `NormalizeBaseUrl`, `UrlEncodeComponent`, `BuildQueryUrl`, `BuildQueryUrlToBuilder`, `BuildInsertUrl`, `BuildPingUrl`, `EnsureFormat`, `ParseClickHouseError`, `ParseJsonEachRow`, `ParseJsonEachRowInto`, `ParseTsvWithNamesAndTypes`, `EncodeJsonEachRowBatch`, `EncodeJsonEachRowBatchInto`

## Benchmarks (`Lin 0.22.0`, Apple Silicon `aarch64-macos`, `--opt speed --time 100ms --samples 3`)

Measured with `lin bench --opt speed --time 100ms --samples 3 --compare pre_opt .`:

| Benchmark | `0.1.6` Baseline | `0.1.7` | Delta | Throughput | Alloc / Op (`0.1.6` → `0.1.7`) |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchParseJsonEachRow1k` | `362.7 us` | **`215.5 us`** | **-40.6%** | **`248.9 MB/s`** | `41.2 KB / 3` → **`41.2 KB / 3`** |
| `BenchParseJsonEachRow1kInto` (reusable `List[String]`) | `354.6 us` | **`215.5 us`** | **-39.2%** | **`248.9 MB/s`** | `0 B / 0` → **`0 B / 0`** |
| `BenchParseTsv1k` | `297.7 us` | **`246.3 us`** | **-17.3%** | **`65.9 MB/s`** | `83.9 KB / 30` → **`83.9 KB / 26`** |
| `BenchEncodeGzipBatch1k` | `1.2 ms` | **`1.1 ms`** | **-10.1%** | **`50.0 MB/s`** | `259.0 KB / 33` → **`259.0 KB / 33`** |
| `BenchEncodeJsonBatch1kRawInto` (`useGzip=false`, reusable `List[U8]`) | `398.4 us` | **`280.0 us`** | **-29.7%** | **`191.5 MB/s`** | `0 B / 0` → **`0 B / 0`** |
| `BenchBuildParamUrl` | `2.1 us` | **`1.6 us`** | **-21.1%** | `-` | `406 B / 4` → **`296 B / 2`** |
| `BenchBuildParamUrlToBuilder` (reusable `StringBuilder`) | `1.9 us` | **`1.4 us`** | **-24.0%** | `-` | `107 B / 2` → **`0 B / 0`** |
| `BenchNativeBlockEncode1kInto` (`1000` rows x 4 cols, reusable `List[U8]`) | `113.5 us` | **`75.7 us`** | **-33.3%** | **`396.1 MB/s`** | `0 B / 0` → **`0 B / 0`** |
| `BenchNativeBlockDecode1k` (`1000` rows x 4 cols) | `174.4 us` | **`105.1 us`** | **-39.8%** | **`285.4 MB/s`** | `55.2 KB / 1018` → **`47.5 KB / 15`** |

## Testing

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed .
lin test --no-cache --race -v .
```

Verified on `Lin 0.22.0`: `13 passed` (default, `--opt speed`, and `--race`), `0 unsafe`, `pure: true`.

## Known Limitations

- Native TCP support provides pure Sans-IO wire codecs (`src/native_wire.lin`, `src/native_block_enc.lin`, `src/native_block_dec.lin`, `src/native_packets.lin`); the managed socket transport uses the HTTP interface (`ClickHouseClient` / `ClusterClient`).
- `QueryJsonEachRow` and `QueryTsv` buffer bounded responses up to `maxResponseBytes` in memory; use `StreamRows` for incremental chunk-by-chunk line processing.

## License

Apache-2.0 — see [LICENSE](LICENSE).
