# PostgreSQL

用于独立开发工作区的 PostgreSQL 服务。先完成 [快速开始](快速开始)，并阅读 [服务运维](服务运维) 与 [安全与用户](安全与用户)。

## 身份与前置条件

PostgreSQL 的 `initdb` 和服务器必须由非 root 用户运行，见 [PostgreSQL 官方 initdb 文档](https://www.postgresql.org/docs/current/app-initdb.html)。本页使用 guest `postgres` 用户，需要真实多 UID 映射：宿主安装 uidmap、配置 subuid/subgid，并由 `doctor` 确认 multi。single UID 不满足本页要求，不要把初始化错误当作成功。

```sh
capbox config set CAPBOX_IDMAP on
capbox doctor
```

多 UID 模式会影响 `--disable-userns`，应限于受信任的开发服务；不要直接套用到不可信 agent 的工作区。本页配置已对照 CLI，未作为本次发布（v0.6.0）测试重跑完整数据库生命周期。

## 1. 安装

```sh
# Alpine v3.24（main/community 中的包按当前索引提供）
capbox pkg install postgresql16 postgresql16-client
# Ubuntu 改为：capbox pkg install postgresql postgresql-client
capbox exec -- id postgres
```

Alpine 包来源：[官方 v3.24 community 索引](https://dl-cdn.alpinelinux.org/alpine/v3.24/community/x86_64/)。Ubuntu 的二进制可能在 `/usr/lib/postgresql/*/bin`，以下脚本同时探测 PATH 和该路径。

## 2. 初始化新的数据目录

只对新目录执行；已有数据库先备份并按原主版本维护。数据目录的宿主数字属主会对应 subordinate UID，日常管理用 guest `postgres` 身份。

```sh
capbox exec -- sh -eu -c '
  test ! -e /workspace/pg/data/PG_VERSION
  mkdir -p /workspace/pg/data /workspace/pg/run /workspace/pg/logs
  chown postgres:postgres /workspace/pg/data /workspace/pg/run /workspace/pg/logs
  chmod 700 /workspace/pg/data
'
capbox exec --user postgres -- sh -eu -c '
  INITDB=$(command -v initdb || true)
  [ -n "$INITDB" ] || INITDB=$(ls /usr/lib/postgresql/*/bin/initdb | head -n1)
  "$INITDB" -D /workspace/pg/data --auth-local=peer --auth-host=scram-sha-256 --username=postgres
'
capbox exec --user postgres -- sh -c 'cat >> /workspace/pg/data/postgresql.conf' <<'CONF'
listen_addresses = '127.0.0.1'
port = 15432
unix_socket_directories = '/workspace/pg/run'
logging_collector = on
log_directory = '/workspace/pg/logs'
CONF
```

本地 Unix socket 使用 peer 身份认证，TCP 使用 SCRAM；无需临时开放无密码 trust。guest root 对该数据库仍处于信任边界内，不能借数据库用户来隔离已控制整个 guest 的代码。

## 3. 定义与启动

```sh
mkdir -p .capbox/services
cat > .capbox/services/postgres.env <<'ENV'
CMD='PG_BIN=$(command -v postgres || ls /usr/lib/postgresql/*/bin/postgres | head -n1); exec "$PG_BIN" -D /workspace/pg/data'
USER=postgres
CWD=/
NET=open
REQUIRE_IDMAP=1
READY_TCP=127.0.0.1:15432
READY_TIMEOUT=60
STOP_TIMEOUT=20
RESTART=on-failure
RESTART_MAX=3
ENV
capbox service start postgres
capbox service status postgres
capbox service logs postgres -n 40
```

`NET=open` 共享宿主网络；这里仅监听回环。TCP 就绪只验证端口可达，不代表已验证数据库认证。

## 4. 查询与密码

```sh
capbox exec --user postgres -- psql -h /workspace/pg/run -p 15432 -U postgres -d postgres -c 'SELECT version();'
# 设置密码：先进交互式 psql（不要用 -c），再执行 \password
capbox exec --user postgres -- psql -h /workspace/pg/run -p 15432 -U postgres -d postgres
# 进入后输入：\password postgres
# ⚠ 不要写成 `psql ... -c '\password postgres'`：-c 模式下 psql 从 stdin 读密码，
#   非交互时读到 EOF 会当成空串，输出 "empty string is not a valid password, clearing password"
#   并把已有密码清空。
# TCP 连接需要密码（scram-sha-256）；无 tty 时 -W 也只会报 no password supplied，
# 请用 PGPASSWORD 或 ~/.pgpass：
capbox exec -- env PGPASSWORD='***' psql -h 127.0.0.1 -p 15432 -U postgres -d postgres -c 'SELECT 1;'
```

应用应使用专用数据库角色和最小授权。不要把数据库口令写进 `.env`、Wiki 或仓库，也不要为连接方便把 `pg_hba.conf` 改成全网 trust。

## 5. 备份与停止

```sh
mkdir -p backups
capbox exec --user postgres -- pg_dump -h /workspace/pg/run -p 15432 -U postgres -d postgres > backups/postgres.sql
capbox service stop postgres
```

业务数据在 `pg/data/`，socket 在 `pg/run/`，数据库日志在 `pg/logs/`；supervisor 输出通过 `service logs` 读取。rootfs snapshot 不包含工作区中的 `pg/data`。跨 PostgreSQL 主版本迁移使用数据库支持的升级或逻辑导出流程，不直接复用数据目录。

返回：[服务目录](服务) · [备份与恢复](备份与恢复) · [组合场景](组合场景) · [排障](排障)
