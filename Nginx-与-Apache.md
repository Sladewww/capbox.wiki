# Nginx 与 Apache

对照仓库慢测 `test/slow/run-slow.sh`：自定义配置、日志与 pid 落在 `/workspace`，用 `capbox service` 前台运行（`daemon off` / `FOREGROUND`）。

## 安装

| | Alpine | Ubuntu |
|--|--------|--------|
| Nginx | `capbox pkg install nginx` | `capbox pkg install nginx` |
| Apache | `capbox pkg install apache2` | `capbox pkg install apache2` |

```sh
capbox exec -- sh -c 'command -v nginx; command -v apache2 || command -v httpd'
```

---

## Nginx

### 配置与站点

```sh
mkdir -p svc/nginx/logs svc/nginx/body svc/nginx/www
printf 'Nginx inside CapBox\n' > svc/nginx/www/index.html

cat > svc/nginx/nginx.conf <<'NG'
worker_processes 1;
error_log /workspace/svc/nginx/logs/error.log;
pid /workspace/svc/nginx/nginx.pid;
events { worker_connections 64; }
http {
  access_log /workspace/svc/nginx/logs/access.log;
  client_body_temp_path /workspace/svc/nginx/body;
  server {
    listen 127.0.0.1:18080;
    location / {
      root /workspace/svc/nginx/www;
      index index.html;
      # 或直接：default_type text/plain; return 200 'Nginx inside CapBox\n';
    }
  }
}
NG
```

### 服务定义

```sh
mkdir -p .capbox/services
cat > .capbox/services/nginx.env <<'ENV'
CMD='nginx -c /workspace/svc/nginx/nginx.conf -g "daemon off;"'
CWD=/
READY_TCP=127.0.0.1:18080
READY_TIMEOUT=20
ENV
```

慢测里 Alpine/Ubuntu 用户未强制 `USER=`；若要用 `www-data`，需 guest passwd 中存在该用户，且 idmap 可用。

### 启停与验证

```sh
capbox service start nginx
capbox service status nginx
curl -fsS http://127.0.0.1:18080/
# 期望包含 Nginx inside CapBox
capbox service logs nginx -n 30
capbox service stop nginx
```

持久化：`svc/nginx/`（配置、www、logs、pid）+ `.capbox/run/services/nginx/`。

---

## Apache httpd

Ubuntu 慢测使用独立 `httpd.conf`，`ServerRoot` 与 `DocumentRoot` 指向工作区，并链接 modules：

```sh
mkdir -p svc/apache2/logs
printf 'Apache inside CapBox\n' > svc/apache2/index.html

# modules：指向 rootfs 内系统模块（Ubuntu）
# 宿主路径示例（按你的工作区根调整）：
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
```

Alpine 上二进制多为 `httpd`，模块路径不同；可用 `capbox exec -- apachectl -V` / `httpd -V` 核对后改 `LoadModule`。

```sh
cat > .capbox/services/apache.env <<'ENV'
CMD='apache2 -f /workspace/svc/apache2/httpd.conf -DFOREGROUND'
CWD=/
READY_TCP=127.0.0.1:18081
READY_TIMEOUT=20
ENV

capbox service start apache
curl -fsS -o /tmp/apache-out -w '%{http_code}\n' http://127.0.0.1:18081/
capbox service logs apache -n 30
capbox service stop apache
```

## 端口与安全

- 示例端口：Nginx `18080`，Apache `18081`，均 `127.0.0.1`。
- `CAPBOX_NET=open` 时宿主可直连；`none` 则不通。

## 清理

```sh
capbox service stop nginx 2>/dev/null || true
capbox service stop apache 2>/dev/null || true
# rm -rf svc/nginx svc/apache2
# rm -f .capbox/services/nginx.env .capbox/services/apache.env
```

返回：[Home](Home) · [组合场景](组合场景)
