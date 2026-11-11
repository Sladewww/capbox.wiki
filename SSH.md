# SSH（sshd）

上级：[服务](服务)

慢测使用独立 `sshd_config`、主机密钥与客户端 ed25519，并设置 **`REQUIRE_IDMAP=1`**（需要 multi UID 映射与 `setgroups`）。先 `capbox doctor`，确认 UID 映射为 **multi**。

相关：[安全与用户](安全与用户) · [服务运维](服务运维) · [网络与端口](网络与端口) · [排障](排障)

## 前置：idmap

```sh
capbox config get CAPBOX_IDMAP
capbox doctor
```

期望：UID 映射 **multi**。若为 single/blocked：

```sh
# 宿主安装 uidmap，并保证 /etc/subuid /etc/subgid 有映射范围
capbox config set CAPBOX_IDMAP auto
capbox doctor
```

`CAPBOX_IDMAP=on` 在不可用时直接失败（不假装多用户）。详见 [安全与用户](安全与用户)。

## 安装

```sh
# Ubuntu
capbox pkg install openssh-server openssh-client
# Alpine
capbox pkg install openssh openssh-server

capbox exec -- test -x /usr/sbin/sshd
```

## 准备密钥与配置

```sh
mkdir -p svc/sshd
capbox exec -- ssh-keygen -t ed25519 -N '' -f /workspace/svc/sshd/host_ed25519_key
capbox exec -- ssh-keygen -t ed25519 -N '' -f /workspace/svc/sshd/client_ed25519_key
cp -f svc/sshd/client_ed25519_key.pub svc/sshd/authorized_keys
chmod 600 svc/sshd/client_ed25519_key svc/sshd/host_ed25519_key

cat > svc/sshd/sshd_config <<'CFG'
Port 12222
ListenAddress 127.0.0.1
HostKey /workspace/svc/sshd/host_ed25519_key
PidFile /workspace/svc/sshd/sshd.pid
AuthorizedKeysFile /workspace/svc/sshd/authorized_keys
PasswordAuthentication no
KbdInteractiveAuthentication no
# UsePAM：Alpine 默认 openssh-server 是无 PAM 构建，写这一行会打
# "Unsupported option UsePAM"；装 openssh-server-pam 才有。Ubuntu 的包认这一项。
# UsePAM no
PermitRootLogin prohibit-password
StrictModes no
Subsystem sftp internal-sftp
CFG

capbox exec -- sh -c '
  mkdir -p /root/.ssh
  chmod 700 /root/.ssh
  cp /workspace/svc/sshd/authorized_keys /root/.ssh/authorized_keys
  chmod 600 /root/.ssh/authorized_keys
'
```

**不要**把私钥提交到 git；将无 `.pub` 的密钥文件加入 `.gitignore`。

## 服务定义

```sh
mkdir -p .capbox/services
cat > .capbox/services/sshd.env <<'ENV'
CMD='mkdir -p /run/sshd; /usr/sbin/sshd -D -f /workspace/svc/sshd/sshd_config -e'
CWD=/
REQUIRE_IDMAP=1
READY_TCP=127.0.0.1:12222
READY_TIMEOUT=20
RESTART=on-failure
STOP_TIMEOUT=10
ENV
```

`REQUIRE_IDMAP=1`：非 multi 时 start 失败并诊断。

## 启停与验证

```sh
capbox service start sshd
capbox service status sshd

ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -i svc/sshd/client_ed25519_key -p 12222 root@127.0.0.1 'echo CapBoxSSH_OK'

capbox exec -- ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -i /workspace/svc/sshd/client_ed25519_key -p 12222 root@127.0.0.1 'echo CapBoxSSH_OK'

capbox service logs sshd -n 50
capbox service stop sshd
```

期望：输出 `CapBoxSSH_OK`。

## 安全说明

- 仅 `127.0.0.1:12222`；密码登录关闭
- 开发用 `StrictModes no`；收紧时修正目录/密钥权限
- single-UID 不要指望完整 sshd 用户切换
- 可配合 `CAPBOX_FS_HIDE=.ssh` 降低其它服务看见密钥目录的风险

## 清理

```sh
capbox service stop sshd
# rm -rf svc/sshd
# rm -f .capbox/services/sshd.env
```

返回：[服务](服务) · [Home](Home) · [安全与用户](安全与用户) · [排障](排障)
