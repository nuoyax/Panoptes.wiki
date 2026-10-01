[English](Installation) | **简体中文**

# 安装

环境要求、安装命令与启动方式。另见[使用](Usage.zh-CN)。

## 环境要求

| 要求 | 说明 |
|---|---|
| Python 3 | 仓库未固定最低版本。请使用当前 FastAPI / uvicorn 版本所支持的 Python。 |
| pip | 用于从 `backend/requirements.txt` 安装依赖。 |
| git | 用于克隆仓库。 |
| 网络访问 | 服务会查询公共上游数据源，并在富化阶段连接其解析出的主机。 |

运行时依赖（`backend/requirements.txt`）：

```text
fastapi>=0.110
uvicorn[standard]>=0.29
httpx>=0.27
aiosqlite>=0.20
dnspython>=2.6
```

## 安装与启动

以下命令取自仓库 README：

```bash
git clone <repo-url> && cd query-sub-domin
pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

打开 **http://127.0.0.1:8000**。

> README 中的 `cd query-sub-domin` 指克隆后的项目目录，请按实际克隆目录名调整。

### 可选：虚拟环境

README 未强制要求虚拟环境。如需使用，可在安装依赖前先创建并激活：

```bash
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
```

### Docker

仓库未提供 Dockerfile 或 Docker Compose 配置。请按上述方式直接用 uvicorn 运行服务。

## 监听地址

API **无任何鉴权**。请绑定到 `127.0.0.1`（如上例），或置于带鉴权的反向代理之后，避免它成为任何能访问该端口者的开放扫描中继。

## 数据与配置

| 项目 | 位置 | 说明 |
|---|---|---|
| 配置 | `backend/config.py` | 单一配置来源：超时、TTL、主机上限、正则 |
| SQLite 数据库 | `data/` | 已 gitignore。保存子域名清单、分阶段富化与任务记录。 |

所有可调参数（超时、TTL、`JOB_MAX_CONCURRENT`、`MAX_*_HOSTS`、`HTTP_VERIFY_TLS` 等）均在 `backend/config.py` 中。完整默认值表见仓库 README。

## 授权提示

本工具属于安全侦察工具。富化阶段（`dns`、`http`、`ports`、`security`）会对**你所查询 apex 解析出的主机发起主动外连**——其中包括对常见敏感路径的请求。请仅扫描你自有或已获书面授权测试的域名。自托管部署本身并不授予该授权，授权范围由使用者自行确认并留档。
