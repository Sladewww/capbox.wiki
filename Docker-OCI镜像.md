# Docker 与 OCI 镜像

[首页](Home) / 配置与运维 · 相关：[工作区与文件系统](工作区与文件系统) · [资源限额](资源限额) · [排障](排障)

`capbox image docker` 把本机已有的 Docker / OCI 镜像展开成目录，再用同一个 bubblewrap 启动器运行。它不连接 Docker daemon，也不读 `docker.sock`。`pull` 只是调用宿主已有的 `skopeo` 或 `crane`。

## 三种输入

| 输入 | 来源 |
|---|---|
| docker-archive | `docker save` / `podman save` 产出的 `.tar`、`.tar.gz`、`.tar.zst` |
| OCI layout | 含 `oci-layout`、`index.json`、`blobs/` 的目录 |
| OCI archive | 上述 layout 打成的 tar |

```sh
capbox image docker inspect alpine.tar
capbox image docker import alpine.tar --name alpine
capbox exec --image alpine -- cat /etc/os-release
capbox image docker run alpine.tar -- uname -a
```

`import` 落到 `.capbox/images/docker/<name>/rootfs`，旁边写 `meta.json`。它不改 `DISTRO`，也不替换 `os/alpine` 或 `os/ubuntu`；同名已存在时要 `--force`。`image docker run` 的参数是文件且同名镜像尚未导入时，会先导入再启动；已导入则复用，除非显式传 `--force`。外层解压限 8GiB。

## 从 registry 拉取

`pull` 不实现仓库协议，也不连 daemon。宿主 PATH 上有 `skopeo` 就用它，否则用 `crane`；两个都没有则失败。标签先解析成 `sha256`，再按该摘要复制到临时 OCI layout，复制结果的摘要必须与解析值一致。

```sh
capbox image docker pull alpine:3.20 --name alpine
capbox image docker pull ghcr.io/org/app@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

默认白名单是 `docker.io`、`ghcr.io`、`quay.io`、`public.ecr.aws`、`registry.k8s.io`。`CAPBOX_OCI_REGISTRIES` 用逗号**替换**整个白名单（不是追加）：一旦设了非空值，默认的 `docker.io`/`ghcr.io`/`quay.io` 等全部失效，要保留必须显式写出，如 `docker.io,ghcr.io,example.com`；`*` 关闭白名单。短名按 Docker Hub 规则补全（`alpine` → `docker.io/library/alpine`）。登录态用 `skopeo` / `crane` 自己的配置，CapBox 不读 `~/.docker`。拉取走宿主网络；`CAPBOX_PROXY` 仅在尚未设置 `https_proxy` 时传给这两个命令。临时 layout 超过 8GiB 会拒绝。

## 平台与层

多平台镜像默认选宿主架构（`linux/amd64` 或 `linux/arm64`）。`inspect` / `import` / `run` 可用 `--platform linux/arm64`、`--index N` 或 `--tag REF` 指定；**`pull` 只接受 `--platform`**。非 Linux 镜像直接拒绝。

层按顺序应用，包括 OCI whiteout（`.wh.<name>` 删除下层文件，`.wh..wh..opq` 清空目录）。绝对路径、`..`、以及会走出 rootfs 的符号链接都会拒绝。层里的设备节点与 fifo 不在宿主上创建，`/dev` 仍由 bwrap 提供。导入时不做数字属主映射，文件属主是执行导入的用户；没有多 UID 映射时，这与现有 rootfs 的单 UID 边界一致。

## run 与 exec --image

`image docker run` 把镜像的 `Entrypoint`、`Cmd`、`User`、`WorkingDir`、`Env` 当数据用：argv 直接交给 bwrap，`Env` 只变成 `--setenv`，不写进宿主 shell，也不 source。`--` 后面的参数替换 `Cmd`，保留 `Entrypoint`。

```sh
capbox image docker run alpine --entrypoint /bin/sh -- -c 'echo "$IMAGE_ENV"'
capbox image docker run alpine.tar --cwd /tmp -- uname -a
```

`exec --image NAME` 只更换这一次的 rootfs，命令仍是你写的那条，并且要求镜像里有 `/bin/sh`。它不能和 `--daemon` 一起用，也不套用 OCI 配置。

```sh
capbox exec --image alpine --profile untrusted -- sh -c 'id; cat /etc/os-release'
```

写入落点要说清：`exec --image` 的改动**直接落在 `.capbox/images/docker/<name>/rootfs`**，不是一次性的上层副本。命令结束后改动仍保留，下次 `exec --image` 还在。要还原镜像就重新 `image docker import --force`。

RPM 系的镜像里跑包操作被打断（超时、进程被杀、两个操作挨太近）会留下未完成事务，之后报 `rpmdb: BDB0113` 或 `cannot open Packages database`。同一份 rootfs 上一次只跑一个包操作；已经坏了就在 guest 内按顺序修：

```sh
capbox exec --image NAME -- sh -c 'rm -f /var/lib/rpm/__db* && rpm --rebuilddb && yum-complete-transaction --cleanup-only'
```

`yum check` 报同一个包多版本并存时再跑 `package-cleanup --cleandupes`（来自 `yum-utils`）。`centos:7` 官方镜像自带一条构建期未完成的卸载事务（`yum history` 里标记为 `E<`），先跑上面三步再装包。

## 限制

- 需要宿主 Python 3.10+；`pull` 还需要 `skopeo` 或 `crane`。`.tar.zst` 与 zstd 层需要宿主有 `zstd`。
- 不可信镜像加 `--profile untrusted` 或 `--profile strict`。`compat` 仍是全 capability、无 seccomp。
- `image docker rm` 与 `--force` 重导入会先 `chmod -R u+w` 再删，只读目录（如 `0555` 的 `/usr/lib64`）也能删掉。
- 镜像落 `.capbox/images/docker/<name>/`，和 `os/<distro>/` 是两套目录。`clean --all` 只清 rootfs 与缓存，不动镜像；rootfs 侧的 `image import --force` 与切 `CAPBOX_DISTRO` 也不影响它。要回收空间得显式 `image docker rm`。
- 拉取走宿主网络，登录态用 `skopeo` / `crane` 自己的配置。CapBox 不读 `~/.docker`，也不替你传凭据。临时 layout 与层解压各有 8GiB 上限，超出直接拒绝。

## 退出码与两处易混行为

| 情况 | 行为 |
|---|---|
| `exec --image` 的镜像没有 `/bin/sh` | 报错，退出 **4** |
| 同名镜像已存在且未加 `--force` | 拒绝导入，退出非 0 |
| registry 不在白名单 | 拒绝拉取 |
| 镜像 `os` 不是 linux | 拒绝导入 |

`exec --image` 与 `image docker run` 对 OCI 配置的处理不同，别当成等价：

- `run` 套用镜像的 `Entrypoint` / `Cmd` / `User` / `WorkingDir` / `Env`。
- `exec --image` 只换这一次的 rootfs，**不套用** OCI 的 `Env` 与 `Entrypoint`，命令就是你写的那条；安全档沿用项目当前配置，除非你显式传 `--profile`。

实测（镜像带 `IMAGE_ENV=hello-from-image`）：`image docker run ... --entrypoint /bin/sh -- -c 'echo $IMAGE_ENV'` 打印 `hello-from-image`；同样内容走 `exec --image` 则是空值。

返回：[Home](Home) · [资源限额](资源限额) · [排障](排障)
