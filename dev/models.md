# 开发文档 - 数据模型

> 更新时间：2026-03-11

## 4. 数据模型（DB 表设计）

字段为建议最小集合，实际可加索引/冗余字段提升性能。
必须字段：tenant_id 贯穿 user/group/conversation/message。
完整 Schema 详见 `docs/DATABASE.md`。

### 4.1 tenants（私域）

id (pk)

code (unique) 私域编码（登录/注册必填）

username_prefix 2~4 位前缀

系统私域（tenant_id=1）：
- code 为空
- 登录/注册未输入私域编码时默认进入系统私域

default_password_hash

status active/ban

created_at

### 4.2 users

id (pk)

tenant_id (idx)

username (unique within tenant) 最长 12 位：prefix + 随机数字后缀（安全随机，禁止顺序递增；冲突重试）

phone (unique within tenant optional)

password_hash

nickname

avatar_url

gender 性别（male/female/other/空）

signature 个性签名（最多200字符）

birthday 生日（date 类型，YYYY-MM-DD）

status active/disabled

created_at

### 4.3 friend_requests

id (pk)

tenant_id (idx)

from_user_id (idx)

to_user_id (idx)

note

status pending/accepted/rejected/canceled

created_at, handled_at

### 4.4 friend_relations（对称存储或单表双向）

推荐：一条关系存两端状态（更易查）

id (pk)

tenant_id (idx)

user_a_id (idx)

user_b_id (idx)

status ACCEPTED/DELETED/BLOCKED

blocked_by nullable

created_at, updated_at

### 4.5 conversations

id (pk)

tenant_id (idx)

type SINGLE/GROUP/SYSTEM

peer_user_id (single)

group_id (group)

created_at

### 4.6 conversation_user_settings（会话-用户设置，含清空游标）

id (pk)

tenant_id (idx)

conversation_id (idx)

user_id (idx)

pinned bool

muted bool

cleared_seq bigint 或 cleared_at datetime

last_read_seq bigint（已读回执）

updated_at

deleted_at（软删除，用于单边删除会话）

### 4.7 messages（不可物理删，支持撤回）

id (pk)

tenant_id (idx)

conversation_id (idx)

seq bigint (idx) 会话内自增

sender_id

type TEXT/IMAGE/FILE/AUDIO/CONTACT_CARD/FAVORITE/SYSTEM

content json/text

created_at

is_revoked bool

revoked_by

revoked_at

original_content_for_admin（可与 content 分字段或单独表）

### 4.8 groups

id (pk)

tenant_id (idx)

name

avatar_url

owner_id

group_no (unique within tenant) 群号（自动生成，便于搜索）

allow_scan_search bool default true 是否允许扫码/群号搜索

private_chat_enabled bool default true

all_mute bool default false

join_verification bool default false

allow_member_change_nickname bool default true

invite_verification bool default false 非管理员邀请需审核

announcement_updated_at datetime 公告更新时间

created_at

### 4.9 group_members

id (pk)

tenant_id (idx)

group_id (idx)

user_id (idx)

role OWNER/ADMIN/MEMBER

nickname_in_group

is_muted bool

muted_until datetime null

last_read_announcement_at datetime 最后阅读公告时间

joined_at

4.9.1 group_files（群共享文件）

id (pk)

tenant_id (idx)

group_id (idx)

uploader_id (idx)

file_name

file_size

file_type (image/video/audio/file)

file_url

storage_key

created_at

deleted_at (soft delete)

### 4.10 rtc_calls（声网呼叫记录）

id (pk) call_id

tenant_id

from_user_id

to_user_id

media_type audio/video

channel

status ringing/accepted/rejected/ended/canceled/timeout

duration 通话时长（秒，仅接通后累计）

accepted_at 接通时间（nullable）

created_at, ended_at

### 4.11 admin_users（后台账号）

id

username

password_hash

permissions json

status

### 4.12 admin_audit_logs（强制）

id

admin_id

tenant_id

action view/search/export

target_type user/group/conversation

target_id

query json（time_range/keywords 等）

ip

created_at

### 4.13 group_admin_logs（群管理日志）

id

tenant_id

group_id

operator_id

action mute/unmute/kick/set_admin/unset_admin/transfer_owner/update_settings

target_user_id

payload json（变更明细，如设置开关/群公告/群名称等）

created_at

### 4.14 group_join_requests（入群申请）

id (pk)

tenant_id (idx)

group_id (idx)

user_id (idx)

note 申请备注

status pending/approved/rejected

handled_by 处理人 ID

created_at, handled_at

### 4.15 group_events（群事件审计）

id (pk)

tenant_id (idx)

group_id (idx)

event_type 21 种事件类型（成员/角色/群设置/群信息/生命周期）

operator_id

target_user_id

old_value json

new_value json

extra json

created_at

### 4.16 favorites（消息收藏）

id (pk)

tenant_id (idx)

user_id (idx)

message_id

conversation_id

created_at

### 4.17 user_devices（用户设备）

id (pk)

user_id (idx)

device_id

platform ios/android/web

push_token

device_info json

last_active_at

created_at

### 4.18 tenant_nodes（子节点注册表）- 中心控制台

id (pk)

node_id (unique) 节点标识

name

base_url

is_default bool

status active/draining/disabled

version

last_heartbeat_at

created_at, updated_at

### 4.19 tenant_bindings（租户-节点绑定）- 中心控制台

id (pk)

tenant_id (unique)

node_id

bound_by 操作人

bound_at

### 4.20 control_plane_audit_logs（控制台审计日志）

id (pk)

operator_id

action

target_type node/tenant/binding

target_id

before json

after json

meta json（ip/ua/reason）

created_at

### 4.21 system_configs（系统配置）

id (pk)

config_key (unique) 如 default_avatar_pool

value jsonb

created_at, updated_at

### 4.22 tenant_settings（私域设置）

id (pk)

tenant_id (unique)

max_text_length int（默认 5000）

max_image_size_mb int（默认 10）

max_file_size_mb int（默认 50）

created_at, updated_at
