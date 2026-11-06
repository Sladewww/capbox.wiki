# CapBox Wiki

CapBox 是工作区内持久化的 **root Linux** 环境（`bwrap` + user namespace）。状态都在项目下的 `.capbox/`；容器内 `/workspace` 就是宿主项目目录。

本 Wiki 面向 **可复制的运维手册**：从 `init` 到服务启停、连通验证、备份快照、资源与安全。命令对照 CapBox **0.3.3** CLI（`capbox --help` / 各子命令 `--help`）与仓库慢测 `test/slow/run-slow.sh`。**不要发明 flag**；不确定时跑帮助。

仓库：[Sladewww/capbox](https://github.com/Sladewww/capbox) · 发行版：[v0.3.3](https://github.com/Sladewww/capbox/releases/tag/v0.3.3)

---

## 学习路径（建议顺序）

1. [快速开始](快速开始) — bootstrap / init / doctor / 第一个 `service`
2. [发行版对比](发行版对比) — Alpine vs Ubuntu、何时用 SQL Server
3. [工作区与文件系统](工作区与文件系统) — `/workspace`、rootfs、`cp`、隐藏与 bind
4. [服务运维](服务运维) — `.env` 键、READY/健康检查、重启、DEPENDS_ON
5. [网络与端口](网络与端口) — `open` / `none` / `restricted`、PUBLISH
6. 打开 [服务](服务) 索引，挑一页实操（如 [PostgreSQL](PostgreSQL) / [Nginx](Nginx)）
7. [资源限额](资源限额) · [安全与用户](安全与用户) · [备份与恢复](备份与恢复)
8. [组合场景](组合场景) · [配方](配方) · [FAQ](FAQ) · [排障](排障)

---

## 手册索引

### 平台

完整列表见 **[平台](平台)**。

| 页面 | 内容 |
|------|------|
| [快速开始](快速开始) | 初始化、装包、最小 HTTP 服务、退出码 |
| [发行版对比](发行版对比) | Alpine / Ubuntu、包管理、适用场景 |
| [工作区与文件系统](工作区与文件系统) | 目录契约、`cp`、FS_HIDE / FS_BINDS、clean |
| [服务运维](服务运维) | service 全生命周期与 `.env` 键表 |
| [网络与端口](网络与端口) | CAPBOX_NET、allowlist、端口互通、PUBLISH |
| [资源限额](资源限额) | MEMORY/CPU/PIDS/DISK、warn/require、metrics |
| [安全与用户](安全与用户) | 安全档、Landlock、bwrap 下限、UID/GID、idmap、审计 |
| [备份与恢复](备份与恢复) | 数据目录、snapshot、image export/import |
| [配方](配方) | `capbox recipe` 声明式初始化 |
| [FAQ](FAQ) | 高频问答 |
| [排障](排障) | doctor、日志、常见失败表 |

### 服务

每种中间件单独一页，入口见 **[服务](服务)**。

| 页面 | 内容 |
|------|------|
| [PostgreSQL](PostgreSQL) | initdb、`pg_hba`、远程访问、CRUD、备份 |
| [SQL-Server](SQL-Server) | **仅 Ubuntu**；EULA、密码、内存、排序规则、数据目录 |
| [Nginx](Nginx) | 静态站、反向代理 |
| [Apache](Apache) | DocumentRoot / vhost |
| [MariaDB](MariaDB) | 初始化、授权、备份 |
| [Redis](Redis) | AUTH、RDB/AOF |
| [Memcached](Memcached) | 内存缓存约束 |
| [SSH](SSH) | sshd、密钥、`REQUIRE_IDMAP` |
| [组合场景](组合场景) | Nginx 反代 + Python + PostgreSQL |

---

## 服务模型（必读）

配置化服务定义在 `.capbox/services/<name>.env`（**纯 `KEY=value`，不会被 shell source**）：

```sh
CMD='nginx -g "daemon off;"'
CWD=/
READY_TCP=127.0.0.1:18080
```

```sh
capbox service start nginx
capbox service status nginx
capbox service logs nginx -n 50
capbox service stop nginx
capbox service list
```

要点：

- `service start` 使用**独立** bwrap，**不依赖** `capbox up`。
- 允许的键：`CMD`、`UID`/`GID`/`USER`、`CWD`、`PIDFILE`、`LOG`、`NET`、`REQUIRE_IDMAP`、`READY_CMD`/`READY_TCP`/`READY_HTTP`/`READY_TIMEOUT`、`HEALTH_CMD`/`HEALTH_INTERVAL`/`HEALTH_RETRIES`、`RESTART`/`RESTART_MAX`/`RESTART_BACKOFF`、`STOP_TIMEOUT`、`DEPENDS_ON`、`PUBLISH`。**没有**单独的 `ENV=` 键；环境变量写进 `CMD`（例如 `env KEY=value …`）。
- 默认 `CAPBOX_NET=open`（别名 `host`）共享宿主网络：guest 监听 `127.0.0.1:PORT` 时，宿主通常也能连同一地址。
- 数据、配置、日志放在 **`/workspace/...`**，宿主才能直接看到并持久化。

完整键表与运维流程见 [服务运维](服务运维)。

---

## Alpine 与 Ubuntu（速查）

| | Alpine | Ubuntu |
|--|--------|--------|
| 初始化 | `capbox init --distro alpine` | `capbox init --distro ubuntu` |
| 装包 | `capbox pkg install …` → apk | `capbox pkg install …` → apt |
| 体积 / 速度 | 小、快 | 大、慢，兼容性更好 |
| SQL Server | **不支持** | 支持（见 [SQL-Server](SQL-Server)） |

详解：[发行版对比](发行版对比)。

---

## 慢测常用端口（本机回环）

| 端口 | 服务 |
|------|------|
| 18080 | Nginx（慢测 / 组合网关） |
| 18081 | Apache |
| 18000 / 18090 | 示例 HTTP / 应用 |
| 15432 | PostgreSQL（手册示例） |
| 13307 | MariaDB |
| 16379 | Redis |
| 11212 | Memcached |
| 12222 | sshd |
| 11433 | SQL Server（手册示例，避开宿主 1433） |

全部示例默认绑定 **`127.0.0.1`**。不要把真实密码、私钥写进 Wiki 或提交 git。
