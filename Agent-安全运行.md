# Agent 安全运行

在专用工作区执行 agent 任务，把宿主密钥与不需要的数据留在工作区外。CapBox 共享宿主内核，guest 能修改 `/workspace` 中的代码；宿主运行这些修改前仍需审查。

[首页](Home) / 开始使用 · 相关：[安全与用户](安全与用户) · [资源限额](资源限额)

从 CLI 保存任务 ID、按字节重连日志并在副本中导出 diff，见 [任务与隔离](任务与隔离)；客户端配置与 **Claude Code / Codex 五分钟路径** 见 [MCP 接入](MCP接入)。默认任务命令使用当前项目配置；MCP 日常默认 **isolated / untrusted / none**，工具不能抬高策略。`--isolate` 支持 Git 与非 Git；`task diff` / `capbox_diff` **不自动应用**补丁。

## 创建预设

在新的独立工作区中：

```sh
capbox init --agent --distro alpine
capbox config get CAPBOX_SECURITY_PROFILE
capbox config get CAPBOX_NET
capbox config get CAPBOX_IDMAP
capbox config get CAPBOX_RESOURCES_MODE
```

| 设置 | v0.4.2 的值 | 作用 |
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
