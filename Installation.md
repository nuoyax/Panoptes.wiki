**English** | [简体中文](Installation.zh-CN)

# Installation

Prerequisites, install commands and starting the server. See also [Usage](Usage).

## Prerequisites

| Requirement | Notes |
|---|---|
| Python 3 | The repository does not pin a minimum version. Use a version supported by the current FastAPI / uvicorn releases. |
| pip | Used to install the dependencies from `backend/requirements.txt`. |
| git | To clone the repository. |
| Network access | The service queries public upstream sources and, during enrichment stages, the hosts it resolves. |

Runtime dependencies (`backend/requirements.txt`):

```text
fastapi>=0.110
uvicorn[standard]>=0.29
httpx>=0.27
aiosqlite>=0.20
dnspython>=2.6
```

## Install and run

The commands below are taken from the repository README:

```bash
git clone <repo-url> && cd query-sub-domin
pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000**.

> The README's `cd query-sub-domin` refers to the project directory after cloning; adjust it to the directory name you clone into.

### Optional: virtual environment

The README does not require a virtual environment. If you want one, create and activate it before installing:

```bash
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
```

### Docker

The repository does not provide a Dockerfile or Docker Compose setup. Run the server directly with uvicorn as above.

## Bind address

The API has **no authentication**. Bind it to `127.0.0.1` (as in the command above), or place it behind an authenticating reverse proxy, so it is not an open scanning relay for anyone who can reach the port.

## Data and configuration

| Item | Location | Notes |
|---|---|---|
| Configuration | `backend/config.py` | Single source of truth: timeouts, TTLs, host caps, regex |
| SQLite database | `data/` | Gitignored. Holds the subdomain inventory, per-stage enrichment and job rows. |

All tuning knobs (timeouts, TTLs, `JOB_MAX_CONCURRENT`, `MAX_*_HOSTS`, `HTTP_VERIFY_TLS`, …) live in `backend/config.py`. See the repository README for the full table of defaults.

## Authorization notice

This is a security reconnaissance tool. The enrichment stages (`dns`, `http`, `ports`, `security`) make **active, outbound connections to the resolved hosts of the apex you query** — including requests to well-known sensitive paths. Only scan domains you own or have written authorization to test. A self-hosted deployment does not grant that authorization; the operator decides and documents the scope.
