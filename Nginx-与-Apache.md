# Nginx 与 Apache

对照慢测 `test/slow/run-slow.sh`：配置、日志、pid 落在 `/workspace`，`capbox service` 前台运行（`daemon off` / `FOREGROUND`）。

相关：[服务运维](服务运维) · [组合场景](组合场景) · [网络与端口](网络与端口) · [排障](排障)

## 安装

| | Alpine | Ubuntu |
|--|--------|--------|
| Nginx | `capbox pkg install nginx` | 同左 |
| Apache | `capbox pkg install apache2`（或 `httpd`） | `capbox pkg install apache2` |

```sh
capbox pkg install nginx
capbox exec -- sh -c 'command -v nginx; nginx -v'
capbox pkg install apache2
capbox exec -- sh -c 'command -v apache2 || command -v httpd; apache2 -v 2>/dev/null || httpd -v 2>/dev/null | head'
```

---

## Nginx：静态站点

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
    server_name localhost;
    location / {
      root /workspace/svc/nginx/www;
      index index.html;
    }
  }
}
NG

mkdir -p .capbox/services
cat > .capbox/services/nginx.env <<'ENV'
CMD='nginx -c /workspace/svc/nginx/nginx.conf -g "daemon off;"'
CWD=/
READY_TCP=127.0.0.1:18080
READY_HTTP=http://127.0.0.1:18080/
READY_TIMEOUT=20
RESTART=on-failure
STOP_TIMEOUT=10
ENV

capbox service start nginx
capbox service status nginx
curl -fsS http://127.0.0.1:18080/
# 期望：Nginx inside CapBox
capbox exec -- curl -fsS http://127.0.0.1:18080/
capbox service logs nginx -n 30
```

慢测未强制 `USER=`；若用 `USER=www-data`，需 guest passwd 存在该用户且 idmap 允许。

### 校验配置后重载

```sh
capbox exec -- nginx -c /workspace/svc/nginx/nginx.conf -t
capbox service stop nginx
capbox service start nginx
```

## Nginx：反向代理

```sh
mkdir -p svc/nginx-proxy/logs svc/nginx-proxy/body
# 假设后端已在 127.0.0.1:18090（见组合场景）
cat > svc/nginx-proxy/nginx.conf <<'NG'
worker_processes 1;
error_log /workspace/svc/nginx-proxy/logs/error.log;
pid /workspace/svc/nginx-proxy/nginx.pid;
events { worker_connections 64; }
http {
  access_log /workspace/svc/nginx-proxy/logs/access.log;
  client_body_temp_path /workspace/svc/nginx-proxy/body;
  server {
    listen 127.0.0.1:18080;
    location /api/ {
      proxy_pass http://127.0.0.1:18090;
      proxy_http_version 1.1;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
    location /health {
      proxy_pass http://127.0.0.1:18090/health;
    }
  }
}
NG
```

完整依赖链见 [组合场景](组合场景)。

---

## Apache：独立 DocumentRoot / vhost

Ubuntu 慢测用独立 `httpd.conf`，模块链到系统目录：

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

Alpine：二进制多为 `httpd`，模块路径不同；用 `httpd -V` 核对后改 `LoadModule` 与 `CMD`。

### 多站点

增加第二个 `Listen` + `<VirtualHost 127.0.0.1:PORT>`，或第二个 service。DocumentRoot 保持在 `/workspace/...`。

## 端口与安全

- Nginx `18080`，Apache `18081`，均 `127.0.0.1`
- `CAPBOX_NET=open` 时宿主可直连；`none` 则不通

## 清理

```sh
capbox service stop nginx 2>/dev/null || true
capbox service stop apache 2>/dev/null || true
# rm -rf svc/nginx svc/apache2 svc/nginx-proxy
# rm -f .capbox/services/nginx.env .capbox/services/apache.env
```

返回：[Home](Home) · [组合场景](组合场景) · [服务运维](服务运维)
