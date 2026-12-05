# frostctl config

查询和更新 FrostAgent 设置。用 `--scope global` 选择全局设置，或用 `--instance <ID>` 选择实例设置；两者不可同时指定。下文将这一选择记作 `<范围>`。`--file` 使用客户端上的 JSON 文件路径。

## frostctl config schema

```txt
frostctl config schema [<键>] <范围>
```

向当前服务端查询所选范围内支持的字段。指定键时只返回该字段；省略时返回完整字段列表。可用 `--output json` 读取 `type`、`scope`、`defaultValue`、`defaultHint`、`constraints` 和 `restartRequired` 等字段。语义类型不改变配置文件中值的输入格式。

## 读取与编辑

| 用法 | 说明 |
| --- | --- |
| `frostctl config list <范围>` | 列出配置、来源和敏感项的配置状态。 |
| `frostctl config get <键> <范围>` | 读取一个键。不返回敏感项原文。 |
| `frostctl config export <范围> --file <路径>` | 导出当前范围显式保存的普通配置。 |
| `frostctl config validate <范围> --file <路径>` | 校验候选配置，不写入服务端。 |
| `frostctl config diff <范围> --file <路径>` | 查看校验后的变更，不写入服务端。 |
| `frostctl config apply <范围> --file <路径> [--dry-run]` | 重新校验并原子提交整批变更；`--dry-run` 只预演。 |
| `frostctl config set <键> <范围> --value <值>` | 设置普通键。传入 `--value=` 表示空字符串，是否允许由服务端校验。 |
| `frostctl config unset <键> <范围>` | 移除普通键的覆盖，恢复继承值或默认值。 |

## frostctl config secret

| 用法 | 说明 |
| --- | --- |
| `frostctl config secret set <键> <范围> --stdin` | 从标准输入读入一行非空的敏感值。 |
| `frostctl config secret unset <键> <范围>` | 移除敏感键的覆盖。 |

`--stdin` 最多读取 4096 字节（含换行）。不要将秘密写进命令参数、配置文件或 Shell 历史。若要轮换全局 `MCP_CONTROL_TOKEN`，在[本机管理接口](./setup#连接本机)上把新令牌通过管道传给 `frostctl config secret set MCP_CONTROL_TOKEN --scope global --stdin`；然后更新 Web 控制台和保存了[远程凭据](./remote)的客户端。

## 配置文件

`values` 中每个值都必须是字符串，即使字段的语义类型是数字、布尔值或 JSON。`unset` 列出要移除的覆盖，未在文件中出现的键保持不变。

```json
{
  "values": { "BOT_NAME": "Example" },
  "unset": ["BOT_ALIASES"]
}
```

导出不包含继承值、代码默认值或秘密原文。导出文件中的 `secret_states` 仅用于查看配置状态，应用时忽略。`validate`、`diff` 和 `apply --dry-run` 使用相同的服务端校验，并返回候选变更；是否需要重启请查对应字段的 `restartRequired`。

## 示例

将上面的 JSON 保存为 `candidate.json`，用真实实例 ID 替换占位符，再读取和预演：

```bash
frostctl config schema BOT_NAME --instance INSTANCE_ID --output json
frostctl config diff --instance INSTANCE_ID --file candidate.json --output json
frostctl config apply --instance INSTANCE_ID --file candidate.json --dry-run
```

另见[配置参考](../reference/configuration)和[命令帮助](./cli)。
