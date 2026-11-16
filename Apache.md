# Apache

对照慢测 `test/slow/run-slow.sh`：独立 `httpd.conf`，DocumentRoot / 日志 / pid 在 `/workspace`，`capbox service` 以前台方式运行（`-DFOREGROUND`）。

上级：[服务](服务) · 相关：[Nginx](Nginx) · [服务运维](服务运维) · [网络与端口](网络与端口) · [排障](排障)

## 安装

| | Alpine | Ubuntu |
|--|--------|--------|
| 包 | `apache2`（二进制叫 `/usr/sbin/httpd`，没有名为 `httpd` 的包） | `apache2` |

```sh
capbox pkg install apache2
capbox exec -- sh -c 'command -v apache2 || command -v httpd; apache2 -v 2>/dev/null || httpd -v 2>/dev/null | head'
```

## DocumentRoot / vhost（Ubuntu 慢测形态）

```sh
mkdir -p svc/apache2/logs
printf 'Apache inside CapBox\n' > svc/apache2/index.html
ln -sfn "$(pwd)/.capbox/os/ubuntu/usr/lib/apache2/modules" svc/apache2/modules

cat > svc/apache2/httpd.conf <<'AP'
ServerRoot /workspace/svc/apache2
Listen 127.0.0.1:18081
PidFile /workspace/svc/apache2/httpd.pid
ServerName localhost
ErrorLog /workspace/svc/apache2/logs/error.log
LogLevel warn
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule dir_module modules/mod_dir.so
LoadModule mime_module modules/mod_mime.so
TypesConfig /etc/mime.types
DocumentRoot /workspace/svc/apache2
DirectoryIndex index.html
<Directory /workspace/svc/apache2>
  Require all granted
</Directory>
AP

mkdir -p .capbox/services
cat > .capbox/services/apache.env <<'ENV'
CMD='apache2 -f /workspace/svc/apache2/httpd.conf -DFOREGROUND'
CWD=/
READY_TCP=127.0.0.1:18081
READY_TIMEOUT=20
ENV

capbox service start apache
code=$(curl -fsS -o /tmp/apache-out -w '%{http_code}' http://127.0.0.1:18081/ || true)
echo "HTTP $code"
cat /tmp/apache-out
capbox service logs apache -n 30
```

期望：`HTTP 200`，正文含 `Apache inside CapBox`。

Alpine：二进制多为 `httpd`，模块路径不同；用 `httpd -V` / `apachectl -V` 核对后改 `LoadModule` 与 `CMD`。

### 多站点

增加第二个 `Listen` + `<VirtualHost 127.0.0.1:PORT>`，或第二个 `capbox service`。DocumentRoot 保持在 `/workspace/...`。

## 端口与安全

- 示例端口 **18081**，绑定 `127.0.0.1`
- `CAPBOX_NET=open` 时宿主可直连

## 清理

```sh
capbox service stop apache 2>/dev/null || true
# rm -rf svc/apache2
# rm -f .capbox/services/apache.env
```

返回：[服务](服务) · [Home](Home) · [Nginx](Nginx)
