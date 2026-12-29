# clickhouse

[English](README.md) | 简体中文

基于 `grove.http` 与 `gzip` 构建的轻量纯 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0`）ClickHouse HTTP 与 Native TCP 协议客户端。

## 特性

- **ClickHouse Native TCP 线协议编解码**：纯 Sans-IO LEB128 varint、`ClientHello` / `ServerHello`、`ClientQuery`、列式 `Data` 块（`UInt64`、`Int64`、`Float64`、`String`）、`Progress`、`Exception`、`Pong` 与 `EndOfStream`，内置严格预分配上限（`NativeCodecLimits`）。
- **流式 `StreamRows` 游标**：增量分块安全的 `JSONEachRow` 与 `TabSeparatedWithNamesAndTypes` 行解析器，支持有界行缓冲与回调提前终止。
- **多节点 `ClusterClient` 与 `EndpointPool`**：基于 `std.sync.RwLock` 的线程安全轮询负载均衡，支持不健康节点冷却以及在传输/超时/5xx 错误时自动故障转移。

- **参数化查询**：通过经过校验的 `?param_<name>=<url-encoded>` 绑定参数（键名严格匹配 `[A-Za-z_][A-Za-z0-9_]{0,63}`），零 SQL 字符串拼接。
- **有界格式解析**：内置严格的 `JSONEachRow`（`maxDepth = 128`，基于零分配 RFC 8259 快路径 + `std.json` 回退实现重复键拒绝，并提供可复用 `ParseJsonEachRowInto`）与 `TabSeparatedWithNamesAndTypes`（`ChResult { columns, types, rowsJson }`，连续缓冲零拷贝行切片）解析器，执行字节数、行数与列数预算校验。
- **gzip 批量写入**：`InsertJsonEachRow` / `EncodeJsonEachRowBatchInto` 单遍校验单行 JSON（拒绝嵌入 `\r`/`\n`/`\0`），在 `useGzip = true` 时自动执行 RFC 1952 `gzip` 压缩上传。
- **会话头与安全加固**：`baseUrl` 仅允许 `http://` 与 `https://`（拒绝 userinfo、query、fragment 及控制字符）；校验 `table` 标识（`[A-Za-z_][A-Za-z0-9_.]{0,127}` 且禁 `..` 与尾点）；自动注入 `X-ClickHouse-Database`/`User`/`Key`；支持 `readonly=1` 模式并禁用 HTTP 重定向（`followRedirects = false`）。
- **离线 CI 与跨端友好**：网络传输层位于 `@file:When(BuildTarget.HAS_NET)` 的 `src/client.lin` 中；全套测试采用 `:0` 环回 mock HTTP 服务器，零外网依赖。

## 安装

```toml
[dependencies]
"lin-community/clickhouse" = "0.1.5"
```

需要 Lin `>=0.22.0-rc.1`。依赖：`lin-community/grove >= 0.7.0`（`features = ["http"]`）、`lin-community/gzip >= 0.3.0`。

## 快速上手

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

## 公开 API

- 错误类型：`ClickHouseErrorKind`（`InvalidConfig`、`Http`、`Query`、`Parse`、`LimitExceeded`、`Timeout`、`Io`）、`ClickHouseError`（`kind`、`code`、`status`、`message`、`KindName()`、`ToString()`）
- 配置与结果：`ClickHouseConfig`、`ChResult`
- 客户端（`HAS_NET`）：`ClickHouseClient.New(cfg)`、`Ping(self)`、`QueryJsonEachRow(self, sql, params)`、`QueryTsv(self, sql, params)`、`InsertJsonEachRow(self, table, rowsJson)`、`Close(self)`
- 集群故障转移：`DEFAULT_FAILOVER_COOLDOWN_MS`、`EndpointPool`（`New`、`Endpoints`、`HealthyCountAt`、`SelectNextAt`、`MarkFailureAt`、`MarkSuccess`）、`IsClusterFailoverError`、`ClusterClient`（`New`、`HealthyCount`、`Ping`、`QueryJsonEachRow`、`QueryTsv`、`InsertJsonEachRow`、`Close`）
- 流式游标（Sans-IO）：`StreamFormat`（`JsonEachRow`、`TabSeparatedWithNamesAndTypes`）、`StreamRows`（`New`、`Columns`、`Types`、`RowsDelivered`、`IsStopped`、`Feed`、`Finish`）
- Native TCP 编解码（Sans-IO）：`NativeCodecLimits`、`EncodeUvarint`、`DecodeUvarint`、`WriteChString`、`ReadChString`、`ClientHello`、`ServerHello`、`EncodeClientHello`、`DecodeClientHelloBody`、`EncodeServerHello`、`DecodeServerHelloBody`、`ClientQuery`、`EncodeClientQuery`、`DecodeClientQueryBody`、`NativeColumn`、`NamedNativeColumn`、`NativeBlock`、`EncodeNativeBlockPacket`、`EncodeNativeBlockPacketInto`、`DecodeNativeBlockBody`、`ServerProgress`、`ServerException`、`ServerPacket`、`EncodeServerProgress`、`EncodeServerException`、`EncodeServerEndOfStream`、`DecodeServerPacket`
- 纯函数助手（Sans-IO）：`ValidateBaseUrl`、`ValidateConfig`、`ValidateTableName`、`ValidateParamName`、`ValidateHeaderSafe`、`NormalizeBaseUrl`、`UrlEncodeComponent`、`BuildQueryUrl`、`BuildQueryUrlToBuilder`、`BuildInsertUrl`、`BuildPingUrl`、`EnsureFormat`、`ParseClickHouseError`、`ParseJsonEachRow`、`ParseJsonEachRowInto`、`ParseTsvWithNamesAndTypes`、`EncodeJsonEachRowBatch`、`EncodeJsonEachRowBatchInto`

## 性能基准（`Lin 0.22.0-rc.1`，Apple M6 `aarch64-macos`，`samples=5, time=200ms`）

实跑 `lin bench . --samples 5 --time 200ms`：

| 基准测试 | `0.1.4` 基线 | `0.1.5` | 加速比 | 吞吐 | 每次分配（`0.1.4` → `0.1.5`） |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchParseJsonEachRow1kInto`（复用 `List[String]`） | `2.0 ms` | **`273.8 us`** | **7.30x** | **`195.9 MB/s`** | `782.0 KB / 4010` → **`0 B / 0`** |
| `BenchParseJsonEachRow1k` | `2.0 ms` | **`275.2 us`** | **7.27x** | **`194.9 MB/s`** | `782.0 KB / 4010` → **`41.2 KB / 3`** |
| `BenchEncodeGzipBatch1k` | `3.2 ms` | **`1.4 ms`** | **2.29x** | **`38.7 MB/s`** | `1.4 MB / 4035` → **`643.0 KB / 33`** |
| `BenchParseTsv1k` | `612.3 us` | **`300.5 us`** | **2.04x** | **`54.0 MB/s`** | `234.7 KB / 3037` → **`83.9 KB / 30`** |
| `BenchBuildParamUrlToBuilder`（复用 `StringBuilder`） | `3.4 us` | **`1.9 us`** | **1.79x** | `-` | `1.0 KB / 20` → **`115 B / 2`** |
| `BenchBuildParamUrl` | `3.4 us` | **`2.2 us`** | **1.55x** | `-` | `1.0 KB / 20` → **`402 B / 4`** |
| `BenchEncodeJsonBatch1kRawInto`（非压缩，复用 `List[U8]`） | `-` | **`324.4 us`** | `-` | **`165.3 MB/s`** | **`0 B / 0`** |
| `BenchNativeBlockEncode1kInto`（1000 行 × 4 列，复用 `List[U8]`） | `-` | **`106.8 us`** | `-` | **`280.7 MB/s`** | **`0 B / 0`** |
| `BenchNativeBlockDecode1k`（1000 行 × 4 列） | `-` | **`182.8 us`** | `-` | **`164.0 MB/s`** | **`54.8 KB / 994`** |

## 测试

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

`Lin 0.22.0-rc.1` 实测：`12 passed`（`1.49s`），`--race` `12 passed`（`1.80s`），`0 unsafe`，`pure: true`。

## 已知限制（Known Limitations）

- Native TCP 当前提供纯 Sans-IO 线协议编解码器（`src/native_protocol.lin`）；托管网络客户端基于 HTTP 接口（`ClickHouseClient` / `ClusterClient`）。
- `QueryJsonEachRow` 与 `QueryTsv` 在内存中按 `maxResponseBytes` 有界缓冲完整响应体；如需分块增量处理请使用 `StreamRows`。
- `src/client.lin` 中将 `grove.http` 别名导入为 `gh`，用于规避与传递依赖 `std.http` 的模块短名冲突。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
