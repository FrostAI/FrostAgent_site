# frostctl session

查看实例的会话。模型上下文、持久化聊天原文和工具调用档案是不同的数据来源；档案为空时，先看返回的 `coverage`。

## 查询会话

| 用法 | 说明 |
| --- | --- |
| `frostctl session list --instance <ID> [--platform <平台>] [--limit <条数>] [--cursor <游标>]` | 列出可查询会话。会话 ID 见 `data.sessions[].sessionId`。 |
| `frostctl session inspect <会话 ID> --instance <ID> [--include-prompt]` | 查看模型上下文；可选完整 Prompt。 |
| `frostctl session history <会话 ID> --instance <ID> [--limit <条数>] [--cursor <游标>] [--after <时间>] [--before <时间>]` | 查看持久化聊天原文，时间使用 RFC 3339。 |
| `frostctl session tools <会话 ID> --instance <ID> [--limit <条数>]` | 列出归档的工具调用。调用 ID 见 `data.calls[].refId`。 |

会话列表的下一页用 `data.pagination.pageToken`；消息历史则用 `data.nextPageToken`。将对应值传给 `--cursor`。

## frostctl session tool show

```txt
frostctl session tool show <会话 ID> <调用 ID> --instance <ID> [--include-result] [--offset <字符偏移>]
```

默认查看调用参数；`--include-result` 还会读取原始结果。长结果按字符分页，用 `data.result.resultNextOffset` 作为下一次的 `--offset`。调用参数、结果、Prompt 和聊天原文均可能含有敏感信息。

## frostctl session summary clear

```txt
frostctl session summary clear <会话 ID> --instance <ID> --confirm
```

清除指定群会话的摘要。该命令不是删除聊天记录；执行前请确认实例和会话 ID。

## 示例

```bash
frostctl session list --instance INSTANCE_ID --platform onebot --output json
frostctl session history SESSION_ID --instance INSTANCE_ID --limit 20
frostctl session tools SESSION_ID --instance INSTANCE_ID
```

另见[会话与 Prompt](../usage/sessions)和[处理时间线](./trace)。
