# PostgreSQL

在 CapBox 里跑 PostgreSQL：数据落在 `/workspace`，用 `capbox service` 托管进程。

## 发行版与包名

| | Alpine | Ubuntu |
|--|--------|--------|
| 服务器 | `postgresql16`（或当前仓库提供的 `postgresqlNN`） | `postgresql` / `postgresql-16` |
| 客户端 | `postgresql16-client` | 通常随 `postgresql` / `postgresql-client` |

```sh
# Alpine
capbox pkg install postgresql16 postgresql16-client

# Ubuntu
capbox pkg install postgresql postgresql-client
```

确认二进制（路径因发行版略有差异）：

```sh
capbox exec -- sh -c 'command -v initdb; command -v postgres; command -v psql; ls /usr/lib/postgresql/*/bin 2>/dev/null | head'
```

## 初始化数据目录

把数据放在工作区，宿主可见、可备份：

```sh
mkdir -p pg/data pg/run pg/logs
capbox exec -- sh -c '
  set -e
  if [ ! -f /workspace/pg/data/PG_VERSION ]; then
    # Alpine 常见：initdb 在 PATH；Ubuntu 常见：/usr/lib/postgresql/16/bin/initdb
    INITDB=$(command -v initdb || true)
    [ -n "$INITDB" ] || INITDB=$(ls /usr/lib/postgresql/*/bin/initdb 2>/dev/null | head -n1)
    "$INITDB" -D /workspace/pg/data --auth-local=trust --auth-host=scram-sha-256 --username=postgres
  fi
'
```

监听仅本机（示例端口 **15432**，避免与宿主 Postgres 冲突）：

```sh
cat >> pg/data/postgresql.conf <<'CONF'
listen_addresses = '127.0.0.1'
port = 15432
unix_socket_directories = '/workspace/pg/run'
logging_collector = on
log_directory = '/workspace/pg/logs'
CONF

# 允许本机 TCP（开发用；生产请改用 scram + 强密码）
cat > pg/data/pg_hba.conf <<'HBA'
local   all             all                                     trust
host    all             all             127.0.0.1/32            trust
host    all             all             ::1/128                 trust
HBA
```

> 上面 `trust` 仅适合本机开发。对外暴露前改为 `scram-sha-256`，并用环境变量注入密码，**不要**把真实密码写进 Wiki 或提交到 git。

## 服务定义与启停

```sh
mkdir -p .capbox/services
# 解析 postgres 二进制
PG_BIN=$(capbox exec -- sh -c 'command -v postgres || ls /usr/lib/postgresql/*/bin/postgres 2>/dev/null | head -n1')
printf '%s\n' \
  "CMD='mkdir -p /workspace/pg/run /workspace/pg/logs; exec ${PG_BIN} -D /workspace/pg/data'" \
  'CWD=/' \
  'READY_TCP=127.0.0.1:15432' \
  'READY_TIMEOUT=60' \
  'STOP_TIMEOUT=20' \
  > .capbox/services/postgres.env

capbox service start postgres
capbox service status postgres
capbox service logs postgres -n 40
```

## 客户端连通与读写验证

```sh
capbox exec -- psql -h 127.0.0.1 -p 15432 -U postgres -d postgres -c "SELECT version();"

capbox exec -- psql -h 127.0.0.1 -p 15432 -U postgres -d postgres <<'SQL'
CREATE DATABASE capbox;
\c capbox
CREATE TABLE IF NOT EXISTS items(id INT PRIMARY KEY, name TEXT);
INSERT INTO items(id, name) VALUES (1, 'PostgreSQL inside CapBox')
  ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name;
SELECT name FROM items WHERE id = 1;
SQL
```

期望看到 `PostgreSQL inside CapBox`。

## 持久化路径

| 路径（guest = 宿主相对工作区） | 用途 |
|--|--|
| `pg/data/` | 数据目录（`PG_VERSION`、表空间） |
| `pg/run/` | Unix socket |
| `pg/logs/` | 日志（若开启 logging_collector） |
| `.capbox/run/services/postgres/` | supervisor 状态与 `service.log` |

## 端口与安全

- 示例绑定 `127.0.0.1:15432`：在 `CAPBOX_NET=open` 下宿主与 guest 皆可连本机回环。
- `CAPBOX_NET=none` 时本机互通也会断；先 `capbox config get CAPBOX_NET`。
- 不要把 Postgres 明文监听 `0.0.0.0` 除非你清楚暴露面。

## 清理

```sh
capbox service stop postgres
# 仅停服务、保留数据：到此为止
# 删除数据（不可恢复）：
# rm -rf pg/data pg/run pg/logs
# rm -f .capbox/services/postgres.env
```

返回：[Home](Home) · [组合场景](组合场景) · [排障](排障)
