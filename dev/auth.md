# 开发文档 - 鉴权与中间件

## 3. 鉴权与中间件（必须实现）
### 3.1 Token 方案

JWT / PASETO 均可（推荐 PASETO 更安全）

token payload：

user_id, tenant_id, device_id, role(optional), exp

### 3.2 必备中间件（按顺序）

AuthGuard：解析 token，校验用户状态

TenantGuard：校验私域一致（跨私域 -> NOT_FOUND）

FriendshipGuard：单聊/通话校验好友状态

GroupPermissionGuard：群上下文私聊限制

RecallGuard：撤回权限与时间窗

RateLimit：发送消息、登录、好友申请、二维码解析等接口限流

ErrorHandler：统一错误响应格式

### 3.3 中心控制台登录与节点签发（方案 B）- 已实现

**流程概览**
1. 客户端请求中心控制台登录/注册（带 tenant_code 或邀请码）。
2. 控制台解析租户并返回：
   - `tenant_id`
   - `node_id`
   - `node_base_url`
   - `node_token`（issuer=`pim-node`，role=`node:{nodeID}`）
3. 客户端后续业务请求直连子节点 `node_base_url`。

**已实现**
- `LoginResponse` / `RegisterResponse` 新增 `node` 字段（`NodeInfoDTO`），租户未绑定时为 `null`
- `jwt.GenerateNodeToken(userID, tenantID, deviceID, nodeID)` 生成节点作用域 Token
- `AuthService.resolveNodeInfo()` 内部方法：查绑定→查节点→签 token
- `NodeBindingGuard` 中间件：校验租户绑定 + 节点状态 + X-Node-Token 一致性

**约束**
- 控制台仅签发"租户级 + 节点级" token，子节点必须校验 `tenant_id + node_id` 一致性。
- 过期/吊销走控制台统一处理；子节点需支持 token 失效列表或短期 token。
- 中间件待 W15-BE 端口分离后挂载至数据平面路由。
