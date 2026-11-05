# Memcached

命令形态对照 `test/slow/run-slow.sh`。

上级：[服务](服务) · 相关：[Redis](Redis) · [服务运维](服务运维) · [网络与端口](网络与端口) · [排障](排障)

## 约束

- **默认不落盘**；进程退出即数据丢失
- `-m` 为内存上限（MB）
- 无内置强 AUTH（依赖网络隔离）；本手册只绑 `127.0.0.1`
- 需要非 root 时再配 `USER=` / `-u`，并确认 idmap（见 [安全与用户](安全与用户)）

## 安装

```sh
capbox pkg install memcached
capbox exec -- sh -c 'command -v memcached; memcached -h 2>&1 | head'
```

Alpine / Ubuntu 包名均为 `memcached`。

## 服务与 SET/GET

```sh
mkdir -p .capbox/services
cat > .capbox/services/memcached.env <<'ENV'
CMD='memcached -p 11212 -u root -l 127.0.0.1 -m 64'
CWD=/
READY_TCP=127.0.0.1:11212
ENV

capbox service start memcached
capbox service status memcached

python3 - <<'PY'
import socket
s = socket.create_connection(("127.0.0.1", 11212), 3)
s.sendall(b"set capbox 0 0 19\r\nCapBox Memcached OK\r\nget capbox\r\nquit\r\n")
print(s.recv(4096).decode(errors="replace"))
PY

capbox service logs memcached -n 20
capbox service stop memcached
```

期望：输出含 `STORED` 与 `CapBox Memcached OK`。

## 清理

```sh
capbox service stop memcached 2>/dev/null || true
# rm -f .capbox/services/memcached.env
```

返回：[服务](服务) · [Home](Home) · [Redis](Redis)
