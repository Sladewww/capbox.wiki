# PostgreSQL

上级：[服务](服务)

在 CapBox 里跑 PostgreSQL：数据落在 `/workspace`，用 `capbox service` 托管。对照 CLI 0.3.3；包名因发行版而异。

相关：[服务运维](服务运维) · [备份与恢复](备份与恢复) · [网络与端口](网络与端口) · [组合场景](组合场景) · [排障](排障)

## 发行版与包名

| | Alpine | Ubuntu |
|--|--------|--------|
| 服务器 | `postgresql16`（或仓库提供的 `postgresqlNN`） | `postgresql` / `postgresql-16` |
| 客户端 | `postgresql16-client` | `postgresql-client` 等 |

```sh
# Alpine
capbox pkg install postgresql16 postgresql16-client

# Ubuntu
capbox pkg install postgresql postgresql-client

capbox exec -- sh -c 'command -v initdb; command -v postgres; command -v psql; ls /usr/lib/postgresql/*/bin 2>/dev/null | head'
```

期望：能解析到 `initdb`/`postgres`/`psql`（Ubuntu 可能仅在 `/usr/lib/postgresql/*/bin`）。

## 初始化数据目录

```sh
mkdir -p pg/data pg/run pg/logs
capbox exec -- sh -c '
  set -e
  if [ ! -f /workspace/pg/data/PG_VERSION ]; then
    INITDB=$(command -v initdb || true)
    [ -n "$INITDB" ] || INITDB=$(ls /usr/lib/postgresql/*/bin/initdb 2>/dev/null | head -n1)
    "$INITDB" -D /workspace/pg/data --auth-local=trust --auth-host=scram-sha-256 --username=postgres
  fi
'
```

期望：出现 `pg/data/PG_VERSION`。

### postgresql.conf（本机端口 15432）

```sh
cat >> pg/data/postgresql.conf <<'CONF'
listen_addresses = '127.0.0.1'
port = 15432
unix_socket_directories = '/workspace/pg/run'
logging_collector = on
log_directory = '/workspace/pg/logs'
CONF
```

### pg_hba.conf：本机开发 vs 收紧

**开发（仅本机回环，trust）**：

```sh
cat > pg/data/pg_hba.conf <<'HBA'
# TYPE  DATABASE  USER  ADDRESS       METHOD
local   all       all                 trust
host    all       all   127.0.0.1/32  trust
host    all       all   ::1/128       trust
HBA
```

**收紧（scram；密码勿写入仓库）**：

```sh
# 1) 先用临时 trust 启动一次，创建角色密码，再改回 scram
cat > pg/data/pg_hba.conf <<'HBA'
local   all       all                 trust
host    all       all   127.0.0.1/32  scram-sha-256
host    all       all   ::1/128       scram-sha-256
HBA
```

设置密码（在宿主准备变量，**不要**把真实密码贴进聊天或 git）：

```sh
# 占位：换成你自己的强密码
export PGPASSWORD_PLACEHOLDER='Replace_Me_With_Your_Own_1'
capbox exec -- psql -h 127.0.0.1 -p 15432 -U postgres -d postgres -c \
  "ALTER USER postgres PASSWORD '${PGPASSWORD_PLACEHOLDER}';"
unset PGPASSWORD_PLACEHOLDER
```

### “远程”访问说明

CapBox 默认 `CAPBOX_NET=open` 共享宿主网络。`listen_addresses='127.0.0.1'` 时：

- **同一宿主**上的进程可连 `127.0.0.1:15432`
- **不是**把数据库暴露到局域网；若改 `0.0.0.0` + `pg_hba` 放行其它网段，你必须自己清楚暴露面与防火墙

局域网示例（高风险，仅说明写法）：

```sh
# listen_addresses = '*'   # 或具体网卡 IP —— 慎用
# host all all 192.168.0.0/16 scram-sha-256
```

## 服务定义与启停

```sh
mkdir -p .capbox/services
PG_BIN=$(capbox exec -- sh -c 'command -v postgres || ls /usr/lib/postgresql/*/bin/postgres 2>/dev/null | head -n1')
printf '%s\n' \
  "CMD='mkdir -p /workspace/pg/run /workspace/pg/logs; exec ${PG_BIN} -D /workspace/pg/data'" \
  'CWD=/' \
  'READY_TCP=127.0.0.1:15432' \
  'READY_TIMEOUT=60' \
  'RESTART=on-failure' \
  'RESTART_MAX=3' \
  'STOP_TIMEOUT=20' \
  > .capbox/services/postgres.env

capbox service start postgres
capbox service status postgres
capbox service logs postgres -n 40
capbox service list
```

期望：`READY_TCP` 通过；`status` 显示运行中。

## 连通与 CRUD

```sh
capbox exec -- psql -h 127.0.0.1 -p 15432 -U postgres -d postgres -c "SELECT version();"

# 宿主（open 网络下）
psql -h 127.0.0.1 -p 15432 -U postgres -d postgres -c "SELECT 1;" 2>/dev/null || \
  echo '宿主未装 psql 时可只用 capbox exec'

capbox exec -- psql -h 127.0.0.1 -p 15432 -U postgres -d postgres <<'SQL'
CREATE DATABASE capbox;
\c capbox
CREATE TABLE IF NOT EXISTS items(id INT PRIMARY KEY, name TEXT);
INSERT INTO items(id, name) VALUES (1, 'PostgreSQL inside CapBox')
  ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name;
SELECT name FROM items WHERE id = 1;
SQL
```

期望：`PostgreSQL inside CapBox`。

## 备份 / 恢复

```sh
mkdir -p backups
capbox exec -- pg_dump -h 127.0.0.1 -p 15432 -U postgres capbox > backups/capbox.sql
# 恢复：
# capbox exec -- psql -h 127.0.0.1 -p 15432 -U postgres -d postgres -c 'CREATE DATABASE capbox;'
# capbox exec -- psql -h 127.0.0.1 -p 15432 -U postgres -d capbox < backups/capbox.sql

# 物理拷贝前先 stop
capbox service stop postgres
tar -czf backups/pg-data.tgz pg/data
capbox service start postgres
```

也可用 [备份与恢复](备份与恢复) 的 `snapshot` 保护 rootfs（不含 `pg/data` 若在 workspace）。

## 资源建议

```sh
capbox config get CAPBOX_MEMORY_MAX
# 较大库时可：
# capbox config set CAPBOX_MEMORY_MAX 1G
capbox metrics
```

## 持久化路径

| 路径 | 用途 |
|--|--|
| `pg/data/` | 数据目录 |
| `pg/run/` | Unix socket |
| `pg/logs/` | 日志 |
| `.capbox/run/services/postgres/` | supervisor / service.log |

## 清理

```sh
capbox service stop postgres
# 保留数据：到此为止
# rm -rf pg/data pg/run pg/logs
# rm -f .capbox/services/postgres.env
```

返回：[服务](服务) · [Home](Home) · [组合场景](组合场景) · [排障](排障)
