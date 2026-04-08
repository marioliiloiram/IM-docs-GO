# Web/Admin 端口彻底分离实施蓝图

> 状态：已部分实现（Phase A 已完成，Phase B/C 进行中）
> 更新时间：2026-03-11

## 1. 目标与约束

- 目标：Web 端与 Admin 端在前端访问入口、API 入口、跨域策略上完全隔离，不共用端口。
- 约束：
  - 不改变现有业务能力口径。
  - 保持单体后端可运行（是否拆微服务不作为前置条件）。
  - 先实现“对外入口隔离”，再逐步推进“内部服务拆分”。

## 2. 当前问题

- Web/Admin 虽有独立前端开发端口，但默认 API 仍使用同一后端端口与相对路径。
- 后端 CORS 采用 Origin 反射策略，缺少白名单边界。
- 文档对端口矩阵缺少统一基线，容易回滚到“共享端口”。

## 3. 目标架构（基线）

建议最小基线（可按环境调整实际端口值）：

- Web 前端：`3000`
- Admin 前端：`3001`
- Web API 入口：`18080`（仅用户 IM API + WS）
- Admin API 入口：`18081`（仅 Admin API）

说明：
- 后端可暂时保持单进程，但必须通过双入口路由隔离对外暴露能力。
- 最终对外不允许出现“同一 API 端口同时服务 Web 与 Admin”。

## 4. 执行方案（按阶段）

### Phase A：前端配置硬分离

- `web/.env.example`、`admin/.env.example` 改为各自独立绝对 URL（不再默认 `/api/v1`）。
- `web/vite.config.ts`、`admin/vite.config.ts` 代理目标拆分，禁止共用同一 API 端口默认值。
- README 与开发文档同步端口矩阵。

### Phase B：网关/入口隔离

- 新增独立 listener：
  - `web-api listener` 仅转发用户接口与 WS。
  - `admin-api listener` 仅转发 `/api/v1/admin/*`。
- 加入路由拒绝规则：
  - Web API 入口拒绝 `/api/v1/admin/*`。
  - Admin API 入口拒绝用户 IM API 与 `/ws`。

### Phase C：后端与安全收敛

- CORS 从反射 Origin 改为白名单：
  - `WEB_ALLOWED_ORIGINS`
  - `ADMIN_ALLOWED_ORIGINS`
- 审计日志记录入口来源（web/admin）用于问题追踪。
- 提供隔离回归脚本（curl + WS 连接测试）。

## 5. 验收标准（必须全部通过）

- 端口隔离：
  - Web 与 Admin 前端端口不同。
  - Web API 与 Admin API 对外端口不同。
- 路由隔离：
  - Web API 入口调用 `/api/v1/admin/*` 返回 404。
  - Admin API 入口调用用户 API 返回 404。
- 安全隔离：
  - 非白名单 Origin 跨域请求被拒绝。
  - 预检请求（OPTIONS）在白名单内正常通过。
- 稳定性：
  - 任一 API 入口异常，不影响另一路径健康检查与页面启动。

## 6. 建议回归脚本（示例）

```bash
# 1) Web API 不可访问 Admin 路由
curl -i http://127.0.0.1:18080/api/v1/admin/stats

# 2) Admin API 不可访问用户路由
curl -i http://127.0.0.1:18081/api/v1/conversations

# 3) CORS 白名单校验（示例 Origin）
curl -i -X OPTIONS http://127.0.0.1:18080/api/v1/auth/login \
  -H "Origin: http://localhost:3000" \
  -H "Access-Control-Request-Method: POST"
```

## 7. 关联任务

- `TASKS.md`:
  - `W15-BE` Web/Admin API 入口硬分离（后端）
  - `W16-FE` Web/Admin 前端端口与 API BaseURL 硬分离
  - `W17-ARCH` 对外入口与网关端口彻底分离
