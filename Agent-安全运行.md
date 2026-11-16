# Agent 安全运行

在专用工作区执行 agent 任务，把宿主密钥与不需要的数据留在工作区外。CapBox 共享宿主内核，guest 能修改 `/workspace` 中的代码；宿主运行这些修改前仍需审查。

[首页](Home) / 开始使用 · 相关：[安全与用户](安全与用户) · [资源限额](资源限额)

CLI 任务 ID、按字节重连日志、隔离 diff：见 [任务与隔离](任务与隔离)。
MCP 客户端配置：见 [MCP 接入](MCP接入)。
默认任务命令使用当前项目配置。MCP 日常入口是 `mcp serve`（`isolated` / `untrusted` / `none`）；工具不能抬高策略。`--isolate` 支持 Git 与非 Git。`task diff` / `capbox_diff` 只导出补丁。

## 创建预设

在新的独立工作区中：

```sh
capbox init --agent --distro alpine
capbox config get CAPBOX_SECURITY_PROFILE
capbox config get CAPBOX_NET
capbox config get CAPBOX_IDMAP
capbox config get CAPBOX_RESOURCES_MODE
```

| 设置 | `--agent` 预设的值 | 作用 |
|---|---|---|
| `SECURITY_PROFILE` | `untrusted` | 收紧 capability、seccomp 与敏感路径 |
| `NET` | `none` | 默认隔离网络 |
| `IDMAP` | `off` | 单 UID，保留禁用嵌套用户命名空间的限制 |
| `RESOURCES_MODE` | `require` | 已配置限额无法兑现时拒绝启动 |

在已有项目重复运行 `init --agent` 会改写这些设置，不是只读检查。

## 显式设置任务预算

预设没有自动选择内存、CPU 或进程数。按任务需求设置，例如：

```sh
capbox config set CAPBOX_MEMORY_MAX 512M
capbox config set CAPBOX_CPU_MAX 50%
capbox config set CAPBOX_PIDS_MAX 256
capbox doctor
capbox exec -- id -u
capbox metrics --json
```

宿主需要 cgroup v2 委派才能兑现这些限制。`require` 下配置了限额却无法应用会失败；先修复宿主委派。`DISK_MAX` 只覆盖指定 guest 数据目录，需要宿主 loop/mount 权限，不是工作区总容量限制。

## 仅为需要的操作开放网络

```sh
capbox pkg install curl
capbox config set CAPBOX_NET_ALLOW 'example.com'
capbox exec --net restricted -- curl -fsS https://example.com/
capbox exec --net none -- sh -c 'echo offline task'
```

`pkg install/update` 有本次装包出网例外。`restricted` 是 HTTP(S) 代理白名单，应用必须使用代理；它不提供通用 TCP 路由。需要开放网络的其它操作应单次声明 `--net`，不要为了一个下载任务长期切换为 `open`。

## 隔离任务由可信模板锁定

0.6.0 起，隔离任务与 MCP 走可信模板提交的启动器：固定 `strict`、单 UID、rootfs 只读，并在放行命令前核对最终的 Bubblewrap 进程；核对结果写进任务状态、审计与 `doctor --agent`。隔离任务默认离线，只有显式 `--net restricted` 才启用模板根目录 `agent-network.allow` 里的白名单，`--net-allow` 只能收窄。凭据注入也要模板显式授权：模板根目录的 `agent-credentials.allow` 每行一个已保存的凭据标识（如 `service:openai`），占位符只在配置的请求头上、经校验的 HTTPS 中被替换。普通 CLI 路径的策略不变。

## 收窄隔离任务的写入与出站

隔离副本默认可写整个工作树。只让任务写它该写的目录：

```sh
capbox task start --isolate --workspace-readonly --write-dir build --write-dir output -- \
  sh -c 'printf "%s\n" result > output/result.txt'
```

`--write-dir` 可重复，只接受已存在的项目相对目录，其后代也可写；一个都不给就是整个工作树只读。含符号链接的路径、受保护路径、与 `FS_HIDE` 相交的范围、已配置的 `FS_BINDS` 和显式 `IDMAP=on` 都会被拒绝。该模式用单 UID 映射并去掉挂载管理权限。

只让任务看到它该读的文件：

```sh
mkdir -p build
capbox task start --isolate --input src --input Makefile --write-dir build -- \
  make BUILD_DIR=build
```

给出 `--input` 时工作树自动只读，只有 `--write-dir` 目录可写。宿主可在模板根目录写 `agent-inputs.json` 限定允许范围（最多 256 项，配置与请求各有限），范围外的路径会被拒绝。详见 [任务与隔离](任务与隔离)。

受限网络还可以按任务收窄：

```sh
CAPBOX_NET_ALLOW='*.example.com' \
  capbox task start --net restricted --net-allow 'build.example.com:443' -- wget https://build.example.com/
```

规则先用宿主 `CAPBOX_NET_ALLOW` 校验，只能收窄不能放宽。MCP 的 `execute` 接受同样的 `workspace_readonly` / `write_dirs` / `net_allow`。

导出补丁前先扫一遍新增行：

```sh
capbox task diff "$task_id" --scan-secrets --json    # 命中时退出 3，不给补丁
```

扫的是 GitHub token 与常见私钥起始标记，不是完整秘密识别。详见 [任务与隔离](任务与隔离)。

## 完成任务后

```sh
capbox task list --json
# 对活动任务 cancel 后再 wait 确认结束
capbox service list
# 逐个停止任务启动的服务：capbox service stop NAME
capbox down
capbox audit tail 30
```

审查工作区变更、构建脚本和依赖安装产物后，再在宿主运行。`FS_HIDE` 可遮盖指定子路径，但不代替把无关生产密钥移出工作区。

要留证据或续跑时：

```sh
capbox audit query --task-id "$task_id"
capbox audit report --task-id "$task_id" --output "$HOME/capbox-reports/task.html"
capbox task checkpoint "$task_id" "$HOME/capbox-checkpoints/$task_id"
```

`audit query` 从项目审计流查已记录的策略、终态与退出码（任务副本清掉后仍可用）。`task checkpoint` 归档已结束隔离任务的工作树、合并后的 rootfs 与策略，之后可在新项目 `task restore` 继续。两者都只读、不改项目。
