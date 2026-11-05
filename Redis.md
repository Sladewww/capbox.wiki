# Redis

命令形态对照 `test/slow/run-slow.sh`。

上级：[服务](服务) · 相关：[MariaDB](MariaDB) · [Memcached](Memcached) · [服务运维](服务运维) · [安全与用户](安全与用户) · [排障](排障)

## 安装

| | Alpine | Ubuntu |
|--|--------|--------|
| 包 | `redis` | `redis-server` `redis-tools` |

```sh
# Ubuntu
capbox pkg install redis-server redis-tools
# Alpine
# capbox pkg install redis

capbox exec -- sh -c 'command -v redis-server; command -v redis-cli'
```

## 开发（本机、无 AUTH）

与慢测一致（`protected-mode no` 仅因绑定回环；勿对公网网卡这样开）：

```sh
mkdir -p svc/redis .capbox/services
cat > .capbox/services/redis.env <<'ENV'
CMD='redis-server --port 16379 --bind 127.0.0.1 --protected-mode no --daemonize no --dir /workspace/svc/redis --dbfilename dump.rdb --save 60 1'
CWD=/
READY_TCP=127.0.0.1:16379
ENV

capbox service start redis
capbox service status redis
capbox exec -- redis-cli -p 16379 PING
capbox exec -- redis-cli -p 16379 SET capbox:key 'CapBox Redis works'
capbox exec -- redis-cli -p 16379 GET capbox:key
capbox service logs redis -n 20
```

期望：`PONG` 与 `CapBox Redis works`。宿主在 `CAPBOX_NET=open` 下也可对 `127.0.0.1:16379` 使用本机 `redis-cli`（若已安装）。

## AUTH + 持久化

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

- RDB：`svc/redis/dump.rdb`
- 可按需加 `--appendonly yes`（目录仍指向 `/workspace/svc/redis`）
- `redis-cli -a` 可能出现在进程列表；注意暴露面

## 端口与清理

端口示例 **16379** @ `127.0.0.1`。

```sh
capbox service stop redis
# rm -rf svc/redis
# rm -f .capbox/services/redis.env .secrets/redis_pass
```

返回：[服务](服务) · [Home](Home) · [Memcached](Memcached)
