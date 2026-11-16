# CapBox · 本地 Agent 执行与项目 Linux

在独立项目中准备 Linux 环境，让本地 Agent 执行受限任务、重连日志、导出补丁，也可托管开发服务。基于 bubblewrap 与用户命名空间，共享宿主内核。

**当前手册：v0.6.0** · [下载发行版](https://github.com/Sladewww/capbox/releases/tag/v0.6.0) · [源码](https://github.com/Sladewww/capbox) · [升级已有项目](升级迁移)

文档语言：[`README.md`](https://github.com/Sladewww/capbox/blob/v0.6.0/README.md) 英文 · [`README.zh-CN.md`](https://github.com/Sladewww/capbox/blob/v0.6.0/README.zh-CN.md) 中文 · [`docs/`](https://github.com/Sladewww/capbox/tree/v0.6.0/docs) 中文。本 Wiki 与中文文档对齐。

CLI 的用户可见输出支持中文和英文，由 `CAPBOX_LANG=zh|en` 控制；未设置时跟随 locale。规则见 [排障](排障) 的「语言」一节。

## MCP：Claude Code / Codex 外层沙箱

把 CapBox 放在 Claude Code / Codex 类 Agent 前面作外层 Linux 沙箱（无 Docker、无 KVM）。

日常入口：`mcp serve`，工作区 `isolated`、profile `untrusted`、网络 `none`。补丁只导出、不自动应用。真实 API key 留在宿主（`secret set`）。

1. 安装模板到业务工作区外，确认 `capbox version` → `CapBox 0.6.0`，`bwrap --version` ≥ 0.12.0，宿主 Python 3.10+。
2. 在独立项目里：`capbox init --agent --distro alpine` → `capbox doctor`，并预装/预建 guest rootfs。
3. 复制仓库 [`examples/mcpServers.capbox.json`](https://github.com/Sladewww/capbox/blob/v0.6.0/examples/mcpServers.capbox.json)，改成绝对路径；客户端只跑裸 `mcp serve`（不要默认加 `--net open` / `--workspace-mode shared`）。
4. 可选：`secret set` + `CAPBOX_NET_ALLOW` + 显式 `--net restricted`（工作区与 profile 仍用上面的日常入口）。
5. 用 `capbox_policy` / `capbox_execute` / `capbox_status` / `capbox_diff` 跑通一次。`capbox_diff` 只导出。

逐步说明见 [MCP 接入](MCP接入)。仓库文档：[docs/envkit.md §5](https://github.com/Sladewww/capbox/blob/v0.6.0/docs/envkit.md#5-外层-linux-沙箱路径claude-code--codex)。

## 从目标开始

| 我想…… | 阅读 | 得到什么 |
|---|---|---|
| 给 Agent 接 MCP | [MCP 接入](MCP接入) · [快速开始](快速开始) | Claude Code / Codex 外层沙箱入口 |
| 安装并检查宿主 | [安装与预检](安装与预检) · [快速开始](快速开始) | 依赖报告、安装计划、第一个命令 |
| 让 Agent 执行并审阅修改 | [Agent 安全运行](Agent-安全运行) · [任务与隔离](任务与隔离) | 任务 ID、日志游标、隔离副本与 diff |
| 只给 Agent 一部分源文件 | [任务与隔离](任务与隔离) | `--input` 选源、`--write-dir` 开写、宿主 `agent-inputs.json` 设上限 |
| 查任务证据、留检查点续跑 | [任务与隔离](任务与隔离) | `audit query` 按任务查、`task checkpoint` 归档后在新项目恢复 |
| 从 MCP 客户端调用 | [MCP 接入](MCP接入) | 固定工作区与策略的六个 stdio 工具 |
| 复用 Python / Node / 构建环境 | [配方](配方) · [环境包与包锁](环境包与包锁) | starter 配方、精确包锁、可校验的离线环境 |
| 运行现成的 Docker / OCI 镜像 | [Docker 与 OCI 镜像](Docker-OCI镜像) | 导入 `docker save` 归档、拉取后按摘要运行，不连 daemon |
| 更新已有项目运行时 | [升级迁移](升级迁移) | 差异检查、私有备份、自动恢复与回滚 |
| 运行数据库或 Web 服务 | [服务目录](服务) · [服务运维](服务运维) | 按软件配置身份、数据、端口与生命周期 |
| 定位失败 | [排障](排障) · [FAQ](FAQ) | 依赖、策略、状态和日志 |

## 先理解边界

| 边界 | 实际含义 |
|---|---|
| 内核与身份 | guest root 不等于宿主 root；共用内核，不提供虚拟机边界 |
| 文件 | 普通 `/workspace` 可写；`task start --isolate` 支持 Git 脏树与非 Git 目录遍历，可只开放指定写入目录，也可用 `--input` 只复制选定源路径；导出的 diff 不自动应用 |
| 网络 | 普通初始化为 compat/open；Agent 预设与 MCP 默认无网络；隔离任务固定离线，只有显式 `--net restricted --net-allow` 才在半窄范围出站；装包有明确的单次出网例外 |
| 凭据 | 真实 API key 只在宿主（`secret set`）；guest 仅见占位符；隔离任务注入需模板显式授权；见 [安全与用户](安全与用户) |
| 资源 | 额度需显式配置，执行依赖宿主委派；隔离任务用宿主 cgroup v2 额度并在启动前回读核验；预检报告不把请求值当成已经生效 |
| 生命周期 | 任务可重连，不能承诺越过外层监督器回收或宿主重启；已结束的隔离任务可存成冷检查点，但那是人工归档，不是断电续跑；Linux-only，无 nsjail / macOS |

宿主控制记录、任务参数与输出保存在工作区外的私有位置；它们仍可能含敏感内容。见 [安全与用户](安全与用户)、[工作区与文件系统](工作区与文件系统)、[资源限额](资源限额)。

## 常用入口

```sh
capbox setup check --probe --json
capbox policy show --json
capbox task list --json
capbox service list
capbox doctor
capbox doctor --agent
```

## 文档导航

[安装与预检](安装与预检) · [发行版对比](发行版对比) · [网络与端口](网络与端口) · [备份与恢复](备份与恢复) · [持续安全检查](持续安全检查) · [平台索引](平台)

应用手册：[Nginx](Nginx) · [Apache](Apache) · [SSH](SSH) · [PostgreSQL](PostgreSQL) · [MariaDB](MariaDB) · [SQL Server](SQL-Server) · [Redis](Redis) · [Memcached](Memcached) · [组合场景](组合场景)。这些案例没有在本次发布逐一重跑完整中间件生命周期，包名、身份与数据迁移仍需按环境验证。
