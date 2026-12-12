# 命令帮助与输出

## frostctl help

```txt
frostctl help [<命令>...]
```

`frostctl`、`frostctl help` 和 `frostctl --help` 均显示帮助首页。指定命令组或完整子命令可查看相应的用法、选项和约束，不需要连接服务端。

```bash
frostctl --help
frostctl model endpoint --help
frostctl model endpoint add --help
frostctl help model endpoint add
```

`--help` 必须紧跟在命令路径末尾，不带执行时的位置参数或其他选项。例如查询 `model endpoint add` 的帮助时，不要加 `--file`。

## frostctl schema

```txt
frostctl schema [<命令>...] [--output json]
```

输出 CLI 的命令定义，包括位置参数、选项类型、互斥或依赖条件、资源范围和输出格式。JSON 的命令列表位于 `data`。此命令不连接服务端；要查看服务端支持的设置字段，请用 [`frostctl config schema`](./config#frostctl-config-schema)。

```bash
frostctl schema logs tail --output json
```

## frostctl version

```txt
frostctl version [--server [--remote <名称>]]
```

默认显示本机 CLI 的版本和提交标识。`--server` 查询服务端版本；不指定 `--remote` 时连接本机。

## 通用选项

| 选项 | 说明 |
| --- | --- |
| `--output <格式>` | 默认 `table`，可用 `json`。只有 [`logs tail`](./logs#frostctl-logs-tail) 还支持 `jsonl`。 |
| `--timeout <时长>` | 最长等待时间，默认 `30s`。接受 `500ms`、`2m` 等正时长；超时不会撤销已提交的写入。 |
| `--remote <名称>` | 本次调用使用的 HTTPS 连接名称。只对连接服务端的操作有效。 |
| `--instance <ID>` | 对支持此选项的命令选定实例。与全局或控制面范围互斥。部分 `instance` 命令将 ID 作为位置参数。 |
| `--scope <范围>` | 对支持此选项的命令选择 `global`（全局设置或共享模型）、`instance`（需同时指定实例 ID）或 `control-plane`（控制面日志）。 |

语法中的 `<值>` 表示必填项，`[选项]` 表示可选项。用法行通常省略 `--output`、`--timeout` 和 `--remote`；各命令可用的选项以 `frostctl help <命令>` 为准。带值的选项可写作 `--timeout 10s` 或 `--timeout=10s`。

## 输出格式

- `table` 面向终端阅读，错误写到标准错误。
- `json` 在标准输出返回一个对象。按 `status` 判断 `success`、`failed` 或 `unknown`，读取 `data`（如有）或 `error.code` 与 `error.message`。
- `jsonl` 用于实时处理日志：`logs tail --follow` 逐行输出事件，结束时再输出命令结果。日志[导出文件](./logs#frostctl-logs-export)也是 JSONL，与终端的输出格式无关。

## 退出码

| 退出码 | 含义 |
| --- | --- |
| `0` | 命令成功。 |
| `1` | 操作失败，或命令结果无法输出。 |
| `2` | CLI 参数错误。 |
| `3` | 写入结果未知；不能假定写入未发生。 |

收到 `unknown` 时不要直接重试。将 JSON 结果中 `verification_command`（如有）作为参数数组执行，核对资源当前状态，并保留 `correlation` 中的关联 ID。表格模式也会在标准错误给出核对提示。如果配置查询因数据库不可读而失败，先恢复数据库连接并重启服务，再尝试通过本机 IPC 核对。
