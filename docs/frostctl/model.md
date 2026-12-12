# frostctl model

模型端点及其凭据由整个部署共享，实例路由单独配置。CLI 写入直接作用于当前生效配置；若 Web 上的草稿在此期间发生版本冲突，刷新后再编辑。正在执行的模型轮次继续使用原有配置快照。

## frostctl model endpoint

| 用法 | 说明 |
| --- | --- |
| `frostctl model endpoint list --scope global` | 列出当前生效的共享端点。 |
| `frostctl model endpoint show <端点 ID> --scope global` | 查看指定端点。 |
| `frostctl model endpoint add --scope global --file <路径>` | 从客户端 JSON 文件添加端点并生效。 |
| `frostctl model endpoint update <端点 ID> --scope global --file <路径>` | 完整替换端点定义；不能改 ID。 |
| `frostctl model endpoint remove <端点 ID> --scope global` | 移除未被使用的端点。 |
| `frostctl model endpoint secret set <端点 ID> --scope global --stdin` | 从标准输入读取一行端点凭据。 |
| `frostctl model endpoint secret unset <端点 ID> --scope global` | 移除端点凭据。 |

端点文件使用 `ModelEndpoint` 的 JSON 字段。不要把凭据写进文件或 URL；使用 `model endpoint secret set` 单独保存。

```json
{
  "id": "example",
  "displayName": "Example",
  "baseUrl": "https://models.example/v1",
  "enabled": true,
  "apiFormat": "openai_chat_completions"
}
```

## frostctl model list

```txt
frostctl model list --scope global --endpoint <端点 ID>
```

向指定端点查询上游模型列表。此操作不登记模型；要登记可供路由引用的模型，在 Web 控制台编辑模型目录。

## frostctl model test

```txt
frostctl model test <已登记模型 ID> --endpoint <端点 ID>
```

发送一次上游测试请求，可能产生费用。模型必须已登记，并属于指定的生效端点。这个命令不接受 `--scope global` 或 `--instance`。

## frostctl model route

| 用法 | 说明 |
| --- | --- |
| `frostctl model route list --instance <ID>` | 列出当前实例的生效路由。 |
| `frostctl model route show <任务> --instance <ID>` | 查看指定任务的路由。 |
| `frostctl model route set <任务> --instance <ID> --file <路径>` | 使用客户端 JSON 文件设置路由。 |
| `frostctl model route unset <任务> --instance <ID>` | 移除实例覆盖，恢复该任务的默认规则。 |

任务名为 `dialogue`、`subagent`、`vision`、`reflection`、`memory-extract`、`group-compact`、`embedding` 或 `media`。路由文件示例中的 `modelId` 必须替换为模型目录中已登记的 ID：

```json
{
  "mode": "MODEL_BINDING_MODE_MODEL",
  "modelId": "registered-model"
}
```

## 示例

```bash
frostctl model endpoint list --scope global
frostctl model route show dialogue --instance INSTANCE_ID --output json
```

另见[模型配置与路由](../usage/model-router)。
