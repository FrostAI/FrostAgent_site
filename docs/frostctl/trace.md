# frostctl trace

根据实例中留存的日志和审计记录查询处理过程。Trace ID 可能覆盖整个会话，不一定只对应一条消息。缺乏证据的阶段会标为 `unavailable`；这不表示该阶段没有发生。

## frostctl trace find

```txt
frostctl trace find --instance <ID> (--trace <Trace ID> | --error <错误 UUID>)
```

按 Trace ID 或错误 UUID 查找留存记录。`--trace` 和 `--error` 必须且只能指定一个。

## frostctl trace show

```txt
frostctl trace show <Trace ID> --instance <ID>
```

查看指定 Trace ID 的处理时间线。未记录的阶段、结果或耗时不会补推。

## 示例

```bash
frostctl trace find --error ERROR_UUID --instance INSTANCE_ID --output json
frostctl trace show TRACE_ID --instance INSTANCE_ID
```

另见[日志](./logs)和[会话](./session)。
