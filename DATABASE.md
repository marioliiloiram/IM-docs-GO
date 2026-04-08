# 数据库表结构文档

> 基于 GORM 模型定义，更新于 2026-04-08

---

## 目录

1. [基础设施](#1-基础设施)
   - [tenants](#tenants---私域表)
   - [system_configs](#system_configs---系统配置表)
   - [id_counters](#id_counters---编号计数器表)
2. [用户模块](#2-用户模块)
   - [users](#users---用户表)
   - [user_devices](#user_devices---用户设备表)
   - [user_device_login_logs](#user_device_login_logs---设备登录日志表)
   - [user_notification_settings](#user_notification_settings---用户通知设置表)
3. [好友模块](#3-好友模块)
   - [friend_requests](#friend_requests---好友申请表)
   - [friend_relations](#friend_relations---好友关系表)
4. [群组模块](#4-群组模块)
   - [groups](#groups---群组表)
   - [group_members](#group_members---群成员表)
   - [group_join_requests](#group_join_requests---入群申请表)
   - [group_files](#group_files---群文件表)
   - [group_events](#group_events---群事件记录表)
5. [会话模块](#5-会话模块)
   - [conversations](#conversations---会话表)
   - [conversation_user_settings](#conversation_user_settings---会话用户设置表)
   - [conversation_read_events](#conversation_read_events---会话已读事件表)
6. [消息模块](#6-消息模块)
   - [messages](#messages---消息表)
   - [message_read_receipts](#message_read_receipts---消息已读回执表)
   - [message_reactions](#message_reactions---消息表态表)
   - [favorites](#favorites---收藏表)
   - [user_deleted_messages](#user_deleted_messages---用户删除消息表)
   - [message_outbox](#message_outbox---消息发件箱表)
7. [通话模块](#7-通话模块)
   - [rtc_calls](#rtc_calls---通话记录表)
8. [文件与安全](#8-文件与安全)
   - [file_records](#file_records---文件记录表)
   - [reports](#reports---举报记录表)
   - [login_failure_logs](#login_failure_logs---登录失败日志表)
9. [管理后台](#9-管理后台)
   - [admin_users](#admin_users---管理员表)
   - [admin_roles](#admin_roles---管理员角色表)
   - [admin_audit_logs](#admin_audit_logs---审计日志表)
   - [announcements](#announcements---系统公告表)
   - [sensitive_words](#sensitive_words---敏感词表)
   - [invite_codes](#invite_codes---邀请码表)
10. [中心控制台](#10-中心控制台)
    - [tenant_nodes](#tenant_nodes---子节点表)
    - [tenant_bindings](#tenant_bindings---租户绑定表)
    - [control_plane_audit_logs](#control_plane_audit_logs---控制台审计表)

---

## 基础模型

所有表继承两种基础模型之一：

```
BaseModel:       id(PK) + created_at + updated_at + deleted_at(软删除)
TenantBaseModel: BaseModel + tenant_id(INDEX, NOT NULL)
```

注：部分表（AdminUser、Announcement 等）使用独立字段定义，不继承基础模型。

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
| retention_days | int | DEFAULT 0 | 消息保留天数（0=永久） |
| tenant_no | bigint | NOT NULL, DEFAULT 0 | 展示编号（连续递增，仅展示用） |
| max_users | int | DEFAULT 0 | 最大用户数(0=不限) |
| max_text_length | int | DEFAULT 5000 | 消息字符上限（1~5000） |
| max_image_size_mb | int | DEFAULT 10 | 图片大小上限MB（1~10） |
| max_file_size_mb | int | DEFAULT 50 | 文件大小上限MB（1~100） |
| user_max_login_attempts | int | DEFAULT 5 | 密码错误锁定次数 |
| user_lockout_duration | int | DEFAULT 30 | 锁定时长（分钟） |
| user_captcha_threshold | int | DEFAULT 3 | 验证码触发阈值 |
| password_min_length | int | DEFAULT 8 | 密码最小位数（8~32） |
| password_require_letter | boolean | DEFAULT true | 是否强制包含字母 |
| allow_user_deactivate | boolean | DEFAULT true | 允许用户注销账号 |
| allow_user_register | boolean | DEFAULT true | 用户注册开关 |
| allow_change_password | boolean | DEFAULT true | 修改密码开关 |
| allow_user_login | boolean | DEFAULT true | 用户登录开关 |
| allow_friend_function | boolean | DEFAULT true | 好友功能开关 |
| allow_group_message | boolean | DEFAULT true | 群消息开关 |
| allow_private_message | boolean | DEFAULT true | 私聊消息开关 |
| allow_group_search | boolean | DEFAULT true | 群搜索开关 |
| allow_group_create | boolean | DEFAULT true | 创建群聊开关 |
| allow_group_dissolve | boolean | DEFAULT true | 解散群聊开关 |
| allow_group_admin | boolean | DEFAULT true | 群管理员功能开关 |
| allow_voice_call | boolean | DEFAULT true | 语音通话开关 |
| allow_video_call | boolean | DEFAULT true | 视频通话开关 |
| show_message_read_status | boolean | DEFAULT false | 消息已读状态开关 |
| push_encrypt_enabled | boolean | DEFAULT false | 加密推送开关 |
| admin_user_id | uint64 | INDEX | 最高管理员用户ID |
| status | varchar(20) | DEFAULT 'active' | 状态: active/banned |
| ban_reason | varchar(500) | | 封禁原因 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

辅助方法：`GetEffectiveMaxTextLength()` / `GetEffectiveMaxImageSizeMB()` / `GetEffectiveMaxFileSizeMB()` — 兼容旧数据（字段为 0 时返回默认值）。

### system_configs - 系统配置表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 配置ID |
| config_key | varchar(100) | UNIQUE, NOT NULL | 配置键 |
| value | jsonb | NOT NULL | 配置值（JSON） |
| updated_by | uint64 | | 最后更新者ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

**已定义配置键**：

| 配置键 | 常量 | 值类型 | 说明 |
|--------|------|--------|------|
| `default_avatar_pool` | `ConfigKeyDefaultAvatarPool` | `DefaultAvatarPoolConfig` | 默认头像池（avatars 数组 + strategy） |
| `domain_encrypt_config` | `ConfigKeyDomainEncrypt` | `DomainEncryptConfig` | 域名加密（AES 密钥 + XOR 混淆 + 加密记录） |
| `admin_security_settings` | `ConfigKeyAdminSecurity` | `AdminSecuritySettings` | 管理员安全策略（登录锁定次数/时长） |

### id_counters - 编号计数器表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| name | varchar(50) | PK | 计数器名称（tenant/user/group） |
| tenant_id | uint64 | PK, DEFAULT 0 | 租户ID（0=全局计数器） |
| next_id | bigint | NOT NULL, DEFAULT 1 | 下一个编号 |

复合主键 `(name, tenant_id)`，用于为 tenant_no、user_no、group_no 生成连续递增编号。

---

## 2. 用户模块

### users - 用户表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 用户ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| user_no | bigint | NOT NULL, DEFAULT 0 | 租户内展示编号（连续递增） |
| username | varchar(12) | UNIQUE(tenant_id,username), NOT NULL | 用户名（prefix + 随机数字） |
| phone | varchar(20) | UNIQUE(tenant_id,phone) WHERE NOT NULL | 手机号（NULL=未设置） |
| password_hash | varchar(255) | NOT NULL | 密码哈希（bcrypt） |
| nickname | varchar(50) | NOT NULL | 昵称 |
| avatar_url | varchar(500) | | 头像URL |
| status | varchar(20) | DEFAULT 'active' | 状态: active/disabled/deleted |
| gender | varchar(10) | | 性别: male/female/other |
| signature | varchar(200) | | 个性签名 |
| birthday | timestamp | | 生日 |
| register_source | varchar(20) | DEFAULT 'admin' | 注册来源: android/ios/admin |
| register_ip | varchar(50) | | 注册IP |
| last_login_at | timestamp | | 最近登录时间 |
| last_login_ip | varchar(50) | | 最近登录IP |
| can_view_security_info | boolean | DEFAULT false | 可查看他人安全信息 |
| allow_friend_request | boolean | DEFAULT true | 允许好友请求 |
| deactivated_at | timestamp | | 注销时间 |
| deactivated_nickname | varchar(50) | | 注销前昵称（历史消息展示） |
| deactivated_avatar | varchar(500) | | 注销前头像（历史消息展示） |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### user_devices - 用户设备表

继承 `BaseModel`（非 TenantBaseModel）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 设备ID |
| user_id | uint64 | INDEX, NOT NULL | 用户ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| device_id | varchar(100) | INDEX, NOT NULL | 设备唯一标识 |
| device_type | varchar(20) | NOT NULL | 设备类型: ios/android/web |
| device_name | varchar(100) | | 设备名称 |
| device_model | varchar(100) | | 设备型号（如 iPhone 15 Pro） |
| os_version | varchar(50) | | 系统版本（如 iOS 17.2） |
| app_version | varchar(50) | | 应用版本（如 1.0.0） |
| push_token | varchar(500) | | 推送token |
| push_encrypt_key | varchar(100) | | 推送加密密钥（Base64 AES-256） |
| push_key_version | uint | DEFAULT 0 | 推送密钥版本号 |
| last_login_ip | varchar(50) | | 最近登录IP |
| ip_location | varchar(100) | | IP地理位置 |
| last_active_at | timestamp | AUTO | 最后活跃时间 |
| is_online | boolean | DEFAULT false | 是否在线 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### user_device_login_logs - 设备登录日志表

继承 `BaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 日志ID |
| user_id | uint64 | INDEX(idx_user_login_time), NOT NULL | 用户ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| device_id | varchar(100) | INDEX | 设备ID |
| device_type | varchar(20) | | 设备类型 |
| device_name | varchar(100) | | 设备名称 |
| device_model | varchar(100) | | 设备型号 |
| os_version | varchar(50) | | 系统版本 |
| app_version | varchar(50) | | 应用版本 |
| login_ip | varchar(50) | | 登录IP |
| ip_location | varchar(100) | | IP地理位置 |
| user_agent | varchar(500) | | User-Agent |
| login_at | timestamp | INDEX(idx_user_login_time), NOT NULL | 登录时间 |
| logout_at | timestamp | | 登出时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### user_notification_settings - 用户通知设置表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 设置ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| user_id | uint64 | UNIQUE(tenant_id,user_id), NOT NULL | 用户ID |
| browser_notification_enabled | boolean | DEFAULT true | 浏览器通知开关 |
| sound_enabled | boolean | DEFAULT true | 声音通知开关 |
| dnd_enabled | boolean | DEFAULT false | 免打扰模式开关 |
| dnd_start_time | varchar(5) | DEFAULT '22:00' | 免打扰开始时间（HH:MM） |
| dnd_end_time | varchar(5) | DEFAULT '08:00' | 免打扰结束时间（HH:MM） |
| priority_override_dnd | boolean | DEFAULT true | 重要消息突破免打扰 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 3. 好友模块

### friend_requests - 好友申请表

继承 `TenantBaseModel`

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

继承 `TenantBaseModel`，双向存储（user_a_id < user_b_id）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 关系ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| user_a_id | uint64 | UNIQUE(tenant_id,user_a_id,user_b_id), NOT NULL | 用户A(较小ID) |
| user_b_id | uint64 | UNIQUE(tenant_id,user_a_id,user_b_id), NOT NULL | 用户B(较大ID) |
| status | varchar(20) | DEFAULT 'accepted' | 状态: accepted/deleted/blocked |
| blocked_by | uint64 | | 拉黑发起者ID |
| a_remark_b | varchar(50) | | A给B的备注 |
| b_remark_a | varchar(50) | | B给A的备注 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

---

## 4. 群组模块

### groups - 群组表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 群组ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| group_no | bigint | NOT NULL, DEFAULT 0 | 群编号（租户内连续递增） |
| status | varchar(20) | DEFAULT 'normal' | 状态: normal/banned/dissolved |
| ban_reason | varchar(500) | | 封禁原因 |
| name | varchar(100) | NOT NULL | 群名称 |
| avatar_url | varchar(500) | | 群头像 |
| owner_id | uint64 | INDEX, NOT NULL | 群主ID |
| description | varchar(500) | | 群简介 |
| announcement | text | | 群公告 |
| announcement_updated_at | timestamp | | 公告更新时间 |
| private_chat_enabled | boolean | DEFAULT true | 允许成员私聊 |
| all_mute | boolean | DEFAULT false | 全体禁言 |
| join_verification | boolean | DEFAULT false | 进群需验证 |
| allow_member_invite | boolean | DEFAULT true | 允许成员邀请 |
| invite_verification | boolean | DEFAULT false | 邀请需审核 |
| allow_member_change_nickname | boolean | DEFAULT true | 允许修改群昵称 |
| allow_member_upload_file | boolean | DEFAULT true | 允许成员上传群文件 |
| show_member_role | boolean | DEFAULT false | 展示身份标识 |
| member_count | int | DEFAULT 0 | 成员数量 |
| max_member_count | int | DEFAULT 500 | 最大成员数 |
| allow_search | boolean | DEFAULT true | 允许被搜索 |
| group_code | varchar(20) | UNIQUE(tenant_id,group_code) | 群号（8位随机数字） |
| group_qr_url | varchar(500) | | 群二维码URL |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### group_members - 群成员表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 成员ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| group_id | uint64 | UNIQUE(group_id,user_id), NOT NULL | 群组ID |
| user_id | uint64 | UNIQUE(group_id,user_id), INDEX, NOT NULL | 用户ID |
| role | varchar(20) | DEFAULT 'member' | 角色: owner/admin/member |
| nickname_in_group | varchar(50) | | 群内昵称 |
| is_muted | boolean | DEFAULT false | 是否禁言 |
| muted_until | timestamp | | 禁言截止时间 |
| joined_at | timestamp | AUTO | 加入时间 |
| pending_owner_transfer | boolean | DEFAULT false | 待确认群主转让 |
| transfer_from_user_id | uint64 | | 转让来源用户ID |
| last_read_announcement_at | timestamp | | 最后阅读公告时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### group_join_requests - 入群申请表

继承 `TenantBaseModel`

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

继承 `TenantBaseModel`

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

### group_events - 群事件记录表

继承 `BaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 事件ID |
| tenant_id | uint64 | INDEX, NOT NULL | 租户ID |
| group_id | uint64 | INDEX, NOT NULL | 群组ID |
| event_type | varchar(30) | INDEX, NOT NULL | 事件类型 |
| operator_id | uint64 | INDEX, NOT NULL | 操作人ID（系统=0） |
| target_user_id | uint64 | INDEX | 目标用户ID |
| old_value | varchar(500) | | 旧值 |
| new_value | varchar(500) | | 新值 |
| extra | text | | 额外信息（JSON） |
| ip_address | varchar(50) | | 操作IP |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

**事件类型 (event_type)**：

| 分类 | 事件类型 | 说明 |
|------|----------|------|
| 成员 | member_joined | 成员加入 |
| 成员 | member_left | 成员退出 |
| 成员 | member_kicked | 成员被踢 |
| 成员 | member_deactivated | 成员注销退出 |
| 成员 | member_invited | 成员被邀请 |
| 成员 | member_muted / member_unmuted | 禁言/解禁 |
| 角色 | admin_set / admin_removed | 设置/取消管理员 |
| 角色 | owner_transfer | 转让群主 |
| 设置 | all_mute | 全体禁言开关 |
| 设置 | join_verify | 入群验证开关 |
| 设置 | private_chat | 群私聊开关 |
| 设置 | member_upload | 成员上传权限开关 |
| 设置 | member_nickname | 成员改昵称权限开关 |
| 设置 | show_member_role | 展示身份标识开关 |
| 信息 | name_changed / avatar_changed / desc_changed | 修改群名/头像/简介 |
| 信息 | announcement_set | 发布公告 |
| 生命周期 | group_created / group_dismissed | 群创建/解散 |
| 生命周期 | group_banned / group_unbanned | 群封禁/解封 |
| 文件 | file_uploaded / file_deleted | 上传/删除群文件 |
| 消息 | message_revoked | 管理员撤回消息 |

---

## 5. 会话模块

### conversations - 会话表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 会话ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| type | varchar(20) | NOT NULL | 类型: single/group/system |
| peer_user_id | uint64 | INDEX | 单聊对方ID（废弃，改用 settings 表） |
| group_id | uint64 | INDEX | 群聊群ID |
| is_official | boolean | DEFAULT false | 是否官方会话（系统会话） |
| system_name | varchar(50) | | 系统会话名称 |
| system_avatar | varchar(255) | | 系统会话头像URL |
| last_seq | bigint | DEFAULT 0 | 最后消息序号 |
| last_msg_at | timestamp | | 最后消息时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### conversation_user_settings - 会话用户设置表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 设置ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| conversation_id | uint64 | UNIQUE(conv_id,user_id), NOT NULL | 会话ID |
| user_id | uint64 | UNIQUE(conv_id,user_id), INDEX, NOT NULL | 用户ID |
| pinned | boolean | DEFAULT false | 是否置顶 |
| muted | boolean | DEFAULT false | 是否免打扰 |
| archived | boolean | DEFAULT false | 是否归档 |
| cleared_seq | bigint | DEFAULT 0 | 清空游标 |
| cleared_at | timestamp | | 清空时间 |
| join_seq | bigint | DEFAULT 0 | 入群消息序号 |
| last_read_seq | bigint | DEFAULT 0 | 最后已读序号 |
| last_read_at | timestamp | | 最后已读时间 |
| unread_count | int | DEFAULT 0 | 未读消息数 |
| draft | text | | 草稿内容 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### conversation_read_events - 会话已读事件表

独立字段定义（无软删除）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 事件ID |
| conversation_id | uint64 | UNIQUE(conv_id,user_id,read_seq), NOT NULL | 会话ID |
| user_id | uint64 | UNIQUE(conv_id,user_id,read_seq), NOT NULL | 用户ID |
| read_seq | bigint | UNIQUE(conv_id,user_id,read_seq), NOT NULL | 已读序号 |
| read_at | timestamp | NOT NULL | 已读时间 |

用于记录每次标记已读的时间点，计算每条消息的独立已读时间。

---

## 6. 消息模块

### messages - 消息表

独立字段定义（无软删除，使用 is_revoked / is_admin_deleted 标记）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 消息ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| conversation_id | uint64 | UNIQUE(conv_id,seq), NOT NULL | 会话ID |
| seq | bigint | UNIQUE(conv_id,seq), NOT NULL | 消息序号 |
| sender_id | uint64 | INDEX, NOT NULL | 发送者ID |
| type | varchar(20) | NOT NULL | 消息类型 |
| content | jsonb | | 消息内容 |
| created_at | timestamp | INDEX, AUTO | 创建时间 |
| is_revoked | boolean | DEFAULT false | 是否已撤回 |
| revoked_by | uint64 | | 撤回者ID |
| revoked_at | timestamp | | 撤回时间 |
| original_content | jsonb | | 原始内容（撤回后，仅管理后台可见） |
| is_admin_deleted | boolean | DEFAULT false | 管理员删除标记 |
| admin_deleted_by | uint64 | | 管理员删除操作者ID |
| admin_deleted_at | timestamp | | 管理员删除时间 |
| at_user_ids | jsonb | | @用户ID列表 |
| at_all | boolean | DEFAULT false | 是否@所有人 |
| client_id | varchar(64) | UNIQUE(conv_id,client_id) WHERE NOT NULL | 客户端消息ID（幂等校验） |
| reply_to_id | uint64 | INDEX | 引用回复的消息ID |
| reply_to | jsonb | | 引用消息快照（JSON） |

**消息类型 (type)**：text / image / audio / video / file / contact_card / favorite / system

**消息内容结构 (content)**：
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
  "contact_username": "联系人用户名",
  "sender_role": "owner",
  "favorite_id": 456,
  "from_group_file": false,
  "system_msg": "系统消息文本",
  "system_msg_data": { "type": "member_joined", "actor_id": 1, "..." }
}
```

**引用消息快照 (reply_to)**：
```json
{
  "message_id": 100,
  "sender_id": 1,
  "sender_name": "昵称",
  "type": "text",
  "preview": "消息预览（前50字）",
  "is_revoked": false,
  "is_deleted": false
}
```

### message_read_receipts - 消息已读回执表

独立字段定义

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 回执ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| conversation_id | uint64 | INDEX, NOT NULL | 会话ID |
| message_id | uint64 | INDEX, NOT NULL | 消息ID |
| user_id | uint64 | INDEX, NOT NULL | 读取者ID |
| read_at | timestamp | AUTO | 读取时间 |

### message_reactions - 消息表态表

独立字段定义（无软删除）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 表态ID |
| tenant_id | uint64 | UNIQUE(tenant,msg,user,emoji), NOT NULL | 私域ID |
| message_id | uint64 | UNIQUE(tenant,msg,user,emoji), INDEX, NOT NULL | 消息ID |
| user_id | uint64 | UNIQUE(tenant,msg,user,emoji), NOT NULL | 用户ID |
| emoji | varchar(20) | UNIQUE(tenant,msg,user,emoji), INDEX, NOT NULL | 表情符号 |
| created_at | timestamp | AUTO | 创建时间 |

**预设表情**：👍 ❤️ 😂 😮 😢 😡

### favorites - 收藏表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 收藏ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| user_id | uint64 | INDEX, NOT NULL | 用户ID |
| type | varchar(20) | NOT NULL | 内容类型 |
| content | jsonb | | 收藏内容（复用 MessageContent） |
| from_msg_id | uint64 | | 来源消息ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### user_deleted_messages - 用户删除消息表

独立字段定义（无软删除）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 记录ID |
| user_id | uint64 | UNIQUE(user_id,message_id), NOT NULL | 用户ID |
| message_id | uint64 | UNIQUE(user_id,message_id), NOT NULL | 消息ID |
| created_at | timestamp | AUTO | 创建时间 |

记录用户单方删除的消息，仅影响该用户可见性。

### message_outbox - 消息发件箱表

独立字段定义（Outbox 模式，保证消息广播可靠性）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 记录ID |
| message_id | uint64 | INDEX, NOT NULL | 消息ID |
| conversation_id | uint64 | NOT NULL | 会话ID |
| payload | bytea | | 预构建广播内容 |
| status | smallint | NOT NULL, DEFAULT 0 | 状态: 0=待发布, 1=已发布, 2=失败 |
| retry_count | smallint | NOT NULL, DEFAULT 0 | 重试次数 |
| next_retry_at | timestamp | | 下次重试时间 |
| last_error | varchar(256) | | 最后错误信息 |
| created_at | timestamp | AUTO | 创建时间 |

与消息在同一 DB 事务内写入，后台 Worker 轮询 pending/failed 记录发布到广播通道。

---

## 7. 通话模块

### rtc_calls - 通话记录表

继承 `TenantBaseModel`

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
| accepted_at | timestamp | | 接通时间 |
| ended_at | timestamp | | 结束时间 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

**通话状态 (status)**：ringing / accepted / rejected / ended / canceled / timeout / busy

---

## 8. 文件与安全

### file_records - 文件记录表

独立字段定义（记录所有发送的媒体文件）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 文件ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| user_id | uint64 | INDEX, NOT NULL | 上传者ID |
| message_id | uint64 | INDEX | 关联消息ID |
| file_type | varchar(20) | INDEX, NOT NULL | 文件类型: image/video/audio/file |
| file_name | varchar(500) | | 文件名 |
| file_size | bigint | | 文件大小(字节) |
| mime_type | varchar(100) | | MIME类型 |
| url | varchar(1000) | NOT NULL | 文件URL |
| created_at | timestamp | INDEX, AUTO | 创建时间 |

### reports - 举报记录表

继承 `TenantBaseModel`

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 举报ID |
| tenant_id | uint64 | INDEX, NOT NULL | 私域ID |
| reporter_id | uint64 | INDEX, NOT NULL | 举报人ID |
| target_type | varchar(20) | NOT NULL | 类型: user/group/message |
| target_id | uint64 | INDEX, NOT NULL | 被举报对象ID |
| reason | varchar(500) | NOT NULL | 举报原因 |
| evidence | text | | 证据（图片URL等，JSON数组） |
| status | varchar(20) | DEFAULT 'pending' | 状态: pending/resolved/rejected |
| handler_id | uint64 | | 处理人（管理员ID） |
| handle_note | varchar(500) | | 处理备注 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |
| deleted_at | timestamp | INDEX | 软删除时间 |

### login_failure_logs - 登录失败日志表

独立字段定义（无软删除）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 日志ID |
| tenant_id | uint64 | INDEX | 私域ID（0=管理员登录） |
| target_type | varchar(10) | INDEX | 目标类型: user/admin |
| target_id | uint64 | INDEX | 匹配到的用户/管理员ID |
| login_account | varchar(100) | INDEX | 输入的账号 |
| failure_reason | varchar(50) | | 原因: password_error/locked/disabled/captcha_failed/tenant_banned |
| ip | varchar(50) | INDEX | IP地址 |
| user_agent | varchar(500) | | User-Agent |
| created_at | timestamp | INDEX | 创建时间 |

---

## 9. 管理后台

### admin_users - 管理员表

独立字段定义

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 管理员ID |
| tenant_id | uint64 | INDEX, NULL | 私域ID（NULL=平台管理员） |
| username | varchar(50) | UNIQUE, NOT NULL | 用户名 |
| password_hash | varchar(255) | NOT NULL | 密码哈希 |
| nickname | varchar(50) | | 昵称 |
| permissions | jsonb | | 权限配置 |
| status | varchar(20) | DEFAULT 'active' | 状态: active/disabled |
| last_login_at | timestamp | | 最后登录时间 |
| last_login_ip | varchar(50) | | 最后登录IP |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

**权限配置 (permissions)**：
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

独立字段定义

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 角色ID |
| name | varchar(50) | UNIQUE, NOT NULL | 角色名称 |
| permissions | jsonb | | 权限配置（同 admin_users） |
| description | varchar(255) | | 角色描述 |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### admin_audit_logs - 审计日志表

独立字段定义（无软删除，追加写入）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 日志ID |
| admin_id | uint64 | INDEX, NOT NULL | 管理员ID |
| tenant_id | uint64 | INDEX | 私域ID |
| action | varchar(20) | NOT NULL | 操作类型 |
| target_type | varchar(30) | NOT NULL | 目标类型 |
| target_id | uint64 | | 目标ID |
| query | jsonb | | 查询条件 |
| ip | varchar(50) | | IP地址 |
| user_agent | varchar(500) | | User-Agent |
| created_at | timestamp | INDEX, AUTO | 创建时间 |

**操作类型 (action)**：view / search / export / handle_report / update_status / reset_password / update_security_perm / kick_user / dismiss_group / ban_group / unban_group / create_user / delete_message / kick_group_member / mute_group_member / unmute_group_member / batch_create_users / import_csv_users / delete_group_file / force_deactivate / update_security_settings / delete_user / create_tenant / update_tenant / update_tenant_status / create_admin / update_admin / update_admin_status / delete_admin / create_tenant_admin / update_tenant_admin / update_tenant_admin_status / delete_tenant_admin / update_tenant_settings / create_announcement / update_announcement / publish_announcement / delete_announcement

**目标类型 (target_type)**：user / group / conversation / message / report / tenant / admin / announcement

### announcements - 系统公告表

独立字段定义

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 公告ID |
| tenant_id | uint64 | INDEX | 私域ID(NULL=全局) |
| title | varchar(200) | NOT NULL | 公告标题 |
| content | text | NOT NULL | 公告内容 |
| status | varchar(20) | DEFAULT 'draft' | 状态: draft/published |
| published_at | timestamp | | 发布时间 |
| created_by | uint64 | INDEX | 创建者ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### sensitive_words - 敏感词表

独立字段定义

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 敏感词ID |
| tenant_id | uint64 | INDEX | 私域ID(NULL=全局) |
| word | varchar(200) | NOT NULL | 敏感词 |
| level | varchar(20) | DEFAULT 'medium' | 级别: low/medium/high |
| replacement | varchar(200) | | 替换词 |
| status | varchar(20) | DEFAULT 'active' | 状态: active/disabled |
| created_by | uint64 | INDEX | 创建者ID |
| created_at | timestamp | AUTO | 创建时间 |
| updated_at | timestamp | AUTO | 更新时间 |

### invite_codes - 邀请码表

继承 `TenantBaseModel`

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

## 10. 中心控制台

### tenant_nodes - 子节点表

独立字段定义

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

独立字段定义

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

独立字段定义（追加写入）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | uint64 | PK, AUTO_INCREMENT | 记录ID |
| operator_id | uint64 | INDEX, NOT NULL | 操作管理员ID |
| action | varchar(50) | INDEX, NOT NULL | 操作类型 |
| target_type | varchar(50) | | 目标类型（node/tenant/binding） |
| target_id | varchar(64) | | 目标ID |
| before | jsonb | | 变更前内容 |
| after | jsonb | | 变更后内容 |
| meta | jsonb | | 额外信息（IP/UA/原因） |
| created_at | timestamp | INDEX, AUTO | 创建时间 |

---

## 索引说明

### 手动创建的索引（migrate.go CreateIndexes）

| 表 | 索引名 | 字段/条件 | 说明 |
|----|--------|-----------|------|
| messages | idx_messages_conv_seq | conversation_id, seq (UNIQUE) | 消息排序，防并发重复 seq |
| messages | idx_messages_tenant_created | tenant_id, created_at DESC | 按私域+时间查询 |
| messages | idx_messages_conv_client | conversation_id, client_id (UNIQUE WHERE NOT NULL) | 客户端幂等校验 |
| conversation_user_settings | idx_conv_settings_user_pinned | user_id, pinned DESC, updated_at DESC | 会话列表排序 |
| group_events | idx_group_events_group_time | group_id, created_at DESC | 群事件按时间查询 |
| group_events | idx_group_events_target_time | target_user_id, created_at DESC WHERE NOT NULL | 按目标用户查询 |
| groups | idx_groups_tenant_group_code | tenant_id, group_code (UNIQUE WHERE NOT NULL) | 群号租户内唯一 |
| groups | idx_groups_tenant_group_no | tenant_id, group_no (UNIQUE WHERE > 0) | 群编号唯一 |
| group_members | idx_group_members_user | user_id | 用户加入的群列表 |
| friend_requests | idx_friend_requests_from_to_status | from_user_id, to_user_id, status | 待处理申请查询 |
| users | idx_users_tenant_created | tenant_id, created_at DESC | 趋势统计 |
| users | idx_tenant_phone | tenant_id, phone (UNIQUE WHERE NOT NULL) | 手机号部分唯一 |
| users | idx_users_tenant_user_no | tenant_id, user_no (UNIQUE WHERE > 0) | 用户编号唯一 |
| tenants | idx_tenants_tenant_no | tenant_no (UNIQUE WHERE > 0) | 租户编号唯一 |
| rtc_calls | idx_rtc_calls_from_user_status | tenant_id, from_user_id, status | 用户活跃通话 |
| rtc_calls | idx_rtc_calls_to_user_status | tenant_id, to_user_id, status | 用户活跃通话 |
| message_outbox | idx_outbox_pending | status, next_retry_at WHERE status IN (0,2) | Worker 轮询 |

### 软删除

所有包含 `deleted_at` 字段的表支持 GORM 软删除，查询自动添加 `deleted_at IS NULL` 条件。

**注意**：JOIN 查询时需手动添加软删除条件，GORM 自动条件仅对主表生效。

---

## 统计摘要

| 维度 | 数量 |
|------|------|
| 总表数 | 36 |
| 继承 TenantBaseModel 的表 | 12 |
| 继承 BaseModel 的表 | 5 |
| 独立字段定义的表 | 19 |
| 支持软删除的表 | 17 |
| 手动索引 | 17 |

---

*最后更新: 2026-04-08*
