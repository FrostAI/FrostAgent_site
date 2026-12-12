# 安装与连接

使用与服务端同版本的 `frostctl`。[预编译包](../guide/installation#下载预编译包)同时包含 `frostagent` 和 `frostctl`（Windows 文件名带 `.exe`）；Docker 镜像中的命令位于 `/usr/local/bin/frostctl`。

从 FrostAgent 源码构建时，先[生成 Go 协议代码](../guide/installation)，再在源码根目录执行 `make build-frostctl`，产物为 `bin/frostctl`。在 Windows PowerShell 中可执行 `go build -o bin/frostctl.exe ./cmd/frostctl`。若未将程序加入 `PATH`，请用实际路径替换下文的 `frostctl`，例如 `./bin/frostctl` 或 `.\bin\frostctl.exe`。

## 连接本机

不传 `--remote` 时，`frostctl` 只连接本机管理接口（IPC），不回退到 HTTP，也不使用之前保存的远程连接。请先启动服务端。

- Linux：默认套接字为 `/run/frostagent/management.sock`。客户端必须是同一用户命名空间中的 UID 0。原生部署应由服务管理器为运行账号准备 `/run/frostagent`（`0700`）；父目录必须由 root 或服务账号控制，且其他账号不可写。未能准备目录时，服务端仍可运行，但本机管理不可用。

```bash
sudo frostctl version --server
sudo frostctl instance list
```

- Docker：在 Compose 项目目录执行，在运行 FrostAgent 的同一个容器内以 UID 0 调用命令。服务端仍以 UID 10001 运行。若启动时用 `-f` 指定了 Compose 文件，执行 `exec` 时也使用同一组文件；不要把管理套接字挂载给其他容器。

```bash
docker compose exec --user 0 frostagent frostctl instance list
```

- Windows：从「以管理员身份运行」的 PowerShell 执行。默认命名管道为 `\\.\pipe\FrostAgent.Management`。服务端须以提升权限的管理员或 SYSTEM 身份运行，或由 SCM 注册的 `FrostAgent` 服务运行，且管道进程就是 SCM 记录的服务进程。`frostctl` 不安装 Windows 服务。

包括 MacOS 在内的其他平台不支持本机 IPC；如需管理，请使用 HTTPS。

## 连接远程部署

先在服务端[初始化管理令牌](./bootstrap)，再按 [`frostctl remote`](./remote) 保存 HTTPS 地址与令牌。命令调用时显式选择连接：

```bash
frostctl version --server --remote homelab
frostctl instance list --remote homelab
```

远程连接验证系统信任的证书和主机名，不跟随重定向。FrostAgent 的 HTTP 管理接口（包括回环地址）要求当前管理令牌；上游代理的访问策略与 FrostAgent 自身的认证是两回事。

## 环境变量

| 环境变量 | 用途 |
| --- | --- |
| `FROSTAGENT_IPC_PATH` | 覆盖 Linux 管理套接字路径或 Windows 管道名；服务端和客户端必须一致。 |
| `FROSTCTL_CONFIG_DIR` | 覆盖远程连接配置目录。默认使用系统的用户配置目录下的 `frostctl` 子目录。 |
| `HTTPS_PROXY`、`NO_PROXY` | 远程 HTTPS 的代理设置，不影响本机 IPC。 |
| `FROSTAGENT_BOOTSTRAP_CONTROL_TOKEN` | 服务端启动时的一次性初始化输入，不是客户端登录变量。参见 [`frostctl bootstrap init`](./bootstrap)。 |
