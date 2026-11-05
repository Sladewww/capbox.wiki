# MariaDB、Redis、Memcached

命令形态对照 `test/slow/run-slow.sh`。

## 安装

| 组件 | Alpine | Ubuntu |
|--|--------|--------|
| MariaDB | `mariadb` `mariadb-client` | `mariadb-server` `mariadb-client` |
| Redis | `redis` | `redis-server` `redis-tools` |
| Memcached | `memcached` | `memcached` |

```sh
# Ubuntu 示例（慢测环境）
capbox pkg install mariadb-server mariadb-client redis-server redis-tools memcached

# Alpine 示例
capbox pkg install mariadb mariadb-client redis memcached
```

---

## MariaDB

数据与 socket 放在工作区：

```sh
mkdir -p svc/mariadb/data .capbox/services

# 首次初始化（仅当 data 为空）
capbox exec -- sh -c '
  if [ ! -d /workspace/svc/mariadb/data/mysql ]; then
    mysql_install_db --user=root --datadir=/workspace/svc/mariadb/data \
      || mariadb-install-db --user=root --datadir=/workspace/svc/mariadb/data
  fi
'

cat > .capbox/services/mariadb.env <<'ENV'
CMD='mkdir -p /run/mysqld /workspace/svc/mariadb; mysqld --datadir=/workspace/svc/mariadb/data --socket=/workspace/svc/mariadb/mysql.sock --pid-file=/workspace/svc/mariadb/mysqld.pid --port=13307 --bind-address=127.0.0.1 --user=root'
CWD=/
READY_TIMEOUT=60
ENV
# 也可用 READY_TCP=127.0.0.1:13307；慢测用 socket ping
```

```sh
capbox service start mariadb

# 就绪：socket ping（与慢测一致）
capbox exec -- sh -c '
  mariadb-admin --socket=/workspace/svc/mariadb/mysql.sock ping 2>/dev/null \
    || mysqladmin --socket=/workspace/svc/mariadb/mysql.sock ping
'

capbox exec -- mariadb --socket=/workspace/svc/mariadb/mysql.sock -e "
CREATE DATABASE IF NOT EXISTS capbox;
USE capbox;
CREATE TABLE IF NOT EXISTS items(id INT PRIMARY KEY, name VARCHAR(64));
INSERT INTO items VALUES (1,'MariaDB inside CapBox')
  ON DUPLICATE KEY UPDATE name=VALUES(name);
SELECT name FROM capbox.items WHERE id=1;
"

capbox service logs mariadb -n 40
capbox service stop mariadb
```

持久化：`svc/mariadb/data/`。端口示例 **13307** @ `127.0.0.1`。

---

## Redis

```sh
mkdir -p svc/redis .capbox/services
cat > .capbox/services/redis.env <<'ENV'
CMD='redis-server --port 16379 --bind 127.0.0.1 --protected-mode no --daemonize no --dir /workspace/svc/redis --dbfilename dump.rdb'
CWD=/
READY_TCP=127.0.0.1:16379
ENV

capbox service start redis
capbox exec -- redis-cli -p 16379 PING
# PONG
capbox exec -- redis-cli -p 16379 SET capbox:key 'CapBox Redis works'
capbox exec -- redis-cli -p 16379 GET capbox:key
capbox service stop redis
```

说明：`--protected-mode no` 仅因绑定 `127.0.0.1` 的开发场景；勿对公网网卡这样开。

持久化：`svc/redis/dump.rdb`（若触发 save）。

---

## Memcached

```sh
cat > .capbox/services/memcached.env <<'ENV'
CMD='memcached -p 11212 -u root -l 127.0.0.1 -m 64'
CWD=/
READY_TCP=127.0.0.1:11212
ENV

capbox service start memcached

# 文本协议 SET/GET（慢测用 python socket；也可用 nc）
python3 - <<'PY'
import socket
s = socket.create_connection(("127.0.0.1", 11212), 3)
s.sendall(b"set capbox 0 0 19\r\nCapBox Memcached OK\r\nget capbox\r\nquit\r\n")
print(s.recv(4096).decode(errors="replace"))
PY

capbox service stop memcached
```

Memcached 默认不落盘；`-m 64` 为内存上限（MB）。

---

## 清理

```sh
for s in mariadb redis memcached; do capbox service stop "$s" 2>/dev/null || true; done
# rm -rf svc/mariadb svc/redis
# rm -f .capbox/services/{mariadb,redis,memcached}.env
```

返回：[Home](Home) · [排障](排障)
