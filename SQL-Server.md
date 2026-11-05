# SQL Server（Ubuntu）

Microsoft SQL Server on Linux **面向 Ubuntu**。Alpine / musl **不要**尝试安装官方 `mssql-server` 包。

本页约束来自微软文档与 CapBox 实测环境（Ubuntu 24.04 rootfs + `mssql-server` / `mssql-tools18`）。

## 硬性约束

1. **发行版**：`capbox init --distro ubuntu`，`capbox config set CAPBOX_DISTRO ubuntu`。
2. **EULA**：必须接受最终用户许可协议（环境变量 `ACCEPT_EULA=Y`，或 `mssql-conf` / 配置里 `accepteula`）。
3. **SA 密码**：使用 **`MSSQL_SA_PASSWORD`**（`SA_PASSWORD` 已弃用）。须符合 SQL Server 密码策略：至少 8 位，且包含「大写、小写、数字、符号」四类中的至少三类。Wiki **不写真实密码**——只使用你在宿主 export 的可替换变量。
4. **内存**：官方镜像/引擎对内存敏感；生产建议宿主可用内存 **≥ 2 GiB**。CapBox 默认若配置了较小的 `CAPBOX_MEMORY_MAX`（例如 `128M`），请先提高，否则进程可能起不来或极慢：

```sh
capbox config set CAPBOX_MEMORY_MAX 2G
capbox doctor
capbox metrics
```

## 安装（Ubuntu）

添加微软仓库（与 Ubuntu 版本匹配；示例为 24.04 / noble 的 2025 通道，按你需要改列表文件）：

```sh
capbox pkg install curl ca-certificates gnupg apt-transport-https

capbox exec -- sh -c '
  set -e
  curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
    | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
  # 示例：Ubuntu 24.04 + mssql-server-2025
  echo "deb [arch=amd64,arm64,armhf signed-by=/usr/share/keyrings/microsoft-prod.gpg] https://packages.microsoft.com/ubuntu/24.04/mssql-server-2025 noble main" \
    > /etc/apt/sources.list.d/mssql-server.list
'

capbox pkg install mssql-server
# 可选工具：
capbox pkg install mssql-tools18 unixodbc-dev
```

确认：

```sh
capbox exec -- sh -c 'test -x /opt/mssql/bin/sqlservr && /opt/mssql/bin/sqlservr --version | head'
```

## 首次配置（EULA + SA 密码）

在**宿主**设置强密码变量（勿提交 git、勿贴进聊天）：

```sh
export MSSQL_SA_PASSWORD='REPLACE_ME_StrongPass1!'   # 占位符：换成你自己的强密码；须满足策略；勿提交 git
: "${MSSQL_SA_PASSWORD:?请先设置 MSSQL_SA_PASSWORD}"
```

非交互 setup（密码从宿主环境传入，写入一次性命令，不要把明文写进仓库）：

```sh
# 接受 EULA（可单独执行）
capbox exec -- /opt/mssql/bin/mssql-conf setup accept-eula

# 非交互完整 setup：-n/--noprompt + 环境变量（真实 CLI）
capbox exec --timeout 0 -- sh -c "
  export ACCEPT_EULA=Y
  export MSSQL_PID=Developer
  export MSSQL_SA_PASSWORD=$(printf %q "$MSSQL_SA_PASSWORD")
  /opt/mssql/bin/mssql-conf -n setup
"
```

数据与日志默认在 guest 的 `/var/opt/mssql/`（位于 rootfs，即 `.capbox/os/ubuntu/var/opt/mssql/`）。若要放到工作区，请用 `mssql-conf` 调整目录后再拷数据（进阶；慢测环境使用默认路径）。

可选：改 TCP 端口（示例 **11433**，避免与宿主 1433 冲突）：

```sh
capbox exec -- /opt/mssql/bin/mssql-conf set network.tcpport 11433
```

## 服务定义与启停

`.env` **不会**展开宿主变量。生成服务文件时在宿主注入密码，或让 `CMD` 从仅本机可读的密钥文件读取：

```sh
mkdir -p .secrets
umask 077
printf '%s' "$MSSQL_SA_PASSWORD" > .secrets/mssql_sa
# 确保 .secrets/ 已在 .gitignore

mkdir -p .capbox/services
cat > .capbox/services/mssql.env <<'ENV'
CMD='env ACCEPT_EULA=Y MSSQL_SA_PASSWORD="$(cat /workspace/.secrets/mssql_sa)" /opt/mssql/bin/sqlservr'
CWD=/
READY_TCP=127.0.0.1:11433
READY_TIMEOUT=120
STOP_TIMEOUT=30
ENV
# 若仍用默认 1433，把 READY_TCP 改成 127.0.0.1:1433
```

```sh
capbox service start mssql
capbox service status mssql
capbox service logs mssql -n 80
```

## 客户端验证（读写）

```sh
SQLCMD=/opt/mssql-tools18/bin/sqlcmd
PORT=11433   # 或 1433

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

## 持久化与安全

| 位置 | 说明 |
|--|--|
| `.capbox/os/ubuntu/var/opt/mssql/` | 默认数据/日志（rootfs 内） |
| `.secrets/mssql_sa` | 本机密钥文件；权限 `0600`；勿提交 |
| `.capbox/services/mssql.env` | 勿写入明文密码 |

- 仅绑定本机回环；`CAPBOX_NET=open` 时宿主可连 `127.0.0.1`。
- 接受 EULA 即表示你同意微软许可条款：https://go.microsoft.com/fwlink/?LinkId=746388

## 清理

```sh
capbox service stop mssql
# 保留数据：到此为止
# 危险：删除引擎数据（不可恢复）
# capbox exec -- rm -rf /var/opt/mssql/data
# rm -f .capbox/services/mssql.env .secrets/mssql_sa
```

返回：[Home](Home) · [排障](排障)
