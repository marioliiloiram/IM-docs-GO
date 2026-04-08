# Flutter 客户端架构设计方案

> 基于 Android 端 (Kotlin + Jetpack Compose) 1:1 对齐的 Flutter 版本

## 1. 技术选型

### 1.1 核心框架

| 类别 | Android (现有) | Flutter (选型) | 说明 |
|------|---------------|----------------|------|
| UI 框架 | Jetpack Compose | Flutter Widget | 声明式 UI，天然对齐 |
| 状态管理 | ViewModel + StateFlow | **Riverpod 2.0** | 类型安全，支持异步，替代 ViewModel |
| 路由 | Navigation Compose | **go_router** | 声明式路由，支持深链接 |
| DI | Hilt | **Riverpod** (自带 DI) | 无需额外 DI 框架 |
| HTTP | Retrofit + OkHttp | **Dio** | 拦截器 + Token 刷新 + 日志 |
| JSON | Gson | **json_serializable + freezed** | 编译时代码生成，类型安全 |
| 本地数据库 | Room | **drift (moor)** | 类型安全 SQL，支持 Flow/Stream |
| KV 存储 | DataStore | **shared_preferences** | 同步时间戳等简单数据 |
| 安全存储 | Security Crypto | **flutter_secure_storage** | Token 等敏感数据 |
| WebSocket | OkHttp WebSocket | **web_socket_channel** | 原生 Dart WebSocket |
| 图片加载 | Coil | **cached_network_image** | 自带磁盘/内存缓存 |
| 推送 | JPush 6.0.1 | **jpush_flutter** | 极光官方 Flutter 插件 |
| 推送 (FCM) | Firebase Messaging | **firebase_messaging** | Google FCM |
| 音视频 | Agora RTC 4.3.0 | **agora_rtc_engine** | 声网官方 Flutter SDK |
| 文件上传 | 阿里云 OSS SDK | **aliyun_oss_flutter** 或 Dio 直传 | STS 直传 OSS |
| 视频播放 | Media3/ExoPlayer | **video_player / chewie** | Flutter 原生视频 |
| 录音 | MediaRecorder | **record** | 语音消息录制 |
| 音频播放 | AudioManager | **just_audio** | 语音消息播放 |
| 权限 | Accompanist | **permission_handler** | 统一权限管理 |
| 网络监听 | ConnectivityManager | **connectivity_plus** | 网络状态监听 |
| 日志 | Timber | **logger** | 分级日志 |
| 文件选择 | Intent | **file_picker / image_picker** | 文件/图片选择 |
| 相机 | CameraX | **camera** | 拍照/录像 |
| 地图/定位 | - | **geolocator + flutter_map** | 位置消息 |

### 1.2 开发工具

| 工具 | 选型 | 说明 |
|------|------|------|
| 代码生成 | build_runner + freezed + json_serializable | Model/DTO 自动生成 |
| 静态分析 | flutter_lints (very_good_analysis) | 严格 lint 规则 |
| 测试 | flutter_test + mockito + integration_test | 单元/集成测试 |
| 国际化 | flutter_localizations + intl | 中英文支持 |
| 最低版本 | iOS 13+ / Android API 26+ (与现有 Android 对齐) | |

### 1.3 依赖清单 (pubspec.yaml)

```yaml
dependencies:
  flutter:
    sdk: flutter

  # 状态管理 & DI
  flutter_riverpod: ^2.5.0
  riverpod_annotation: ^2.3.0

  # 路由
  go_router: ^14.0.0

  # 网络
  dio: ^5.4.0
  web_socket_channel: ^3.0.0
  connectivity_plus: ^6.0.0

  # 数据库
  drift: ^2.16.0
  sqlite3_flutter_libs: ^0.5.0

  # 存储
  shared_preferences: ^2.2.0
  flutter_secure_storage: ^9.0.0

  # JSON 序列化
  freezed_annotation: ^2.4.0
  json_annotation: ^4.8.0

  # UI 组件
  cached_network_image: ^3.3.0
  shimmer: ^3.0.0             # 骨架屏
  flutter_slidable: ^3.1.0     # 滑动操作
  pull_to_refresh: ^2.0.0      # 下拉刷新

  # 消息相关
  record: ^5.0.0               # 录音
  just_audio: ^0.9.36          # 音频播放
  video_player: ^2.8.0         # 视频播放
  chewie: ^1.8.0               # 视频播放器 UI
  photo_view: ^0.15.0          # 图片查看
  file_picker: ^8.0.0          # 文件选择
  image_picker: ^1.0.0         # 图片/视频选择
  camera: ^0.11.0              # 相机

  # 推送
  jpush_flutter: ^2.7.0
  firebase_messaging: ^14.7.0
  firebase_core: ^2.24.0

  # 音视频通话
  agora_rtc_engine: ^6.3.0

  # 文件上传 (OSS STS 直传)
  dio: ^5.4.0                  # 复用 Dio 直传 OSS
  crypto: ^3.0.0               # HMAC-SHA1 签名
  xml: ^6.5.0                  # OSS XML 响应解析

  # 工具
  permission_handler: ^11.3.0
  geolocator: ^12.0.0
  logger: ^2.0.0
  uuid: ^4.3.0
  intl: ^0.19.0
  path_provider: ^2.1.0
  path: ^1.9.0
  mime: ^1.0.5

dev_dependencies:
  build_runner: ^2.4.0
  freezed: ^2.4.0
  json_serializable: ^6.7.0
  riverpod_generator: ^2.3.0
  drift_dev: ^2.16.0
  mockito: ^5.4.0
  flutter_test:
    sdk: flutter
```

---

## 2. 项目结构

```
flutter_im/
├── lib/
│   ├── main.dart                          # 应用入口
│   ├── app.dart                           # MaterialApp + Router + Providers
│   │
│   ├── core/                              # 基础设施层（不依赖业务）
│   │   ├── config/
│   │   │   ├── app_config.dart            # BASE_URL、环境配置
│   │   │   └── constants.dart             # 全局常量
│   │   ├── network/
│   │   │   ├── dio_client.dart            # Dio 实例 + 拦截器
│   │   │   ├── token_interceptor.dart     # 自动附加 Token
│   │   │   ├── token_refresh_interceptor.dart  # 401 自动刷新
│   │   │   ├── api_response.dart          # 统一响应 { code, message, data }
│   │   │   └── api_exception.dart         # 业务错误码异常
│   │   ├── storage/
│   │   │   ├── secure_storage.dart        # Token 安全存储
│   │   │   └── preferences.dart           # SharedPreferences 封装
│   │   ├── database/
│   │   │   ├── app_database.dart          # Drift 数据库定义
│   │   │   ├── app_database.g.dart        # 生成代码
│   │   │   └── converters.dart            # 类型转换器
│   │   ├── websocket/
│   │   │   ├── ws_manager.dart            # WebSocket 连接管理
│   │   │   ├── ws_event.dart              # 27 种事件枚举 + 数据类
│   │   │   ├── ws_event_dispatcher.dart   # 事件路由分发
│   │   │   ├── ws_reconnect_handler.dart  # 重连处理 + jitter
│   │   │   └── msg_seq_validator.dart     # SEQ 验证 + Gap 检测
│   │   ├── push/
│   │   │   ├── push_manager.dart          # JPush + FCM 统一管理
│   │   │   ├── push_router.dart           # 推送通知点击路由
│   │   │   └── notification_helper.dart   # 本地通知
│   │   ├── upload/
│   │   │   ├── oss_upload_manager.dart    # STS 直传阿里云 OSS
│   │   │   └── file_cache_manager.dart    # 文件下载缓存
│   │   ├── rtc/
│   │   │   ├── agora_rtc_manager.dart     # Agora SDK 封装
│   │   │   ├── call_manager.dart          # 通话状态机
│   │   │   └── call_audio_manager.dart    # 音频路由
│   │   └── util/
│   │       ├── logger.dart                # 日志工具
│   │       ├── date_util.dart             # 日期格式化
│   │       └── debounce.dart              # 防抖工具
│   │
│   ├── data/                              # 数据层
│   │   ├── remote/                        # 远程 API
│   │   │   ├── api/
│   │   │   │   ├── auth_api.dart          # 认证 API (7 endpoints)
│   │   │   │   ├── user_api.dart          # 用户 API (10 endpoints)
│   │   │   │   ├── friend_api.dart        # 好友 API (10 endpoints)
│   │   │   │   ├── conversation_api.dart  # 会话 API (11 endpoints)
│   │   │   │   ├── message_api.dart       # 消息 API (7 endpoints)
│   │   │   │   ├── group_api.dart         # 群组 API (25 endpoints)
│   │   │   │   ├── upload_api.dart        # 上传 API (5 endpoints)
│   │   │   │   ├── sync_api.dart          # 同步 API (1 endpoint)
│   │   │   │   ├── rtc_api.dart           # 音视频 API (6 endpoints)
│   │   │   │   ├── reaction_api.dart      # 表态 API (3 endpoints)
│   │   │   │   ├── favorite_api.dart      # 收藏 API (3 endpoints)
│   │   │   │   ├── security_api.dart      # 安全 API (4 endpoints)
│   │   │   │   ├── push_api.dart          # 推送 API (3 endpoints)
│   │   │   │   └── report_api.dart        # 举报 API (1 endpoint)
│   │   │   └── dto/
│   │   │       ├── request/               # 请求 DTO
│   │   │       │   ├── auth_request.dart
│   │   │       │   ├── message_request.dart
│   │   │       │   ├── conversation_request.dart
│   │   │       │   ├── friend_request.dart
│   │   │       │   ├── group_request.dart
│   │   │       │   └── ...
│   │   │       └── response/              # 响应 DTO
│   │   │           ├── auth_response.dart
│   │   │           ├── message_dto.dart
│   │   │           ├── conversation_dto.dart
│   │   │           ├── friend_dto.dart
│   │   │           ├── group_dto.dart
│   │   │           ├── sync_response.dart
│   │   │           ├── upload_dto.dart
│   │   │           ├── rtc_response.dart
│   │   │           └── ...
│   │   ├── local/                         # 本地存储
│   │   │   ├── tables/                    # Drift 表定义
│   │   │   │   ├── messages_table.dart
│   │   │   │   ├── conversations_table.dart
│   │   │   │   ├── friends_table.dart
│   │   │   │   ├── groups_table.dart
│   │   │   │   ├── group_members_table.dart
│   │   │   │   └── users_table.dart
│   │   │   ├── dao/                       # Drift DAO
│   │   │   │   ├── message_dao.dart
│   │   │   │   ├── conversation_dao.dart
│   │   │   │   ├── friend_dao.dart
│   │   │   │   ├── group_dao.dart
│   │   │   │   ├── group_member_dao.dart
│   │   │   │   └── user_dao.dart
│   │   │   └── cache/
│   │   │       ├── avatar_cache.dart      # 头像本地缓存
│   │   │       └── conversation_cache.dart # 会话内存缓存
│   │   └── repository/                    # Repository 实现
│   │       ├── auth_repository.dart
│   │       ├── user_repository.dart
│   │       ├── friend_repository.dart
│   │       ├── conversation_repository.dart
│   │       ├── message_repository.dart    # 含 SEQ 管理 + 重连补拉
│   │       ├── group_repository.dart
│   │       ├── sync_repository.dart       # 增量同步
│   │       ├── reaction_repository.dart
│   │       ├── favorite_repository.dart
│   │       ├── rtc_repository.dart
│   │       ├── push_repository.dart
│   │       └── upload_repository.dart
│   │
│   ├── domain/                            # 领域层
│   │   ├── model/                         # 领域模型 (freezed)
│   │   │   ├── auth.dart
│   │   │   ├── user.dart
│   │   │   ├── conversation.dart
│   │   │   ├── message.dart               # MessageType, MessageStatus 枚举
│   │   │   ├── friend.dart
│   │   │   ├── group.dart
│   │   │   ├── group_member.dart
│   │   │   ├── reaction.dart
│   │   │   ├── favorite.dart
│   │   │   └── rtc_call.dart
│   │   └── repository/                    # Repository 接口 (抽象类)
│   │       ├── i_auth_repository.dart
│   │       ├── i_user_repository.dart
│   │       ├── i_friend_repository.dart
│   │       ├── i_conversation_repository.dart
│   │       ├── i_message_repository.dart
│   │       ├── i_group_repository.dart
│   │       ├── i_sync_repository.dart
│   │       ├── i_reaction_repository.dart
│   │       ├── i_favorite_repository.dart
│   │       ├── i_rtc_repository.dart
│   │       ├── i_push_repository.dart
│   │       └── i_upload_repository.dart
│   │
│   ├── presentation/                      # UI 层
│   │   ├── router/
│   │   │   └── app_router.dart            # go_router 路由配置
│   │   ├── theme/
│   │   │   ├── app_theme.dart             # 主题定义 (light/dark)
│   │   │   ├── app_colors.dart            # 颜色常量
│   │   │   └── app_typography.dart        # 字体样式
│   │   ├── common/                        # 通用组件
│   │   │   ├── loading_widget.dart
│   │   │   ├── error_widget.dart
│   │   │   ├── avatar_widget.dart
│   │   │   ├── badge_widget.dart
│   │   │   ├── empty_state_widget.dart
│   │   │   └── search_bar_widget.dart
│   │   ├── auth/                          # 认证模块
│   │   │   ├── login_screen.dart
│   │   │   ├── register_screen.dart
│   │   │   ├── tenant_verify_screen.dart
│   │   │   └── auth_provider.dart         # Riverpod provider
│   │   ├── conversation/                  # 会话模块
│   │   │   ├── conversation_list_screen.dart
│   │   │   ├── conversation_settings_screen.dart
│   │   │   ├── conversation_provider.dart
│   │   │   └── widgets/
│   │   │       ├── conversation_item.dart
│   │   │       └── conversation_search.dart
│   │   ├── chat/                          # 聊天模块
│   │   │   ├── chat_screen.dart
│   │   │   ├── chat_provider.dart
│   │   │   └── widgets/
│   │   │       ├── message_item.dart      # 消息气泡
│   │   │       ├── message_input_bar.dart  # 输入栏
│   │   │       ├── attachment_panel.dart   # 附件面板
│   │   │       ├── emoji_picker.dart       # 表情选择
│   │   │       ├── audio_recorder.dart     # 语音录制
│   │   │       ├── audio_player.dart       # 语音播放
│   │   │       ├── image_bubble.dart       # 图片消息
│   │   │       ├── video_bubble.dart       # 视频消息
│   │   │       ├── file_bubble.dart        # 文件消息
│   │   │       ├── card_bubble.dart        # 名片消息
│   │   │       ├── location_bubble.dart    # 位置消息
│   │   │       ├── quoted_message.dart     # 引用消息
│   │   │       ├── reaction_bar.dart       # 表态展示
│   │   │       ├── reaction_picker.dart    # 表态选择
│   │   │       ├── mention_picker.dart     # @提及选择
│   │   │       ├── forward_dialog.dart     # 转发对话框
│   │   │       └── chat_search_bar.dart    # 消息搜索
│   │   ├── friend/                        # 好友模块
│   │   │   ├── friend_list_screen.dart
│   │   │   ├── friend_request_screen.dart
│   │   │   ├── add_friend_screen.dart
│   │   │   ├── blocked_users_screen.dart
│   │   │   └── friend_provider.dart
│   │   ├── group/                         # 群组模块
│   │   │   ├── group_list_screen.dart
│   │   │   ├── group_detail_screen.dart
│   │   │   ├── group_members_screen.dart
│   │   │   ├── create_group_screen.dart
│   │   │   ├── invite_members_screen.dart
│   │   │   ├── group_files_screen.dart
│   │   │   ├── group_join_requests_screen.dart
│   │   │   └── group_provider.dart
│   │   ├── favorite/                      # 收藏模块
│   │   │   ├── favorites_screen.dart
│   │   │   └── favorite_provider.dart
│   │   ├── call/                          # 音视频通话
│   │   │   ├── call_screen.dart
│   │   │   ├── incoming_call_overlay.dart
│   │   │   └── call_provider.dart
│   │   ├── profile/                       # 个人中心
│   │   │   ├── profile_screen.dart
│   │   │   ├── edit_profile_screen.dart
│   │   │   ├── settings_screen.dart
│   │   │   ├── notification_settings_screen.dart
│   │   │   ├── privacy_settings_screen.dart
│   │   │   ├── login_history_screen.dart
│   │   │   ├── user_profile_screen.dart   # 他人资料页
│   │   │   └── profile_provider.dart
│   │   └── main/                          # 主页框架
│   │       ├── main_screen.dart           # 底部导航
│   │       └── ws_event_handler.dart      # 全局 WS 事件监听
│   │
│   └── providers/                         # 全局 Riverpod Providers
│       ├── dio_provider.dart              # Dio 实例
│       ├── database_provider.dart         # Drift 数据库
│       ├── websocket_provider.dart        # WebSocket
│       ├── auth_state_provider.dart       # 全局认证状态
│       ├── sync_provider.dart             # 增量同步
│       └── push_provider.dart             # 推送管理
│
├── test/                                  # 测试
│   ├── unit/
│   │   ├── repository/
│   │   └── provider/
│   └── widget/
│       ├── chat/
│       └── conversation/
│
├── pubspec.yaml
├── analysis_options.yaml
└── CLAUDE.md
```

---

## 3. 核心架构设计

### 3.1 分层架构（对齐 Android Clean Architecture）

```
┌─────────────────────────────────────────────────┐
│                Presentation Layer                │
│   Screens + Widgets + Riverpod Providers         │
│   (对应 Android: Composable + ViewModel)         │
├─────────────────────────────────────────────────┤
│                  Domain Layer                    │
│   Models (freezed) + Repository Interfaces       │
│   (对应 Android: domain/model + domain/repository)│
├─────────────────────────────────────────────────┤
│                   Data Layer                     │
│   API + DTO + DAO + Repository Impl              │
│   (对应 Android: data/ 全部)                      │
├─────────────────────────────────────────────────┤
│                   Core Layer                     │
│   Network + DB + WS + Push + Upload              │
│   (对应 Android: DI modules + 基础设施)            │
└─────────────────────────────────────────────────┘
```

### 3.2 状态管理方案 (Riverpod 替代 ViewModel)

**Android ViewModel → Flutter Riverpod 对照**:

```dart
// Android: ConversationViewModel + StateFlow
// Flutter: Riverpod AsyncNotifier + State

@riverpod
class ConversationList extends _$ConversationList {
  @override
  Stream<List<Conversation>> build() {
    // 对应 Android 的 Room Flow 订阅
    final db = ref.watch(databaseProvider);
    return db.conversationDao.watchConversations(accountId);
  }

  // 对应 Android ViewModel 中的操作方法
  Future<void> pinConversation(int id, bool pinned) async {
    final repo = ref.read(conversationRepositoryProvider);
    await repo.pinConversation(id, pinned);
  }
}

// 使用方式（对应 Compose collectAsState）
class ConversationListScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final conversations = ref.watch(conversationListProvider);
    return conversations.when(
      data: (list) => ListView.builder(...),
      loading: () => ShimmerList(),
      error: (e, _) => ErrorWidget(e),
    );
  }
}
```

### 3.3 数据库方案 (Drift 替代 Room)

**表定义示例**:

```dart
// 对应 Android ConversationEntity
class Conversations extends Table {
  IntColumn get id => integer()();
  IntColumn get accountId => integer().named('account_id')();
  IntColumn get tenantId => integer().named('tenant_id')();
  TextColumn get type => text()(); // SINGLE, GROUP
  IntColumn get peerUserId => integer().named('peer_user_id').nullable()();
  IntColumn get groupId => integer().named('group_id').nullable()();
  TextColumn get title => text()();
  TextColumn get avatar => text().nullable()();
  TextColumn get lastMessage => text().named('last_message').nullable()();
  TextColumn get lastMessageType => text().named('last_message_type').nullable()();
  IntColumn get lastMessageAt => integer().named('last_message_at').nullable()();
  IntColumn get lastSeq => integer().named('last_seq').withDefault(const Constant(0))();
  IntColumn get readSeq => integer().named('read_seq').withDefault(const Constant(0))();
  IntColumn get unreadCount => integer().named('unread_count').withDefault(const Constant(0))();
  BoolColumn get isPinned => boolean().named('is_pinned').withDefault(const Constant(false))();
  BoolColumn get isMuted => boolean().named('is_muted').withDefault(const Constant(false))();
  BoolColumn get isArchived => boolean().named('is_archived').withDefault(const Constant(false))();
  TextColumn get draft => text().nullable()();
  IntColumn get clearedSeq => integer().named('cleared_seq').withDefault(const Constant(0))();
  IntColumn get deletedAt => integer().named('deleted_at').nullable()();
  IntColumn get createdAt => integer().named('created_at')();
  IntColumn get updatedAt => integer().named('updated_at')();

  @override
  Set<Column> get primaryKey => {id};
}
```

### 3.4 WebSocket 方案

```dart
/// 对应 Android WebSocketManager
class WsManager {
  WebSocketChannel? _channel;
  final _eventController = StreamController<WsEvent>.broadcast();
  Stream<WsEvent> get events => _eventController.stream;

  // 连接状态
  final _stateController = BehaviorSubject<WsState>.seeded(WsState.disconnected);
  Stream<WsState> get state => _stateController.stream;

  // 重连参数（对齐 Android）
  static const _maxReconnectDelay = Duration(seconds: 30);
  static const _initialDelay = Duration(seconds: 1);
  int _reconnectAttempt = 0;

  Future<void> connect(String wsUrl, String token, int tenantId, int userId);
  void disconnect();
  void _scheduleReconnect();      // 指数退避 + 30% jitter
  void _handleMessage(dynamic data);  // JSON → WsEvent 分发
  void _startHeartbeat();         // 30s foreground / 120s background
}
```

### 3.5 Token 自动刷新 (Dio 拦截器)

```dart
/// 对应 Android TokenAuthenticator (OkHttp Authenticator)
class TokenRefreshInterceptor extends QueuedInterceptor {
  final Dio _dio;
  final SecureStorage _storage;

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    if (err.response?.statusCode == 401) {
      // Mutex 保护，防止并发刷新（对齐 Android 的 Mutex）
      final newToken = await _refreshToken();
      if (newToken != null) {
        // 用新 Token 重试原请求
        final retryResponse = await _retryWithNewToken(err.requestOptions, newToken);
        return handler.resolve(retryResponse);
      }
    }
    handler.next(err);
  }
}
```

---

## 4. 模块对齐清单

### 4.1 Android → Flutter 文件映射

| Android 文件 | Flutter 对应 | 说明 |
|-------------|-------------|------|
| **Data Layer** | | |
| `AuthApi.kt` (Retrofit) | `auth_api.dart` (Dio) | 7 个认证端点 |
| `MessageApi.kt` | `message_api.dart` | 7 个消息端点 |
| `GroupApi.kt` | `group_api.dart` | 25 个群组端点 |
| `ConversationApi.kt` | `conversation_api.dart` | 11 个会话端点 |
| `FriendApi.kt` | `friend_api.dart` | 10 个好友端点 |
| `UserApi.kt` | `user_api.dart` | 10 个用户端点 |
| `SyncApi.kt` | `sync_api.dart` | 1 个同步端点 |
| `RtcApi.kt` | `rtc_api.dart` | 6 个音视频端点 |
| `ReactionApi.kt` | `reaction_api.dart` | 3 个表态端点 |
| `FavoriteApi.kt` | `favorite_api.dart` | 3 个收藏端点 |
| `SecurityApi.kt` | `security_api.dart` | 4 个安全端点 |
| `PushApi.kt` | `push_api.dart` | 3 个推送端点 |
| `UploadApi.kt` | `upload_api.dart` | 5 个上传端点 |
| `MessageEntity.kt` (Room) | `messages_table.dart` (Drift) | 消息表 |
| `ConversationEntity.kt` | `conversations_table.dart` | 会话表 |
| `FriendEntity.kt` | `friends_table.dart` | 好友表 |
| `GroupEntity.kt` | `groups_table.dart` | 群组表 |
| `GroupMemberEntity.kt` | `group_members_table.dart` | 群成员表 |
| `UserEntity.kt` | `users_table.dart` | 用户缓存表 |
| `MessageRepositoryImpl.kt` | `message_repository.dart` | 含 SEQ + 补拉 |
| `ConversationRepositoryImpl.kt` | `conversation_repository.dart` | 三层缓存 |
| `SyncRepositoryImpl.kt` | `sync_repository.dart` | 增量同步 |
| **WebSocket** | | |
| `WebSocketManager.kt` | `ws_manager.dart` | 连接 + 重连 + 心跳 |
| `WsEventDispatcher.kt` | `ws_event_dispatcher.dart` | 27 种事件路由 |
| `WebSocketReconnectHandler.kt` | `ws_reconnect_handler.dart` | jitter + 补拉 |
| `MessageSeqValidator.kt` | `msg_seq_validator.dart` | Gap 检测 |
| **Push** | | |
| `JPushManager.kt` | `push_manager.dart` | 统一推送管理 |
| `JPushReceiver.kt` | (jpush_flutter 回调) | 插件处理 |
| `FCMService.kt` | (firebase_messaging 回调) | 插件处理 |
| `PushRouter.kt` | `push_router.dart` | 点击路由 |
| `NotificationHelper.kt` | `notification_helper.dart` | 本地通知 |
| **RTC** | | |
| `AgoraRtcManager.kt` | `agora_rtc_manager.dart` | Agora 封装 |
| `CallManager.kt` | `call_manager.dart` | 通话状态机 |
| **Domain** | | |
| `Message.kt` (model) | `message.dart` (freezed) | 消息领域模型 |
| `Conversation.kt` | `conversation.dart` | 会话领域模型 |
| 11 个 Repository 接口 | 12 个抽象类 | 完全对齐 |
| 59 个 UseCase | (省略，逻辑内联到 Provider) | Riverpod 简化 |
| **Presentation** | | |
| `ConversationViewModel.kt` | `conversation_provider.dart` | Riverpod 替代 |
| `ChatViewModel.kt` | `chat_provider.dart` | |
| `AuthViewModel.kt` | `auth_provider.dart` | |
| 68 个 Screen/Widget | ~70 个 Screen/Widget | 1:1 对齐 |

### 4.2 WebSocket 事件清单 (27 种)

| 事件 | 触发场景 | 客户端处理 |
|------|---------|-----------|
| `MESSAGE_NEW` | 新消息到达 | 写入 Room + 更新会话摘要 + 通知 |
| `MESSAGE_REVOKED` | 消息被撤回 | 标记 isRevoked + UI 替换 |
| `CONVERSATION_UPDATED` | 会话属性变化 | 更新本地会话 |
| `CONVERSATION_CLEARED` | 清空消息 | 更新 clearedSeq |
| `CONVERSATION_READ` | 已读回执 | 更新 peerLastReadSeq |
| `FRIEND_REQUEST_NEW` | 收到好友申请 | 显示红点 + 通知 |
| `FRIEND_STATUS_CHANGED` | 好友状态变化 | 更新好友列表 |
| `GROUP_CREATED` | 新建群组 | 插入群组 + 会话 |
| `GROUP_UPDATED` | 群信息更新 | 同步更新 |
| `GROUP_DISMISSED` | 群被解散 | 软删除会话 |
| `GROUP_MEMBER_JOINED` | 新成员入群 | 更新成员列表 |
| `GROUP_MEMBER_LEFT` | 成员退群/被踢 | 更新成员列表 |
| `GROUP_SETTINGS_CHANGED` | 群设置变更 | 同步设置 |
| `GROUP_ANNOUNCEMENT_UPDATED` | 群公告更新 | 弹窗/标记 |
| `GROUP_OWNER_TRANSFERRED` | 群主转让 | 更新角色 |
| `GROUP_MEMBER_MUTED` | 成员被禁言 | 更新禁言状态 |
| `GROUP_MEMBER_UNMUTED` | 成员解禁 | 更新禁言状态 |
| `GROUP_ALL_MUTE_CHANGED` | 全员禁言切换 | 更新群设置 |
| `USER_ONLINE` | 好友上线 | 更新在线状态 |
| `USER_OFFLINE` | 好友下线 | 更新在线状态 |
| `USER_PROFILE_UPDATED` | 资料更新 | 更新头像/昵称 |
| `RTC_CALL_INVITE` | 来电邀请 | 弹出来电界面 |
| `RTC_CALL_STATE` | 通话状态变化 | 更新通话 UI |
| `REACTION_ADDED` | 新增表态 | 更新消息 reactions |
| `REACTION_REMOVED` | 移除表态 | 更新消息 reactions |
| `FORCE_LOGOUT` | 强制下线 | 清除状态 → 登录页 |
| `PING` | 心跳 | 回复 PONG |

---

## 5. 关键设计决策

### 5.1 UseCase 层简化

Android 有 59 个 UseCase 文件，大部分只是透传 Repository。Flutter 中 **省略 UseCase 层**，业务逻辑直接写在 Riverpod Provider 中：

```dart
// Android: SendMessageUseCase → MessageRepository → MessageApi
// Flutter: chatProvider 直接调用 messageRepository
@riverpod
class Chat extends _$Chat {
  Future<void> sendMessage(SendMessageRequest request) async {
    final repo = ref.read(messageRepositoryProvider);
    await repo.sendMessage(request);  // 直接调用
  }
}
```

**保留 UseCase 的场景**：跨多个 Repository 的复合操作（如登录后的初始化链路）。

### 5.2 三层缓存策略（完全对齐 Android）

```
1. 内存缓存 (Riverpod StateProvider / Map)
   ↓ miss
2. 本地数据库 (Drift / SQLite)
   ↓ miss
3. 远程 API (Dio)
   ↓ 写回
   更新 Drift → 触发 Stream → 自动刷新 UI
```

### 5.3 消息可靠性（完全对齐 Android）

| 机制 | 实现方式 |
|------|---------|
| 乐观更新 | 发送时先写入 Drift (status=PENDING)，UI 立即显示 |
| SEQ 校验 | `msg_seq_validator.dart` 检测 Gap |
| Gap 补拉 | HTTP `/messages/history?before_seq=X` 拉缺失消息 |
| 失败标记 | catch 异常 → status=FAILED → 显示重发按钮 |
| 孤儿恢复 | 启动时扫描 PENDING 超时消息 → 标记 FAILED |
| 重连补拉 | `ws_reconnect_handler.dart` → jitter + sync + catchUp |
| ACK 重试 | 发送 ACK 失败 → 最多重试 3 次，间隔 1s |

### 5.4 iOS / Android 差异处理

| 差异点 | iOS | Android |
|--------|-----|---------|
| 推送 | APNs (firebase_messaging) | JPush + FCM |
| 文件存储路径 | `getApplicationDocumentsDirectory()` | 同左 (path_provider 统一) |
| 后台保活 | 受限（依赖推送唤醒） | 前台 Service (原生插件) |
| 权限提示 | 系统弹窗 | 运行时权限 |
| 厂商推送 | 无 | 小米/华为/OPPO/vivo (JPush 自动处理) |

---

## 6. 实施阶段规划

### 阶段一：基础框架 + 认证（~3 天）
- [ ] Flutter 项目初始化 + 依赖配置
- [ ] core/ 基础设施：Dio + 拦截器 + Token 管理
- [ ] Drift 数据库 + 6 张表定义
- [ ] 认证模块：租户验证 → 登录/注册 → Token 存储
- [ ] 路由框架 + 主页骨架（底部导航）
- **产出**：可登录，进入空主页

### 阶段二：核心通信（~5 天）
- [ ] WebSocket 连接管理（连接/重连/心跳/jitter）
- [ ] 27 种 WS 事件定义 + 分发器
- [ ] 会话列表（Room 订阅 + 全量拉取 + 置顶/免打扰/删除）
- [ ] 聊天页面：文本消息收发 + 消息列表
- [ ] SEQ 校验 + Gap 补拉
- [ ] 增量同步（群组/好友/会话）
- [ ] 重连补拉（sync + catchUp）
- **产出**：可收发文本消息，会话列表实时更新

### 阶段三：完整消息（~5 天）
- [ ] 图片消息（拍照/相册 + OSS 上传 + 预览）
- [ ] 视频消息（录制/选择 + 上传 + 播放）
- [ ] 语音消息（录制 + 播放 + 时长显示）
- [ ] 文件消息（选择 + 上传 + 下载）
- [ ] 名片 / 位置消息
- [ ] 消息撤回 + 引用回复 + @提及
- [ ] 消息搜索 + 收藏 + 表态
- [ ] 表情面板
- **产出**：完整消息功能

### 阶段四：社交 + 通话 + 推送（~5 天）
- [ ] 好友模块（列表/申请/接受/删除/拉黑/备注）
- [ ] 群组模块（创建/编辑/成员管理/公告/文件/禁言）
- [ ] 音视频通话（Agora 1v1 + 来电浮层）
- [ ] 推送通知（JPush + FCM + 点击路由）
- [ ] 个人中心（资料/设置/通知/隐私/登录历史）
- **产出**：功能完整，可上线

---

## 7. 与 Android 的代码量对比

| 层级 | Android (Kotlin) | Flutter (Dart) | 说明 |
|------|------------------|----------------|------|
| Data 层 | 84 文件 | ~65 文件 | Drift 比 Room 更简洁 |
| Domain 层 | 119 文件 (含 59 UseCase) | ~25 文件 | 省略 UseCase 层 |
| Presentation 层 | 68 文件 | ~70 文件 | Widget 拆分粒度类似 |
| Core/DI 层 | 8 模块 | ~20 文件 | Riverpod 替代 Hilt |
| **总计** | ~258 文件 | ~180 文件 | 减少 30% |
| **预估代码行** | ~25,000 行 | ~18,000 行 | Dart 更简洁 |
