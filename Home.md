# CapBox · 本地 Agent 执行与项目 Linux

在独立项目中准备 Linux 环境，让本地 Agent 执行受限任务、重连日志、导出补丁，也可托管开发服务。基于 bubblewrap 与用户命名空间，共享宿主内核。

**当前手册：v0.4.0** · [下载发行版](https://github.com/Sladewww/capbox/releases/tag/v0.4.0) · [源码](https://github.com/Sladewww/capbox) · [升级已有项目](升级迁移)

## 从目标开始

| 我想…… | 阅读 | 得到什么 |
|---|---|---|
| 安装并检查宿主 | [安装与预检](安装与预检) · [快速开始](快速开始) | 依赖报告、安装计划、第一个命令 |
| 让 Agent 执行并审阅修改 | [Agent 安全运行](Agent-安全运行) · [任务与隔离](任务与隔离) | 任务 ID、日志游标、隔离副本与 diff |
| 从 MCP 客户端调用 | [MCP 接入](MCP接入) | 固定工作区与策略的六个 stdio 工具 |
| 复用 Python / Node / 构建环境 | [配方](配方) · [环境包与包锁](环境包与包锁) | starter 配方、精确包锁、可校验的离线环境 |
| 更新已有项目运行时 | [升级迁移](升级迁移) | 差异检查、私有备份、自动恢复与回滚 |
| 运行数据库或 Web 服务 | [服务目录](服务) · [服务运维](服务运维) | 按软件配置身份、数据、端口与生命周期 |
| 定位失败 | [排障](排障) · [FAQ](FAQ) | 依赖、策略、状态和日志 |

## 先理解边界

| 边界 | 实际含义 |
|---|---|
| 内核与身份 | guest root 不等于宿主 root；共用内核，不提供虚拟机边界 |
| 文件 | 普通 `/workspace` 可写；隔离任务复制受支持的 Git 工作文件与独立 rootfs，diff 不自动应用 |
| 网络 | 普通初始化为 compat/open；Agent 预设与 MCP 默认无网络；装包有明确的单次出网例外 |
| 资源 | 额度需显式配置，执行依赖宿主委派；预检报告不把请求值当成已经生效 |
| 生命周期 | 任务可重连，不能承诺越过外层监督器回收或宿主重启 |

宿主控制记录、任务参数与输出保存在工作区外的私有位置；它们仍可能含敏感内容。见 [安全与用户](安全与用户)、[工作区与文件系统](工作区与文件系统)、[资源限额](资源限额)。

## 常用入口

```sh
capbox setup check --probe --json
capbox policy show --json
capbox task list --json
capbox service list
capbox doctor
```

## 文档导航

[安装与预检](安装与预检) · [发行版对比](发行版对比) · [网络与端口](网络与端口) · [备份与恢复](备份与恢复) · [持续安全检查](持续安全检查) · [平台索引](平台)

应用手册：[Nginx](Nginx) · [Apache](Apache) · [SSH](SSH) · [PostgreSQL](PostgreSQL) · [MariaDB](MariaDB) · [SQL Server](SQL-Server) · [Redis](Redis) · [Memcached](Memcached) · [组合场景](组合场景)。这些案例没有在本次发布逐一重跑完整中间件生命周期，包名、身份与数据迁移仍需按环境验证。
