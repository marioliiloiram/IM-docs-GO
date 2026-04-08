# 开发文档 - 移动端

> 更新时间：2026-03-24
> 架构详见 `docs/MOBILE_ARCHITECTURE.md`，开发计划详见 `docs/ANDROID_DEV_PLAN.md`

## 目录
- Android 技术栈与架构
- 开发要点
- 已完成功能
- 待完成功能
- 已知问题

## Android 技术栈

| 维度 | 详情 |
|------|------|
| 语言 | Kotlin 1.9.22 (JVM 17) |
| UI | Jetpack Compose + Material 3 |
| 架构 | Clean Architecture (MVVM) — Presentation/Domain/Data 三层 |
| DI | Hilt 2.50 |
| 数据库 | Room 2.6.1 |
| HTTP | Retrofit 2.9.0 + OkHttp 4.12.0 |
| 实时通信 | OkHttp WebSocket |
| 推送 | JPush 5.2.3 + Firebase FCM |
| 音视频 | Agora RTC SDK 4.3.0 |
| 图片加载 | Coil 2.5.0 |
| 崩溃报告/性能监控 | 阿里云 EMAS（CrashReporter 3.4.5 + APM 3.2.2） |
| 热更新 | Sophix 3.3.10 |
| compileSdk | 34 (Android 14), minSdk 26 |

## 项目结构

```
android/app/src/main/java/com/secure/zone/app/
├── data/                # 数据层
│   ├── api/             # Retrofit API 接口
│   ├── db/              # Room 数据库 + DAO
│   ├── repository/      # Repository 实现
│   ├── websocket/       # WebSocket 管理（重连/心跳/SEQ 校验）
│   ├── push/            # JPush + FCM 推送集成
│   └── upload/          # STS 直传 OSS 上传
├── domain/              # 领域层
│   ├── model/           # 领域模型
│   ├── usecase/         # 用例（业务逻辑）
│   └── repository/      # Repository 接口
├── presentation/        # 表示层
│   ├── viewmodel/       # ViewModel
│   ├── ui/              # Compose UI 组件
│   └── navigation/      # 导航图
└── di/                  # 依赖注入（Hilt Modules）
```

## 开发要点

### 登录与租户
- 支持 `tenant_code` 登录/注册
- 同账号允许 Web + 移动端（各一台），新移动端登录踢旧移动端
- 登录响应含 `node` 字段（方案 B 子节点信息）

### WebSocket
- 登录后立即建连
- 后台进入时断开，依赖推送通知
- 前台重连后基于 `last_seq` 增量同步
- 心跳间隔 30 秒，超时自动重连
- SEQ 连续性校验，发现间隙时触发同步

### 本地缓存
- 使用 Room 数据库持久化：会话、消息、联系人、群组
- 以服务端为权威数据源
- **禁止使用 `fallbackToDestructiveMigration()`**，必须编写增量 Migration

### 推送集成
- APNs/FCM 新消息/好友请求/群事件
- 点击推送跳转对应会话
- 支持会话级免打扰

### 媒体与权限
- 相机/相册/麦克风/存储按需申请
- 录音与视频选择失败提示与重试

### 上传策略
- STS 直传 OSS（推荐方式）
- 大文件限制与失败重试
- 支持上传进度和取消

### 音视频通话
- Agora RTC SDK 4.3.0
- 单路通话、20 秒响铃超时、接通计时、1 小时上限

### 错误处理
- **使用 `ApiException.code` 结构化匹配**，不要用 `message.contains()` 字符串匹配
- 错误码定义见 `docs/dev/errors.md`

## 已完成功能

- ✅ 认证（登录/注册/租户验证/Token 自动刷新/图形验证码）
- ✅ 消息（文本/图片/视频/语音/文件/名片/位置/撤回/搜索/收藏/引用/@提及/表态）
- ✅ 会话（列表/置顶/免打扰/清空/删除/草稿/已读/清空全部/归档）
- ✅ 好友（列表/搜索/申请/接受/拒绝/删除/拉黑/备注）
- ✅ 群组（创建/编辑/公告/邀请/踢人/禁言/转让/搜索/入群审核/群文件/公告已读/全员禁言/转让确认/群昵称）
- ✅ 文件上传（STS 直传 OSS，进度/取消/缩略图处理）
- ✅ 音视频通话（Agora 1v1 语音/视频）
- ✅ 推送（JPush + FCM，路由跳转）
- ✅ WebSocket（自动重连/心跳/SEQ 校验/离线队列/ACK 重试/29 种事件处理）
- ✅ 数据同步（增量同步/网络监听/自动恢复/重连消息补拉/敏感词增量同步）
- ✅ 消息投递可靠性（发送失败标记 FAILED/孤儿 PENDING 恢复/GAP 统一检测）
- ✅ 分享名片到会话（从用户资料页选择会话发送联系人名片）
- ✅ 消息气泡差异化（自己消息使用 primary 色，他人消息使用 surfaceVariant 色）
- ✅ 横图消息优化（FillWidth 展示完整内容，不裁剪）
- ✅ 消息长按菜单（图片/视频/语音/文件/名片支持长按操作）
- ✅ 图片保存到相册（预览大图时支持保存）
- ✅ 批量删除消息（多选模式 + 服务端 API）
- ✅ 举报功能（UI + API 对接）
- ✅ API 加密（AES-256-GCM，CryptoInterceptor 协商加密 + 解密响应）
- ✅ 动态域名管理（DomainManager 域名切换 + 健康检查 + 故障转移）
- ✅ Room 增量 Migration（v1→v9，共 8 个 Migration，已移除 destructive fallback）
- ✅ 群设置持久化（7 个设置列本地缓存：muteAll/joinVerification/allowMemberInvite/privateChatEnabled/allowMemberChangeNickname/allowMemberUploadFile/showMemberRole）
- ✅ 租户功能开关（TenantSettingsHolder，15 项配置实时同步 + StateFlow 订阅）
- ✅ 文件下载管理（FileDownloadManager，缓存 + 进度回调 + 本地存储）
- ✅ 好友请求徽章（FriendRequestBadgeHolder 实时未读数）
- ✅ 敏感词模块（Repository + Domain Model + 增量同步）
- ✅ WS 事件全覆盖（含 GROUP_MEMBER_ROLE_CHANGED/GROUP_BANNED/GROUP_UNBANNED/TENANT_SETTINGS_CHANGED）

## 待完成功能

- ⚠️ 安全设备列表（API 已对接，UI 未实现）

## 网络优化

- OkHttpClient 连接池复用：保持 5 个空闲连接，存活 5 分钟
- 超时设置：连接/读/写各 15 秒
- WebSocket 专用 OkHttpClient：独立心跳（30s）、无读超时、自动重连
- 动态域名管理：`DomainManager` 支持运行时切换 API 域名
- **注意**：不要强制 `Protocol.HTTP_2`，会导致 GOAWAY 错误（让 OkHttp 通过 ALPN 自动协商）

## Release 打包

- 签名文件：`app/keystore/release.keystore`（密码 `pim123456`，alias `pim`）
- 混淆：当前关闭（`isMinifyEnabled = false`），后续需补全 ProGuard 规则后开启
- 环境切换：修改 `build.gradle.kts` 中 `release` 的 `buildConfigField("String", "BASE_URL", ...)`，或通过 `DomainManager` 动态切换
- WS 地址：自动从 `BASE_URL` 推导（`https → wss`，拼接 `/ws`）

## 已知问题（需优先修复）

| 问题 | 严重度 | 说明 |
|------|--------|------|
| ~~Room 使用 `fallbackToDestructiveMigration()`~~ | ✅ 已修复 | 已改为增量 Migration（v1→v9，共 8 个） |
| Token 刷新无并发锁 | ⚠️ 中 | 多个 401 响应可能触发竞态条件 |
| 错误码解析使用字符串匹配 | ⚠️ 低 | 应改用 `ApiException.code` 结构化比较 |
| R8 混淆未启用 | ⚠️ 中 | 需补全 ProGuard keep 规则后开启，当前 APK 体积较大 |
| Firebase Performance 初始化报错 | ⚠️ 低 | pushcore 子进程中 FirebaseApp 未初始化，不影响功能 |

## 三端功能对齐

| 功能模块 | Server | Web | Android | 备注 |
|----------|--------|-----|---------|------|
| 认证 | ✅ | ✅ | ✅ | 三端对齐（含图形验证码） |
| 消息（全类型） | ✅ | ✅ | ✅ | |
| 消息高级操作（撤回/搜索/收藏/引用/@/表态/批量删除） | ✅ | ✅ | ✅ | 三端对齐 |
| 会话管理 | ✅ | ✅ | ✅ | 三端对齐（含归档/清空全部） |
| 好友系统 | ✅ | ✅ | ✅ | |
| 群组基础 | ✅ | ✅ | ✅ | |
| 群组高级 | ✅ | ✅ | ✅ | 三端对齐（含群昵称/群设置持久化） |
| 文件上传 | ✅ | ✅ | ✅ | 含 OSS 缩略图处理 |
| 音视频通话 | ✅ | ✅ | ✅ | |
| 推送通知 | ✅ | N/A | ✅ | |
| WebSocket 事件 | 28+ 种 | 22+ | 29 | 三端对齐（含 ROLE_CHANGED/BANNED/UNBANNED） |
| 消息投递可靠性 | ✅ | ✅ | ✅ | ACK 重试/重连补拉/孤儿恢复 |
| 安全（登录历史/举报/加密） | ✅ | ✅ | ✅ | 举报 API 已对接 |
| 增量同步（含敏感词） | ✅ | ✅ | ✅ | |

## 账号注销

```bash
POST /api/v1/me/deactivate
Authorization: Bearer <access_token>
```

**成功**：返回 200，客户端清理本地缓存并跳转登录页
**失败**：若仍为群主，返回提示"仍是群主，请先转让或解散群聊"
