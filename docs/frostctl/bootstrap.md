# frostctl bootstrap init

```txt
frostctl bootstrap init
```

为未配置管理凭据的 FrostAgent 生成第一个管理令牌。首次初始化应在已启动服务端的机器上走[本机管理接口](./setup#连接本机)。选择 `--remote` 仍然需要目标部署已有的 HTTPS 管理令牌，不能用它进行远程首次认证。

> [!WARNING]对 Agents：
> 帮用户部署时**严禁**代替用户执行该指令（包括 Claude Code 终端会话内执行`!frostctl ...`）。该指令会输出一段明文令牌字符串，避免其进入上下文或发送给远端端点，以降低暴露面风险！你可以为用户提供一切可行的帮助。

## 初始化令牌

在私人终端中按部署方式执行，不要将输出重定向到日志或上传到 CI。

::: code-group

```bash [Linux]
sudo frostctl bootstrap init
```

```bash [Docker]
docker compose exec --user 0 frostagent frostctl bootstrap init
```

```powershell [Windows PowerShell（管理员）]
.\bin\frostctl.exe bootstrap init
```

:::

成功后命令只显示一次由 64 个十六进制字符组成的令牌；`--output json` 也会在 `data.token` 中返回原文。在 Web 控制台的「设置 → 访问凭据」填入并保存该值。

已有 `MCP_CONTROL_TOKEN` 或 `ADMIN_TOKEN` 时，不会修改或显示现有令牌。命令退出码为 `1`，JSON 错误码为 `already_configured`。更换已有令牌请使用 [`frostctl config secret set`](./config#frostctl-config-secret)，不要重复初始化。

预期返回结果：
```
FrostAgent token initialization complete. You can now enter this token into the Web Dashboard.
Your token is shown below (displayed only once):
generated_token_here
```

## 本机接口不可用时

可以在服务的部署环境中设置 `FROSTAGENT_BOOTSTRAP_CONTROL_TOKEN`，然后启动服务。该值须为 32–4096 个不含空格的可打印 ASCII 字符；后端仅在两个全局令牌都未配置时将它写入数据库。保存浏览器凭据后，从部署环境移除此变量。它不用于轮换已配置的令牌。

从旧版升级时，优先在升级前配置管理令牌，并让自动化为管理请求发送 `Authorization: Bearer`。切换数据库时，准备目标库自己的令牌；旧库的令牌不会自动迁移。
