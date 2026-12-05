# frostctl logs

查询 FrostAgent 留存的日志。使用 `--instance <ID>` 选择实例日志，或使用 `--scope control-plane` 选择控制面日志；二者不可同时指定。下文将这一选择记作 `<范围>`。

## frostctl logs list

```txt
frostctl logs list <范围> [筛选选项] [--limit <条数>] [--cursor <游标>]
```

返回一页留存日志。`--limit` 接受 1–10000，默认 50；如需继续查询，把 JSON 结果中的 `data.pagination.pageToken` 作为下一次的 `--cursor`，并保留原筛选条件。

## frostctl logs tail

```txt
frostctl logs tail <范围> [筛选选项] [--limit <条数>] [--cursor <游标>] [--follow]
```

先查询现有日志；`--follow` 继续接收新事件。实时流是尽力交付，断开期间可能漏掉事件；需要核对历史时重新查询留存日志。实时消费时建议用 `--output jsonl` 并按需延长 `--timeout`。

```bash
frostctl logs tail --scope control-plane --follow --output jsonl --timeout 5m
```

## frostctl logs show

```txt
frostctl logs show <错误 UUID> <范围> [--include-payload]
```

按错误 UUID 查日志。`--include-payload` 会读取完整诊断内容，输出可能包含敏感数据，请勿直接公开分享。

## frostctl logs stats

```txt
frostctl logs stats <范围> [筛选选项]
```

查看日志统计，不使用分页选项。查询结果中的 `coverage` 用于判断留存时间范围、容量和持久化情况，不等同于故障发生以来的完整记录。

## frostctl logs export

```txt
frostctl logs export <范围> --file <路径> [筛选选项] [--limit <每页条数>] [--cursor <游标>]
```

分页导出留存日志到客户端上的 JSONL 文件；`--limit` 是每页条数，而不是整个文件的总条数。不指定 `--until` 时以开始导出时的时间为上界。导出失败可能留下 `<路径>.partial`，结果会标记 `complete=false`（如已建立导出结果）。

## frostctl logs clear

```txt
frostctl logs clear <范围> --confirm
```

永久清空选中范围的内存和磁盘历史。不能按筛选条件只清理部分日志。执行前请核对范围，并视需要先导出日志。

## 筛选选项

| 选项 | 说明 |
| --- | --- |
| `--since <时间>`、`--until <时间>` | 时间范围，使用 RFC 3339，例如 `2026-01-01T00:00:00Z`。 |
| `--level <级别>` | 最低级别：`debug`、`info`、`warn` 或 `error`。 |
| `--source <来源>` | 按日志来源筛选。 |
| `--trace <ID>` | 按 Trace ID 筛选。 |
| `--search <文本>` | 按文本搜索。 |

控制面日志保存在服务端数据目录的 `control-plane-logs`，容量为 128 MiB，按容量淘汰，不按天过期。实例日志由实例设置 `LOG_STORAGE_MIB` 控制。

另见 [`frostctl trace`](./trace) 和[日志与故障排查](../operations/troubleshooting)。
