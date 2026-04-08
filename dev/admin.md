# 开发文档 - 管理后台

> 来源：合订本 6.9 章节拆分。
> 更新时间：2026-03-24

## 目录
- 6.9 Admin（后台）
- 系统会话管理 API
- 群管理日志 API（历史口径）
- 群事件审计 API（W9，已实现）
- 默认头像池配置 API（W10，已实现）

## 6.9 Admin（后台）

### 聊天审计

- `GET /admin/chats/private`：查询私聊消息（tenant/user/time_range/keyword）
  - 权限：`IM_VIEW_PRIVATE_CHAT` / `IM_SEARCH_CHAT`
  - 必须写入 `admin_audit_logs`
- `GET /admin/chats/group`：查询群聊消息（同上）

### 审计日志

- `GET /admin/audit/logs`：查看审计日志

### 备注

- 管理后台 P1 扩展接口已实现（私域、管理员、角色、邀请码、公告、敏感词、群成员、用户扩展）
- 接口清单详见 `server/docs/ADMIN.md`（表结构见 `server/docs/DATABASE.md`）

## 系统会话管理 API（已实现）

- `GET /admin/system-conversations`
- `POST /admin/system-conversations`
- `PUT /admin/system-conversations/:id`
- `POST /admin/system-conversations/send`

## 群管理日志 API（历史口径）

- `GET /admin/groups/{id}/logs`
  - 支持筛选：action/operator_id/target_user_id/time_range
  - 权限：后台审计权限（与群聊审计同等级）
  - 说明：当前实现已迁移到 `GET /admin/groups/events` 的统一群事件审计接口

## 群管理日志（服务端落库与验收）

### 执行项
- 数据表：`group_admin_logs`（或复用现有 `group_admin_logs`/`group_logs`）
  - 建议字段：`id`, `tenant_id`, `group_id`, `operator_id`, `operator_role`, `action`, `target_user_id`, `meta`, `created_at`
  - `action` 枚举：`member_muted` / `member_unmuted` / `member_kicked` / `admin_set` / `admin_removed` / `owner_transferred` / `group_settings_changed` / `announcement_updated`
- 触发点：群管理相关 service 内（禁言/踢人/设管/撤管/转让/设置/公告）
- 与系统消息同步：日志与系统消息同事务或同事件链路写入
- 索引：`(tenant_id, group_id, created_at)`、`(group_id, action, created_at)`

### 验收项
- 触发任一管理动作后，日志表新增记录且字段齐全
- `GET /admin/groups/{id}/logs` 支持过滤（action/operator/target/time）
- 跨租户访问返回 NOT_FOUND

## 群事件审计 API（W9，已实现）

### 已实现路由
- `GET /admin/groups/events`：群事件审计列表（支持多条件筛选 + 分页）

### 查询条件
- `tenant_id` / `group_id` / `operator_id` / `target_user_id`
- `event_type`
- `start_time` / `end_time`
- `page` / `page_size`

### 返回字段（关键）
- 事件基础字段：`tenant_id`、`group_id`、`event_type`、`operator_id`、`target_user_id`、`old_value`、`new_value`、`extra`、`created_at`
- 展示增强字段：`group_name`、`operator_name`、`target_user_name`
- 可见范围快照：`visibility`
  - 派生规则由 `EventVisibility()` 统一计算
  - 枚举：`全员可见` / `仅管理员可见` / `仅群主+目标用户可见`

### 写入链路（已补齐）
- `GroupService.recordGroupEvent()` 统一记录群事件，失败仅告警不阻断主流程
- 事件写入覆盖 21 种 `GroupEventType`（成员、角色、群设置、群信息、生命周期）

### 前端
- 路由：`/group-events`
- 表格新增“可见范围”Tag 列，与后端 `visibility` 字段对齐

## 默认头像池配置 API（W10，已实现）

### 已实现路由
- `GET /admin/avatar-pool`：读取头像池配置
- `PUT /admin/avatar-pool`：更新头像池配置
- `POST /admin/avatar-pool/backfill`：为无头像用户执行存量补齐

### 配置模型
- `SystemConfig`（`config_key` + JSONB `value`）
- `ConfigKeyDefaultAvatarPool = default_avatar_pool`
- `DefaultAvatarPoolConfig`
  - `avatars`：`key/url/enabled/sort_order`
  - `strategy`：`random` / `sequential`

### 关键行为
- `GetEnabledAvatarURLs()` 按 `sort_order` 升序输出启用头像
- `GetAvatarPool()` 区分 `RecordNotFound`（返回空配置）与其他 DB 错误（上抛）
- `BackfillAvatars()` 使用 `avatar_url` 列查询与更新
- 注册联动：`AuthService.pickDefaultAvatar()` 在 `Register` 时自动分配默认头像

## 中心控制台（子节点管理）API（核心能力已实现，Phase 2+ 仍有后续项）

### 已实现路由
- `GET /admin/nodes`：节点列表（含绑定租户数、心跳时间）
- `POST /admin/nodes`：创建节点（node_id/name/base_url/version）
- `PUT /admin/nodes/{id}`：更新节点（name/base_url/status/version）
- `DELETE /admin/nodes/{id}`：删除节点（有绑定租户时拒绝）
- `POST /admin/tenants/{id}/bind-node`：绑定租户到节点（禁用节点拒绝）
- `POST /admin/tenants/{id}/unbind-node`：解绑租户
- `GET /admin/tenants/{id}/binding`：查询租户绑定信息
- `GET /admin/control/audit-logs`：控制台审计日志列表
- 所有写操作自动写入 `control_plane_audit_logs`

### 数据模型
- `TenantNode`：`id`, `node_id`(unique), `name`, `base_url`, `is_default`, `status`(active/draining/disabled), `version`, `last_heartbeat_at`, `created_at`, `updated_at`
- `TenantBinding`：`id`, `tenant_id`(unique), `node_id`, `bound_by`, `bound_at`
- `ControlPlaneAuditLog`：`id`, `operator_id`, `action`, `target_type`, `target_id`, `before`(JSON), `after`(JSON), `meta`(JSON: ip/ua/reason), `created_at`

### 前端管理页面
- 路径：`/nodes`（侧边栏"节点管理"，ClusterOutlined 图标）
- 权限：`tenant_manage`
- 双 Tab 布局：节点管理（CRUD + 状态标签）+ 控制台操作日志
- 私域管理页面（`/tenants`）：「绑定节点」列 + 绑定/换绑/解绑操作按钮

### 方案 B 后端能力（W3-BE，已实现）
- **登录签发**：`LoginResponse` / `RegisterResponse` 新增 `node` 字段（`NodeInfoDTO`：node_id/base_url/token）
  - `AuthService.resolveNodeInfo()` 查询绑定→节点→签发 node token（issuer=`pim-node`）
  - 未绑定或节点禁用时 `node=null`，不阻断登录
- **子节点强校验**：`NodeBindingGuard` 中间件
  - 校验链路：tenant_id → 绑定存在 → 节点存在 → 节点非禁用 → X-Node-Token node_id 一致性
  - 中间件已就绪，待 W15-BE 端口分离后挂载至数据平面路由

### 待完成（Phase 2+）
- 节点心跳上报与健康检测
- W15-BE 端口分离后挂载 `NodeBindingGuard`

## 私域设置 API（已实现）

### 已实现路由
- `GET /admin/tenant-settings`：获取私域设置
- `PUT /admin/tenant-settings`：更新私域设置

### 权限
- 租户管理员：自动读取/更新自身租户设置
- 平台管理员：通过 `tenant_id` 参数指定目标租户

### 配置项

| 字段 | 范围 | 默认值 | 调整规则 |
|------|------|--------|----------|
| max_text_length | 1~5000 | 5000 | 仅允许调低 |
| max_image_size_mb | 1~10 | 10 | 仅允许调低 |
| max_file_size_mb | 1~100 | 50 | 可调高至 100 |

### 限制执行点
- `message_service.go` SendMessage：文本消息校验 `len([]rune(text)) > maxLen`
- `upload_handler.go`：上传时根据 `tenant_id` 查询租户配置，动态校验文件大小

### 前端
- 路由：`/tenant-settings`
- 菜单位置：私域管理下方，SettingOutlined 图标

## 消息管理 API 增强（已实现）

### 消息搜索 message_types 筛选
- `GET /admin/messages/search` 新增 `message_types` 参数（逗号分隔，如 `image,video,audio,file`）
- 文件管理页面复用消息搜索接口，传入 `message_types=image,video,audio,file`

### 消息删除
- `DELETE /admin/messages/:id`：软删除消息

### 前端
- 文件管理路由：`/file-records`（复用 MessagesPage 组件，传入 messageTypes prop）
- 文件模式额外展示：文件名、文件大小、URL 列

## 系统状态 API 增强（已实现）

### OSS 桶统计
- `GET /admin/system/status` 响应新增 `oss` 字段
- 字段：`storage_bytes` / `storage_human` / `object_count` / `bucket`
- 数据来源：阿里云 `GetBucketStat` API（约 1 小时延迟）

### 前端
- 系统状态页面新增「OSS 存储」卡片（桶名称、已用空间、文件数量）

## 安全设置（已实现）

### 功能
- 通话功能开关（语音/视频通话启用/禁用）
- 加密推送配置

### 前端
- 路由：`/security-settings`
- 独立安全设置管理页面

## 登录历史增强（已实现）

### 改进
- 新增设备型号字段
- 新增系统版本字段
- 设备类型标签颜色优化

## 登录失败日志（已实现）

### 前端
- 路由：`/login-failure-logs`
- 展示登录失败记录，支持审计追溯

## 租户设置增强（已实现）

### 功能
- 15 项租户功能开关管理
- 配置实时同步到客户端（通过 TENANT_SETTINGS_CHANGED WS 事件）

## 敏感词增量同步（已实现）

### 服务端
- `SyncService.Sync()` 支持敏感词增量同步
- `syncSensitiveWords()` 方法：基于 since 时间戳返回新增/更新 + 已删除项
- DTO：`SensitiveWordSyncData`（新增/更新项 + 已删除项）、`SensitiveWordItem`（ID/Word/Level/Replacement）

### 客户端
- Android 已实现敏感词 Repository + Domain Model + 增量同步
