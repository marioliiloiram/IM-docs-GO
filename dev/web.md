# 开发文档 - Web 端

> 本文档记录 Web 端特有的开发规范和已实现功能。通用开发指南见 `docs/DEVELOPMENT.md`。

## 技术栈

| 组件 | 技术选型 | 版本 |
|------|---------|------|
| 框架 | React 18 + TypeScript | ^18.2.0 |
| 构建 | Vite 5 | ^5.0.11 |
| 状态管理 | Zustand 4 | ^4.4.7 |
| UI 库 | Ant Design 5 | ^5.12.8 |
| HTTP | Axios | ^1.6.5 |
| 路由 | React Router 6 | ^6.21.0 |
| 虚拟列表 | react-virtuoso 4 | ^4.18.1 |
| 音视频 | Agora RTC SDK | ^4.22.0 |
| OSS 直传 | ali-oss | ^6.23.0 |
| 表情 | emoji-mart 5 | ^5.5.2 |
| 富文本 | react-quill 2 | ^2.0.0 |
| 视频播放 | xgplayer 3 | ^3.0.20 |
| 拼音搜索 | pinyin-pro 3 | ^3.28.0 |

## 项目目录

```
web/src/
├── api/                    # HTTP API 客户端（14 个模块）
│   ├── client.ts           # Axios 基础客户端（Token 自动刷新）
│   ├── auth.ts             # 认证（6 个端点）
│   ├── users.ts            # 用户（9 个端点）
│   ├── friends.ts          # 好友（10 个端点 + 用户搜索）
│   ├── conversations.ts    # 会话（10 个端点）
│   ├── messages.ts         # 消息（7 个端点 + 收藏 3 个）
│   ├── groups.ts           # 群组（22 个端点）
│   ├── upload.ts           # 文件上传（STS 直传 OSS）
│   ├── reactions.ts        # 表态（3 个端点）
│   ├── rtc.ts              # 音视频通话（6 个端点）
│   ├── sync.ts             # 增量同步（1 个端点）
│   ├── reports.ts          # 举报（1 个端点）
│   ├── security.ts         # 安全信息（4 个端点）
│   └── index.ts            # 统一导出
├── components/             # 可复用组件
│   ├── AudioRecorder/      # 语音录制（MediaRecorder）
│   ├── EmojiPicker/        # 表情选择器（8 分类）
│   ├── ImageMessage.tsx    # 图片消息（渐进加载：缩略图→中图→原图）
│   └── ...
├── layouts/
│   └── MainLayout/         # 主布局 + WS 事件分发中心
├── pages/
│   ├── Login/              # 登录
│   ├── Register/           # 注册
│   ├── TenantVerify/       # 私域验证
│   ├── Messages/           # 消息页（核心）
│   │   ├── index.tsx       # 会话列表 + 消息加载 + 跳转逻辑
│   │   ├── components/     # ChatPane, SettingsPanel, MemberModals 等
│   │   └── hooks/          # useMessageEvents, useMessageSend, useMessageScroll, useGroupManagement
│   ├── Friends/            # 好友管理
│   ├── Groups/             # 群组管理
│   ├── Favorites/          # 收藏夹
│   └── Profile/            # 个人中心
├── stores/
│   ├── auth.ts             # 认证状态（用户信息、Token、sessionStorage）
│   └── unread.ts           # 未读计数 + @me 追踪（sessionStorage 持久化）
├── types/
│   └── index.ts            # 全局类型定义
├── utils/
│   ├── ws-manager.ts       # WebSocket 管理器（单例，含 seq 连续性校验）
│   ├── db.ts               # IndexedDB 存储层（7 个 Object Store）
│   ├── sync-service.ts     # 增量同步服务
│   └── oss.ts              # OSS URL 处理（缩略图/中图/原图）
├── App.tsx                 # 路由配置
├── main.tsx                # 应用入口
└── index.css               # 全局样式
```

## 核心架构模式

### 消息系统

- **IndexedDB 为权威存储**，UI 状态可从 IndexedDB + seq 重建
- **seq 连续性校验**：ws-manager 检测 Gap 后自动 HTTP 补拉
- **乐观更新**：发送消息先显示（is_sending），WS 推送确认后替换（client_id 匹配）
- **虚拟列表**：react-virtuoso + customScrollParent 模式
- 详见 `docs/WEBSOCKET_ARCHITECTURE.md`

### 滚动管理 (useMessageScroll)

- **Follow 模式**：发送/切换会话后自动跟随最新消息
- **Follow 窗口**：切换会话后 1500ms 内强制滚底
- **cancelFollow**：@me 跳转等场景需要取消跟随
- `scrollToIndex('LAST')` 在 customScrollParent 下不可靠，使用 DOM `scrollTop = scrollHeight`

### 状态管理

- **Zustand** 无 provider 模式
- **auth store**：用户信息 + Token（sessionStorage）
- **unread store**：未读计数 + 静音状态 + @me 追踪（sessionStorage）
- **预定义 selectors** 避免不必要重渲染

### 文件上传

- **STS 直传 OSS**：`GET /upload/sts` 获取临时凭证，客户端直传
- **上传路径**：`{type}/{year}/{month}/{day}/{uuid}.{ext}`
- **图片处理**：OSS 图片处理参数生成缩略图/中图 URL

## 已实现功能清单

### 消息功能
- [x] 文本/图片/语音/视频/文件/名片消息收发
- [x] 消息撤回（2 分钟限制，管理员无限制）
- [x] 消息删除（单方删除）
- [x] 消息搜索（按关键词/类型）
- [x] 消息收藏/取消收藏
- [x] 消息引用回复
- [x] @提及（@指定用户 + @所有人）
- [x] @我 跳转提示（浮动按钮 + 高亮）
- [x] 表态/Reaction（👍❤️😮）
- [x] 乐观更新 + 失败重试
- [x] 图片渐进加载（缩略图→中图→原图）
- [x] 语音录制 + 播放
- [x] 视频播放（xgplayer）

### 会话功能
- [x] 会话列表（置顶、免打扰、未读计数）
- [x] 会话搜索（拼音支持）
- [x] 消息草稿保存
- [x] 清空会话消息
- [x] 删除会话
- [x] 标记已读

### 好友功能
- [x] 好友列表（按拼音分组）
- [x] 用户搜索 + 添加好友
- [x] 好友请求处理（接受/拒绝）
- [x] 好友备注
- [x] 拉黑/取消拉黑
- [x] 删除好友
- [x] 好友在线状态

### 群组功能
- [x] 创建群聊
- [x] 群信息编辑（名称/头像/描述/公告）
- [x] 群公告（富文本编辑 + 已读标记）
- [x] 邀请成员
- [x] 踢出成员
- [x] 退出群聊
- [x] 解散群组
- [x] 群主转让（含确认通知）
- [x] 管理员设置/取消
- [x] 成员禁言/解禁
- [x] 全员禁言
- [x] 群内昵称
- [x] 群文件管理（上传/下载/删除/配额）
- [x] 入群申请审核
- [ ] 申请入群（`POST /groups/:id/join` 未实现）

### 音视频通话
- [x] 1v1 语音/视频通话（Agora SDK）
- [x] 通话邀请/接听/拒绝/结束
- [x] 通话状态实时同步

### 其他功能
- [x] 表情选择器
- [x] 举报（用户/群组/消息）
- [x] 安全信息（设备列表/登录历史）
- [x] 增量同步（群组/成员/好友）
- [x] 浏览器通知（Notification API）
- [x] 新消息音效（@me 优先音效）
- [x] 用户资料弹窗

## UI 规范

### 6.8.1 用户资料弹窗
- 生日展示格式：`M月D日`
- 年龄仅在生日包含"有效年份"（>1900）时展示
- 弹窗信息结构：头像（居中）→ 昵称/性别 → 签名 → 信息卡片（生日/年龄/备注）→ 主按钮

### 图片消息
- 缩略图尺寸约束：120~280px
- 预计算显示尺寸消除 layout shift
- 渐进加载：缩略图 → 中图（预览弹窗）→ 原图（用户点击"查看原图"）

### @me 提示
- 红色浮动按钮 "有人@我"，位于返回底部按钮上方
- 点击后滚动到 @me 消息位置 + 背景高亮 2 秒
- 不在加载范围内时重新加载附近消息 + 显示"回到最新"按钮

---

*更新时间: 2026-03-11*
