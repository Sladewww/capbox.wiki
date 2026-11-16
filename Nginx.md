# Nginx

对照慢测 `test/slow/run-slow.sh`：配置、日志、pid 落在 `/workspace`，`capbox service` 以前台方式运行（`daemon off`）。

上级：[服务](服务) · 相关：[服务运维](服务运维) · [Apache](Apache) · [组合场景](组合场景) · [网络与端口](网络与端口) · [排障](排障)

## 安装

```sh
capbox pkg install nginx curl   # curl 供下面的 guest 侧验证用
capbox exec -- sh -c 'command -v nginx; nginx -v'
```

Alpine / Ubuntu 包名均为 `nginx`。

## 静态站点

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

慢测未强制 `USER=`；若用 `USER=www-data`，需 guest passwd 存在该用户且 idmap 允许（见 [安全与用户](安全与用户)）。

### 校验配置后重载

```sh
capbox exec -- nginx -c /workspace/svc/nginx/nginx.conf -t
capbox service stop nginx
capbox service start nginx
```

## 反向代理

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

cat > .capbox/services/gateway.env <<'ENV'
CMD='nginx -c /workspace/svc/nginx-proxy/nginx.conf -g "daemon off;"'
CWD=/
READY_TCP=127.0.0.1:18080
DEPENDS_ON=app
ENV
```

完整依赖链（Postgres + 应用 + 网关）见 [组合场景](组合场景)。

## 端口与安全

- 示例端口 **18080**，绑定 `127.0.0.1`
- `CAPBOX_NET=open` 时宿主可直连；`none` 则不通

## 清理

```sh
capbox service stop nginx 2>/dev/null || true
capbox service stop gateway 2>/dev/null || true
# rm -rf svc/nginx svc/nginx-proxy
# rm -f .capbox/services/nginx.env .capbox/services/gateway.env
```

返回：[服务](服务) · [Home](Home) · [Apache](Apache)
