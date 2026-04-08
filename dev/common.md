# 开发文档 - 共性规则

## 目录
- [开发文档 - 共性规则](#开发文档---共性规则)
  - [1. 总体架构](#1-总体架构)
    - [1.1 组件](#11-组件)
    - [1.2 模块拆分（推荐）](#12-模块拆分推荐)
    - [1.3 中心控制台 + 子节点（方案 B）](#13-中心控制台--子节点方案-b)
  - [2. 全局规则（服务端必须兜底）](#2-全局规则服务端必须兜底)
    - [2.1 私域隔离（最高优先级）](#21-私域隔离最高优先级)
    - [2.2 好友制（私聊/通话必须好友）](#22-好友制私聊通话必须好友)
    - [2.3 群成员私聊权限（group.private_chat_enabled）](#23-群成员私聊权限groupprivate_chat_enabled)
    - [2.4 清空聊天记录（全端清空、用户不可拉取，后台可查）](#24-清空聊天记录全端清空用户不可拉取后台可查)
    - [2.5 撤回（2分钟，发送人+管理员）](#25-撤回2分钟发送人管理员)
    - [2.6 群成员上限（私域配额）](#26-群成员上限私域配额)
  - [3. 鉴权与中间件（必须实现）](#3-鉴权与中间件必须实现)
    - [3.1 Token 方案](#31-token-方案)
    - [3.2 必备中间件（按顺序）](#32-必备中间件按顺序)
  - [4. 数据模型（DB 表设计）](#4-数据模型db-表设计)
    - [4.1 tenants（私域）](#41-tenants私域)
    - [4.2 users](#42-users)
    - [4.3 friend_requests](#43-friend_requests)
    - [4.4 friend_relations（对称存储或单表双向）](#44-friend_relations对称存储或单表双向)
    - [4.5 conversations](#45-conversations)
    - [4.6 conversation_user_settings（会话-用户设置，含清空游标）](#46-conversation_user_settings会话-用户设置含清空游标)
    - [4.7 messages（不可物理删，支持撤回）](#47-messages不可物理删支持撤回)
    - [4.8 groups](#48-groups)
    - [4.9 group_members](#49-group_members)
    - [4.10 rtc_calls（声网呼叫记录）](#410-rtc_calls声网呼叫记录)
    - [4.11 admin_users（后台账号）](#411-admin_users后台账号)
    - [4.12 admin_audit_logs（强制）](#412-admin_audit_logs强制)
    - [4.13 group_admin_logs（群管理日志）](#413-group_admin_logs群管理日志)
  - [5. 错误码与响应格式（固定）](#5-错误码与响应格式固定)
    - [5.1 响应格式](#51-响应格式)
    - [5.2 错误码（建议固定）](#52-错误码建议固定)

私域 IM 开发文档（Developer Spec）V1.1

平台：iOS / Android / Web
后端：Golang
实时：WebSocket
音视频：声网 Agora SDK（Web / iOS / Android）
核心约束：私域隔离 + 好友制 + 群成员私聊权限 + 全端清空游标 + 2分钟撤回 + 后台可审计查看

## 1. 总体架构
### 1.1 组件

API 服务（Golang）：REST + WS（或 WS 单独服务）

DB（MySQL/PostgreSQL）：权威数据（用户/群/消息/关系/审计）

Redis：在线状态、WS 会话、限流、幂等 key、热点缓存

对象存储：图片/文件（S3/OSS/MinIO）

消息队列（可选）：Kafka/RabbitMQ（用于异步审计/推送/索引）

### 1.2 模块拆分（推荐）

Auth & Tenant：登录、私域编码校验、token

User：用户资料、搜索（同私域）

Friend：好友申请/同意/删除/拉黑

Conversation：会话列表、置顶/免打扰/清空游标

Message：发送、历史、撤回、已读回执、收藏（可选）

Group：建群、邀请、踢人、管理员、开关项

QR：群/个人二维码签名与解析

RTC：声网 token/频道、呼叫状态

Admin：后台检索/查看/导出 + 审计日志

### 1.3 中心控制台 + 子节点（方案 B）

**目标**：中心控制台统一管控租户与子节点，子节点承载数据与业务 API，严格租户隔离。

**中心控制台（Control Plane）职责**
- 租户管理：创建/封禁/解封/配额/功能开关
- 子节点管理：注册/启停/健康状态/版本信息
- 租户与子节点绑定：可视化绑定/解绑、迁移策略（预留）
- 配置下发：短信/推送渠道、风控策略、白名单/黑名单
- 审计：对租户与子节点的关键操作必须写入审计日志

**子节点（Data Plane）职责**
- 提供 IM 业务 API（用户/群/消息/文件/RTC）
- 全量租户隔离：所有查询/写入强制 `tenant_id` 过滤
- 本地审计：关键管理操作落库，必要时回传中心

**强制约束**
- 控制台配置必须可视化、可回溯（含操作人/时间/影响范围）
- 跨租户访问统一返回 NOT_FOUND，避免信息泄露

**执行项（工程落地）**
- 增加 `control_plane` 服务或模块（可复用现有 admin），提供子节点/租户管理 API
- 子节点注册表：`tenant_nodes`（node_id, name, base_url, status, version, created_at）
- 租户绑定表：`tenant_bindings`（tenant_id, node_id, bound_at, bound_by）
- 审计表：`control_plane_audit_logs`（operator_id, action, target, meta, created_at）
- 客户端登录完成后下发 `node_base_url` 与 `node_token`（见 `docs/dev/auth.md`）

**验收项**
- 中心可视化配置子节点与租户绑定/解绑；操作均有审计记录
- 子节点拒绝非绑定租户请求（返回 NOT_FOUND）
- 子节点日志可按租户/时间检索，并支持回传中心（可先以导出为最低可用）

## 2. 全局规则（服务端必须兜底）
### 2.1 私域隔离（最高优先级）

任何涉及 target_user_id / group_id / conversation_id / message_id 的接口必须校验：

current_user.tenant_id == target.tenant_id

跨私域统一返回：

code=40401 NOT_FOUND

message="用户不存在或群不存在"
目的：避免信息泄露（不要告诉对方“跨私域”）

### 2.2 好友制（私聊/通话必须好友）

单聊建会话 / 单聊发消息 / 发起 1v1 通话：必须满足

friend_status == ACCEPTED

且不处于 BLOCKED / DELETED

### 2.3 群成员私聊权限（group.private_chat_enabled）

当 private_chat_enabled=false：

普通成员禁止：点头像进入资料、群内发起私聊、群内加好友、发送名片

群内发起音视频通话：当前版本不支持（所有角色统一拒绝，服务端返回 400）

群主/管理员不受限制

必须服务端拦截（UI 只是辅助）

### 2.4 清空聊天记录（全端清空、用户不可拉取，后台可查）

清空后用户历史接口必须过滤清空点之前消息

服务端保留消息用于后台审计（不物理删除）

### 2.5 撤回（2分钟，发送人+管理员）

单聊：发送人可撤回

群聊：发送人 + 群主/管理员可撤回

时间窗：120 秒

用户端展示“撤回占位”，后台仍可看到原内容

### 2.6 群成员上限（私域配额）

  规则：
  - 系统私域判定：`tenant.code == "system"`，群成员上限固定 500 人。
  - 非系统私域：群成员上限 = `tenants.max_users`，且必须设置 `max_users > 0`。
  - 租户不存在或 `max_users <= 0`：视为配置错误，直接报错，不做默认值兜底。
  - 群创建/邀请/入群等入口需统一校验：若 `当前成员数 + 新增数 > 上限`，则拒绝。
  - 成员数展示口径：以服务端返回的 `member_count` 为准；分页列表 `items.length` 不可作为成员数。

(已迁移：见 `docs/dev/auth.md`)
(已迁移：见 `docs/dev/models.md`)
(已迁移：见 `docs/dev/errors.md`)
