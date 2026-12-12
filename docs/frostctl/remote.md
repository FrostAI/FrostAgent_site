# frostctl remote

管理当前用户保存的 HTTPS 连接。下列命令只修改或查询客户端的配置，不会连接服务端，也不会初始化或轮换服务端令牌。

## 命令

| 用法 | 说明 |
| --- | --- |
| `frostctl remote list` | 列出连接。 |
| `frostctl remote show <名称>` | 查看地址、是否已保存令牌和凭据存储方式，不显示令牌。 |
| `frostctl remote add <名称> --url <HTTPS URL>` | 新建连接，不保存令牌。 |
| `frostctl remote update <名称> --url <HTTPS URL>` | 更新地址；主机或有效端口变化时解除原凭据绑定。 |
| `frostctl remote remove <名称>` | 删除连接和客户端保存的凭据。 |
| `frostctl remote token set <名称> --stdin` | 从标准输入读取一行管理令牌并保存。 |
| `frostctl remote token unset <名称>` | 清除客户端保存的令牌，保留连接。 |

连接名最多 64 个字符，可用英文字母、数字、连字符和下划线。地址必须为 HTTPS，不能包含用户信息、查询参数或片段。`--stdin` 需要一行非空且不含空格的可打印 ASCII 令牌；输入总长不得超过 4096 字节（含换行）。不要将实际令牌写进命令参数或 Shell 历史。

## 示例

下例假设已从密码管理器等可信来源将令牌读入当前 Bash 会话的 `FROST_TOKEN` 变量。替换 HTTPS 地址后运行，核对 `remote show` 显示的连接地址，确认无误后输入 `yes`。如果 `homelab` 已存在，添加会失败，请换一个未使用的连接名。

```bash
if frostctl remote add homelab --url https://agent.example &&
   frostctl remote show homelab &&
   read -r -p '确认将令牌用于此地址？输入 yes 继续：' confirm &&
   [[ $confirm == yes ]]; then
  printf '%s' "$FROST_TOKEN" | frostctl remote token set homelab --stdin &&
    frostctl instance list --remote homelab --output json
fi
unset FROST_TOKEN confirm
```

## 凭据存储

`store=system` 表示使用系统凭据存储。系统存储不可用时，CLI 会发出警告并回退到当前用户私有的**未加密文件**（`store=file`）。不要把该目录放进共享备份。地址变更导致令牌解绑后，使用 `remote token set` 为新地址单独配置令牌。

另见[安装与连接](./setup)和[初始化管理令牌](./bootstrap)。
