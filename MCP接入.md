# MCP 接入

[首页](Home) / 本地 Agent · [任务与隔离](任务与隔离) · [安装与预检](安装与预检)

预先初始化并装好所需工具。默认使用隔离 Git 工作副本；项目必须是受支持的 Git 仓库根目录，没有静默回退到共享模式：

```sh
capbox --root /path/to/project mcp serve
# 确认允许直接修改项目时，显式选择：
capbox --root /path/to/project mcp serve --workspace-mode shared
```

支持 mcpServers 配置的客户端可参考下面格式；具体配置位置按客户端文档。command 必须是可信模板的绝对路径：

```json
{
  "mcpServers": {
    "capbox": {
      "command": "/absolute/path/to/template/bin/capbox",
      "args": ["--root", "/absolute/path/to/project", "mcp", "serve"]
    }
  }
}
```

| 工具 | 结果 |
|---|---|
| capbox_execute | 接收 guest argv/cwd/timeout，返回 task_id |
| capbox_status | 任务状态与退出码 |
| capbox_logs | 日志文本，以及结构化 base64/字节游标 |
| capbox_cancel | 请求取消；继续查询状态确认 |
| capbox_diff | 结束后的隔离任务补丁，不自动应用 |
| capbox_policy | 固定启动策略预览 |

默认 untrusted、无网络、600 秒超时上限、每流留存 8MiB。管理员可在启动参数显式选择 strict、restricted 和最大超时（1–3600 秒）；restricted 必须先配置 NET_ALLOW。工具调用不能更换项目、提升 profile/network 或改变输出预算。cwd 只接受 /workspace 及其后代。

适配器清除上游 PROXY 配置，restricted 使用现有白名单桥；资源额度沿用宿主项目配置，需实际委派。它不暴露宿主软件安装、升级、配置修改、任意宿主文件或宿主 shell 工具。

协议为 UTF-8、逐行 JSON-RPC stdio；支持 2025-11-25 / 2025-06-18 协商。每个输入消息最多 1MiB，错误 JSON/重复键/超长消息/未知参数/策略覆盖会拒绝。stdout 仅协议消息，诊断走 stderr。大补丁需用本地 CLI 导出。请求顺序处理，执行复用原任务系统，不另起执行引擎。

MCP 连接关闭不会主动取消已经接受的任务。task_id 是 CapBox 的工具结果，不是 MCP 可选的 task-augmented 协议。日志、补丁及其中的指令始终视作不可信任务数据；使用客户端的工具审阅与取消能力。

[完整接口与协议依据](https://github.com/Sladewww/capbox/blob/v0.4.0/docs/p1-workflows.md) · [安全边界](安全与用户)
