# 数据库表结构文档

> 自动生成于 2026-01-28

---

## 目录

1. [基础设施](#1-基础设施)
   - [tenants](#tenants---私域表)
2. [用户模块](#2-用户模块)
   - [users](#users---用户表)
   - [user_devices](#user_devices---用户设备表)
3. [好友模块](#3-好友模块)
   - [friend_requests](#friend_requests---好友申请表)
   - [friend_relations](#friend_relations---好友关系表)
4. [群组模块](#4-群组模块)
   - [groups](#groups---群组表)
   - [group_members](#group_members---群成员表)
   - [group_join_requests](#group_join_requests---入群申请表)
   - [group_files](#group_files---群文件表)
5. [会话模块](#5-会话模块)
   - [conversations](#conversations---会话表)
   - [conversation_user_settings](#conversation_user_settings---会话用户设置表)
6. [消息模块](#6-消息模块)
   - [messages](#messages---消息表)
   - [message_read_receipts](#message_read_receipts---消息已读回执表)
   - [favorites](#favorites---收藏表)
7. [通话模块](#7-通话模块)
   - [rtc_calls](#rtc_calls---通话记录表)
8. [管理后台](#8-管理后台)
   - [admin_users](#admin_users---管理员表)
   - [admin_roles](#admin_roles---管理员角色表)
   - [admin_audit_logs](#admin_audit_logs---审计日志表)
   - [announcements](#announcements---系统公告表)
   - [sensitive_words](#sensitive_words---敏感词表)
   - [invite_codes](#invite_codes---邀请码表)
9. [中心控制台](#9-中心控制台)
   - [tenant_nodes](#tenant_nodes---子节点表)
   - [tenant_bindings](#tenant_bindings---租户绑定表)
   - [control_plane_audit_logs](#control_plane_audit_logs---控制台审计表)

---

## 1. 基础设施

### tenants - 私域表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 私域ID |
| code | varchar(32) | UNIQUE, NOT NULL | 私域编码 |
| name | varchar(100) | NOT NULL | 私域名称 |
| username_prefix | varchar(4) | NOT NULL | 用户名前缀(2-4位) |
| default_password_hash | varchar(255) | | 默认密码哈希 |
| retention_days | int | DEFAULT 0 | 消息保留天数（固定 0=永久，不开放配置） |
| max_users | int | DEFAULT 0 | 私域最大用户数(0=不限) |
| admin_user_id | uint64 | INDEX | 私域最高管理员用户ID |
| status | varchar(20) | DEFAULT 'active' | 状态: active/banned |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

---

## 2. 用户模块

### users - 用户表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 用户ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| username | varchar(12) | UNIQUE(tenant_id,username), NOT NULL | 用户名（prefix + 随机数字后缀，安全随机，禁止顺序递增） |
| phone | varchar(20) | UNIQUE(tenant_id,phone) | 手机号 |
| password_hash | varchar(255) | NOT NULL | 密码哈希 |
| nickname | varchar(50) | NOT NULL | 昵称 |
| avatar_url | varchar(500) | | 头像URL |
| status | varchar(20) | DEFAULT 'active' | 状态: active/disabled |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### user_devices - 用户设备表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 设备ID |
| user_id | uint64 | INDEX, NOT NULL | 用户ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| device_id | varchar(100) | INDEX, NOT NULL | 设备唯一标识 |
| device_type | varchar(20) | NOT NULL | 设备类型: ios/android/web |
| device_name | varchar(100) | | 设备名称 |
| push_token | varchar(500) | | 推送token |
| last_active_at | timestamp | AUTO | 最后活跃时间 |
| is_online | boolean | DEFAULT false | 是否在线 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 3. 好友模块

### friend_requests - 好友申请表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 申请ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| from_user_id | uint64 | INDEX, NOT NULL | 发起人ID |
| to_user_id | uint64 | INDEX, NOT NULL | 接收人ID |
| note | varchar(200) | | 附言 |
| status | varchar(20) | DEFAULT 'pending' | 状态: pending/accepted/rejected/canceled |
| handled_at | timestamp | | 处理时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### friend_relations - 好友关系表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 关系ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| user_a_id | uint64 | UNIQUE(tenant_id,user_a_id,user_b_id), NOT NULL | 用户A(较小ID) |
| user_b_id | uint64 | UNIQUE(tenant_id,user_a_id,user_b_id), NOT NULL | 用户B(较大ID) |
| status | varchar(20) | DEFAULT 'accepted' | 状态: accepted/deleted/blocked |
| blocked_by | uint64 | | 被谁拉黑 |
| a_remark_b | varchar(50) | | A给B的备注 |
| b_remark_a | varchar(50) | | B给A的备注 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 4. 群组模块

### groups - 群组表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 群组ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| name | varchar(100) | NOT NULL | 群名称 |
| avatar_url | varchar(500) | | 群头像 |
| owner_id | uint64 | INDEX, NOT NULL | 群主ID |
| description | varchar(500) | | 群简介 |
| announcement | text | | 群公告 |
| private_chat_enabled | boolean | DEFAULT true | 允许成员私聊 |
| all_mute | boolean | DEFAULT false | 全体禁言 |
| join_verification | boolean | DEFAULT false | 进群需验证 |
| allow_member_invite | boolean | DEFAULT true | 允许成员邀请 |
| invite_verification | boolean | DEFAULT false | 邀请需审核 |
| allow_member_change_nickname | boolean | DEFAULT true | 允许修改群昵称 |
| member_count | int | DEFAULT 0 | 成员数量 |
| max_member_count | int | DEFAULT 500 | 最大成员数 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### group_members - 群成员表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 成员ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| group_id | uint64 | UNIQUE(group_id,user_id), NOT NULL | 群组ID |
| user_id | uint64 | UNIQUE(group_id,user_id), NOT NULL | 用户ID |
| role | varchar(20) | DEFAULT 'member' | 角色: owner/admin/member |
| nickname_in_group | varchar(50) | | 群内昵称 |
| is_muted | boolean | DEFAULT false | 是否禁言 |
| muted_until | timestamp | | 禁言截止时间 |
| pending_owner_transfer | boolean | DEFAULT false | 待确认群主转让通知 |
| transfer_from_user_id | uint64 | | 转让来源用户ID |
| joined_at | timestamp | AUTO | 加入时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### group_join_requests - 入群申请表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 申请ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| group_id | uint64 | INDEX, NOT NULL | 群组ID |
| user_id | uint64 | INDEX, NOT NULL | 申请人ID |
| inviter_id | uint64 | | 邀请人ID |
| note | varchar(200) | | 申请附言 |
| status | varchar(20) | DEFAULT 'pending' | 状态: pending/accepted/rejected |
| handled_by | uint64 | | 处理人ID |
| handled_at | timestamp | | 处理时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### group_files - 群文件表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 文件ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| group_id | uint64 | INDEX, NOT NULL | 群组ID |
| uploader_id | uint64 | NOT NULL | 上传者ID |
| file_name | varchar(255) | NOT NULL | 文件名 |
| file_url | varchar(500) | NOT NULL | 文件URL |
| file_size | bigint | NOT NULL | 文件大小(字节) |
| content_type | varchar(100) | | MIME类型 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 5. 会话模块

### conversations - 会话表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 会话ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| type | varchar(20) | NOT NULL | 类型: single/group |
| peer_user_id | uint64 | INDEX | 单聊对方ID(废弃) |
| group_id | uint64 | INDEX | 群聊群ID |
| last_seq | bigint | DEFAULT 0 | 最后消息序号 |
| last_msg_at | timestamp | | 最后消息时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### conversation_user_settings - 会话用户设置表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 设置ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| conversation_id | uint64 | UNIQUE(conversation_id,user_id), NOT NULL | 会话ID |
| user_id | uint64 | UNIQUE(conversation_id,user_id), NOT NULL | 用户ID |
| pinned | boolean | DEFAULT false | 是否置顶 |
| muted | boolean | DEFAULT false | 是否免打扰 |
| cleared_seq | bigint | DEFAULT 0 | 清空游标 |
| cleared_at | timestamp | | 清空时间 |
| join_seq | bigint | DEFAULT 0 | 入群消息序号 |
| last_read_seq | bigint | DEFAULT 0 | 最后已读序号 |
| unread_count | int | DEFAULT 0 | 未读消息数 |
| draft | text | | 草稿内容 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 6. 消息模块

### messages - 消息表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 消息ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| conversation_id | uint64 | INDEX(conversation_id,seq), NOT NULL | 会话ID |
| seq | bigint | INDEX(conversation_id,seq), NOT NULL | 消息序号 |
| sender_id | uint64 | INDEX, NOT NULL | 发送者ID |
| type | varchar(20) | NOT NULL | 消息类型 |
| content | jsonb | | 消息内容 |
| created_at | timestamp | INDEX, AUTO | 创建时间 |
| is_revoked | boolean | DEFAULT false | 是否已撤回 |
| revoked_by | uint64 | | 撤回者ID |
| revoked_at | timestamp | | 撤回时间 |
| original_content | jsonb | | 原始内容(撤回后) |
| at_user_ids | jsonb | | @用户ID列表 |
| at_all | boolean | DEFAULT false | 是否@所有人 |

**消息类型 (type)**:
- `text` - 文本消息
- `image` - 图片消息
- `audio` - 语音消息
- `video` - 视频消息
- `file` - 文件消息
- `contact_card` - 名片消息
- `favorite` - 收藏内容转发
- `system` - 系统消息

**消息内容结构 (content)**:
```json
{
  "text": "文本内容",
  "url": "媒体URL",
  "thumbnail": "缩略图URL",
  "file_name": "文件名",
  "file_size": 1024,
  "duration": 60,
  "width": 1920,
  "height": 1080,
  "contact_id": 123,
  "contact_name": "联系人名称",
  "system_msg": "系统消息内容"
}
```

### message_read_receipts - 消息已读回执表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 回执ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| conversation_id | uint64 | INDEX, NOT NULL | 会话ID |
| message_id | uint64 | INDEX, NOT NULL | 消息ID |
| user_id | uint64 | INDEX, NOT NULL | 读取者ID |
| read_at | timestamp | AUTO | 读取时间 |

### favorites - 收藏表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 收藏ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| user_id | uint64 | INDEX, NOT NULL | 用户ID |
| type | varchar(20) | NOT NULL | 内容类型 |
| content | jsonb | | 收藏内容 |
| from_msg_id | uint64 | | 来源消息ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 7. 通话模块

### rtc_calls - 通话记录表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 通话ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| from_user_id | uint64 | INDEX, NOT NULL | 发起人ID |
| to_user_id | uint64 | INDEX, NOT NULL | 接收人ID |
| media_type | varchar(20) | NOT NULL | 媒体类型: audio/video |
| channel | varchar(100) | NOT NULL | 声网频道名 |
| status | varchar(20) | DEFAULT 'ringing' | 状态 |
| duration | int | DEFAULT 0 | 通话时长(秒) |
| ended_at | timestamp | | 结束时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

**通话状态 (status)**:
- `ringing` - 响铃中
- `accepted` - 已接听
- `rejected` - 已拒绝
- `ended` - 已结束
- `canceled` - 已取消
- `timeout` - 超时未接
- `busy` - 对方忙

---

## 8. 管理后台

### admin_users - 管理员表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 管理员ID |
| username | varchar(50) | UNIQUE, NOT NULL | 用户名 |
| password_hash | varchar(255) | NOT NULL | 密码哈希 |
| nickname | varchar(50) | | 昵称 |
| tenant_id | uint64 | INDEX, NULL | 私域ID（仅 tenant_admin 绑定） |
| role | varchar(30) | DEFAULT 'system_admin' | 角色：system_admin/tenant_admin |
| permissions | jsonb | | 权限配置 |
| status | varchar(20) | DEFAULT 'active' | 状态: active/disabled |
| last_login_at | timestamp | | 最后登录时间 |
| last_login_ip | varchar(50) | | 最后登录IP |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

**权限配置 (permissions)**:
```json
{
  "tenant_manage": true,
  "user_manage": true,
  "group_manage": true,
  "view_private_chat": false,
  "view_group_chat": true,
  "export_chat": false,
  "view_audit_log": true
}
```

### admin_roles - 管理员角色表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 角色ID |
| name | varchar(50) | UNIQUE, NOT NULL | 角色名称 |
| permissions | jsonb | | 权限配置 |
| description | varchar(255) | | 角色描述 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### admin_audit_logs - 审计日志表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 日志ID |
| admin_id | uint64 | INDEX, NOT NULL | 管理员ID |
| tenant_id | uint64 | INDEX | 私域ID |
| action | varchar(20) | NOT NULL | 操作: view/search/export |
| target_type | varchar(30) | NOT NULL | 目标类型: user/group/conversation/message |
| target_id | uint64 | | 目标ID |
| query | jsonb | | 查询条件 |
| ip | varchar(50) | | IP地址 |
| user_agent | varchar(500) | | User-Agent |
| created_at | timestamp | INDEX, AUTO | 创建时间 |

### announcements - 系统公告表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 公告ID |
| tenant_id | uint64 | INDEX | 私域ID(空=全局) |
| title | varchar(200) | NOT NULL | 公告标题 |
| content | text | NOT NULL | 公告内容 |
| status | varchar(20) | DEFAULT 'draft' | 状态: draft/published |
| published_at | timestamp | | 发布时间 |
| created_by | uint64 | INDEX | 创建者ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### sensitive_words - 敏感词表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 敏感词ID |
| tenant_id | uint64 | INDEX | 私域ID(空=全局) |
| word | varchar(200) | NOT NULL | 敏感词 |
| level | varchar(20) | DEFAULT 'medium' | 级别: low/medium/high |
| replacement | varchar(200) | | 替换词 |
| status | varchar(20) | DEFAULT 'active' | 状态: active/disabled |
| created_by | uint64 | INDEX | 创建者ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### invite_codes - 邀请码表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 邀请码ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| code | varchar(32) | UNIQUE, NOT NULL | 邀请码 |
| usage_limit | int | DEFAULT 1 | 使用次数限制 |
| used_count | int | DEFAULT 0 | 已使用次数 |
| expires_at | timestamp | | 过期时间 |
| status | varchar(20) | DEFAULT 'active' | 状态: active/disabled/expired |
| created_by | uint64 | INDEX | 创建者ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 9. 中心控制台

### tenant_nodes - 子节点表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 记录ID |
| node_id | varchar(64) | UNIQUE, NOT NULL | 节点唯一标识 |
| name | varchar(100) | NOT NULL | 节点名称 |
| base_url | varchar(255) | NOT NULL | 节点基地址 |
| is_default | boolean | DEFAULT false | 是否默认节点 |
| status | varchar(20) | DEFAULT 'active' | 状态: active/draining/disabled |
| version | varchar(50) | | 节点版本 |
| last_heartbeat_at | timestamp | INDEX | 最近心跳时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### tenant_bindings - 租户绑定表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 记录ID |
| tenant_id | uint64 | UNIQUE, NOT NULL | 租户ID |
| node_id | varchar(64) | INDEX, NOT NULL | 绑定节点ID |
| bound_by | uint64 | | 操作管理员ID |
| bound_at | timestamp | | 绑定时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### control_plane_audit_logs - 控制台审计表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 记录ID |
| operator_id | uint64 | INDEX | 操作管理员ID |
| action | varchar(50) | INDEX | 操作类型 |
| target_type | varchar(50) | | 目标类型（node/tenant/binding） |
| target_id | varchar(64) | | 目标ID |
| before | jsonb | | 变更前内容 |
| after | jsonb | | 变更后内容 |
| meta | jsonb | | 额外信息（IP/UA/原因） |
| created_at | timestamp | AUTO | 创建时间 |

---

## 索引说明

### 复合索引

| 表 | 索引名 | 字段 | 说明 |
|-----|--------|------|------|
| messages | idx_conv_seq | conversation_id, seq | 消息排序和分页 |
| messages | idx_messages_tenant_created | tenant_id, created_at DESC | 按私域+时间查询 |
| conversation_user_settings | idx_conv_settings_user_pinned | user_id, pinned DESC, updated_at DESC | 会话列表排序 |
| tenant_nodes | idx_tenant_nodes_default | is_default (WHERE true) | 默认节点唯一约束 |

### 软删除

所有包含 `deleted_at` 字段的表都支持软删除，GORM 会自动在查询时添加 `deleted_at IS NULL` 条件。

**注意**: JOIN 查询时需要手动添加软删除条件，GORM 自动条件仅对主表生效。

---

*最后更新: 2026-03-11*
