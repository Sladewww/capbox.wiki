# FAQ

相关：[排障](排障) · [快速开始](快速开始) · [服务运维](服务运维)

## 和 Docker 什么关系？

CapBox 用 `bwrap` + user namespace，状态是工作区里的普通目录（`.capbox/os/...`），不是 Docker daemon / 镜像仓库工作流。没有 `docker run` 兼容层。

但要跑现成镜像时不必自己转换：`capbox image docker import|pull` 把 `docker save` 归档或 OCI layout 展开到 `.capbox/images/docker/<name>/`，`image docker run` 或 `exec --image` 用同一个 bwrap 启动器运行。全程不连 `docker.sock`，`pull` 只借用宿主的 `skopeo` / `crane`。见 [Docker 与 OCI 镜像](Docker-OCI镜像)。

## 界面为什么是英文，怎么切中文？

设 `CAPBOX_LANG=zh`，或写进项目配置：`capbox config set CAPBOX_LANG zh`。优先级是进程环境 > `config.env` > locale。注意显式值和 locale 兜底规则不同：`CAPBOX_LANG=zh_TW` 这类不支持的显式值会报错退出 2，而 `LANG=zh_TW`、`LANG=C` 只是静默回落到英文。日志类输出固定英文，`--json` 的键名与枚举也始终英文。见 [排障](排障) 的「语言」一节。

## 必须先 `capbox up` 才能跑服务吗？

**不必。** `capbox service start` 使用独立 bwrap。`up` 用于需要跨多次 `exec --daemon` 共享的常驻整机。

## 为什么 `exec --daemon` 返回 3？

守护容器未运行。用后台任务起 `capbox up`，或改用 `service`。

## 宿主 `curl 127.0.0.1:端口` 失败？

1. `capbox config get CAPBOX_NET` 是否为 `none`
2. 服务是否监听 `127.0.0.1`（或你连的地址）
3. `capbox service status/logs`
4. `ss -lntu | head`

见 [网络与端口](网络与端口)。

## 可以 `nohup` 在一次性 `exec` 里起守护吗？

**不能指望。** 在 DSH/带 `--die-with-parent` 的调用里，调用结束会杀整棵进程树。用 `capbox service` 或后台托管的 `capbox up`。

## Alpine 能装 SQL Server 吗？

**不能**按官方 `mssql-server` 路径安装。用 Ubuntu：见 [SQL-Server](SQL-Server) · [发行版对比](发行版对比)。

## 密码写哪？

不要写进 Wiki、git、聊天。宿主环境默认不会传入 guest。需要给服务提供秘密时应明确控制可见范围；工作区中的 `.secrets/` 即使是 `0600` 且被 Git 忽略，也仍可能被 guest 读取。见 [安全与用户](安全与用户)。

## `chown Invalid argument`？

常见于 single-UID。看 `capbox doctor` 的 idmap。`auto` 能 multi 就用 multi，否则诚实回退 single。`on` 在映射不可用时直接失败，不会假装多用户。multi 时 apt postinst 更可能成功。

## 如何看是否真的限额成功？

`capbox metrics` / `doctor`。无 cgroup 时 `warn` 可能只用近似 `prlimit`；`DISK_MAX` 不可用会标 `unavailable`。配额盘在 guest `/var/lib/capbox-data`，镜像在 `.capbox/state/disk/`，不会改 rootfs 挂载。见 [资源限额](资源限额)。

## 更新 PATH 后为什么还是旧版？

已有项目有自己的 `.capbox/bin`、`.capbox/lib`，只更新模板不够。先用旧 CLI 停任务和服务，再用新模板的 upgrade check/apply 更新每个项目；见 [升级迁移](升级迁移)。

## 如何完全重置？

```sh
capbox service list
# 逐个 stop
capbox down 2>/dev/null || true
capbox clean --all
capbox init --distro alpine
```

业务数据在 `/workspace` 下的目录不会被 `clean --all` 自动删掉（只删当前 distro rootfs/缓存相关）；删数据请显式 `rm`。


## 怎么给 Claude Code / Codex 接 CapBox？

见 [MCP 接入](MCP接入)：裸 `mcp serve`，复制 `examples/mcpServers.capbox.json`。仓库文档：[envkit.md §5](https://github.com/Sladewww/capbox/blob/v0.5.2/docs/envkit.md#5-外层-linux-沙箱路径claude-code--codex)。

## isolate 是否必须是 Git 仓库？

**不必。** Git 根复制已跟踪 + 允许的 untracked；非 Git 目录按 CapBox 排除规则遍历普通文件。`task diff` / `capbox_diff` 只导出、不自动应用。见 [任务与隔离](任务与隔离)。

## 任务跑完了，宿主重启后还能继续吗？

不能直接续跑。任务进程属于宿主上的监督器，宿主重启或运行时清理之后就没了。能留的是证据和归档：`capbox audit query --task-id ID` 从项目审计流查已记录的策略、终态和退出码；`capbox task checkpoint` 把已结束的隔离任务工作树、合并后的 rootfs 与策略存成目录，在新项目用 `task restore` 起一个新任务接着做。归档是一次性人工动作，不是内存检查点；恢复要求同架构，新项目由本地 CLI 重建。

## `task diff` 会不会把密钥导出去？

默认只导出补丁，不外发任何东西；补丁要不要给别人看由你决定。想先把关就加 `--scan-secrets`：只扫新增行里的 GitHub token 与常见私钥起始标记，命中时退出 3 且不给补丁。它能减少误发，但不是完整的秘密识别——上下文行、删除行和别的密钥格式都不在范围内。

返回：[Home](Home) · [排障](排障)
