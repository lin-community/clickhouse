# clickhouse

[English](README.md) | 简体中文

基于 `grove.http` 与 `gzip` 构建的轻量纯 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0`）ClickHouse HTTP 与 Native TCP 协议客户端。

## 特性

- **ClickHouse Native TCP 线协议编解码**：纯 Sans-IO LEB128 varint、`ClientHello` / `ServerHello`、`ClientQuery`、列式 `Data` 块（`UInt64`、`Int64`、`Float64`、`String`）、`Progress`、`Exception`、`Pong` 与 `EndOfStream`，内置严格预分配上限（`NativeCodecLimits`）。
- **流式 `StreamRows` 游标**：增量分块安全的 `JSONEachRow` 与 `TabSeparatedWithNamesAndTypes` 行解析器，支持有界行缓冲与回调提前终止。
- **多节点 `ClusterClient` 与 `EndpointPool`**：基于 `std.sync.RwLock` 的线程安全轮询负载均衡，支持不健康节点冷却以及在传输/超时/5xx 错误时自动故障转移。

- **参数化查询**：通过经过校验的 `?param_<name>=<url-encoded>` 绑定参数（键名严格匹配 `[A-Za-z_][A-Za-z0-9_]{0,63}`），零 SQL 字符串拼接。
- **有界格式解析**：内置严格的 `JSONEachRow`（`maxDepth = 128`，基于 `std.json` 拒绝重复键）与 `TabSeparatedWithNamesAndTypes`（`ChResult { columns, types, rowsJson }`）解析器，执行字节数、行数与列数预算校验。
- **gzip 批量写入**：`InsertJsonEachRow` 逐行校验单行 JSON（拒绝嵌入 `\r`/`\n`/`\0`），在 `useGzip = true` 时自动执行 RFC 1952 `gzip` 压缩上传。
- **会话头与安全加固**：`baseUrl` 仅允许 `http://` 与 `https://`（拒绝 userinfo、query、fragment 及控制字符）；校验 `table` 标识（`[A-Za-z_][A-Za-z0-9_.]{0,127}` 且禁 `..` 与尾点）；自动注入 `X-ClickHouse-Database`/`User`/`Key`；支持 `readonly=1` 模式并禁用 HTTP 重定向（`followRedirects = false`）。
- **离线 CI 与跨端友好**：网络传输层位于 `@file:When(BuildTarget.HAS_NET)` 的 `src/client.lin` 中；全套测试采用 `:0` 环回 mock HTTP 服务器，零外网依赖。

## 安装

```toml
[dependencies]
"lin-community/clickhouse" = "0.1.3"
```

需要 Lin `>=0.22.0`。依赖：`lin-community/grove >= 0.7.0`（`features = ["http"]`）、`lin-community/gzip >= 0.3.0`。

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
- Native TCP 编解码（Sans-IO）：`NativeCodecLimits`、`EncodeUvarint`、`DecodeUvarint`、`WriteChString`、`ReadChString`、`ClientHello`、`ServerHello`、`EncodeClientHello`、`DecodeClientHelloBody`、`EncodeServerHello`、`DecodeServerHelloBody`、`ClientQuery`、`EncodeClientQuery`、`DecodeClientQueryBody`、`NativeColumn`、`NamedNativeColumn`、`NativeBlock`、`EncodeNativeBlockPacket`、`DecodeNativeBlockBody`、`ServerProgress`、`ServerException`、`ServerPacket`、`EncodeServerProgress`、`EncodeServerException`、`EncodeServerEndOfStream`、`DecodeServerPacket`
- 纯函数助手（Sans-IO）：`ValidateBaseUrl`、`ValidateConfig`、`ValidateTableName`、`ValidateParamName`、`ValidateHeaderSafe`、`NormalizeBaseUrl`、`UrlEncodeComponent`、`BuildQueryUrl`、`BuildInsertUrl`、`BuildPingUrl`、`EnsureFormat`、`ParseClickHouseError`、`ParseJsonEachRow`、`ParseTsvWithNamesAndTypes`、`EncodeJsonEachRowBatch`

## 性能基线（Performance Baselines）

在 `lin 0.20.2` / `aarch64-macos` 下实跑 `lin bench . --samples 5 --time 200ms`：

| 基准测试 | 中位数 | 波动 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseJsonEachRow1k` | `7.9 ms` | `10.3%` | `6.8 MB/s` | `844.5 KB` | `5010` |
| `BenchParseTsv1k` | `10.0 ms` | `11.3%` | `1.6 MB/s` | `357.9 KB` | `10925` |
| `BenchEncodeGzipBatch1k` | `11.0 ms` | `17.8%` | `4.9 MB/s` | `1.6 MB` | `5036` |
| `BenchBuildParamUrl` | `17.4 us` | `0.8%` | `-` | `1.0 KB` | `20` |

## 测试

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

`lin 0.20.2` 实测：`7 passed`（`7.67s`），`--race -v` `7 passed`（`7.98s`）。

## 已知限制（Known Limitations）

- Native TCP 当前提供纯 Sans-IO 线协议编解码器（`src/native_protocol.lin`）；托管网络客户端基于 HTTP 接口（`ClickHouseClient` / `ClusterClient`）。
- `QueryJsonEachRow` 与 `QueryTsv` 在内存中按 `maxResponseBytes` 有界缓冲完整响应体；如需分块增量处理请使用 `StreamRows`。
- `src/client.lin` 中将 `grove.http` 别名导入为 `gh`，用于规避与传递依赖 `std.http` 的模块短名冲突。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
