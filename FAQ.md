**English** | [简体中文](FAQ.zh-CN)

# FAQ

## Is it legal to use this? Do I need authorization?

Panoptes performs baseline, non-exploitative checks, but the enrichment stages (`dns`, `http`, `ports`, `security`) make **active outbound connections to the hosts of the apex you query** — including requests to well-known sensitive paths such as `/.git/HEAD` and `/.env`, which will appear in a third party's access log. Only scan domains you own or have **written authorization** to test. Self-hosting the tool does not grant that authorization: you are the operator, and documenting the scope is your responsibility. Bounding the blast radius is up to you — `JOB_MAX_CONCURRENT`, `MAX_SCAN_HOSTS`, `MAX_HTTP_HOSTS` and `HTTP_PROBE_TIMEOUT` in `backend/config.py` all limit what a scan does.

## Does it need API keys?

No. Panoptes requires no API keys, credentials or authentication of any kind — neither for the upstream data sources it queries, nor for its own API. The SQLite database stores only public subdomain names and enrichment results.

## Which data sources does it query?

The subdomain lookup aggregates from five public sources concurrently:

| Source | Module | What it queries |
|---|---|---|
| crt.sh | `backend/sources/crtsh.py` | crt.sh JSON API (`exclude=expired` for speed) |
| AlienVault OTX | `backend/sources/otx.py` | OTX passive DNS |
| HackerTarget | `backend/sources/hackertarget.py` | HackerTarget `hostsearch` CSV |
| Wayback CDX | `backend/sources/wayback.py` | Wayback CDX index (slowest source) |
| Cert Spotter | `backend/sources/certspotter.py` | Cert Spotter `v1/issuances` |

A single source failure never breaks the response; per-source counts and errors are reported in `sources` / `errors`.

## Is there rate limiting?

Panoptes itself applies no request rate limit — and its API has **no authentication**, so `POST /api/v1/scan` lets any caller direct traffic at an arbitrary apex. That is why it should be bound to `127.0.0.1` or placed behind an authenticating reverse proxy.

The upstream sources do rate-limit, and the code handles it:

- Cert Spotter `429` responses are raised explicitly as a rate-limit signal rather than returning an empty result.
- HackerTarget's exhausted free tier answers **HTTP 200 with an error sentence**; the body is string-checked and an error raised instead of silently returning nothing.

Scan jobs are also bounded: `JOB_MAX_CONCURRENT` (default `2`) jobs run at once, and each job has a `JOB_MAX_SECONDS` (default `900`) wall-clock budget.

## Can it be self-hosted?

Panoptes is self-hosted by design — the project provides the server, and you run it yourself. Start it with uvicorn as shown in [Installation](Installation); there is no public hosted instance to use.

## What is the license?

[MIT](https://github.com/nuoyax/Panoptes/blob/master/LICENSE).

## Which versions are supported?

Per the security policy, versions `1.1.x` and `1.0.x` are supported. See [CHANGELOG.md](https://github.com/nuoyax/Panoptes/blob/master/CHANGELOG.md) for release history.

## How do I report a bug or a vulnerability?

- **General bugs and questions:** open a GitHub issue at https://github.com/nuoyax/Panoptes/issues.
- **Security vulnerabilities:** do **not** open a public issue. Open a private security advisory on GitHub, or contact the maintainer directly, as stated in the [Security Policy](https://github.com/nuoyax/Panoptes/blob/master/SECURITY.md).

## How long do results take, and how much is cached?

A cold query of a large apex (e.g. `baidu.com`) takes roughly 5–20 seconds, dominated by the upstream CT sources. Subdomain results are cached for 24 hours (`CACHE_TTL_SECONDS`), and each enrichment stage has its own TTL (`TTL_DNS`, `TTL_HTTP`, `TTL_PORTS`, `TTL_SECURITY`). Re-scanning reuses every result still fresh and only probes what is missing. Use `?refresh=1` to bypass the caches, or `force: true` on `POST /scan` to re-probe everything.
