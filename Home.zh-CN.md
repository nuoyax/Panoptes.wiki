[English](Home) | **简体中文**

# Panoptes · 子域名全景查询

![Panoptes 图标](https://raw.githubusercontent.com/nuoyax/Panoptes/master/frontend/logo.svg)

**Panoptes**（Πανόπτης，「无所不见者」）是一个自托管的子域名全景查询服务，基于 Certificate Transparency（证书透明度）日志聚合，参考 [crt.name](https://crt.name) 实现。它可查询任意 apex 域名的全部已知子域名，并发地从多个公共 CT 数据源聚合结果，去重、规范化后缓存在 SQLite 中。

## 页面导航

| 页面 | 内容 |
|---|---|
| [安装](Installation.zh-CN) | 环境要求、安装命令、启动服务 |
| [使用](Usage.zh-CN) | 服务启动方式、HTTP API、全部参数与输出格式 |
| [常见问题](FAQ.zh-CN) | 授权范围、数据源、API Key、自托管、许可证 |

## 侦察流水线

扫描以后台任务形式执行，按标准顺序 `dns → http → ports → security` 依次推进：

- **多源 CT 聚合** —— 并发查询 crt.sh、AlienVault OTX、HackerTarget、Wayback CDX 与 Cert Spotter；单源失败不影响整体响应。结果去重、规范化后缓存，TTL 为 24 小时。
- **DNS 存活探测**（`dns`）—— 对发现的每个子域名并发解析 A 记录。
- **HTTP 探测**（`http`）—— 获取每个 DNS 存活主机的 HTTP 状态码与网页标题。
- **端口扫描**（`ports`）—— 对每个 DNS 存活主机尝试 TCP 连接 38 个常见端口。
- **安全基线检查**（`security`）—— 请求 22 条常见敏感路径，检查安全响应头，并完成一次 TLS 握手。

所有阶段结果均按 `(apex, 主机, 阶段)` 持久化，各自拥有独立 TTL，重扫时会复用所有未过期结果。阶段依赖自动解析：勾选 `security` 会自动补齐 `http` 与 `dns`。

## 技术栈

| 层次 | 组件 |
|---|---|
| Web 框架 | FastAPI |
| ASGI 服务 | uvicorn（`uvicorn[standard]`） |
| HTTP 客户端 | httpx |
| 数据库 | SQLite（经 aiosqlite，位于 `data/`，已 gitignore） |
| DNS | dnspython |
| 前端 | 深色主题单页 UI（`frontend/index.html`、`frontend/app.js`） |

## 相关链接

- 仓库地址：https://github.com/nuoyax/Panoptes
- API 参考：[docs/API.md](https://github.com/nuoyax/Panoptes/blob/master/docs/API.md)
- 安全策略：[SECURITY.md](https://github.com/nuoyax/Panoptes/blob/master/SECURITY.md)
- 许可证：[MIT](https://github.com/nuoyax/Panoptes/blob/master/LICENSE)
