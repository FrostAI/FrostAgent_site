# 安全审计与计费

## frostctl security audit list

```txt
frostctl security audit list --instance <ID> [--limit <条数>] [--offset <偏移>]
```

按实例筛选安全审计事件，然后按新到旧分页。`--limit` 接受 1–1000，默认 100；`--offset` 指跳过的匹配条数，接受 0–10000。审计只保留最近最多 1000 条事件；查询期间有事件新增或淘汰时，不同页的结果可能移动。

## frostctl security audit show

```txt
frostctl security audit show <事件 ID> --instance <ID>
```

按事件 ID 查看一条留存的审计记录。先从 `audit list` 的结果取得 ID。

```bash
frostctl security audit list --instance INSTANCE_ID --limit 20 --output json
frostctl security audit show EVENT_ID --instance INSTANCE_ID
```

## frostctl billing status

```txt
frostctl billing status
```

查看各实例的计费开关和部署共享的连接配置。不需要选择实例，不发起连通性测试；缺少连接健康证据时显示 `unobserved`，不应解读为连接失败。

另见[安全控制](../operations/security)和[计费](../integrations/billing)。
