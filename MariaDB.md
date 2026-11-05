# MariaDB

命令形态对照 `test/slow/run-slow.sh`。

上级：[服务](服务) · 相关：[Redis](Redis) · [Memcached](Memcached) · [服务运维](服务运维) · [备份与恢复](备份与恢复) · [排障](排障)

## 安装

| | Alpine | Ubuntu |
|--|--------|--------|
| 服务器 / 客户端 | `mariadb` `mariadb-client` | `mariadb-server` `mariadb-client` |

```sh
# Ubuntu
capbox pkg install mariadb-server mariadb-client
# Alpine
# capbox pkg install mariadb mariadb-client

capbox exec -- sh -c 'command -v mysqld || command -v mariadbd; command -v mariadb || command -v mysql'
```

## 初始化与服务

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
capbox service status mariadb
capbox exec -- sh -c '
  mariadb-admin --socket=/workspace/svc/mariadb/mysql.sock ping 2>/dev/null \
    || mysqladmin --socket=/workspace/svc/mariadb/mysql.sock ping
'
```

期望：输出含 `alive`。

## 库表 CRUD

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

## 用户与授权（开发示例）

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

## 备份

```sh
mkdir -p backups
capbox exec -- mariadb-dump --socket=/workspace/svc/mariadb/mysql.sock --databases capbox \
  > backups/capbox-mariadb.sql
```

持久化：`svc/mariadb/data/`。端口 **13307**。

## 清理

```sh
capbox service stop mariadb
# rm -rf svc/mariadb
# rm -f .capbox/services/mariadb.env
```

返回：[服务](服务) · [Home](Home) · [PostgreSQL](PostgreSQL)
