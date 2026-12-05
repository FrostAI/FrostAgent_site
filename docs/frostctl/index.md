# frostctl 手册

`frostctl` 是 FrostAgent 的管理命令行工具。它可以查询实例、调整配置、排查故障，以及备份和恢复实例。默认通过本机管理接口连接；管理其他部署时，每次调用都要指定 `--remote`。

如果还没有安装命令行工具或初始化管理令牌，先看[安装与连接](./setup)。

## 常用命令

以下命令在能连接 FrostAgent 的终端运行。本机连接要求对应平台的管理员权限；先从实例列表取得 ID，再替换示例中的 `INSTANCE_ID`。

```bash
frostctl instance list
frostctl status --instance INSTANCE_ID
frostctl logs list --instance INSTANCE_ID --level error --limit 20
```

## 命令索引

| 命令 | 用途 |
| --- | --- |
| [`help`、`schema`、`version`](./cli) | 查看命令、参数和版本 |
| [`bootstrap`](./bootstrap) | 初始化第一个管理令牌 |
| [`remote`](./remote) | 管理保存在客户端的 HTTPS 连接和凭据 |
| [`instance`](./instance) | 查看、创建、启停和删除实例 |
| [`status`、`doctor`、`adapter`、`storage`](./diagnostics) | 查看运行状态、诊断、OneBot 和数据库 |
| [`config`](./config) | 查询、校验、导出和更新设置 |
| [`model`](./model) | 管理共享模型端点和实例路由 |
| [`mcp`](./mcp) | 管理 MCP 服务器与工具 |
| [`logs`](./logs) | 查询、跟踪、导出和清空日志 |
| [`trace`](./trace) | 用 Trace ID 或错误 UUID 追踪处理记录 |
| [`session`](./session) | 查看会话上下文、消息历史和工具调用 |
| [`security`、`billing`](./security-billing) | 查询安全审计和计费状态 |
| [`backup`](./backup) | 创建、校验和恢复实例备份 |
| [`support`](./support) | 收集排障用的诊断包 |

## 帮助主题

- [通用选项、输出格式与退出码](./cli)
- [本机与远程连接、环境变量](./setup)

手册按 [FrostAgent `main`（`b80f51d6`）的命令定义](https://github.com/GuaiZai233/FrostAgent/blob/b80f51d6/internal/frostctl/schema.go)编写。使用其他版本时，以该版本的 `frostctl help <命令>` 和 `frostctl schema --output json` 为准。
