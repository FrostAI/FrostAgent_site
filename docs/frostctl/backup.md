# frostctl backup

备份和恢复 FrostAgent 实例。`--file` 指的是运行 CLI 的客户端上的 ZIP 路径，即使使用 `--remote` 也是如此。

## frostctl backup create

```txt
frostctl backup create --instance <ID> --file <ZIP 路径>
```

导出指定实例。备份包含完整模型端点 URL，可能含有内嵌凭据；请当作敏感文件保管，不要将其当成可公开分享的[诊断包](./support)。

## frostctl backup verify

```txt
frostctl backup verify --file <ZIP 路径>
```

由当前连接的服务端检查归档完整性、成员约束、格式和目标数据库是否兼容。旧备份缺失的应用或数据库版本字段会标为未知。备份来源的版本较高并不必然拒绝恢复；关键是最低兼容要求和归档内容能否被当前后端保留。

## frostctl backup restore

```txt
frostctl backup restore --file <ZIP 路径> --name <新实例名称> (--dry-run | --confirm)
```

必须在 `--dry-run` 与 `--confirm` 中选一个。预演只计算恢复计划，不写入、不预留名称或 ID；正式恢复会重新校验并创建停用的新实例，不覆盖现有实例，也不替换已有共享凭据。

若出现后端无法保留的未知字段，校验和恢复都会在写入前失败。请使用支持该字段的后端版本重试。

## 示例

先将备份写入新的本地路径，再验证并预演恢复。只有确定要创建新实例时，才将最后一条命令的 `--dry-run` 换为 `--confirm`。

```bash
frostctl backup create --instance INSTANCE_ID --file instance.zip
frostctl backup verify --file instance.zip
frostctl backup restore --file instance.zip --name Restored --dry-run
```

另见[实例管理](./instance)和[数据库与备份](../operations/storage)。
