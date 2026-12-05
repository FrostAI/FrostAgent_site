# frostctl instance

管理 FrostAgent 实例。先运行 `frostctl instance list` 取得实例 ID；名称不能代替 ID。

## 查看与启停

| 用法 | 说明 |
| --- | --- |
| `frostctl instance list` | 列出部署中的实例。 |
| `frostctl instance show <ID>` | 查看指定实例的元数据。 |
| `frostctl instance create --name <名称>` | 创建实例；新实例默认停用。 |
| `frostctl instance rename <ID> --name <名称>` | 修改实例名称。 |
| `frostctl instance enable <ID>` | 启用实例。 |
| `frostctl instance disable <ID>` | 停用实例。 |
| `frostctl instance restart <ID>` | 在同一生命周期操作中停止并重建运行时。 |

## frostctl instance config copy

```txt
frostctl instance config copy --from <源实例 ID> --instance <目标实例 ID>
```

替换目标实例的可导出设置，不复制运行数据或独立凭据。复制时会移除端点 URL 中的认证信息。操作前请确认源和目标没有写反，并备份目标实例。

## 删除实例

| 用法 | 说明 |
| --- | --- |
| `frostctl instance delete prepare <ID>` | 停止实例并标记为待删除。 |
| `frostctl instance delete cancel <ID>` | 取消待删除，实例仍保持停用。 |
| `frostctl instance delete confirm <ID> --backup <ZIP 路径> --confirm` | 重新校验客户端的备份文件，然后永久删除实例。 |

::: warning 删除不可撤销
先用 [`frostctl backup create`](./backup#frostctl-backup-create) 为该实例创建备份，再校验备份。ZIP 只记录实例名称，不记录能证明归属的实例 ID；`delete confirm` 会校验备份能否恢复，但不会证明它属于要删除的实例（`ownership` 显示 `not-provable`）。操作前请自行核对备份和实例 ID。
:::

## 示例

```bash
frostctl instance list --output json
frostctl instance show INSTANCE_ID
frostctl status --instance INSTANCE_ID
```

另见[运行状态与诊断](./diagnostics)和[备份与恢复](./backup)。
