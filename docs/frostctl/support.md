# frostctl support collect

```txt
frostctl support collect --since <RFC 3339 时间> --file <ZIP 路径>
```

收集用于故障排查的 ZIP。`--since` 为日志起始时间，`--file` 为运行 CLI 的机器上的输出路径。命令收集部署和各实例的日志元数据、配置状态、诊断状态及环境信息，不收集配置值、端点 URL、日志原文、Prompt、聊天内容或工具调用内容。

```bash
frostctl support collect --since 2026-01-01T00:00:00Z --file support.zip
```

归档中的 `manifest.json` 记录起始时间、完整性和警告；日志元数据文件记录各范围的覆盖情况。组件不可用或采集遭截断时，仍可能留下 ZIP，但 `complete` 为 `false`，命令返回失败。分享前请检查归档中仍保留的实例 ID、时间戳等元数据。

另见[运行状态与诊断](./diagnostics)和[日志](./logs)。
