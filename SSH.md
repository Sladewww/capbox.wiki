# SSH（sshd）

慢测使用独立 `sshd_config`、主机密钥与客户端 ed25519 密钥，并设置 **`REQUIRE_IDMAP=1`**（需要 multi UID 映射与 `setgroups`）。先跑 `capbox doctor`，确认 UID 映射为 **multi**。

## 安装

```sh
# Ubuntu
capbox pkg install openssh-server openssh-client

# Alpine
capbox pkg install openssh openssh-server
```

```sh
capbox exec -- test -x /usr/sbin/sshd
capbox doctor   # UID 映射应为 multi
```

## 准备密钥与配置

```sh
mkdir -p svc/sshd
# 主机密钥（仅本机开发）
capbox exec -- ssh-keygen -t ed25519 -N '' -f /workspace/svc/sshd/host_ed25519_key
# 客户端密钥
capbox exec -- ssh-keygen -t ed25519 -N '' -f /workspace/svc/sshd/client_ed25519_key
cp -f svc/sshd/client_ed25519_key.pub svc/sshd/authorized_keys

cat > svc/sshd/sshd_config <<'CFG'
Port 12222
ListenAddress 127.0.0.1
HostKey /workspace/svc/sshd/host_ed25519_key
PidFile /workspace/svc/sshd/sshd.pid
AuthorizedKeysFile /workspace/svc/sshd/authorized_keys
PasswordAuthentication no
KbdInteractiveAuthentication no
UsePAM no
PermitRootLogin prohibit-password
StrictModes no
Subsystem sftp internal-sftp
CFG

# 授权文件也放到 root 的默认位置（双保险；配置已指向工作区 authorized_keys）
capbox exec -- sh -c '
  mkdir -p /root/.ssh
  chmod 700 /root/.ssh
  cp /workspace/svc/sshd/authorized_keys /root/.ssh/authorized_keys
  chmod 600 /root/.ssh/authorized_keys
'
```

**不要**把私钥提交到 git；将 `svc/sshd/*_key`（无 `.pub`）加入 `.gitignore`。

## 服务定义

```sh
mkdir -p .capbox/services
cat > .capbox/services/sshd.env <<'ENV'
CMD='mkdir -p /run/sshd; /usr/sbin/sshd -D -f /workspace/svc/sshd/sshd_config -e'
CWD=/
REQUIRE_IDMAP=1
READY_TCP=127.0.0.1:12222
READY_TIMEOUT=20
ENV
```

`REQUIRE_IDMAP=1`：若当前不是 multi，`service start` 会失败并给出诊断（见 `capbox service` / doctor）。

## 启停与验证

```sh
capbox service start sshd
capbox service status sshd

# 宿主侧（若已装 openssh 客户端）
ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -i svc/sshd/client_ed25519_key -p 12222 root@127.0.0.1 'echo CapBoxSSH_OK'

# 或容器内自测
capbox exec -- ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -i /workspace/svc/sshd/client_ed25519_key -p 12222 root@127.0.0.1 'echo CapBoxSSH_OK'

capbox service logs sshd -n 50
capbox service stop sshd
```

## 安全说明

- 仅 `127.0.0.1:12222`；密码登录关闭。
- 开发用 `StrictModes no`；收紧时需正确目录权限与宿主密钥权限。
- single-UID 回退下不要指望完整 `sshd` 用户切换；先解决 idmap。

## 清理

```sh
capbox service stop sshd
# rm -rf svc/sshd
# rm -f .capbox/services/sshd.env
```

返回：[Home](Home) · [排障](排障)
