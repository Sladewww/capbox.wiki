# CapBox Wiki

CapBox 是工作区内持久化的 root Linux 环境（`bwrap` + user namespace），状态都在项目下的 `.capbox/`。容器内 `/workspace` 就是宿主项目目录。

本 Wiki 面向 **真实服务手册**：如何安装、用 `capbox service` 拉起、验证读写、持久化与清理。命令均对照 CapBox **0.3.0** CLI 帮助与仓库慢测（`test/slow/run-slow.sh`）。

## 手册索引

| 页面 | 内容 |
|------|------|
| [快速开始](快速开始) | 初始化工作区、Alpine/Ubuntu、`service` 模型 |
| [PostgreSQL](PostgreSQL) | 安装、initdb、启动、SQL 读写、持久化 |
| [SQL-Server](SQL-Server) | **仅 Ubuntu**；EULA、`MSSQL_SA_PASSWORD`、内存、验证 |
| [Nginx-与-Apache](Nginx-与-Apache) | HTTP 静态站点与日志 |
| [MariaDB-与-缓存](MariaDB-与-缓存) | MariaDB、Redis、Memcached |
| [SSH](SSH) | `sshd` 密钥登录与 `REQUIRE_IDMAP` |
| [组合场景](组合场景) | Nginx 反代 + 应用 + PostgreSQL |
| [排障](排障) | doctor、网络、idmap、端口、资源限额 |

仓库与发行版：https://github.com/Sladewww/capbox/releases/tag/v0.3.0

## 服务模型（必读）

配置化服务定义在 `.capbox/services/<name>.env`（**纯 `KEY=value`，不会被 shell source**）：

```sh
CMD='nginx -g "daemon off;"'
CWD=/
READY_TCP=127.0.0.1:18080
```

```sh
capbox service start <name>
capbox service status <name>
capbox service logs <name> -n 50
capbox service stop <name>
capbox service list
```

要点：

- `service start` 使用**独立** bwrap，**不依赖** `capbox up`。
- 允许的键包括：`CMD`、`UID`/`GID`/`USER`、`CWD`、`NET`、`REQUIRE_IDMAP`、`READY_CMD`/`READY_TCP`/`READY_HTTP`/`READY_TIMEOUT`、`HEALTH_*`、`RESTART`/`RESTART_MAX`/`RESTART_BACKOFF`、`STOP_TIMEOUT`、`DEPENDS_ON`、`PUBLISH` 等（见 `capbox service --help`）。**没有**单独的 `ENV=` 键；需要环境变量时写进 `CMD`（例如 `env KEY=value …`）。
- 默认 `CAPBOX_NET=open`（别名 `host`）共享宿主网络：在 guest 里监听 `127.0.0.1:PORT` 时，宿主通常也能连同一地址。
- 把数据目录、配置、日志放在 **`/workspace/...`**，宿主才能直接看到并持久化。

## Alpine 与 Ubuntu

| | Alpine | Ubuntu |
|--|--------|--------|
| 初始化 | `capbox init --distro alpine` | `capbox init --distro ubuntu` |
| 装包 | `capbox pkg install …` → apk | `capbox pkg install …` → apt |
| 体积 / 速度 | 小、快 | 大、慢，兼容性更好 |
| SQL Server | **不支持**（微软包面向 Ubuntu） | 支持（见 [SQL-Server](SQL-Server)） |

不要发明 CLI 没有的子命令或 flag。不确定时：`capbox help`、`capbox service --help`、`capbox exec --help`。
