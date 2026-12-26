# Anamnesis 的 Coolify 部署与加密恢复

Anamnesis 是当前部署使用的显示名称。源仓库、Dashboard 和环境变量继续使用 Ombre Brain 的名称。

## 从 Git 仓库部署

1. 在 Coolify 新建 Git 仓库应用，使用 Docker Compose 构建方式，Base Directory 填 `/`，Compose Location 填 `/compose.coolify.yaml`。先选定经过验证的源码版本。
2. 在运行时环境中配置 `OMBRE_MCP_TOKEN` 和 `OMBRE_DASHBOARD_PASSWORD`。迁移沿用原凭据，新部署使用两项独立的强凭据。按原服务补齐模型供应商、Webhook 等运行时配置。相关变量见 [环境变量说明](../docs/ENVIRONMENT_VARIABLES.md)。
3. 通过 Coolify 代理添加 HTTPS 域名，容器端口为 8000。外部 MCP 地址为 `https://<域名>/mcp`。这个 Compose 配置要求令牌鉴权，宿主机无需发布 8000。
4. 配置 `OMBRE_TRUSTED_PROXY_CIDRS` 时，只加入直接连接应用的代理地址或专用网络，并确保代理覆盖它转发的协议头。在公网登录后核对 Cookie 带有 `Secure`、`HttpOnly`、`SameSite=Lax`。代理应保留 MCP 的 `Authorization`、`Mcp-Session-Id` 和流式响应。

## 公网访问保护

- 动态响应使用 `Cache-Control: private, no-store`。在 Cloudflare 或其他 CDN 上为该服务的动态路径保留绕过缓存策略，避免全站强制缓存规则覆盖响应头。只给公开静态资源配置缓存。
- 使用 Tunnel 时，把服务入口指向内部代理并保留回源 TLS 校验。迁移验收时同时核对云防火墙、代理端口和旧域名，确认它们不会形成绕过入口。共享服务器上的其他服务逐项确认后再收紧端口。
- 保留应用自身的登录限流和 MCP 令牌。边缘限流优先针对 `/auth/login`，先在候选域名核对登录和原客户端，再扩大规则范围。验证相同来源的超限登录被拒绝并返回 `429`，正常客户端仍可初始化和读取。MCP 接口保留兼容的 HTTP 鉴权响应，不启用要求浏览器交互的挑战。

现有 Dockerfile 资源可以继续使用原启动方式。新建 Compose 应用会分配独立的 `/app/buckets` 卷，迁移前用临时入口验证。使用 OAuth 或混合模式的其他部署沿用它们原有的鉴权配置。

## 备份与迁移

- Dashboard 的「完整记忆导出」包含可校验的记忆包和 SQLite 一致性快照，适合在线导出与导入演练。压缩包不含运行配置和运行代码，ZIP 本身没有加密。新版导入会跳过旧版 Docker 备份夹带的 `_app` 说明文档。
- 换服务器时备份整个 `/app/buckets`，包括记忆、原文、配置、状态和应用持久文件。先让所有使用该卷的容器停止写入，再用已验证的加密工具把卷快照写入可信的异地存储。别只复制运行中 SQLite 的主库文件。另在密码管理器保存 Coolify 运行时环境变量和反向代理配置。
- 可以使用 [restic](https://restic.readthedocs.io/en/stable/manual_rest.html) 加密备份。对停写后的快照根目录运行 `restic backup . --tag anamnesis`，记录快照 ID。恢复时先在隔离目录执行 `restic restore <快照ID> --target <空目录> --verify`。备份仓库口令和加密数据应分开保管。
- 现有 GitHub 记忆同步会提交可读的内容。备份用加密仓库存放，源代码仓库只保存部署文件和说明。

## 验收与回滚

1. 在隔离环境中，将快照还原到空卷并确认容器具备读写权限。核对版本、记忆数量、抽样记忆、原文引用及模型配置。持久目录内可能有 Dashboard 更新留下的运行代码，核对实际运行版本和镜像提交。
2. 用临时 HTTPS 入口验证 Dashboard：未登录的导出接口应拒绝，授权登录可用。验证 `/mcp` 拒绝未认证请求，原令牌能初始化连接并拿到工具列表。用真实客户端完成一次只读回忆，再切换正式入口。
3. 记录旧资源、旧卷、新资源、目标卷和备份快照 ID。切换后若需回滚，先保存新实例已接受的写入，再把原入口接回旧资源。
