# 安装与构建

本机运行可下载预编译包或从源码构建。使用容器请直接看 [Docker 部署](./docker)。如需构建或使用 `frostctl`，见[命令行工具的安装与连接](../frostctl/setup)。

## 下载预编译包

使用 [ORAS](https://oras.land/docs/installation) 1.4.0 在空目录中下载对应平台的 ZIP 包，无需 Docker。以 Linux AMD64 为例：

```bash
oras pull --platform linux/amd64 ghcr.io/guaizai233/frostagent-binaries:latest
```

将 `linux/amd64` 换成实际平台，如 `windows/amd64` 或 `darwin/arm64`。Linux 和 Windows 支持 `amd64`、`arm64`、`386`，macOS 支持 `amd64` 和 `arm64`。

`latest` 与 `main` 指向同一开发版，并非稳定版。可将 `latest` 换成已发布的版本标签。按 `sha-<完整提交 SHA>` 下载时仅支持 `linux/amd64` 和 `windows/amd64`，除当前提交外保留最近 10 个历史构建。

在解压目录运行 `./frostagent`（Windows 为 `.\frostagent.exe`），然后直接跳到[安装后检查](#安装后检查)。

## 支持的平台 
| 平台 | main / latest | SHA 历史版本 |
| :--- | :---: | :---: |
| Linux AMD64 | ✅ | ✅ |
| Windows AMD64 | ✅ | ✅ |
| Linux ARM64 | ✅ | — |
| Windows ARM64 | ✅ | — |
| macOS AMD64 | ✅ | — |
| macOS ARM64 | ✅ | — |
| Linux 386 | ✅ | — |
| Windows 386 | ✅ | — |

## 工具要求

| 工具        | 要求与用途                                                         |
| ----------- | ------------------------------------------------------------------ |
| Go          | 1.27.3 或更高版本，以编译服务端与协议工具                       |
| Node.js     | 使用 22 或更高版本，以构建控制台                             |
| pnpm        | 根 `package.json` 固定为 10.33.0；使用仓库的 `pnpm-lock.yaml`      |
| Buf         | 编译 Protobuf；使用 Make 构建时会自动安装到 `.tools/bin` |
| Make + Bash | 使用根 `Makefile` 时需要；其中指定 `SHELL := /bin/bash`，需确保 Make 能找到 Bash |

检查 PATH 以确认 `go version`、`node --version` 与 `pnpm --version` 可用。使用 PowerShell 手动构建时需自行准备 `buf`。

## 获取源码

```bash
git clone https://github.com/GuaiZai233/FrostAgent.git
cd FrostAgent
```

然后选择下面一种构建方式。Windows 没有 Bash 时，使用 PowerShell 步骤即可。

## 1° Make 构建 {#make-构建}

```bash
make build
./bin/app
```

首次构建会自动通过 pnpm 安装前端依赖，并把 `buf` 与 protoc 插件安装到 `.tools/bin`。`make build` 会生成协议代码，构建控制台、服务端和 `frostctl`。服务启动后，按[安装后检查](#安装后检查)配置管理令牌。

::: details 其他构建命令

| 命令                            | 作用                              |
| ------------------------------- | --------------------------------- |
| `make build` / `make build-api` | 构建控制台、Go 协议和两个 Go 程序 |
| `make build-web`                | 生成 TypeScript 协议并构建控制台  |
| `make proto-generate`           | 生成 Go 和 TypeScript 协议代码    |
| `make serve-api`                | 构建依赖产物后通过 Go 启动服务    |

:::

## 2° Windows PowerShell 构建 {#windows-powershell-构建}

也可以在 PowerShell 中直接运行各项工具，无需 Make 或 Bash。以下流程与现有 Windows CI 的构建方式一致，并额外显式生成 TypeScript 协议：

```powershell
pnpm install --frozen-lockfile
go install github.com/bufbuild/buf/cmd/buf@v1.75.0
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.36.11
go install connectrpc.com/connect/cmd/protoc-gen-connect-go@v1.20.0
pnpm exec buf generate --template buf.gen.web.yaml
pnpm --filter @frostagent/web build
buf generate --template buf.gen.yaml
New-Item -ItemType Directory -Force bin
go build -o bin/app.exe ./cmd/app
go build -o bin/frostctl.exe ./cmd/frostctl
.\bin\app.exe
```

Buf 的本地插件通过 `PATH` 查找；Go 安装工具后要确保终端能够找到它们。

## 构建输出

日常运行只需启动 `bin/app`（Windows 为 `bin/app.exe`）。从仓库根目录启动，保持 `data/` 和默认示例对话模板路径一致；首次运行默认使用 `data/frostagent.db`。

::: details 产物与部署文件

| 路径                           | 内容                                      |
| ------------------------------ | ----------------------------------------- |
| `bin/app` 或 `bin/app.exe`     | 主服务，包含嵌入的控制台静态资源          |
| `bin/frostctl` 或 `bin/frostctl.exe` | 管理命令行工具，用于初始化令牌和管理实例 |
| `internal/frontend/dist/`      | 控制台静态资源，Go 编译时嵌入             |
| `gen/`                         | 生成的 Go 协议代码                        |

服务部署至少需要主程序、稳定的工作目录和数据存储。保留 `eval/dialogue/dialogue.yml` 可让新实例按默认模板初始化示例对话。

:::

## 安装后检查

首次启动且尚未设置管理令牌时，保持服务运行，在另一个私人终端中进入源码根目录或预编译包的解压目录。确认[本机管理接口](../frostctl/setup#连接本机)可用后，按系统执行以下命令。使用预编译包时，将 `./bin/frostctl` 换成 `./frostctl`，Windows 下将 `.\bin\frostctl.exe` 换成 `.\frostctl.exe`。令牌只显示一次，不要将输出发送给他人或写入日志。

::: code-group

```bash [Linux]
sudo ./bin/frostctl bootstrap init
```

```powershell [Windows 管理员 PowerShell]
.\bin\frostctl.exe bootstrap init
```

:::

若本机管理接口不可用（例如在 macOS 上运行），可[通过部署环境初始化令牌](../frostctl/bootstrap#本机接口不可用时)后重启服务。已有令牌时跳过初始化。

打开 [http://127.0.0.1:11024/#/settings?tab=credentials](http://127.0.0.1:11024/#/settings?tab=credentials)，在「设置 → 访问凭据」中填入并保存管理令牌，再[创建并启用 Bot](./quick-start#_2-创建并启用-bot)。

如果 Go 编译报缺少前端资源或 `gen/proto` 包，先构建控制台和生成 Go 协议；不要用空目录代替实际前端构建。
