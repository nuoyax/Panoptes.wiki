**English** | [简体中文](Usage.zh-CN)

# Usage

How to run Panoptes and query it. See also [Installation](Installation).

Panoptes is a **long-running HTTP service** — there is no command-line subcommand interface. You start the server, then talk to it over HTTP (or through the bundled web UI at `/`).

## Run the server

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

| Argument | Meaning |
|---|---|
| `backend.main:app` | The FastAPI application (`Panoptes`) in `backend/main.py` |
| `--host 127.0.0.1` | Bind loopback only (recommended; the API has no authentication) |
| `--port 8000` | Listen port |

The server also hosts the static UI at `/` (dark-themed single page, `frontend/index.html`).

## Web UI

Open **http://127.0.0.1:8000**. The UI lets you:

- Start a scan and watch per-stage progress pills with a growing result table
- Cancel a running scan (already-finished stages are kept)
- Resume polling after a reload via `?job=<id>`
- Filter results as you type, click a row to copy
- Export as TXT / CSV / JSON

## HTTP API

Base path: `/api/v1`. All responses are JSON unless stated otherwise.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/search` | Subdomain list, plus optional enrichment |
| `POST` | `/api/v1/scan` | Start a background scan → `202` + job id |
| `GET` | `/api/v1/jobs/{job_id}` | Poll one job |
| `GET` | `/api/v1/jobs` | Recent jobs (re-attach after a reload) |
| `DELETE` | `/api/v1/jobs/{job_id}` | Soft-cancel a running job |
| `GET` | `/api/v1/health` | Liveness + job concurrency |

Stage names are `dns`, `http`, `ports`, `security`. The legacy checkbox names `dns_check`, `http_check`, `port_check`, `sec_check` are accepted anywhere a stage name is.

### GET /search

| Query | Type | Default | Notes |
|---|---|---|---|
| `apex` | string | required | Apex domain, e.g. `baidu.com` |
| `format` | `json` \| `text` | `json` | `text` = one subdomain per line |
| `refresh` | bool | `false` | Bypass the 24h subdomain cache and the per-stage caches |
| `dns_check` | bool | `false` | Resolve A records per subdomain |
| `http_check` | bool | `false` | Status code and page title |
| `port_check` | bool | `false` | TCP port scan on DNS-alive hosts |
| `sec_check` | bool | `false` | Sensitive paths, security headers, TLS |
| `enrich_timeout` | float `0..600` | `0` | Seconds to wait for the job before returning `202` |

Status codes: `200` when the job reached a terminal state within `enrich_timeout`; `202` when it is still working (meaning "poll the job", never "failed" — the subdomain list is complete and usable, enrichment columns are `null`); `400` on an invalid apex.

### POST /scan

Request body:

```json
{ "apex": "example.com", "stages": ["dns", "http", "sec"], "force": false }
```

| Field | Type | Default | Notes |
|---|---|---|---|
| `apex` | string | required | Apex domain |
| `stages` | array | `["dns"]` | Any of `dns`, `http`, `ports`, `security` |
| `force` | bool | `false` | Ignore every stored row and re-probe |

Unrequested dependencies are added automatically and reported in `auto_stages`. Returns `202` with `{job_id, apex, stages, auto_stages, state, elapsed_seconds, poll, poll_interval_ms}`. Returns `400` with the valid stage names for an unknown stage.

### Job endpoints

- `GET /api/v1/jobs/{job_id}` — always `200` while the job is known; carries `state`, per-stage `progress` and `results`. `404` if unknown or pruned.
- `GET /api/v1/jobs?apex=example.com&limit=20` — recent jobs, newest first (`limit` is `1..100`, default `20`).
- `DELETE /api/v1/jobs/{job_id}` — `200` `{"cancelled": true, ...}`, `404` if unknown, `409` if already finished. Soft cancel: finished stages stay persisted.

### Stage dependencies

| Stage | Requires | Auto-added | Targets |
|---|---|---|---|
| `dns` | — | — | Subdomains, capped at `MAX_DNS_HOSTS` |
| `http` | `dns` | `dns` | DNS-alive hosts, capped at `MAX_HTTP_HOSTS` |
| `ports` | `dns` | `dns` | DNS-alive hosts, capped at `MAX_SCAN_HOSTS` |
| `security` | `http` (`→ dns`) | `dns`, `http` | Hosts that answered HTTP, capped at `MAX_SCAN_HOSTS` |

Dependencies resolve transitively: `["sec"]` becomes `["dns", "http", "security"]`.

### Job state machine

`queued` → `running` → one of the terminal states `done`, `error`, `timeout`, `cancelled`. Per-stage states are `pending`, `running`, `done`, `skipped`, `error`, `cancelled`. `skipped` with `from_cache: true` means every target was answered from a fresh stored row.

## Worked examples

Plain-text subdomain lookup (from the README):

```bash
curl "http://127.0.0.1:8000/api/v1/search?apex=baidu.com&format=text"
```

```text
www.baidu.com
tieba.baidu.com
image.baidu.com
...
```

Scan with enrichment, then poll (from the README):

```bash
JOB=$(curl -s -X POST http://127.0.0.1:8000/api/v1/scan \
      -H "Content-Type: application/json" \
      -d '{"apex":"example.com","stages":["dns","http","sec"]}' | jq -r .job_id)
curl -s "http://127.0.0.1:8000/api/v1/jobs/$JOB" | jq '{state, progress}'
```

Synchronous search with enrichment and a bounded wait (from `docs/API.md`):

```bash
curl "http://127.0.0.1:8000/api/v1/search?apex=example.com&dns_check=1&enrich_timeout=20"
```

## Output formats

### JSON (`format=json`, default)

Keys: `apex`, `count`, `cached`, `fetched_at`, `sources`, `errors`, `elapsed_seconds`, `subdomains[]`, plus `dns` / `http` / `ports` / `security` (each `null` until that stage finishes) and `job_id`, `truncated`, `job`.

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

### Plain text (`format=text`)

One subdomain per line. Short-circuits before any enrichment work.

### Per-stage result summaries

`results[stage]` (or `progress[stage].summary`) for finished stages:

| Stage | Summary shape |
|---|---|
| `dns` | `{alive: {host: [ip, …]}, alive_count, shared_ips, elapsed_seconds}` |
| `http` | `{results: {host: {url, status, title}}, web_count, elapsed_seconds}` |
| `ports` | `{ports: [80, …], results: {host: {port: {ip, service}}}, hosts_with_open, total_open, elapsed_seconds}` |
| `security` | `{results: {host: {paths: [{path, status}], headers: {missing, present}, tls: {…}}}, flagged_count, checked, elapsed_seconds}` |

### UI export

The UI downloads results as TXT, CSV or JSON. CSV columns include `open_ports`, `security_flags` and `tls_days_left`.

Full reference: [docs/API.md](https://github.com/nuoyax/Panoptes/blob/master/docs/API.md).
