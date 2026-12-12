# 运行状态与诊断

## frostctl status

```txt
frostctl status --instance <ID>
```

查看指定实例的运行概览。使用 [`frostctl instance list`](./instance) 获取实例 ID。

## frostctl doctor

```txt
frostctl doctor [--instance <ID>] [--check <检查项> ...]
```

检查配置与已观测状态，不向模型发送请求，也不主动同步 MCP。`--check` 可重复。省略它时运行全部检查，因此必须提供实例 ID。

| `--check` | 是否要求 `--instance` |
| --- | --- |
| `management`、`storage` | 否 |
| `instance`、`onebot`、`model-router`、`dependencies` | 是 |

```bash
frostctl doctor --check management --check storage
frostctl doctor --instance INSTANCE_ID --output json
```

## frostctl adapter

| 用法 | 说明 |
| --- | --- |
| `frostctl adapter list --instance <ID>` | 查看实例的 OneBot 适配器状态。 |
| `frostctl adapter show onebot --instance <ID>` | 查看 OneBot 状态；当前只接受 `onebot`。 |

## frostctl storage status

```txt
frostctl storage status
```

查看部署的数据库连通性和数据库结构版本兼容性。不需要选择实例。

另见[日志](./logs)和[诊断包](./support)。
