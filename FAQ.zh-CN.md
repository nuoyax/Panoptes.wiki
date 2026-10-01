[English](FAQ) | **简体中文**

# 常见问题

## 使用它合法吗？需要授权吗？

Panoptes 执行的是基线式、非利用性检查，但富化阶段（`dns`、`http`、`ports`、`security`）会**对你所查询 apex 下的主机发起主动外连**——其中包括对 `/.git/HEAD`、`/.env` 等常见敏感路径的请求，这些会在第三方访问日志中留下记录。请仅扫描你自有或**已获书面授权**测试的域名。自托管本工具并不等于获得该授权：你是操作者，授权范围的留档由你负责。控制影响面同样由你决定——`backend/config.py` 中的 `JOB_MAX_CONCURRENT`、`MAX_SCAN_HOSTS`、`MAX_HTTP_HOSTS` 与 `HTTP_PROBE_TIMEOUT` 都能限制单次扫描的行为。

## 需要 API Key 吗？

不需要。Panoptes 不需要任何 API Key、凭据或鉴权——无论是对它查询的上游数据源，还是对它自身的 API。SQLite 数据库中只保存公开的子域名与富化结果。

## 它会查询哪些数据源？

子域名查询会并发聚合五个公共数据源：

| 数据源 | 模块 | 查询内容 |
|---|---|---|
| crt.sh | `backend/sources/crtsh.py` | crt.sh JSON 接口（`exclude=expired` 提速） |
| AlienVault OTX | `backend/sources/otx.py` | OTX passive DNS |
| HackerTarget | `backend/sources/hackertarget.py` | HackerTarget `hostsearch` CSV |
| Wayback CDX | `backend/sources/wayback.py` | Wayback CDX 索引（最慢的数据源） |
| Cert Spotter | `backend/sources/certspotter.py` | Cert Spotter `v1/issuances` |

单个数据源失败不会影响整体响应；各源的数量与错误通过 `sources` / `errors` 返回。

## 有限流吗？

Panoptes 自身不做请求限流——而且它的 API **没有任何鉴权**，因此 `POST /api/v1/scan` 允许任意调用方把流量指向任意 apex。这正是它必须绑定 `127.0.0.1` 或置于带鉴权的反向代理之后的原因。

上游数据源本身有限流，代码也做了相应处理：

- Cert Spotter 的 `429` 会被显式抛出为限流信号，而不是返回空结果。
- HackerTarget 免费额度用尽时会返回 **HTTP 200 加一句错误文本**；代码会做字符串检查并抛出错误，而不是静默返回空。

扫描任务也有边界：同时运行的任务数受 `JOB_MAX_CONCURRENT`（默认 `2`）限制，单任务受 `JOB_MAX_SECONDS`（默认 `900`）墙钟预算约束。

## 可以自托管吗？

Panoptes 本身就是为自托管设计的——项目提供的是服务端，由你自己运行。按[安装](Installation.zh-CN)中的说明用 uvicorn 启动即可；它没有可供直接使用的公共托管实例。

## 许可证是什么？

[MIT](https://github.com/nuoyax/Panoptes/blob/master/LICENSE)。

## 支持哪些版本？

按安全策略，支持 `1.1.x` 与 `1.0.x`。发布历史见 [CHANGELOG.md](https://github.com/nuoyax/Panoptes/blob/master/CHANGELOG.md)。

## 如何反馈 Bug 或安全问题？

- **一般 Bug 与问题：** 在 https://github.com/nuoyax/Panoptes/issues 提交 GitHub Issue。
- **安全漏洞：** **不要**开公开 Issue。请按[安全策略](https://github.com/nuoyax/Panoptes/blob/master/SECURITY.md)所述，在 GitHub 上提交私有安全通告，或直接联系维护者。

## 结果要等多久？缓存多久？

大域名（如 `baidu.com`）的冷查询约需 5–20 秒，瓶颈在上游 CT 数据源。子域名结果缓存 24 小时（`CACHE_TTL_SECONDS`），各富化阶段拥有各自的 TTL（`TTL_DNS`、`TTL_HTTP`、`TTL_PORTS`、`TTL_SECURITY`）。重扫会复用所有未过期结果，只补探测缺失部分。用 `?refresh=1` 绕过缓存，或在 `POST /scan` 中传 `force: true` 重新探测全部。
