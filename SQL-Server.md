# SQL Server（Ubuntu）

上级：[服务](服务)

Microsoft SQL Server on Linux **面向 Ubuntu**。Alpine / musl **不要**安装官方 `mssql-server`。

约束来自微软文档与 CapBox 实测（Ubuntu rootfs + `mssql-server` / `mssql-tools18`）。CLI：CapBox v0.5.2。

相关：[发行版对比](发行版对比) · [资源限额](资源限额) · [安全与用户](安全与用户) · [备份与恢复](备份与恢复) · [排障](排障)

## 硬性约束

1. **发行版**：`capbox init --distro ubuntu`，`capbox config set CAPBOX_DISTRO ubuntu`。
2. **EULA**：`ACCEPT_EULA=Y`（或 `mssql-conf` / `accepteula`）。
3. **SA 密码**：使用 **`MSSQL_SA_PASSWORD`**（`SA_PASSWORD` 已弃用）。至少 8 位，且包含大写、小写、数字、符号四类中的至少三类。Wiki **不写真实密码**。
4. **内存**：引擎对内存敏感；建议宿主可用内存与 `CAPBOX_MEMORY_MAX` **≥ 2G**。默认若为 `128M` 请先提高。
5. **架构**：官方包面向 amd64 等受支持架构；在受限/非标准环境先 `doctor` + 看安装日志。

```sh
capbox init --distro ubuntu
capbox config set CAPBOX_DISTRO ubuntu
capbox config set CAPBOX_MEMORY_MAX 2G
capbox doctor
capbox metrics
```

## 安装（Ubuntu）

```sh
capbox pkg install curl ca-certificates gnupg apt-transport-https

capbox exec -- sh -c '
  set -e
  curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
    | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
  # 示例：Ubuntu 24.04 + mssql-server-2025 —— 按你的版本改写
  echo "deb [arch=amd64,arm64,armhf signed-by=/usr/share/keyrings/microsoft-prod.gpg] https://packages.microsoft.com/ubuntu/24.04/mssql-server-2025 noble main" \
    > /etc/apt/sources.list.d/mssql-server.list
'

capbox pkg install mssql-server
capbox pkg install mssql-tools18 unixodbc-dev

capbox exec -- sh -c 'test -x /opt/mssql/bin/sqlservr && /opt/mssql/bin/sqlservr --version | head'
```

期望：打印 SQL Server 版本行。

## 首次配置（EULA + SA 密码）

在**宿主**设置（勿提交 git、勿贴进聊天）：

```sh
export MSSQL_SA_PASSWORD='REPLACE_ME_StrongPass1!'
: "${MSSQL_SA_PASSWORD:?请先设置 MSSQL_SA_PASSWORD}"
```

```sh
capbox exec -- /opt/mssql/bin/mssql-conf setup accept-eula

capbox exec --timeout 0 -- sh -c "
  export ACCEPT_EULA=Y
  export MSSQL_PID=Developer
  export MSSQL_SA_PASSWORD=$(printf %q "$MSSQL_SA_PASSWORD")
  /opt/mssql/bin/mssql-conf -n setup
"
```

### 排序规则 / 语言（可选）

按微软 `mssql-conf` 文档设置（示例键名以你安装的版本 `mssql-conf set` 帮助为准）：

```sh
capbox exec -- /opt/mssql/bin/mssql-conf set | head
# 常见：locale / collation 相关项在 setup 时选择，或事后 set
# 例（若你的版本支持）：
# capbox exec -- /opt/mssql/bin/mssql-conf set language.lcid 2052
```

改完需重启 `sqlservr`（`service stop` / `start`）。

### TCP 端口

```sh
capbox exec -- /opt/mssql/bin/mssql-conf set network.tcpport 11433
```

默认 1433；手册示例用 **11433** 避开宿主冲突。

## 数据目录与持久化

默认数据/日志在 guest **`/var/opt/mssql/`** → 宿主：

`.capbox/os/ubuntu/var/opt/mssql/`

这是 **rootfs 内**路径：`snapshot`/`clean --all` 会影响它。若希望与工作区一同备份：

1. 停服务  
2. 将数据目录迁到 `/workspace/svc/mssql`（按微软文档改 default data/log 路径或 bind）  
3. 再启动  

最小做法：定期打包 rootfs 内目录或做 `capbox snapshot` + 工作区备份（见 [备份与恢复](备份与恢复)）。

```sh
capbox service stop mssql 2>/dev/null || true
mkdir -p backups
tar -C .capbox/os/ubuntu/var/opt -czf backups/mssql-var-opt.tgz mssql 2>/dev/null || \
  echo '路径不存在则先完成 setup/start'
```

## 服务定义与启停

`.env` **不会**展开宿主变量。把密码放进仅本机可读文件：

```sh
mkdir -p .secrets
umask 077
printf '%s' "$MSSQL_SA_PASSWORD" > .secrets/mssql_sa
chmod 600 .secrets/mssql_sa
# .secrets/ 加入 .gitignore

mkdir -p .capbox/services
cat > .capbox/services/mssql.env <<'ENV'
CMD='env ACCEPT_EULA=Y MSSQL_SA_PASSWORD="$(cat /workspace/.secrets/mssql_sa)" /opt/mssql/bin/sqlservr'
CWD=/
READY_TCP=127.0.0.1:11433
READY_TIMEOUT=120
RESTART=on-failure
RESTART_MAX=2
STOP_TIMEOUT=30
ENV
# 若仍用 1433：READY_TCP=127.0.0.1:1433
```

```sh
capbox service start mssql
capbox service status mssql
capbox service logs mssql -n 80
```

期望：READY 通过；日志无密码策略/EULA 拒绝。

## 客户端验证（读写）

```sh
SQLCMD=/opt/mssql-tools18/bin/sqlcmd
PORT=11433

capbox exec -- sh -c "
  $SQLCMD -S 127.0.0.1,$PORT -U sa -P \"\$(cat /workspace/.secrets/mssql_sa)\" -C \
    -Q \"SELECT @@VERSION;\"
"

capbox exec -- sh -c "
  $SQLCMD -S 127.0.0.1,$PORT -U sa -P \"\$(cat /workspace/.secrets/mssql_sa)\" -C <<'SQL'
CREATE DATABASE capbox_wiki;
GO
USE capbox_wiki;
CREATE TABLE items(id INT PRIMARY KEY, name NVARCHAR(64));
INSERT INTO items(id, name) VALUES (1, N'SQL Server inside CapBox');
SELECT name FROM items WHERE id = 1;
GO
SQL
"
```

期望：查询返回 `SQL Server inside CapBox`。

宿主连通（open + 工具已装时）：对 `127.0.0.1,11433` 使用同等连接串。

## Ubuntu 限制摘要

| 项 | 说明 |
|--|--|
| Alpine | 不支持官方包 |
| 内存 | 过小则起不来；提高 `CAPBOX_MEMORY_MAX` |
| EULA | 必须接受 |
| 密码 | `MSSQL_SA_PASSWORD` + 复杂度策略 |
| 数据默认位置 | rootfs 内 `/var/opt/mssql` |
| cgroup | 无委派时限额可能仅 WARN/近似；见 [资源限额](资源限额) |

许可：https://go.microsoft.com/fwlink/?LinkId=746388

## 清理

```sh
capbox service stop mssql
# 保留数据：到此为止
# capbox exec -- rm -rf /var/opt/mssql/data
# rm -f .capbox/services/mssql.env .secrets/mssql_sa
```

返回：[服务](服务) · [Home](Home) · [排障](排障)
