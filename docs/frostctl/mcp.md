# frostctl mcp

管理指定实例的 MCP 服务器与工具。普通查询隐藏命令和参数、环境变量、请求头、原始错误与 URL 中可能含认证信息的部分；不要将查询输出直接当作更新配置的输入文件。

## frostctl mcp server

| 用法 | 说明 |
| --- | --- |
| `frostctl mcp server list --instance <ID>` | 列出实例的 MCP 服务器。 |
| `frostctl mcp server show <服务器 ID> --instance <ID>` | 查看指定服务器的脱敏配置和状态。 |
| `frostctl mcp server sync <服务器 ID> --instance <ID>` | 主动连接服务器并同步其工具列表。 |
| `frostctl mcp server add --instance <ID> --file <路径>` | 从客户端 JSON 文件添加服务器。 |
| `frostctl mcp server update <服务器 ID> --instance <ID> --file <路径>` | 更新服务器；如果文件中有 `id`，必须与命令中的 ID 相同。 |
| `frostctl mcp server enable <服务器 ID> --instance <ID>` | 启用服务器。 |
| `frostctl mcp server disable <服务器 ID> --instance <ID>` | 停用服务器。 |
| `frostctl mcp server remove <服务器 ID> --instance <ID> --confirm` | 删除服务器配置，执行前请确认目标。 |

输入文件使用平铺 JSON 对象，`transportType` 支持 `stdio`、`streamable_http` 和 `sse`。`stdio` 对应 `command`、`args`、`env` 和 `workingDir`；HTTP 传输使用 `url` 和 `headers`。

```json
{
  "name": "Example",
  "enabled": false,
  "transportType": "streamable_http",
  "url": "https://mcp.example/mcp"
}
```

含请求头或环境变量凭据的输入文件应私下保管，不要提交到版本库。修改配置与执行同步前，先核对服务器地址或启动命令是否可信。

## frostctl mcp tool

| 用法 | 说明 |
| --- | --- |
| `frostctl mcp tool list --instance <ID> [--server <服务器 ID>]` | 列出 MCP 工具，可按服务器筛选。 |
| `frostctl mcp tool enable <服务器 ID> <工具名> --instance <ID>` | 启用指定服务器上的工具。 |
| `frostctl mcp tool disable <服务器 ID> <工具名> --instance <ID>` | 停用指定服务器上的工具。 |

工具名使用列表中该工具的 `name`。

## 示例

```bash
frostctl mcp server list --instance INSTANCE_ID
frostctl mcp tool list --instance INSTANCE_ID --server SERVER_ID --output json
```

另见 [MCP 服务器接入](../integrations/mcp)。
