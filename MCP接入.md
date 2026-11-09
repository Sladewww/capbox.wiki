# MCP 接入

[首页](Home) / 本地 Agent · [任务与隔离](任务与隔离) · [安装与预检](安装与预检) · [Agent 安全运行](Agent-安全运行)

## 五分钟路径：Claude Code / Codex 外层 Linux 沙箱

面向「让 Agent 在 Linux guest 里跑命令、补丁先审再合」的可克隆入口。权威英文步骤见仓库 [docs/envkit.md](https://github.com/Sladewww/capbox/blob/v0.4.2/docs/envkit.md#5-five-minute-path-capbox-as-an-outer-linux-sandbox-claude-code--codex)。

**信任底线（日常路径不要放宽）**

- 工作区 **isolated**（与 CLI `--isolate` 相同规则：Git 脏树 / 非 Git 遍历 / overlay 合并）
- profile **untrusted**
- 网络 **none**（不要把 `open` 当默认建议）
- 工具不能抬高策略或改 root
- 真实 API key 只在宿主（`secret set`）；guest 只见占位符

**步骤（约 5 分钟）**

1. 模板装在业务工作区外并加入 `PATH`；确认 `capbox version`（`CapBox 0.4.2`）、`bwrap --version` ≥ 0.12.0；MCP 需要宿主 Python 3.10+。
2. 独立项目：`capbox init --agent --distro alpine` → `capbox doctor`；再预建 rootfs（recipe / 已知 Alpine rootfs），否则 `execute` 无 guest 可跑。
3. 复制 [`examples/mcpServers.capbox.json`](https://github.com/Sladewww/capbox/blob/v0.4.2/examples/mcpServers.capbox.json)，替换两个绝对路径；Claude Code / Codex / 其它 stdio MCP 客户端指向它。裸 `mcp serve` 即可——**不要**为日常路径加 `--net open` 或 `--workspace-mode shared`。
4. 可选宿主密钥（仅当 Agent 必须打 allowlist HTTPS API）：

```sh
printf '%s' "$PROVIDER_API_KEY" | capbox --root /path/to/project secret set provider --value-stdin
capbox --root /path/to/project config set CAPBOX_NET_ALLOW api.example.com
# 客户端 args：mcp serve --net restricted（仍 isolated + untrusted）
```

也可参考 [`examples/mcpServers.capbox.restricted.json`](https://github.com/Sladewww/capbox/blob/v0.4.2/examples/mcpServers.capbox.restricted.json)。

5. 在客户端跑通：`capbox_policy` → `capbox_execute` → `capbox_status` / `capbox_logs`；需要时 `capbox_cancel`；`capbox_diff` 只导出补丁、**永不自动应用**。
6. 日常循环到此为止。加宽网络或 shared 工作区是显式 opt-in；nsjail / macOS / 托管运行时不在范围。

## 日常启动

预先初始化并装好所需工具。裸 `mcp serve` 即日常入口——默认 **isolated / untrusted / none**。isolated 与 CLI `--isolate` 对齐：支持 Git 仓库与**非 Git** 目录；**不会**静默回退 shared：

```sh
capbox --root /path/to/project mcp serve
# 仅在确认允许直接改项目时显式加宽（不要当日常默认）：
capbox --root /path/to/project mcp serve --workspace-mode shared
capbox --root /path/to/project mcp serve --net restricted
```

支持 `mcpServers` 的客户端示例（command 必须是可信模板绝对路径）：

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
| capbox_diff | 结束后的隔离任务补丁，**不自动应用** |
| capbox_policy | 固定启动策略预览 |

默认 untrusted、无网络、600 秒超时上限、每流留存 8MiB。管理员可在启动参数显式选择 strict、restricted 和最大超时（1–3600 秒）；restricted 必须先配置 `NET_ALLOW`。工具调用不能更换项目、提升 profile/network 或改变输出预算。cwd 只接受 `/workspace` 及其后代。

适配器清除上游 PROXY 配置，restricted 使用现有白名单桥；资源额度沿用宿主项目配置。不暴露宿主软件安装、升级、配置修改、任意宿主文件或宿主 shell。

协议为 UTF-8、逐行 JSON-RPC stdio；支持 2025-11-25 / 2025-06-18 协商。每个输入消息最多 1MiB。stdout 仅协议消息，诊断走 stderr。大补丁用本地 CLI 导出。请求顺序处理，复用原任务系统。

MCP 连接关闭不会主动取消已接受任务。task_id 是 CapBox 工具结果，不是 MCP 可选 task-augmented 协议。日志、补丁及其中指令始终视作不可信任务数据。

[完整接口](https://github.com/Sladewww/capbox/blob/v0.4.2/docs/envkit.md) · [凭据代理](https://github.com/Sladewww/capbox/blob/v0.4.2/docs/credentials.md) · [安全边界](安全与用户)
