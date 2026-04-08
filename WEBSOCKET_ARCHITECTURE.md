# WebSocket 架构设计文档

## 概述

本项目采用 **直连 WebSocket + IndexedDB** 架构实现消息系统，支持：

- 消息 seq 连续性校验
- Gap 检测与自动补拉
- 离线消息存储与恢复
- 断线自动重连
- 页面可见性感知（后台降频心跳）

## 核心设计原则

### 1. IndexedDB 作为权威存储

```
任何 UI/Store 状态都必须能被 IndexedDB + seq 重建
```

- 所有消息必须先写入 IndexedDB，再通知 UI 渲染
- lastSeq 只从 IndexedDB 读取
- UI 状态不可直接推进 seq

### 2. seq 连续性校验

```
seq 为 conversation_id 维度的全局递增值
由服务端生成，客户端只做校验、缓存、确认
```

seq 校验逻辑：
- `newSeq == lastSeq + 1` → 正常，写入 IndexedDB
- `newSeq > lastSeq + 1` → Gap（缺消息），缓存当前消息并触发 HTTP 补拉
- `newSeq <= lastSeq` → 重复/过期，忽略

### 3. 消息串行处理队列

所有消息处理通过 `messageQueue` (Promise 链) 串行执行，防止 TOCTOU 竞态：
- 读取 lastSeq 和写入 IndexedDB 在同一事务中完成
- Gap 补拉期间，后续消息缓存到 `pendingMessages` Map

## 架构图

```
┌─────────────────────────────────────────────────────────────┐
│                         Tab                                  │
│  ┌─────────┐    ┌──────────────┐    ┌─────────────────────┐ │
│  │   UI    │◄───│ WSManager    │◄───│    IndexedDB        │ │
│  │ (React) │    │ (单例)        │    │ (im_tenant_userId)  │ │
│  └─────────┘    └──────────────┘    └─────────────────────┘ │
│                        │                                     │
└────────────────────────│─────────────────────────────────────┘
                         │ WebSocket
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                       服务端 (Go)                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                     Hub                              │   │
│  │  - clients: Map<userId, Map<connId, Client>>        │   │
│  │  - 消息推送、在线状态管理                              │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 消息流程

### 接收消息流程

```
WebSocket 收到消息
       ↓
WSManager（串行队列）：
  1. 从 IndexedDB 读取 lastSeq
  2. seq 连续性校验
  3. 连续 → 写入 IndexedDB → 触发事件 → 更新 lastSeq
     不连续 → 缓存消息 → HTTP 补拉 → 批量写入 → 触发 CONVERSATION_UPDATED
       ↓
IndexedDB (权威存储)
       ↓
UI 渲染 (通过事件订阅)
```

### 发送消息流程

```
用户输入
   ↓
API 发送（POST /messages/send）
   ↓
成功 → 服务端返回消息
   ↓
WebSocket 推送真实消息
   ↓
写入 IndexedDB → 更新 UI
```

### 重连流程

```
WebSocket 重连成功
       ↓
从 IndexedDB 读取 lastSeq
       ↓
HTTP 拉取 lastSeq 之后的消息
       ↓
批量写入 IndexedDB
       ↓
更新 UI
```

## 文件结构

```
web/src/
├── utils/
│   ├── db.ts              # IndexedDB 消息存储层
│   ├── ws-manager.ts      # WebSocket 管理器（单例）
│   └── sync-service.ts    # 增量同步服务
├── stores/
│   └── unread.ts          # 未读消息状态（含 @me 追踪）
├── api/                   # 全部 HTTP API 客户端（14 个模块）
│   ├── client.ts          # Axios 基础客户端（自动刷新 token）
│   ├── auth.ts            # 认证
│   ├── users.ts           # 用户
│   ├── friends.ts         # 好友
│   ├── conversations.ts   # 会话
│   ├── messages.ts        # 消息
│   ├── groups.ts          # 群组
│   ├── upload.ts          # 文件上传（STS 直传 OSS）
│   ├── reactions.ts       # 表态
│   ├── rtc.ts             # 音视频通话
│   ├── sync.ts            # 增量同步
│   ├── reports.ts         # 举报
│   ├── security.ts        # 安全信息
│   └── index.ts           # 统一导出
└── pages/Messages/hooks/
    ├── useMessageEvents.ts  # WS 事件处理（27 种事件）
    ├── useMessageSend.ts    # 消息发送 + 乐观更新
    └── useMessageScroll.ts  # 滚动行为管理
```

## IndexedDB 存储结构

数据库名称：`im_{tenantId}_{userId}`（按账号隔离）

当前版本：**v3**（v3 升级时清除旧数据修复编码问题）

| Object Store | keyPath | 索引 | 说明 |
|-------------|---------|------|------|
| `messages` | `id` | `conversationSeq` [conversationId, seq], `conversationId` | 消息缓存 |
| `conversationMeta` | `conversationId` | - | 会话元数据（lastSeq） |
| `pendingMessages` | `tempId` | `conversationId` | 待发送消息（乐观更新） |
| `syncMeta` | `key='sync'` | - | 增量同步时间戳 |
| `groups` | `id` | - | 群组数据 |
| `groupMembers` | `id` (复合: `{groupId}_{userId}`) | `groupId`, `userId` | 群成员数据 |
| `friends` | `id` | `friendId` | 好友列表 |

## API 参考

### WSManager

```typescript
import { getWebSocketManager } from '@/utils/ws-manager'

const wsManager = getWebSocketManager()

// 连接
await wsManager.connect(tenantId, userId, token)

// 订阅事件
const unsubscribe = wsManager.on('MESSAGE_NEW', (data) => {
  console.log('新消息:', data)
})

// 断开连接
wsManager.disconnect()
```

### MessageDatabase

```typescript
import { getMessageDatabase } from '@/utils/db'

const db = await getMessageDatabase(tenantId, userId)

// 获取 lastSeq
const lastSeq = await db.getLastSeq(conversationId)

// 保存消息
await db.saveMessage(message)

// 获取消息历史
const messages = await db.getMessages(conversationId, {
  beforeSeq: 100,
  limit: 50
})
```

## 事件类型

### 消息事件

| 事件 | 说明 |
|------|------|
| `MESSAGE_NEW` | 新消息 |
| `MESSAGE_REVOKED` | 消息撤回 |
| `MESSAGE_DELETED` | 消息删除（单方删除） |

### 会话事件

| 事件 | 说明 |
|------|------|
| `CONVERSATION_UPDATED` | 会话更新（含 Gap 补拉批量消息） |
| `CONVERSATION_CLEARED` | 会话消息被清空 |
| `CONVERSATION_READ` | 会话已读状态变更 |

### 好友事件

| 事件 | 说明 |
|------|------|
| `FRIEND_REQUEST_NEW` | 新好友请求 |
| `FRIEND_STATUS_CHANGED` | 好友状态变更（上线/离线/删除/拉黑） |

### 群组事件

| 事件 | 说明 |
|------|------|
| `GROUP_CREATED` | 群组创建 |
| `GROUP_UPDATED` | 群信息更新 |
| `GROUP_DISMISSED` | 群解散 |
| `GROUP_MEMBER_JOINED` | 成员加入 |
| `GROUP_MEMBER_LEFT` | 成员离开 |
| `GROUP_SETTINGS_CHANGED` | 群设置变更（私聊开关、全员禁言等） |
| `GROUP_ANNOUNCEMENT_UPDATED` | 群公告更新 |
| `GROUP_OWNER_TRANSFERRED` | 群主转让 |
| `GROUP_MEMBER_MUTED` | 成员被禁言 |
| `GROUP_MEMBER_UNMUTED` | 成员被解除禁言 |
| `GROUP_ALL_MUTE_CHANGED` | 全员禁言状态变更 |

### 用户事件

| 事件 | 说明 |
|------|------|
| `USER_ONLINE` | 用户上线 |
| `USER_OFFLINE` | 用户下线 |
| `USER_PROFILE_UPDATED` | 用户资料更新（昵称/头像等） |

### RTC 音视频事件

| 事件 | 说明 |
|------|------|
| `RTC_CALL_INVITE` | 收到通话邀请 |
| `RTC_CALL_STATE` | 通话状态变更（接听/拒绝/结束） |

### 表态事件

| 事件 | 说明 |
|------|------|
| `REACTION_ADDED` | 添加表态 |
| `REACTION_REMOVED` | 移除表态 |

### 系统事件

| 事件 | 说明 |
|------|------|
| `CONNECTED` | WebSocket 已连接 |
| `DISCONNECTED` | WebSocket 已断开 |
| `ERROR` | 连接错误 |
| `FORCE_LOGOUT` | 强制登出（另一设备登录/被封禁） |

## 连接管理

### 重连机制

```typescript
// 配置
reconnectMaxAttempts = 50          // 最大重连次数
reconnectBaseDelay = 1000          // 基础重连延迟 (ms)
reconnectMaxDelay = 30000          // 最大重连延迟 (ms)
```

- **指数退避 + 随机抖动**：`delay = min(baseDelay × 2^(attempts-1), maxDelay) + random(0, 30%)`
  - 序列：1s → 2s → 4s → 8s → 16s → 30s (上限)
  - 30% 随机抖动防止服务端重启时所有客户端同时重连
- 非正常关闭（code !== 1000 且 code !== 4001）时自动重连
- 达到最大重连次数后强制登出跳转登录页
- **重连前刷新 token**，避免因 token 过期导致无限重连

### 关闭码

| 关闭码 | 含义 | 行为 |
|--------|------|------|
| `1000` | 正常关闭 | 不重连 |
| `4001` | 被踢下线（另一设备登录） | 不重连，触发 FORCE_LOGOUT |
| 其他 | 异常断开 | 自动重连 |

### 心跳检测

```typescript
heartbeatIntervalVisible = 30000   // 30 秒（页面可见时）
heartbeatIntervalHidden = 120000   // 2 分钟（页面后台时）
```

- 定期发送 `{ event: 'ping', data: {} }` 消息保持连接
- 服务端 60 秒未收到消息判定离线
- **页面可见性感知**：后台标签页降低心跳频率节省资源
- 切回前台时恢复心跳频率并检查连接状态

### 页面可见性处理

- **切到后台**：心跳降频至 120s，暂停重连尝试
- **切回前台**：恢复心跳至 30s，重置重连计数器，检查连接状态并自动恢复
- **页面关闭/刷新**：beforeunload 事件主动关闭 WebSocket（code 1000），让服务端快速清理

## 错误处理

| 错误场景 | 处理方式 |
|---------|---------|
| WebSocket 连接失败 | 指数退避重连（最多 50 次） |
| seq 不连续 (Gap) | 缓存当前消息 → HTTP 补拉缺失消息 → 批量写入 IndexedDB |
| IndexedDB 写入失败 | 重试 + 日志记录 |
| Token 过期 | 自动刷新 token 后重连 |
| 凭据完全失效 | 清除本地状态，跳转登录页 |
| 超过最大重连次数 | 放弃重连，强制登出 |

## 浏览器兼容性

| 特性 | Chrome | Firefox | Safari | Edge |
|------|--------|---------|--------|------|
| WebSocket | ✅ | ✅ | ✅ | ✅ |
| IndexedDB | ✅ | ✅ | ✅ | ✅ |

---

*更新时间: 2026-03-11*
*版本: v3.0 (同步代码实现)*
