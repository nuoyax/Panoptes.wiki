**English** | [简体中文](Home.zh-CN)

# Panoptes

![Panoptes logo](https://raw.githubusercontent.com/nuoyax/Panoptes/master/frontend/logo.svg)

**Panoptes** (Πανόπτης, "the all-seeing") is a self-hosted subdomain lookup service powered by Certificate Transparency (CT) log aggregation, inspired by [crt.name](https://crt.name). It queries all known subdomains of an apex domain, aggregating results from multiple public CT sources concurrently, deduplicating and normalizing them, and caching them in SQLite.

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Prerequisites, install commands, running the server |
| [Usage](Usage) | The server invocation, the HTTP API, every parameter and output format |
| [FAQ](FAQ) | Authorization, data sources, API keys, self-hosting, license |

## Recon pipeline

The scan runs as a background job over the following stages, in the canonical order `dns → http → ports → security`:

- **Multi-source CT aggregation** — concurrent queries against crt.sh, AlienVault OTX, HackerTarget, the Wayback CDX index and Cert Spotter; a single source failure never breaks the response. Results are deduplicated and normalized, cached with a 24h TTL.
- **DNS liveness** (`dns`) — concurrent A-record resolution for every discovered subdomain.
- **HTTP probe** (`http`) — HTTP status code and page title for each DNS-alive host.
- **Port scan** (`ports`) — TCP connect attempt against 38 common ports on each DNS-alive host.
- **Security baseline** (`security`) — requests to 22 well-known sensitive paths, security-header inspection, and a TLS handshake.

Every stage is persisted per `(apex, host, stage)` with its own TTL, so re-scanning an apex reuses everything still fresh. Dependencies are resolved automatically: asking for `security` implies `http` and `dns`.

## Tech stack

| Layer | Component |
|---|---|
| Web framework | FastAPI |
| ASGI server | uvicorn (`uvicorn[standard]`) |
| HTTP client | httpx |
| Database | SQLite via aiosqlite (`data/`, gitignored) |
| DNS | dnspython |
| Frontend | Dark-themed single-page UI (`frontend/index.html`, `frontend/app.js`) |

## Links

- Repository: https://github.com/nuoyax/Panoptes
- API reference: [docs/API.md](https://github.com/nuoyax/Panoptes/blob/master/docs/API.md)
- Security policy: [SECURITY.md](https://github.com/nuoyax/Panoptes/blob/master/SECURITY.md)
- License: [MIT](https://github.com/nuoyax/Panoptes/blob/master/LICENSE)
