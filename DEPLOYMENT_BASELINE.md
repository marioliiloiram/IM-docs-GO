# 部署基线文档

> 版本：1.2
> 更新日期：2026-03-21
> 关联任务：W15-BE、W16-FE、W17-ARCH

---

## 1. 端口矩阵

### 1.1 后端服务端口

| 环境 | 数据平面（Web API + WS） | 控制平面（Admin API） | 说明 |
|------|--------------------------|------------------------|------|
| 开发 | `0.0.0.0:8080` | `0.0.0.0:9090` | 双端口模式 |
| 预发 | `0.0.0.0:8080` | `0.0.0.0:9090` | 双端口模式 |
| 生产 | `0.0.0.0:8080` | `0.0.0.0:9090` | 双端口模式 |

> **单端口模式**：设置 `admin_port: 0` 可回退到单端口模式（所有路由走 8080）

### 1.2 前端服务端口

| 环境 | Web 前端 | Admin 前端 | 说明 |
|------|----------|------------|------|
| 开发 | `localhost:3000` | `localhost:3001` | Vite 开发服务器 |
| 预发 | `:80` (Nginx) | `:80` (Nginx) | 不同域名区分 |
| 生产 | `:443` (Nginx) | `:443` (Nginx) | HTTPS + 不同域名 |

### 1.3 前端代理配置（开发环境）

| 前端 | 代理目标 | 端口 | 说明 |
|------|----------|------|------|
| Web | Web API (数据平面) | 8080 | 禁止代理到 9090 |
| Admin | Admin API (控制平面) | 9090 | 禁止代理到 8080 |

> **重要**：前端代理配置错误会导致 API 404 错误
> - Web 前端只能访问数据平面路由（8080）
> - Admin 前端只能访问控制平面路由（9090）

### 1.4 网关/Nginx 端口映射（生产环境示例）

```
┌─────────────────────────────────────────────────────────────────┐
│                         外部访问层                               │
├─────────────────────────────────────────────────────────────────┤
│  web.rrylm.cn:443    ──────────►  Nginx Web Upstream            │
│                                     └── /*        → Web 静态资源 │
├─────────────────────────────────────────────────────────────────┤
│  api.rrylm.cn:443    ──────────►  Nginx API Upstream            │
│                                     ├── /api/v1/* → :8080       │
│                                     └── /ws       → :8080 (WS)  │
├─────────────────────────────────────────────────────────────────┤
│  admin.rrylm.cn:443  ────────►  Nginx Admin Upstream            │
│                                     ├── /api/*    → :9090       │
│                                     └── /*        → Admin 静态资源│
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. CORS 配置

### 2.1 配置项说明

```yaml
cors:
  allowed_origins:
    - http://localhost:3000      # Web 开发
    - http://localhost:3001      # Admin 开发
  allow_credentials: true
```

### 2.2 环境配置示例

**开发环境**（反射模式，允许所有来源）：
```yaml
cors:
  allowed_origins: []  # 空数组 = 反射模式
  allow_credentials: true
```

**预发/生产环境**（白名单模式）：
```yaml
cors:
  allowed_origins:
    - https://web.rrylm.cn
    - https://admin.rrylm.cn
  allow_credentials: true
```

### 2.3 安全要点

- 生产环境 **必须** 配置白名单，禁止反射模式
- Web Origin 与 Admin Origin 必须分离
- 非白名单来源请求返回 403 Forbidden

---

## 3. 配置文件参考

### 3.1 config.yaml 完整端口配置

```yaml
server:
  host: 0.0.0.0
  port: 8080           # 数据平面端口
  mode: release        # debug/release/test
  admin_host: 0.0.0.0  # 控制平面监听地址
  admin_port: 9090     # 控制平面端口（0 = 禁用，走单端口模式）

cors:
  allowed_origins:
    - https://web.rrylm.cn
    - https://admin.rrylm.cn
  allow_credentials: true
```

### 3.2 环境变量覆盖

支持通过环境变量覆盖配置（viper.AutomaticEnv）：

```bash
export SERVER_PORT=8080
export SERVER_ADMIN_PORT=9090
```

---

## 4. 回滚策略

### 4.1 端口分离回滚

如需回滚到单端口模式：

1. 修改 `config.yaml`：
   ```yaml
   server:
     admin_port: 0  # 禁用独立端口
   ```

2. 重启服务，所有路由将走 8080 端口

3. 更新 Nginx 配置，将 Admin 流量也转发到 8080

### 4.2 CORS 回滚

如需临时放开 CORS 限制（紧急排障）：

1. 清空 `allowed_origins`：
   ```yaml
   cors:
     allowed_origins: []
   ```

2. 重启服务，将使用反射模式

> ⚠️ **警告**：生产环境使用反射模式存在安全风险，仅用于紧急排障

### 4.3 服务健康检查

```bash
# 数据平面健康检查
curl http://localhost:8080/health
# 返回: {"plane":"data","status":"ok"}

# 控制平面健康检查
curl http://localhost:9090/health
# 返回: {"plane":"control","status":"ok"}

# 单端口模式健康检查
curl http://localhost:8080/health
# 返回: {"status":"ok"}
```

---

## 5. 验证脚本

### 5.1 端口隔离验证

```bash
#!/bin/bash
# verify-port-isolation.sh

echo "=== 端口隔离验证 ==="

# 1. 数据平面不应包含 Admin 路由
echo -n "数据平面访问 /api/v1/admin/auth/login: "
STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/api/v1/admin/auth/login)
if [ "$STATUS" == "404" ]; then
    echo "✅ 返回 404（符合预期）"
else
    echo "❌ 返回 $STATUS（应为 404）"
fi

# 2. 控制平面不应包含 Web 路由
echo -n "控制平面访问 /api/v1/auth/login: "
STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:9090/api/v1/auth/login)
if [ "$STATUS" == "404" ]; then
    echo "✅ 返回 404（符合预期）"
else
    echo "❌ 返回 $STATUS（应为 404）"
fi

# 3. WebSocket 仅在数据平面
echo -n "数据平面 WebSocket: "
STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/ws)
if [ "$STATUS" == "400" ] || [ "$STATUS" == "101" ]; then
    echo "✅ WebSocket 端点存在"
else
    echo "❌ 返回 $STATUS"
fi

echo -n "控制平面 WebSocket: "
STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:9090/ws)
if [ "$STATUS" == "404" ]; then
    echo "✅ 返回 404（符合预期）"
else
    echo "❌ 返回 $STATUS（应为 404）"
fi

echo "=== 验证完成 ==="
```

### 5.2 CORS 白名单验证

```bash
#!/bin/bash
# verify-cors.sh

echo "=== CORS 白名单验证 ==="

# 白名单来源
echo -n "白名单来源 (localhost:3000): "
HEADER=$(curl -s -I -H "Origin: http://localhost:3000" http://localhost:8080/health | grep -i "access-control-allow-origin")
if echo "$HEADER" | grep -q "localhost:3000"; then
    echo "✅ 允许"
else
    echo "❌ 拒绝"
fi

# 非白名单来源
echo -n "非白名单来源 (evil.com): "
STATUS=$(curl -s -o /dev/null -w "%{http_code}" -H "Origin: http://evil.com" http://localhost:8080/health)
if [ "$STATUS" == "403" ]; then
    echo "✅ 返回 403（符合预期）"
else
    echo "❌ 返回 $STATUS（应为 403）"
fi

echo "=== 验证完成 ==="
```

---

## 6. Nginx 配置示例

### 6.1 Web 前端 + API

```nginx
# /etc/nginx/sites-available/im.example.com
server {
    listen 443 ssl http2;
    server_name im.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    # 静态资源
    location / {
        root /var/www/im-web/dist;
        try_files $uri $uri/ /index.html;
    }

    # API 代理
    location /api/v1/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket 代理
    location /ws {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
```

### 6.2 Admin 前端 + API

```nginx
# /etc/nginx/sites-available/admin.example.com
server {
    listen 443 ssl http2;
    server_name admin.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    # 静态资源
    location / {
        root /var/www/im-admin/dist;
        try_files $uri $uri/ /index.html;
    }

    # Admin API 代理（指向控制平面端口）
    location /api/v1/admin/ {
        proxy_pass http://127.0.0.1:9090;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 7. 生产环境域名配置（实际部署）

### 7.1 域名矩阵

| 域名 | 用途 | 后端端口 |
|------|------|----------|
| `web.rrylm.cn` | Web 前端静态资源 | - |
| `api.rrylm.cn` | Web API + WebSocket | 8080 |
| `admin.rrylm.cn` | Admin 前端 + Admin API | 9090 |

### 7.2 SSL 证书

- 证书路径：`/data/ssl/fullchain.pem`
- 私钥路径：`/data/ssl/privkey.pem`
- 所有域名共用同一证书（通配符或 SAN 证书）

### 7.3 Nginx 配置

生产环境 Nginx 配置位于服务器，核心要点：

- `api.rrylm.cn/api/v1/` → `proxy_pass http://127.0.0.1:8080`
- `api.rrylm.cn/ws` → WebSocket 代理（`proxy_read_timeout 600s`）
- `admin.rrylm.cn/api/` → `proxy_pass http://127.0.0.1:9090`
- 所有 HTTP 请求 301 重定向到 HTTPS

### 7.4 日志路径

| 域名 | 访问日志 | 错误日志 |
|------|----------|----------|
| web | `/data/logs/nginx/web.rrylm.cn.access.log` | `/data/logs/nginx/web.rrylm.cn.error.log` |
| api | `/data/logs/nginx/api.rrylm.cn.access.log` | `/data/logs/nginx/api.rrylm.cn.error.log` |
| admin | `/data/logs/nginx/admin.rrylm.cn.access.log` | `/data/logs/nginx/admin.rrylm.cn.error.log` |

---

## 8. Android 打包部署

### 8.1 环境切换

修改 `android/app/build.gradle.kts` 中 release buildType 的 `BASE_URL`：

```kotlin
release {
    buildConfigField("String", "BASE_URL", "\"https://api.rrylm.cn\"")
}
```

WebSocket 地址自动从 BASE_URL 推导：`https → wss`，路径拼接 `/ws`。

也可通过 `DomainManager` 在运行时动态切换域名，无需重新打包。

### 8.2 签名配置

- Keystore：`android/app/keystore/release.keystore`
- 密码：`pim123456`
- Alias：`pim`

### 8.3 打包方式

```bash
# 命令行
cd android && ./gradlew assembleRelease

# 或 Android Studio
# Build → Generate Signed APK → release
```

APK 产出路径：`android/app/release/app-release.apk`

### 8.4 已知打包问题

| 问题 | 解决方案 |
|------|----------|
| R8 混淆报 missing classes | 当前已关闭混淆（`isMinifyEnabled = false`），后续需补全 ProGuard 规则 |
| jiguang bundleReleaseLocalLintAar FAILED | 在 build.gradle.kts 的 android 块中添加 `lintOptions { checkReleaseBuilds = false }` |
| validateSigningRelease FAILED | 确保 keystore 文件存在且密码正确 |

---

*文档结束*
