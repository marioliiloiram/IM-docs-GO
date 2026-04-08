# Web 前端开发指南

## 快速开始

### 1. 安装依赖

```bash
cd web
npm install
```

### 2. 配置环境变量

复制 `.env.example` 到 `.env.local` 并根据需要修改：

```env
VITE_API_BASE_URL=/api/v1
VITE_WS_URL=ws://localhost:8080/ws
VITE_TENANT_CODE=111111
```

### 3. 启动开发服务器

```bash
npm run dev
```

访问 http://localhost:3000

#### 局域网访问（手机/其他电脑）

建议对外监听并固定端口：

```bash
npm run dev -- --host 0.0.0.0 --port 3000
```

然后用开发机的 **IPv4 地址** 访问：

```
http://<你的局域网IP>:3000/
```

常见问题排查：
- 仍是 `ERR_ADDRESS_UNREACHABLE`：确认两台设备同一 Wi‑Fi，路由器未开启“AP/客户端隔离”
- 只在本机可访问：检查 Windows 防火墙是否放行 3000 端口
- API 调不通：把 `VITE_API_BASE_URL` 改为 `http://<后端IP>:<端口>/api/v1`

### 4. 构建生产版本

```bash
npm run build
npm run preview  # 预览生产构建
```

## 项目架构

### 目录结构说明

```
src/
├── api/              # API 接口层
│   ├── client.ts     # Axios 客户端（拦截器、Token 管理）
│   ├── auth.ts       # 认证相关 API
│   ├── users.ts      # 用户相关 API
│   ├── messages.ts   # 消息相关 API
│   ├── conversations.ts  # 会话相关 API
│   ├── friends.ts    # 好友相关 API
│   ├── groups.ts     # 群组相关 API
│   ├── upload.ts     # 文件上传 API
│   ├── reactions.ts  # 表态相关 API
│   ├── rtc.ts        # 音视频通话 API
│   ├── reports.ts    # 举报相关 API
│   ├── security.ts   # 安全信息 API
│   └── sync.ts       # 增量同步 API
├── components/       # 可复用组件
│   ├── AudioRecorder/  # 语音录制组件
│   └── EmojiPicker/    # 表情选择器组件
├── layouts/          # 布局组件
│   └── MainLayout/   # 主布局（顶部导航 + 侧边菜单）
├── pages/            # 页面组件
│   ├── Login/        # 登录页
│   ├── Register/     # 注册页
│   ├── TenantVerify/ # 私域验证页
│   ├── Messages/     # 消息页（会话列表 + 聊天界面）
│   ├── Friends/      # 好友页（好友列表 + 好友请求）
│   ├── Groups/       # 群组页（群列表 + 群详情）
│   ├── Favorites/    # 收藏夹页
│   └── Profile/      # 个人中心
├── stores/           # Zustand 状态管理
│   ├── auth.ts       # 认证状态（用户信息、Token）
│   └── unread.ts     # 未读计数 + @me 追踪
├── types/            # TypeScript 类型定义
│   └── index.ts      # 全局类型（User, Message, Conversation 等）
├── utils/            # 工具函数
│   ├── ws-manager.ts # WebSocket 管理器（单例，seq 校验 + Gap 补拉）
│   ├── db.ts         # IndexedDB 存储层（7 个 Object Store）
│   ├── sync-service.ts # 增量同步服务
│   └── oss.ts        # OSS URL 处理工具
├── App.tsx           # 根组件（路由配置）
├── main.tsx          # 应用入口
└── index.css         # 全局样式
```

### 核心模块详解

#### 1. API 客户端 (`api/client.ts`)

**功能**:
- 基于 Axios 封装
- 自动添加 Authorization 头
- Token 过期自动刷新
- 统一错误处理

**使用示例**:
```typescript
import apiClient from '@/api/client'

// GET 请求
const response = await apiClient.get('/users/profile')

// POST 请求
const response = await apiClient.post('/messages', { content: 'Hello' })

// 上传文件
const formData = new FormData()
formData.append('file', file)
const response = await apiClient.upload('/upload/image', formData)
```

#### 2. WebSocket 管理器 (`utils/ws-manager.ts`)

**功能**:
- 单例模式
- 自动重连（最多 50 次，指数退避 + 30% 随机抖动）
- 心跳检测（前台 30s / 后台 120s，页面可见性感知）
- 事件订阅/发布机制（27 种事件类型）
- seq 连续性校验 + Gap 自动 HTTP 补拉
- IndexedDB 持久化

**使用示例**:
```typescript
import { getWebSocketManager } from '@/utils/ws-manager'

const wsManager = getWebSocketManager()

// 连接
await wsManager.connect(tenantId, userId, token)

// 订阅事件
const unsubscribe = wsManager.on('MESSAGE_NEW', (data) => {
  console.log('新消息:', data)
})

// 取消订阅
unsubscribe()

// 断开连接
wsManager.disconnect()
```

详见 `docs/WEBSOCKET_ARCHITECTURE.md`。

#### 3. 状态管理 (`stores/auth.ts`)

**功能**:
- 基于 Zustand
- 持久化到 localStorage
- 管理用户信息和 Token

**使用示例**:
```typescript
import { useAuthStore } from '@/stores/auth'

function MyComponent() {
  const { user, isAuthenticated, setAuth, clearAuth, setUser } = useAuthStore()

  // 设置认证信息
  setAuth(userData, accessToken, refreshToken)

  // 更新用户信息
  setUser(newUserData)

  // 清除认证（退出登录）
  clearAuth()

  return <div>{user?.nickname}</div>
}
```

#### 4. 可复用组件

##### AudioRecorder (`components/AudioRecorder`)

**功能**:
- 基于 MediaRecorder API 录音
- 支持 webm/mp4 格式（自动检测浏览器支持）
- 最长录制 60 秒
- 录音界面：红点闪烁 + 计时显示
- 预览界面：试听、重录、发送

**使用示例**:
```typescript
import AudioRecorder from '@/components/AudioRecorder'

function ChatInput() {
  const [showRecorder, setShowRecorder] = useState(false)

  const handleSendAudio = async (audioBlob: Blob, duration: number) => {
    // 1. 上传到 OSS
    const uploadResponse = await uploadApi.uploadAudio(audioBlob)
    // 2. 发送消息
    await messagesApi.send({
      conversation_id: 1,
      type: 'audio',
      content: { url: uploadResponse.data.url, duration }
    })
    setShowRecorder(false)
  }

  return showRecorder ? (
    <AudioRecorder
      onSend={handleSendAudio}
      onCancel={() => setShowRecorder(false)}
    />
  ) : (
    <Button icon={<AudioOutlined />} onClick={() => setShowRecorder(true)} />
  )
}
```

##### EmojiPicker (`components/EmojiPicker`)

**功能**:
- 8 个表情分类（常用、情绪、手势、爱心、动物、食物、活动、符号）
- 点击表情插入到输入框
- 点击外部自动关闭

**使用示例**:
```typescript
import EmojiPicker from '@/components/EmojiPicker'

function ChatInput() {
  const [showEmoji, setShowEmoji] = useState(false)
  const [text, setText] = useState('')

  const handleEmojiSelect = (emoji: string) => {
    setText(prev => prev + emoji)
  }

  return (
    <>
      <Button icon={<SmileOutlined />} onClick={() => setShowEmoji(true)} />
      {showEmoji && (
        <EmojiPicker
          onSelect={handleEmojiSelect}
          onClose={() => setShowEmoji(false)}
        />
      )}
    </>
  )
}
```

#### 5. 路由配置 (`App.tsx`)

**路由结构**:
```
/tenant-verify   - 私域验证页（公开）
/login           - 登录页（公开）
/register        - 注册页（公开）
/                - 主布局（需认证）
  /messages      - 消息列表
  /messages/:id  - 聊天界面
  /friends       - 好友管理
  /groups        - 群组管理
  /favorites     - 收藏夹
  /profile       - 个人中心
```

**私有路由保护**:
```typescript
const PrivateRoute = ({ children }: { children: React.ReactNode }) => {
  const { isAuthenticated } = useAuthStore()
  return isAuthenticated ? <>{children}</> : <Navigate to="/login" replace />
}
```

## API 集成指南

### 认证流程

1. **登录**
```typescript
import { authApi } from '@/api'

const response = await authApi.login({
  username: 'test',
  password: '123456'
})

// response.data 包含:
// - user: 用户信息
// - access_token: 访问令牌
// - refresh_token: 刷新令牌
```

2. **Token 自动刷新**
- 请求返回 401 时自动尝试刷新 Token
- 刷新成功后重试原请求
- 刷新失败跳转登录页

3. **登出**
```typescript
await authApi.logout()
clearAuth()  // 清除本地状态
navigate('/login')
```

### 消息相关

**发送消息**:
```typescript
import { messagesApi, uploadApi } from '@/api'

// 发送文本消息
await messagesApi.send({
  conversation_id: 1,
  type: 'text',
  content: { text: 'Hello' }
})

// 发送图片消息
const imageUpload = await uploadApi.uploadImage(file)
await messagesApi.send({
  conversation_id: 1,
  type: 'image',
  content: { url: imageUpload.data.url }
})

// 发送语音消息
const audioUpload = await uploadApi.uploadAudio(audioBlob)
await messagesApi.send({
  conversation_id: 1,
  type: 'audio',
  content: { url: audioUpload.data.url, duration: 10 }  // duration 单位：秒
})

// 发送视频消息
const videoUpload = await uploadApi.uploadVideo(videoFile)
await messagesApi.send({
  conversation_id: 1,
  type: 'video',
  content: { url: videoUpload.data.url, duration: 30 }
})

// 发送文件消息
const fileUpload = await uploadApi.uploadFile(file)
await messagesApi.send({
  conversation_id: 1,
  type: 'file',
  content: {
    url: fileUpload.data.url,
    name: file.name,
    size: file.size
  }
})

// 发送名片消息
await messagesApi.send({
  conversation_id: 1,
  type: 'contact_card',
  content: { user_id: 123 }  // 被分享用户的 ID
})
```

**获取消息列表**:
```typescript
const response = await messagesApi.getByConversation(conversationId, {
  before_seq: 100,  // 获取 seq < 100 的消息
  limit: 50         // 每次获取50条
})
```

**消息已读**:
```typescript
await messagesApi.markRead(conversationId, lastMessageSeq)
```

### 好友相关

**搜索用户**:
```typescript
import { friendsApi } from '@/api'

const response = await friendsApi.searchUsers('keyword')
```

**添加好友**:
```typescript
await friendsApi.sendRequest({
  friend_id: userId,
  remark: '备注信息'
})
```

**处理好友请求**:
```typescript
await friendsApi.handleRequest(requestId, {
  action: 'accept',  // 或 'reject'
  remark: '备注'
})
```

### 群组相关

**创建群组**:
```typescript
import { groupsApi } from '@/api'

const response = await groupsApi.create({
  name: '群名称',
  member_ids: [userId1, userId2]
})
```

**群成员管理**:
```typescript
// 邀请成员
await groupsApi.inviteMembers(groupId, { user_ids: [userId1, userId2] })

// 移除成员
await groupsApi.removeMember(groupId, memberId)

// 设置管理员
await groupsApi.setAdmin(groupId, memberId)

// 取消管理员
await groupsApi.removeAdmin(groupId, memberId)

// 转让群主
await groupsApi.transferOwner(groupId, { new_owner_id: newOwnerId })
```

**群设置**:
```typescript
// 更新群信息
await groupsApi.update(groupId, {
  name: '新群名',
  avatar: 'https://...',
  description: '群简介'
})

// 群公告
await groupsApi.updateAnnouncement(groupId, { content: '公告内容' })

// 全体禁言
await groupsApi.setAllMute(groupId, { mute: true })

// 单独禁言
await groupsApi.muteMember(groupId, memberId, { mute_until: 3600 })  // 秒
```

**入群审核**:
```typescript
// 获取入群申请列表
const response = await groupsApi.getJoinRequests(groupId)

// 处理入群申请
await groupsApi.handleJoinRequest(groupId, requestId, {
  action: 'accept'  // 或 'reject'
})
```

### 收藏功能

```typescript
import { favoritesApi } from '@/api'

// 添加收藏
await favoritesApi.add({
  message_id: messageId,
  conversation_id: conversationId
})

// 获取收藏列表
const response = await favoritesApi.list({ page: 1, page_size: 20 })

// 删除收藏
await favoritesApi.delete(favoriteId)
```

### 举报功能

```typescript
import { reportsApi } from '@/api'

// 举报用户
await reportsApi.reportUser({
  target_id: userId,
  reason: '举报原因',
  description: '详细描述'
})

// 举报群组
await reportsApi.reportGroup({
  target_id: groupId,
  reason: '举报原因',
  description: '详细描述'
})
```

## WebSocket 事件

### 消息相关事件

| 事件类型 | 说明 | 数据格式 |
|---------|------|---------|
| `MESSAGE_NEW` | 新消息 | `Message` |
| `MESSAGE_REVOKED` | 消息撤回 | `{ conversation_id, message_id, revoked_by }` |
| `CONVERSATION_UPDATED` | Gap 补拉批量更新 | `{ conversation_id, messages }` |
| `CONVERSATION_CLEARED` | 会话清空 | `{ conversation_id, cleared_seq, cleared_at }` |
| `CONVERSATION_READ` | 已读回执/多端同步 | `{ conversation_id, user_id, last_read_seq }` |

### 好友相关事件

| 事件类型 | 说明 | 数据格式 |
|---------|------|---------|
| `FRIEND_REQUEST_NEW` | 收到好友请求 | `FriendRequest` |
| `FRIEND_STATUS_CHANGED` | 好友状态变更（同意/删除/拉黑） | `{ request_id?, from_user_id, to_user_id, status }` |

### 群组相关事件

| 事件类型 | 说明 | 数据格式 |
|---------|------|---------|
| `GROUP_CREATED` | 群组创建 | `Group` |
| `GROUP_UPDATED` | 群组信息更新 | `{ group_id, name?, avatar?, all_mute? }` |
| `GROUP_DISMISSED` | 群组解散 | `{ group_id }` |
| `GROUP_MEMBER_JOINED` | 群成员加入 | `{ group_id, members }` |
| `GROUP_MEMBER_LEFT` | 群成员离开 | `{ group_id, member_id }` |
| `GROUP_OWNER_TRANSFERRED` | 群主转让 | `{ group_id, old_owner_id, new_owner_id }` |
| `GROUP_SETTINGS_CHANGED` | 群设置变更 | `{ group_id, settings }` |
| `GROUP_ANNOUNCEMENT_UPDATED` | 群公告更新 | `{ group_id, announcement, updated_at }` |
| `GROUP_MEMBER_MUTED` | 成员被禁言 | `{ group_id, user_id, muted_until, duration_minutes }` |
| `GROUP_MEMBER_UNMUTED` | 成员被解禁 | `{ group_id, user_id }` |
| `GROUP_ALL_MUTE_CHANGED` | 全体禁言开关 | `{ group_id, all_mute }` |

### 用户状态事件

| 事件类型 | 说明 | 数据格式 |
|---------|------|---------|
| `USER_ONLINE` | 用户上线 | `{ user_id }` |
| `USER_OFFLINE` | 用户离线 | `{ user_id }` |
| `USER_PROFILE_UPDATED` | 用户资料更新 | `{ user_id, nickname?, avatar_url? }` |

### 连接相关事件

| 事件类型 | 说明 | 数据格式 |
|---------|------|---------|
| `CONNECTED` | 连接成功 | `{}` |
| `DISCONNECTED` | 连接断开 | `{}` |
| `ERROR` | 连接错误 | `{ error }` |
| `FORCE_LOGOUT` | 强制下线（另一设备登录） | `{}` |

### RTC 音视频事件

| 事件类型 | 说明 | 数据格式 |
|---------|------|---------|
| `RTC_CALL_INVITE` | 通话邀请 | `{ call_id, channel, media_type, from_user, token }` |
| `RTC_CALL_STATE` | 通话状态变更 | `{ call_id, channel, status, duration?, token? }` |

### Reaction 表态事件

| 事件类型 | 说明 | 数据格式 |
|---------|------|---------|
| `REACTION_ADDED` | 表态添加 | `{ message_id, conversation_id, user_id, emoji }` |
| `REACTION_REMOVED` | 表态移除 | `{ message_id, conversation_id, user_id, emoji }` |

## 开发规范

### TypeScript 规范

1. **严格模式**: 启用 `strict: true`
2. **类型定义**: 所有 API 响应都有类型定义
3. **避免 any**: 尽量使用具体类型，必要时使用 `unknown`
4. **接口优先**: 优先使用 `interface` 定义对象类型

### React 规范

1. **函数式组件**: 使用函数式组件 + Hooks
2. **命名规范**:
   - 组件: PascalCase (`UserProfile`)
   - 文件: PascalCase (`UserProfile.tsx`)
   - 函数: camelCase (`handleSubmit`)
   - 常量: UPPER_SNAKE_CASE (`API_BASE_URL`)
3. **Hooks 规则**:
   - 只在顶层调用 Hooks
   - 只在 React 函数中调用 Hooks
   - 自定义 Hook 以 `use` 开头

### 样式规范

1. **CSS 模块化**: 每个页面/组件有独立的 CSS 文件
2. **类命名**: kebab-case (`message-item`, `chat-content`)
3. **使用 Ant Design**: 优先使用 Ant Design 组件和主题变量
4. **响应式设计**: 考虑不同屏幕尺寸

### 代码组织

1. **单一职责**: 一个文件只做一件事
2. **导入顺序**:
   ```typescript
   // 1. React 相关
   import React, { useState } from 'react'

   // 2. 第三方库
   import { Button, message } from 'antd'

   // 3. 自己的模块
   import { useAuthStore } from '@/stores/auth'
   import { messagesApi } from '@/api'

   // 4. 类型
   import type { Message } from '@/types'

   // 5. 样式
   import './index.css'
   ```
3. **解构导入**: 使用解构导入需要的内容
4. **默认导出**: 页面组件使用默认导出，工具函数使用命名导出

## 常见问题

### 1. Token 过期怎么办？

Token 过期会自动刷新，无需手动处理。如果刷新失败，会自动跳转登录页。

### 2. WebSocket 断线重连？

WebSocket 管理器会自动重连，最多重试 50 次，指数退避（1s → 2s → 4s → 8s → 16s → 30s 上限）+ 30% 随机抖动。页面后台时暂停重连，切回前台时自动恢复。详见 `docs/WEBSOCKET_ARCHITECTURE.md`。

### 3. 如何调试 API 请求？

在浏览器开发者工具的 Network 标签查看请求详情。API 客户端会打印错误信息到控制台。

### 4. 如何添加新的 API？

1. 在 `src/api/` 下创建新的 API 模块
2. 定义接口类型（在 `src/types/index.ts`）
3. 使用 `apiClient` 发起请求
4. 在 `src/api/index.ts` 中导出

```typescript
// src/api/myapi.ts
import apiClient from './client'
import type { MyData, ApiResponse } from '@/types'

export const myApi = {
  getData: (): Promise<ApiResponse<MyData>> => {
    return apiClient.get('/mydata')
  }
}

// src/api/index.ts
export { myApi } from './myapi'
```

### 5. 如何添加新的页面？

1. 在 `src/pages/` 下创建页面文件夹
2. 创建 `index.tsx` 和 `index.css`
3. 在 `App.tsx` 中添加路由

```typescript
// src/pages/MyPage/index.tsx
import React from 'react'
import './index.css'

const MyPage: React.FC = () => {
  return <div>My Page</div>
}

export default MyPage

// src/App.tsx
import MyPage from '@/pages/MyPage'

// 在 Routes 中添加
<Route path="/mypage" element={<MyPage />} />
```

### 6. 如何实现语音消息？

1. 使用 `AudioRecorder` 组件录音
2. 录音完成后上传到 OSS
3. 发送 `audio` 类型消息

```typescript
import AudioRecorder from '@/components/AudioRecorder'
import { uploadApi, messagesApi } from '@/api'

const handleSendAudio = async (audioBlob: Blob, duration: number) => {
  // 上传
  const { data } = await uploadApi.uploadAudio(audioBlob)
  // 发送
  await messagesApi.send({
    conversation_id: conversationId,
    type: 'audio',
    content: { url: data.url, duration }
  })
}
```

### 7. 如何处理文件上传进度？

使用 `uploadApi` 的 `onProgress` 回调：

```typescript
const uploadTask = uploadApi.uploadFile(file, {
  onProgress: (percent) => {
    setProgress(percent)  // 0-100
  }
})

// 可取消上传
uploadTask.abort()

// 等待完成
const response = await uploadTask.promise
```

### 8. 群系统消息如何处理？

系统消息有可见范围控制，前端根据 `system_msg_data` 渲染：

```typescript
// 消息类型判断
if (message.type === 'system') {
  const data = message.content as SystemMsgData
  // 根据 data.type 渲染不同样式
  // 常见类型：member_invited, member_left, admin_set, announcement 等
}
```

## 性能优化

### 1. 代码分割

Vite 已配置自动代码分割：
- `react-vendor`: React 相关库
- `antd-vendor`: Ant Design 相关库

### 2. 懒加载

对于大型组件可以使用 React.lazy：

```typescript
import React, { lazy, Suspense } from 'react'

const HeavyComponent = lazy(() => import('./HeavyComponent'))

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  )
}
```

### 3. 避免不必要的重渲染

使用 `React.memo`、`useMemo`、`useCallback`：

```typescript
import React, { memo, useMemo, useCallback } from 'react'

const MyComponent = memo(({ data }) => {
  const processedData = useMemo(() => {
    return data.map(/* ... */)
  }, [data])

  const handleClick = useCallback(() => {
    // ...
  }, [])

  return <div>...</div>
})
```

### 4. 图片优化

- 使用适当的图片格式（WebP）
- 压缩图片大小
- 使用 CDN 加载图片

## 测试

### 单元测试

```bash
npm run test
```

### E2E 测试

```bash
npm run test:e2e
```

## 部署

### 构建

```bash
npm run build
```

构建产物在 `dist/` 目录。

### Nginx 配置示例

```nginx
server {
    listen 80;
    server_name example.com;
    root /path/to/dist;
    index index.html;

    # SPA 路由支持
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 代理
    location /api {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # WebSocket 代理
    location /ws {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## 相关资源

- [React 官方文档](https://react.dev/)
- [TypeScript 官方文档](https://www.typescriptlang.org/)
- [Vite 官方文档](https://vitejs.dev/)
- [Ant Design 官方文档](https://ant.design/)
- [Zustand 文档](https://github.com/pmndrs/zustand)
- [Axios 文档](https://axios-http.com/)

---

**更新时间**: 2026-03-11
