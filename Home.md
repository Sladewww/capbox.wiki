# CapBox · 项目里的 Linux

在独立项目目录里获得持久化的 Linux root 环境，用来装包、运行工具和托管开发服务。基于 bubblewrap 与用户命名空间，共享宿主内核。

**当前手册：v0.3.5** · [下载发行版](https://github.com/Sladewww/capbox/releases/tag/v0.3.5) · [源码](https://github.com/Sladewww/capbox) · [升级到 0.3.5](升级迁移)

## 从你的目标开始

| 我想…… | 从这里进入 | 完成后你会得到 |
|---|---|---|
| 第一次使用 CapBox | [快速开始](快速开始) | 初始化工作区、装包、运行第一个服务 |
| 让 coding agent 执行任务 | [Agent 安全运行](Agent-安全运行) | 无网预设、明确资源限额与信任边界 |
| 升级已有项目 | [升级迁移](升级迁移) | 停服、更新项目副本、迁移旧 rootfs |
| 部署数据库或 Web 服务 | [服务目录](服务) | 按软件选择配置步骤 |
| 服务失败或网络不通 | [排障](排障) | 用状态、日志和 doctor 定位原因 |

## 先理解三个边界

| 边界 | 实际含义 | 进一步阅读 |
|---|---|---|
| 文件 | `/workspace` 是宿主项目的可写视图；guest 能修改项目代码 | [工作区与文件系统](工作区与文件系统) |
| 身份 | guest root 不等于宿主 root；与宿主共用内核 | [安全与用户](安全与用户) |
| 网络 | 普通初始化默认 `compat` + `open`，会共享宿主网络 | [网络与端口](网络与端口) |

宿主服务启动器、PID 身份和安全辅助程序从 0.3.5 起保存在工作区外的私有目录。业务数据与 rootfs 仍在项目中；服务日志使用 `capbox service logs NAME` 读取。

## 按阶段阅读

| 阶段 | 页面 |
|---|---|
| 安装与准备 | [快速开始](快速开始) · [发行版对比](发行版对比) · [配方](配方) |
| 日常配置 | [文件系统](工作区与文件系统) · [网络与端口](网络与端口) · [资源限额](资源限额) |
| 运行与维护 | [服务运维](服务运维) · [备份与恢复](备份与恢复) · [升级迁移](升级迁移) |
| 安全与诊断 | [安全与用户](安全与用户) · [Agent 安全运行](Agent-安全运行) · [持续安全检查](持续安全检查) · [FAQ](FAQ) · [排障](排障) |

## 常用操作

```sh
capbox doctor
capbox exec -- id -u
capbox service list
capbox service status NAME
capbox service logs NAME -n 50
```

`service start` 独立启动服务，无需先 `up`。跨多次调用共享整机环境时，使用 `capbox up --systemd`，再运行 `capbox exec --daemon -- CMD`。见 [服务运维](服务运维)。

## 应用手册

| Web 与连接 | 数据库 | 缓存与组合 |
|---|---|---|
| [Nginx](Nginx) · [Apache](Apache) · [SSH](SSH) | [PostgreSQL](PostgreSQL) · [MariaDB](MariaDB) · [SQL Server](SQL-Server) | [Redis](Redis) · [Memcached](Memcached) · [组合场景](组合场景) |

应用手册中的数据、身份和软件版本需要匹配你的发行版；它们不是本次安全发布逐一重跑的端到端兼容认证。初始化、网络和服务生命周期以 0.3.5 CLI 为准。
