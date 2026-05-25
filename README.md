# Warden: 一个兼容 Bitwarden 的 Cloudflare Workers 服务端

[![Powered by Cloudflare](https://img.shields.io/badge/Powered%20by-Cloudflare-F38020?logo=cloudflare&logoColor=white)](https://www.cloudflare.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Deploy to Cloudflare Workers](https://img.shields.io/badge/Deploy%20to-Cloudflare%20Workers-orange?logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)

本项目提供了一个可部署到 Cloudflare Workers 的、自托管的、兼容 Bitwarden 的服务端，完全免费。它设计为低维护成本，让你可以"一次部署，从此遗忘"，无需担心服务器管理或持续费用。

## 为什么还需要另一个 Bitwarden 服务端？

像 [Vaultwarden](https://github.com/dani-garcia/vaultwarden) 这样的项目提供了优秀的自托管方案，但它们仍然需要你管理一台服务器或 VPS。这可能很麻烦，而且如果你忘记为服务器续费，可能会丢失对密码的访问。

Warden 旨在通过利用 Cloudflare Workers 生态系统解决这个问题。将 Warden 部署到 Cloudflare Worker 并使用 Cloudflare D1 进行存储，你可以拥有一个完全免费、无服务器且低维护的 Bitwarden 服务端。

## 功能特性

* **核心保险库功能：** 创建、读取、更新和删除密码条目及文件夹。
* **文件附件：** 可选 Cloudflare KV 或 R2 存储用于附件。
* **Bitwarden Send：** 通过链接分享加密文本或文件。
* **设备管理：** 查看和撤销活跃会话。
* **实时同步和推送通知：** 通过 WebSocket 和移动推送实现保险库实时更新。
* **TOTP 支持：** 存储和生成基于时间的一次性密码。
* **Bitwarden 兼容：** 与官方 Bitwarden 客户端配合使用。
* **免费托管：** 运行在 Cloudflare 免费套餐上。
* **低维护：** 部署一次，从此无需操心。
* **安全可靠：** 你的加密数据保存在你的 Cloudflare D1 数据库中。
* **易于部署：** 使用 Wrangler CLI 在几分钟内启动并运行。

### 附件支持

Warden 支持使用 **Cloudflare KV** 或 **Cloudflare R2** 作为附件存储后端：

| 功能 | KV | R2 |
|---------|----|----|
| 最大文件大小 | **25 MB**（硬限制） | 100 MB（取决于 Workers 的请求体大小限制） |
| 需要信用卡 | **否** | 是 |
| 流式 I/O | 是 | 是 |

**后端选择：** R2 优先——如果配置了 R2，则使用 R2；否则使用 KV。

详细设置请参见[部署指南](docs/deployment.md)。R2 可能产生额外费用，详见 [Cloudflare R2 定价](https://developers.cloudflare.com/r2/pricing/)。

### Bitwarden Send

- **文本 Send：** 默认启用，无需额外配置。
- **文件 Send：** 需要存储后端（KV 或 R2），与[附件](#附件支持)相同。

> [!NOTE]
> 由于 D1 单行大小限制为 2 MB，文本 Send 的最大大小约为 **1.8 MiB**。此外，`/api/sync` 端点会将当前用户的所有 Send 序列化到响应中。大量的 Send 或非常大的文本 Send 会显著增加 CPU 时间和响应大小。

## 当前状态

**本项目尚未功能完整**。目前支持个人保险库的核心功能，包括 TOTP。但是，**不支持**以下功能：

* 共享
* 2FA 登录（TOTP 除外）
* 紧急访问
* 管理员操作
* 组织
* 其他 Bitwarden 高级功能

目前没有立即实现这些功能的计划。本项目的主要目标是提供一个简单、免费且低维护的个人密码管理器。

## 兼容性

* **浏览器扩展：** Chrome、Firefox、Safari 等（已在 Chrome 上测试 2026.3.0 版本）
* **Android 应用：** 官方 Bitwarden Android 应用（已在 2026.4.0 版本上测试）
* **iOS 应用：** 官方 Bitwarden iOS 应用（已在 2026.4.0 版本上测试）

## 演示

演示实例可在 [warden.qqnt.de](https://warden.qqnt.de) 访问。

你可以使用以 `@warden-worker.demo` 结尾的邮箱注册新账号（邮箱无需验证）。

如果你决定停止使用演示实例，请删除你的账号，以便为他人腾出空间。

强烈建议部署你自己的实例，因为演示可能会达到速率限制并被 Cloudflare 禁用。

## 快速开始

- 选择一种部署方式：[CLI 部署](docs/deployment.md#cli-deployment) 或 [GitHub Actions 部署](docs/deployment.md#cicd-deployment-with-github-actions)。
- 按照部署文档设置密钥和可选附件。
- 配置 Bitwarden 客户端，将服务器地址指向你的 Worker URL。

## 前端（Web Vault）

前端使用 [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) 与 Worker 捆绑在一起。GitHub Actions 工作流会下载**固定版本**的 [bw_web_builds](https://github.com/dani-garcia/bw_web_builds)（Vaultwarden web vault）发布版（默认：`v2026.4.1`），并与后端一起部署。你可以通过 GitHub Actions Variables（生产环境用 `BW_WEB_VERSION`，开发环境用 `BW_WEB_VERSION_DEV`）覆盖版本，或设置为 `latest` 以追随上游。

**工作原理：**
- 静态文件（HTML、CSS、JS）直接由 Cloudflare 的边缘网络提供。
- API 请求（`/api/*`、`/identity/*`）路由到 Rust Worker。
- 无需单独的 Pages 部署或域名配置。

**UI 覆写（可选）：**
- 本项目附带一套小型的"轻量自托管"UI 调整，位于 `public/css/`。
- 在 CI/CD 中（也可选择在本地），我们在解压 `bw_web_builds` 后执行以下操作：
  - `mkdir -p public/web-vault/css/ && cp public/css/vaultwarden.css public/web-vault/css/`

> [!NOTE]
> 从独立前端部署迁移？如果你之前将前端单独部署到 Cloudflare Pages，可以删除 `warden-frontend` Pages 项目并重新设置 Worker 的路由。前端现已与 Worker 捆绑，不再需要单独部署。

> [!WARNING]
> Web Vault 前端来自 Vaultwarden，因此暴露了许多高级 UI 功能，但其中大部分不可用。请参见[当前状态](#当前状态)。

## 配置自定义域名（可选）

默认的 `*.workers.dev` 域名默认是禁用的，因为它可能会抛出 1101 错误。你可以通过设置 `workers_dev = true` 在 `wrangler.toml` 中启用它。

如果你想使用自定义域名而非默认的 `*.workers.dev` 域名，请按以下步骤操作：

### 步骤 1：添加 DNS 记录

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 选择你的域名（例如 `example.com`）
3. 进入 **DNS** → **Records**
4. 点击 **Add record**：
   - **Type：** `A`（或 `AAAA` 用于 IPv6）
   - **Name：** 你的子域名（例如用于 `vault.example.com` 的 `vault`）
   - **IPv4 address：** `192.0.2.1`（此为占位符，实际路由由 Worker 处理）
   - **Proxy status：** **Proxied**（橙色云图标——这是必须的！）
   - **TTL：** Auto
5. 点击 **Save**

> [!IMPORTANT]
> **Proxy status 必须设置为 "Proxied"**（橙色云）。如果显示 "DNS only"（灰色云），Worker 路由将无法工作。

### 步骤 2：添加 Worker 路由

1. 进入 **Workers & Pages** → 选择你的 `warden-worker`
2. 点击 **Settings** → **Domains & Routes**
3. 点击 **Add** → **Route**
4. 配置路由：
   - **Route：** `vault.example.com/*`（替换为你的域名）
   - **Zone：** 选择你的域名区域
   - **Worker：** `warden-worker`
5. 点击 **Add route**

## 内置速率限制

本项目使用 [Cloudflare 的速率限制 API](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/) 实现了速率限制。敏感端点受到保护：

| 端点 | 速率限制 | 键类型 | 目的 |
|----------|------------|----------|---------|
| `/identity/connect/token` | 5 次/分钟 | 邮箱地址 | 防止密码暴力破解 |
| `/api/accounts/register` | 5 次/分钟 | IP 地址 | 防止批量注册和邮箱枚举 |
| `/api/accounts/prelogin` | 5 次/分钟 | IP 地址 | 防止邮箱枚举 |

你可以在 `wrangler.toml` 中调整速率限制设置：

```toml
[[ratelimits]]
name = "LOGIN_RATE_LIMITER"
namespace_id = "1001"
# 调整限制（请求次数）和时间段（10 或 60 秒）
simple = { limit = 5, period = 60 }
```

> [!NOTE]
> `period` 必须是 `10` 或 `60` 秒。详见 [Cloudflare 文档](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)。

如果绑定缺失，请求将在没有速率限制的情况下继续进行（优雅降级）。

## 配置

### CPU 卸载（通过 Durable Objects）

Cloudflare Workers 免费计划的单请求 CPU 预算非常小。有两类端点的 CPU 消耗特别高：

- 导入端点：大型 JSON 负载（通常 500kB–1MB）+ 解析 + 批量插入。
- 注册、登录和密码验证端点：用于密码验证的服务端 PBKDF2。

为了让主 Worker 保持快速运行，同时仍然支持这些操作，Warden 可以将**选定的端点卸载到 Durable Objects（DO）**：

- **Heavy DO（`HEAVY_DO`）**：用 Rust 实现为 `HeavyDo`（复用现有的 axum 路由），让 CPU 密集型端点获得更高的 CPU 预算。

**如何启用/禁用**

是否卸载 CPU 密集型端点取决于 `wrangler.toml` 中是否配置了 `HEAVY_DO` Durable Object 绑定。

> [!NOTE]
> Durable Objects 在免费计划中每请求有 30 秒的 CPU 预算（参见 [Cloudflare Durable Objects 限制](https://developers.cloudflare.com/durable-objects/platform/limits/)），因此我们可以用它来卸载 CPU 密集型端点。
>
> Durable Objects 可能产生两种计费：计算和存储。本项目不使用存储功能，免费计划每天允许 100,000 次请求和 13,000 GB-秒的计算时长，对大多数用户来说应该绰绰有余。详见 [Cloudflare Durable Objects 定价](https://developers.cloudflare.com/durable-objects/platform/pricing/)。
>
> 如果你选择禁用 Durable Objects，可能需要订阅付费计划以避免被 Cloudflare 限流。

### 实时同步和推送通知

Warden 通过两种机制支持保险库数据的实时同步：WebSocket 推送（用于桌面应用和浏览器扩展）和移动推送通知（用于官方移动应用）。

**WebSocket 推送（桌面端和扩展）**

此功能由 Durable Objects 提供支持，当 `wrangler.toml` 中配置了 `NOTIFY_DO` Durable Object 绑定时默认启用。移除该绑定（和迁移）将优雅地禁用 WebSocket 通知。

**移动推送通知**

Warden 支持通过 Bitwarden 推送中继服务向官方 Bitwarden 移动应用发送推送通知。

**设置：**

1. 从 [https://bitwarden.com/host/](https://bitwarden.com/host/) 获取安装 ID 和密钥。
2. 通过 Cloudflare 仪表板或 `wrangler` CLI 将凭据存储为 secrets（`PUSH_INSTALLATION_ID` 和 `PUSH_INSTALLATION_KEY`）。
3. 在 `wrangler.toml` 的 `[vars]` 中或通过 Cloudflare 仪表板将 `PUSH_ENABLED` 设置为 `true` 来启用推送。

可选地，你可以通过设置 `PUSH_RELAY_URI` 和 `PUSH_IDENTITY_URI` 覆盖默认的中继端点（默认为 `https://push.bitwarden.com` 和 `https://identity.bitwarden.com`）。

有关详细配置和故障排除，请参见 [Vaultwarden 关于推送通知的 Wiki](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-Mobile-Client-push-notification)。

### 其他环境变量

在 `wrangler.toml` 的 `[vars]` 中配置环境变量，或通过 Cloudflare 仪表板设置：

* **`BASE_URL`**（可选）：
  - 覆盖用于文件上传/下载 URL 的提取的基础 URL。
  - 格式：包含 HTTPS 协议、域名和端口（如果使用非 443 的反向代理）。不要包含任何尾部路径。
  - 示例：`https://vault.example.com` 或 `https://vault.example.com:8443`
  - 如果未设置，则从传入请求中提取。
* **`PASSWORD_ITERATIONS`**（可选，默认值：`600000`）：
  - 服务器端密码哈希的 PBKDF2 迭代次数。
  - 最小值为 600000。
* **`TRASH_AUTO_DELETE_DAYS`**（可选，默认值：`30`）：
  - 软删除项目在清理前的保留天数。
  - 设置为 `0` 或负数以禁用。
* **`IMPORT_BATCH_SIZE`**（可选，默认值：`30`）：
  - 导入/删除操作的批次大小。
  - `0` 表示禁用分批处理。
* **`DISABLE_USER_REGISTRATION`**（可选，默认值：`true`）：
  - 控制客户端 UI 中注册按钮的显示（服务器行为不变）。
* **`AUTHENTICATOR_DISABLE_TIME_DRIFT`**（可选，默认值：`false`）：
  - 设置为 `true` 可禁用 TOTP 验证的 ±1 时间步长漂移。
* **`ATTACHMENT_MAX_BYTES`**（可选）：
  - 单个附件文件的最大大小。
  - 示例：`104857600` 表示 100MB。
* **`ATTACHMENT_TOTAL_LIMIT_KB`**（可选）：
  - 每个用户的附件存储总量上限（KB）。
  - 示例：`1048576` 表示 1GB。
* **`ATTACHMENT_TTL_SECS`**（可选，默认值：`300`，最小值：`60`）：
  - 附件上传/下载 URL 的 TTL（有效期）。
* **`SEND_TEXT_MAX_BYTES`**（可选，默认值：`1887436` ≈ 1.8 MiB）：
  - 文本 Send 内容的最大大小。受限于 D1 的 2 MB 单行限制。
* **`SEND_MAX_BYTES`**（可选，默认值：`104857600` = 100 MiB）：
  - 文件 Send 的最大文件大小。受与附件相同的 KV/R2 限制。
* **`USER_SEND_LIMIT_KB`**（可选）：
  - 每个用户的 Send 文件存储总量上限（KB）。
* **`SEND_TTL_SECS`**（可选，默认值：`300`）：
  - Send 文件上传/下载 URL 的 TTL。

### 定时任务（Cron）

Worker 运行一个定时任务来清理软删除的项目。默认情况下，它在 UTC 时间 03:00 每天运行（`wrangler.toml` 中的 `[triggers]` cron `"0 3 * * *"`）。可根据需要调整；参见 [Cloudflare Cron Triggers 文档](https://developers.cloudflare.com/workers/configuration/cron-triggers/)了解 cron 表达式语法。

## 数据库操作

- **备份和恢复：** 参见[数据库备份和恢复](docs/db-backup-recovery.md#github-actions-backups)以了解自动化备份和手动恢复步骤。
- **时间旅行：** 参见 [D1 Time Travel](docs/db-backup-recovery.md#d1-time-travel-point-in-time-recovery) 以恢复到某个时间点。
- **种子全局等效域名（可选）：** 在 CLI 部署和 CI/CD 中，参见 [docs/deployment.md](docs/deployment.md) 了解如何执行种子操作。
- **本地 D1 开发：**
  - 快速开始：`wrangler dev --persist`
  - 全栈（含 Web Vault）：按部署文档下载前端资源，然后运行 `wrangler dev --persist`
  - 在本地导入备份：`wrangler d1 execute vault1 --file=backup.sql`
  - 检查本地数据库：`.wrangler/state/v3/d1/` 下的 SQLite 文件

## 本地 D1 开发

使用 Wrangler 在本地运行带有 D1 支持的 Worker。

**快速开始（仅 API）：**

```bash
wrangler dev --persist
```

**全栈（含 Web Vault）：**

1. 下载前端资源（参见[部署文档](docs/deployment.md#download-the-frontend-web-vault)）。
2. 在本地启动：

   ```bash
   wrangler dev --persist
   ```

3. 在 `http://localhost:8787` 访问保险库。

**临时使用生产数据：**

1. 下载并解密备份（参见[备份文档](docs/db-backup-recovery.md#restoring-database-to-cloudflare-d1)）。
2. 在本地导入（不带 `--remote`）：

   ```bash
   wrangler d1 execute vault1 --file=backup.sql
   ```

3. 启动 `wrangler dev --persist` 并将客户端指向 `http://localhost:8787`。

**检查本地 SQLite：**

```bash
ls .wrangler/state/v3/d1/
sqlite3 .wrangler/state/v3/d1/miniflare-D1DatabaseObject/*.sqlite
```

> [!NOTE]
> 本地开发需要 Node.js 和 Wrangler。Worker 通过 [workerd](https://github.com/cloudflare/workerd) 在模拟环境中运行。

## 更新你的 Fork

如果你通过 GitHub fork 部署，保持同步非常简单：

1. **关注新版本** — 在[此仓库](https://github.com/qaz741wsd856/warden-worker)上，点击 **Watch** → **Custom** → 勾选 **Releases**。当新版本发布时，你会收到通知。
2. **同步你的 Fork** — 进入你的 GitHub fork，点击 **Sync fork** → **Update branch**。这会将上游的最新更改拉入你的 fork 的默认分支。
3. **自动部署** — 如果你通过 GitHub Actions 设置了 CI/CD，推送到 main 的工作流将自动构建和部署新版本到你的 Cloudflare Worker。无需手动操作。

> [!TIP]
> 建议在上游发布新版本时同步你的 fork，这样你始终拥有最新的功能和安全修复。

## 贡献

欢迎提交 Issue 和 PR。提交前请运行 `cargo fmt` 和 `cargo clippy --target wasm32-unknown-unknown --no-deps`。

## 许可证

本项目采用 MIT 许可证。详情请参见 `LICENSE` 文件。
