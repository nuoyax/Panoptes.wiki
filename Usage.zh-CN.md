[English](Usage) | **简体中文**

# 使用

如何运行 Panoptes 并查询它。另见[安装](Installation.zh-CN)。

Panoptes 是一个**常驻 HTTP 服务**，不提供命令行子命令接口。你先启动服务，再通过 HTTP（或内置的网页界面 `/`）与之交互。

## 启动服务

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

| 参数 | 含义 |
|---|---|
| `backend.main:app` | `backend/main.py` 中的 FastAPI 应用（`Panoptes`） |
| `--host 127.0.0.1` | 仅绑定回环地址（推荐；本 API 无鉴权） |
| `--port 8000` | 监听端口 |

服务同时托管 `/` 下的静态 UI（深色主题单页，`frontend/index.html`）。

## 网页界面

打开 **http://127.0.0.1:8000**。界面支持：

- 启动扫描，查看分阶段进度药丸与随扫描增长的结果表
- 取消运行中的扫描（已完成阶段会保留）
- 刷新页面后用 `?job=<id>` 续接轮询
- 输入即过滤，点击任意行复制
- 导出为 TXT / CSV / JSON

## HTTP API

基础路径：`/api/v1`。除特别说明外，响应均为 JSON。

| 方法 | 路径 | 用途 |
|---|---|---|
| `GET` | `/api/v1/search` | 子域名列表，可选富化 |
| `POST` | `/api/v1/scan` | 启动后台扫描 → `202` + 任务 ID |
| `GET` | `/api/v1/jobs/{job_id}` | 轮询单个任务 |
| `GET` | `/api/v1/jobs` | 最近任务（刷新后重新挂载） |
| `DELETE` | `/api/v1/jobs/{job_id}` | 软取消运行中的任务 |
| `GET` | `/api/v1/health` | 存活检查 + 任务并发数 |

阶段名为 `dns`、`http`、`ports`、`security`。旧版复选框名 `dns_check`、`http_check`、`port_check`、`sec_check` 在任何接受阶段名的地方均可使用。

### GET /search

| 查询参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `apex` | string | 必填 | apex 域名，如 `baidu.com` |
| `format` | `json` \| `text` | `json` | `text` = 每行一个子域名 |
| `refresh` | bool | `false` | 绕过 24 小时子域名缓存与各阶段缓存 |
| `dns_check` | bool | `false` | 为每个子域名解析 A 记录 |
| `http_check` | bool | `false` | 状态码与网页标题 |
| `port_check` | bool | `false` | 对 DNS 存活主机做 TCP 端口扫描 |
| `sec_check` | bool | `false` | 敏感路径、安全响应头、TLS |
| `enrich_timeout` | float `0..600` | `0` | 返回 `202` 前等待任务的秒数 |

状态码：`200` 表示任务在 `enrich_timeout` 内到达终态；`202` 表示仍在进行（含义是「去轮询任务」，绝不是「失败」——子域名列表已完整可用，富化列为 `null`）；`400` 表示 apex 非法。

### POST /scan

请求体：

```json
{ "apex": "example.com", "stages": ["dns", "http", "sec"], "force": false }
```

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `apex` | string | 必填 | apex 域名 |
| `stages` | 数组 | `["dns"]` | 可取 `dns`、`http`、`ports`、`security` |
| `force` | bool | `false` | 忽略所有已入库记录并重新探测 |

未请求的依赖会自动补齐，并在 `auto_stages` 中回传。返回 `202` 与 `{job_id, apex, stages, auto_stages, state, elapsed_seconds, poll, poll_interval_ms}`。阶段名未知时返回 `400`，并列出合法名称。

### 任务相关端点

- `GET /api/v1/jobs/{job_id}` —— 任务存在时始终返回 `200`，含 `state`、分阶段 `progress` 与 `results`；未知或已被清理时返回 `404`。
- `GET /api/v1/jobs?apex=example.com&limit=20` —— 最近任务，按时间倒序（`limit` 取值 `1..100`，默认 `20`）。
- `DELETE /api/v1/jobs/{job_id}` —— `200` `{"cancelled": true, ...}`；未知返回 `404`；已终态返回 `409`。属软取消：已完成阶段仍会保留。

### 阶段依赖

| 阶段 | 依赖 | 自动补齐 | 目标 |
|---|---|---|---|
| `dns` | — | — | 全部子域名，上限 `MAX_DNS_HOSTS` |
| `http` | `dns` | `dns` | DNS 存活主机，上限 `MAX_HTTP_HOSTS` |
| `ports` | `dns` | `dns` | DNS 存活主机，上限 `MAX_SCAN_HOSTS` |
| `security` | `http`（→ `dns`） | `dns`、`http` | 有 HTTP 响应主机，上限 `MAX_SCAN_HOSTS` |

依赖按传递闭包解析：`["sec"]` 会变为 `["dns", "http", "security"]`。

### 任务状态机

`queued` → `running` → 终态之一：`done`、`error`、`timeout`、`cancelled`。分阶段状态为 `pending`、`running`、`done`、`skipped`、`error`、`cancelled`。`skipped` 且 `from_cache: true` 表示全部目标都命中了未过期的入库行。

## 实战示例

纯文本子域名查询（摘自 README）：

```bash
curl "http://127.0.0.1:8000/api/v1/search?apex=baidu.com&format=text"
```

```text
www.baidu.com
tieba.baidu.com
image.baidu.com
...
```

带富化的扫描与轮询（摘自 README）：

```bash
JOB=$(curl -s -X POST http://127.0.0.1:8000/api/v1/scan \
      -H "Content-Type: application/json" \
      -d '{"apex":"example.com","stages":["dns","http","sec"]}' | jq -r .job_id)
curl -s "http://127.0.0.1:8000/api/v1/jobs/$JOB" | jq '{state, progress}'
```

带富化与限时等待的同步查询（摘自 `docs/API.md`）：

```bash
curl "http://127.0.0.1:8000/api/v1/search?apex=example.com&dns_check=1&enrich_timeout=20"
```

## 输出格式

### JSON（`format=json`，默认）

字段：`apex`、`count`、`cached`、`fetched_at`、`sources`、`errors`、`elapsed_seconds`、`subdomains[]`，以及 `dns` / `http` / `ports` / `security`（对应阶段完成前均为 `null`）和 `job_id`、`truncated`、`job`。

```json
{
  "apex": "example.com",
  "count": 3,
  "cached": false,
  "fetched_at": 1758400000,
  "sources": { "crt.sh": 3, "hackertarget": 2 },
  "errors": {},
  "elapsed_seconds": 1.42,
  "subdomains": ["a.example.com", "b.example.com", "c.example.com"],
  "dns": { "alive": { "a.example.com": ["93.184.216.34"] }, "alive_count": 1, "shared_ips": {}, "elapsed_seconds": 0.8 },
  "http": null,
  "ports": null,
  "security": null,
  "job_id": "9f2c…",
  "truncated": {},
  "job": { "state": "done", "stages": ["dns"], "auto_stages": [], "progress": { "dns": { "state": "done", "checked": 3, "total": 3 } } }
}
```

### 纯文本（`format=text`）

每行一个子域名，且在任何富化工作前即短路返回。

### 分阶段结果摘要

已完成阶段的 `results[stage]`（即 `progress[stage].summary`）：

| 阶段 | 摘要结构 |
|---|---|
| `dns` | `{alive: {host: [ip, …]}, alive_count, shared_ips, elapsed_seconds}` |
| `http` | `{results: {host: {url, status, title}}, web_count, elapsed_seconds}` |
| `ports` | `{ports: [80, …], results: {host: {port: {ip, service}}}, hosts_with_open, total_open, elapsed_seconds}` |
| `security` | `{results: {host: {paths: [{path, status}], headers: {missing, present}, tls: {…}}}, flagged_count, checked, elapsed_seconds}` |

### UI 导出

界面可将结果导出为 TXT、CSV 或 JSON。CSV 列包含 `open_ports`、`security_flags` 与 `tls_days_left`。

完整参考：[docs/API.md](https://github.com/nuoyax/Panoptes/blob/master/docs/API.md)。
