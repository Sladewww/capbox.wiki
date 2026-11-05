# MariaDB、Redis、Memcached

命令形态对照 `test/slow/run-slow.sh`。

相关：[服务运维](服务运维) · [备份与恢复](备份与恢复) · [安全与用户](安全与用户) · [排障](排障)

## 安装

| 组件 | Alpine | Ubuntu |
|--|--------|--------|
| MariaDB | `mariadb` `mariadb-client` | `mariadb-server` `mariadb-client` |
| Redis | `redis` | `redis-server` `redis-tools` |
| Memcached | `memcached` | `memcached` |

```sh
# Ubuntu
capbox pkg install mariadb-server mariadb-client redis-server redis-tools memcached
# Alpine
capbox pkg install mariadb mariadb-client redis memcached

capbox exec -- sh -c 'command -v mysqld || command -v mariadbd; command -v redis-server; command -v memcached'
```

---

## MariaDB

### 初始化与服务

```sh
mkdir -p svc/mariadb/data .capbox/services

capbox exec -- sh -c '
  if [ ! -d /workspace/svc/mariadb/data/mysql ]; then
    mysql_install_db --user=root --datadir=/workspace/svc/mariadb/data \
      || mariadb-install-db --user=root --datadir=/workspace/svc/mariadb/data
  fi
'

cat > .capbox/services/mariadb.env <<'ENV'
CMD='mkdir -p /run/mysqld /workspace/svc/mariadb; mysqld --datadir=/workspace/svc/mariadb/data --socket=/workspace/svc/mariadb/mysql.sock --pid-file=/workspace/svc/mariadb/mysqld.pid --port=13307 --bind-address=127.0.0.1 --user=root'
CWD=/
READY_TCP=127.0.0.1:13307
READY_TIMEOUT=60
STOP_TIMEOUT=20
ENV

capbox service start mariadb
capbox exec -- sh -c '
  mariadb-admin --socket=/workspace/svc/mariadb/mysql.sock ping 2>/dev/null \
    || mysqladmin --socket=/workspace/svc/mariadb/mysql.sock ping
'
```

期望：输出含 `alive`。

### 库表 CRUD

```sh
capbox exec -- mariadb --socket=/workspace/svc/mariadb/mysql.sock -e "
CREATE DATABASE IF NOT EXISTS capbox;
USE capbox;
CREATE TABLE IF NOT EXISTS items(id INT PRIMARY KEY, name VARCHAR(64));
INSERT INTO items VALUES (1,'MariaDB inside CapBox')
  ON DUPLICATE KEY UPDATE name=VALUES(name);
SELECT name FROM capbox.items WHERE id=1;
"
```

### 用户与授权（开发示例）

不要把真实密码写入 git。下面用明显占位符，请在本机改成你自己的：

```sh
capbox exec -- mariadb --socket=/workspace/svc/mariadb/mysql.sock -e "
CREATE USER IF NOT EXISTS 'app'@'127.0.0.1' IDENTIFIED BY 'Replace_Me_App_Pass1';
CREATE DATABASE IF NOT EXISTS appdb;
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'app'@'127.0.0.1';
FLUSH PRIVILEGES;
SHOW GRANTS FOR 'app'@'127.0.0.1';
"
```

仅绑定 `127.0.0.1`。

### 备份

```sh
mkdir -p backups
capbox exec -- mariadb-dump --socket=/workspace/svc/mariadb/mysql.sock --databases capbox \
  > backups/capbox-mariadb.sql
```

持久化：`svc/mariadb/data/`。端口 **13307**。

---

## Redis

### 开发（本机、无 AUTH）

与慢测一致（`protected-mode no` 仅因绑定回环）：

```sh
mkdir -p svc/redis .capbox/services
cat > .capbox/services/redis.env <<'ENV'
CMD='redis-server --port 16379 --bind 127.0.0.1 --protected-mode no --daemonize no --dir /workspace/svc/redis --dbfilename dump.rdb --save 60 1'
CWD=/
READY_TCP=127.0.0.1:16379
ENV

capbox service start redis
capbox exec -- redis-cli -p 16379 PING
capbox exec -- redis-cli -p 16379 SET capbox:key 'CapBox Redis works'
capbox exec -- redis-cli -p 16379 GET capbox:key
```

期望：`PONG` 与 `CapBox Redis works`。

### AUTH + 持久化

把口令放进本机文件（勿提交），再在 `CMD` 里读取：

```sh
mkdir -p .secrets
umask 077
printf '%s' 'Replace_Me_Redis_Pass1' > .secrets/redis_pass
chmod 600 .secrets/redis_pass

cat > .capbox/services/redis.env <<'ENV'
CMD='redis-server --port 16379 --bind 127.0.0.1 --daemonize no --dir /workspace/svc/redis --dbfilename dump.rdb --save 60 1 --requirepass "$(cat /workspace/.secrets/redis_pass)"'
CWD=/
READY_TCP=127.0.0.1:16379
ENV

capbox service stop redis 2>/dev/null || true
capbox service start redis
capbox exec -- sh -c 'PASS=$(cat /workspace/.secrets/redis_pass); redis-cli -p 16379 -a "$PASS" PING'
```

RDB：`svc/redis/dump.rdb`。可按需加 `--appendonly yes`（目录仍指向 `/workspace/svc/redis`）。

`redis-cli -a` 可能出现在进程列表；注意暴露面。

---

## Memcached

约束：

- **默认不落盘**；进程退出即数据丢失
- `-m` 为内存上限（MB）
- 无内置强 AUTH（依赖网络隔离）；本手册只绑 `127.0.0.1`
- 需要非 root 时再配 `USER=` / `-u`，并确认 idmap

```sh
cat > .capbox/services/memcached.env <<'ENV'
CMD='memcached -p 11212 -u root -l 127.0.0.1 -m 64'
CWD=/
READY_TCP=127.0.0.1:11212
ENV

capbox service start memcached

python3 - <<'PY'
import socket
s = socket.create_connection(("127.0.0.1", 11212), 3)
s.sendall(b"set capbox 0 0 19\r\nCapBox Memcached OK\r\nget capbox\r\nquit\r\n")
print(s.recv(4096).decode(errors="replace"))
PY

capbox service stop memcached
```

期望：输出含 `STORED` 与 `CapBox Memcached OK`。

---

## 清理

```sh
for s in mariadb redis memcached; do capbox service stop "$s" 2>/dev/null || true; done
# rm -rf svc/mariadb svc/redis
# rm -f .capbox/services/mariadb.env .capbox/services/redis.env .capbox/services/memcached.env
```

返回：[Home](Home) · [备份与恢复](备份与恢复) · [排障](排障)
