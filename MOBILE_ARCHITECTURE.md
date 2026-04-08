# 原生移动端架构规划

> 基于 Web 前端架构分析，规划原生 Android（Kotlin）和 iOS（Swift）客户端

**更新时间：** 2026-03-11
**版本：** v1.0

---

## 目录

1. [技术栈选型](#技术栈选型)
2. [整体架构设计](#整体架构设计)
3. [Android 端详细设计](#android-端详细设计)
4. [iOS 端详细设计](#ios-端详细设计)
5. [共性模块设计](#共性模块设计)
6. [核心功能实现要点](#核心功能实现要点)
7. [开发路线图](#开发路线图)

---

## 技术栈选型

### Android 端

| 层级 | 技术选型 | 说明 |
|------|---------|------|
| **架构模式** | MVVM + Clean Architecture | 分层清晰，易测试 |
| **UI 框架** | Jetpack Compose | 现代声明式 UI |
| **状态管理** | ViewModel + StateFlow/SharedFlow | 响应式数据流 |
| **依赖注入** | Hilt (Dagger) | 标准 Android DI |
| **网络层** | Retrofit + OkHttp | HTTP 请求 |
| **WebSocket** | OkHttp WebSocket | 长连接 |
| **本地存储** | Room Database | SQLite ORM |
| **图片加载** | Coil | Kotlin 原生 |
| **音视频** | Agora RTC SDK (Native) | 实时通话 |
| **推送** | JPush + Firebase FCM | 双推送通道 |
| **加密** | Android Keystore + Tink | 安全存储 |
| **协程** | Kotlin Coroutines + Flow | 异步处理 |

### iOS 端

| 层级 | 技术选型 | 说明 |
|------|---------|------|
| **架构模式** | MVVM + Clean Architecture | 分层清晰，易测试 |
| **UI 框架** | SwiftUI | 现代声明式 UI |
| **状态管理** | Combine + ObservableObject | 响应式数据流 |
| **依赖注入** | Swinject / 手动注入 | 轻量级 DI |
| **网络层** | URLSession / Alamofire | HTTP 请求 |
| **WebSocket** | Starscream | 长连接 |
| **本地存储** | Core Data / Realm | 对象数据库 |
| **图片加载** | Kingfisher | Swift 标准库 |
| **音视频** | Agora RTC SDK (Native) | 实时通话 |
| **推送** | APNs | 系统推送 |
| **加密** | Keychain + CryptoKit | 安全存储 |
| **并发** | async/await + AsyncStream | 异步处理 |

---

## 整体架构设计

### 分层架构（Clean Architecture）

```
┌─────────────────────────────────────────────┐
│           Presentation Layer                │
│  ┌──────────────┐      ┌──────────────┐    │
│  │  UI (Compose)│      │  ViewModel   │    │
│  │  / SwiftUI   │◄────►│  + StateFlow │    │
│  └──────────────┘      └──────────────┘    │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────▼────────────────────────┐
│            Domain Layer                     │
│  ┌──────────────┐      ┌──────────────┐    │
│  │  Use Cases   │      │  Entities    │    │
│  │  (Business)  │      │  (Models)    │    │
│  └──────────────┘      └──────────────┘    │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────▼────────────────────────┐
│             Data Layer                      │
│  ┌──────────────────────────────────────┐  │
│  │         Repositories                  │  │
│  │  (数据源协调 + 缓存策略)              │  │
│  └─────┬────────────┬──────────────┬────┘  │
│        │            │              │        │
│  ┌─────▼────┐ ┌────▼─────┐ ┌─────▼─────┐  │
│  │ Remote   │ │  Local   │ │ WebSocket │  │
│  │ API      │ │  DB      │ │ Manager   │  │
│  └──────────┘ └──────────┘ └───────────┘  │
└─────────────────────────────────────────────┘
```

### 核心设计原则

1. **单一数据源（Single Source of Truth）**
   - 本地数据库（Room/Core Data）是权威存储
   - Repository 协调远程 API、本地 DB、WebSocket 数据

2. **响应式数据流**
   - Android: StateFlow/SharedFlow
   - iOS: Combine Publisher/AsyncStream
   - UI 自动响应数据变化

3. **离线优先**
   - 优先从本地 DB 加载数据
   - 后台增量同步更新
   - 网络异常时保持可用

4. **线程安全**
   - 所有 DB 操作在后台线程
   - UI 更新在主线程
   - 使用协程/async 管理并发

---

## Android 端详细设计

### 1. 项目结构

```
app/
├── src/main/
│   ├── java/com/example/pim/
│   │   ├── PIMApplication.kt              # Application 入口
│   │   ├── di/                            # Hilt 依赖注入模块
│   │   │   ├── AppModule.kt
│   │   │   ├── NetworkModule.kt
│   │   │   ├── DatabaseModule.kt
│   │   │   └── RepositoryModule.kt
│   │   ├── data/                          # 数据层
│   │   │   ├── local/                     # 本地数据库
│   │   │   │   ├── dao/                   # Room DAO
│   │   │   │   │   ├── MessageDao.kt
│   │   │   │   │   ├── ConversationDao.kt
│   │   │   │   │   ├── FriendDao.kt
│   │   │   │   │   └── GroupDao.kt
│   │   │   │   ├── entities/              # Room Entity
│   │   │   │   │   ├── MessageEntity.kt
│   │   │   │   │   ├── ConversationEntity.kt
│   │   │   │   │   └── ...
│   │   │   │   └── PIMDatabase.kt         # Database 实例
│   │   │   ├── remote/                    # 远程 API
│   │   │   │   ├── api/                   # Retrofit Service
│   │   │   │   │   ├── AuthApi.kt
│   │   │   │   │   ├── MessageApi.kt
│   │   │   │   │   └── ...
│   │   │   │   ├── dto/                   # 网络数据传输对象
│   │   │   │   │   ├── request/
│   │   │   │   │   └── response/
│   │   │   │   └── interceptor/           # 网络拦截器
│   │   │   │       ├── AuthInterceptor.kt
│   │   │   │       ├── TokenRefreshInterceptor.kt
│   │   │   │       └── DecryptionInterceptor.kt
│   │   │   ├── websocket/                 # WebSocket 管理
│   │   │   │   ├── WebSocketManager.kt
│   │   │   │   ├── WebSocketEvent.kt
│   │   │   │   └── MessageSeqValidator.kt
│   │   │   └── repository/                # Repository 实现
│   │   │       ├── MessageRepository.kt
│   │   │       ├── ConversationRepository.kt
│   │   │       └── ...
│   │   ├── domain/                        # 业务逻辑层
│   │   │   ├── model/                     # 领域模型
│   │   │   │   ├── Message.kt
│   │   │   │   ├── Conversation.kt
│   │   │   │   └── ...
│   │   │   ├── usecase/                   # 用例
│   │   │   │   ├── message/
│   │   │   │   │   ├── SendMessageUseCase.kt
│   │   │   │   │   ├── LoadMessagesUseCase.kt
│   │   │   │   │   └── RevokeMessageUseCase.kt
│   │   │   │   ├── conversation/
│   │   │   │   └── ...
│   │   │   └── repository/                # Repository 接口
│   │   │       ├── IMessageRepository.kt
│   │   │       └── ...
│   │   ├── presentation/                  # UI 层
│   │   │   ├── MainActivity.kt
│   │   │   ├── navigation/                # Compose Navigation
│   │   │   │   └── NavGraph.kt
│   │   │   ├── theme/                     # Material3 主题
│   │   │   ├── common/                    # 通用组件
│   │   │   │   ├── LoadingView.kt
│   │   │   │   ├── ErrorView.kt
│   │   │   │   └── ...
│   │   │   └── feature/                   # 功能模块
│   │   │       ├── auth/                  # 认证
│   │   │       │   ├── login/
│   │   │       │   │   ├── LoginScreen.kt
│   │   │       │   │   └── LoginViewModel.kt
│   │   │       │   └── register/
│   │   │       ├── messages/              # 消息
│   │   │       │   ├── conversation_list/
│   │   │       │   │   ├── ConversationListScreen.kt
│   │   │       │   │   └── ConversationListViewModel.kt
│   │   │       │   ├── chat/
│   │   │       │   │   ├── ChatScreen.kt
│   │   │       │   │   ├── ChatViewModel.kt
│   │   │       │   │   └── components/
│   │   │       │   │       ├── MessageItem.kt
│   │   │       │   │       ├── MessageInput.kt
│   │   │       │   │       └── ...
│   │   │       │   └── settings/
│   │   │       ├── friends/               # 好友
│   │   │       ├── groups/                # 群组
│   │   │       ├── profile/               # 个人中心
│   │   │       └── rtc/                   # 音视频通话
│   │   └── util/                          # 工具类
│   │       ├── crypto/                    # 加密工具
│   │       ├── image/                     # 图片处理
│   │       ├── audio/                     # 音频处理
│   │       └── extension/                 # Kotlin 扩展
│   └── res/                               # 资源文件
└── build.gradle.kts
```

### 2. 核心模块实现

#### 2.1 状态管理（ViewModel + StateFlow）

```kotlin
// ChatViewModel.kt
@HiltViewModel
class ChatViewModel @Inject constructor(
    private val sendMessageUseCase: SendMessageUseCase,
    private val loadMessagesUseCase: LoadMessagesUseCase,
    private val messageRepository: IMessageRepository
) : ViewModel() {

    // UI 状态
    private val _uiState = MutableStateFlow(ChatUiState())
    val uiState: StateFlow<ChatUiState> = _uiState.asStateFlow()

    // 消息列表
    private val _messages = MutableStateFlow<List<Message>>(emptyList())
    val messages: StateFlow<List<Message>> = _messages.asStateFlow()

    // 加载消息
    fun loadMessages(conversationId: String) {
        viewModelScope.launch {
            loadMessagesUseCase(conversationId)
                .onStart { _uiState.update { it.copy(loading = true) } }
                .catch { e -> _uiState.update { it.copy(error = e.message) } }
                .collect { msgs -> _messages.value = msgs }
        }
    }

    // 发送消息（乐观更新）
    fun sendMessage(text: String) {
        viewModelScope.launch {
            val optimisticMsg = Message.createOptimistic(text)
            _messages.update { it + optimisticMsg }

            sendMessageUseCase(text, conversationId)
                .onSuccess { serverMsg ->
                    // 替换为服务端消息
                    _messages.update { list ->
                        list.map { if (it.id == optimisticMsg.id) serverMsg else it }
                    }
                }
                .onFailure { error ->
                    // 标记失败
                    _messages.update { list ->
                        list.map { if (it.id == optimisticMsg.id) it.copy(failed = true) else it }
                    }
                }
        }
    }

    // 监听 WebSocket 事件
    init {
        viewModelScope.launch {
            messageRepository.observeNewMessages()
                .collect { newMsg ->
                    _messages.update { it + newMsg }
                }
        }
    }
}

data class ChatUiState(
    val loading: Boolean = false,
    val error: String? = null
)
```

#### 2.2 Repository 模式（三层缓存）

```kotlin
// MessageRepository.kt
@Singleton
class MessageRepository @Inject constructor(
    private val messageApi: MessageApi,
    private val messageDao: MessageDao,
    private val webSocketManager: WebSocketManager
) : IMessageRepository {

    // 内存缓存
    private val memoryCache = ConcurrentHashMap<String, List<Message>>()

    override suspend fun getMessages(conversationId: String): Flow<List<Message>> = flow {
        // 1. 先从内存缓存读取
        memoryCache[conversationId]?.let { emit(it) }

        // 2. 从本地数据库读取
        val localMessages = messageDao.getMessagesByConversation(conversationId)
            .map { it.toDomainModel() }
        emit(localMessages)
        memoryCache[conversationId] = localMessages

        // 3. 从远程 API 获取最新数据
        try {
            val remoteMessages = messageApi.getHistory(conversationId).data
            val domainMessages = remoteMessages.map { it.toDomainModel() }

            // 更新数据库和缓存
            messageDao.insertAll(domainMessages.map { it.toEntity() })
            memoryCache[conversationId] = domainMessages
            emit(domainMessages)
        } catch (e: Exception) {
            // 网络失败时，使用本地数据
            Timber.w(e, "Failed to fetch remote messages")
        }
    }

    override suspend fun sendMessage(message: Message): Result<Message> {
        return try {
            // 调用 API
            val response = messageApi.send(message.toDto())
            val serverMessage = response.data.toDomainModel()

            // 保存到数据库
            messageDao.insert(serverMessage.toEntity())

            // 更新缓存
            memoryCache[message.conversationId]?.let {
                memoryCache[message.conversationId] = it + serverMessage
            }

            Result.success(serverMessage)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    // 观察 WebSocket 新消息
    override fun observeNewMessages(): Flow<Message> =
        webSocketManager.events
            .filterIsInstance<WebSocketEvent.MessageNew>()
            .map { event ->
                val message = event.data.toDomainModel()
                // 保存到数据库
                messageDao.insert(message.toEntity())
                message
            }
}
```

#### 2.3 WebSocket 管理器（seq 校验 + Gap 补拉）

```kotlin
// WebSocketManager.kt
@Singleton
class WebSocketManager @Inject constructor(
    private val okHttpClient: OkHttpClient,
    private val messageDao: MessageDao,
    private val messageApi: MessageApi
) {
    private var webSocket: WebSocket? = null
    private val _events = MutableSharedFlow<WebSocketEvent>()
    val events: SharedFlow<WebSocketEvent> = _events.asSharedFlow()

    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())

    fun connect(token: String) {
        val request = Request.Builder()
            .url("wss://example.com/ws")
            .addHeader("Authorization", "Bearer $token")
            .build()

        webSocket = okHttpClient.newWebSocket(request, object : WebSocketListener() {
            override fun onMessage(webSocket: WebSocket, text: String) {
                scope.launch { handleMessage(text) }
            }

            override fun onFailure(webSocket: WebSocket, t: Throwable, response: Response?) {
                scheduleReconnect()
            }
        })
    }

    private suspend fun handleMessage(json: String) {
        val event = Json.decodeFromString<WSMessage>(json)

        when (event.type) {
            "MESSAGE_NEW" -> {
                val data = event.data as MessageData
                val conversationId = data.conversationId
                val seq = data.seq

                // 检查 seq 连续性
                val lastSeq = messageDao.getLastSeq(conversationId) ?: 0

                if (seq == lastSeq + 1) {
                    // 连续，直接存储
                    messageDao.insert(data.toEntity())
                    _events.emit(WebSocketEvent.MessageNew(data))
                } else if (seq > lastSeq + 1) {
                    // 发现 Gap，触发补拉
                    val missingMessages = messageApi.getHistory(
                        conversationId = conversationId,
                        minSeq = lastSeq + 1,
                        maxSeq = seq - 1
                    ).data

                    // 批量存储
                    messageDao.insertAll(missingMessages.map { it.toEntity() })

                    // 通知 UI 刷新
                    _events.emit(WebSocketEvent.ConversationUpdated(conversationId))
                }
            }
            "MESSAGE_REVOKED" -> {
                val data = event.data as RevokeData
                messageDao.markAsRevoked(data.messageId)
                _events.emit(WebSocketEvent.MessageRevoked(data))
            }
            // ... 其他事件类型
        }
    }

    // 心跳
    private fun startHeartbeat() {
        scope.launch {
            while (isActive) {
                delay(30_000) // 30 秒
                webSocket?.send("""{"type":"PING"}""")
            }
        }
    }

    // 自动重连（指数退避）
    private fun scheduleReconnect() {
        scope.launch {
            var attempt = 0
            while (attempt < MAX_RETRY) {
                delay((2.0.pow(attempt) * 1000).toLong())
                try {
                    connect(getCurrentToken())
                    break
                } catch (e: Exception) {
                    attempt++
                }
            }
        }
    }
}

sealed class WebSocketEvent {
    data class MessageNew(val data: MessageData) : WebSocketEvent()
    data class MessageRevoked(val data: RevokeData) : WebSocketEvent()
    data class ConversationUpdated(val conversationId: String) : WebSocketEvent()
}
```

#### 2.4 本地数据库（Room）

```kotlin
// MessageEntity.kt
@Entity(
    tableName = "messages",
    indices = [
        Index(value = ["conversation_id", "seq"]),
        Index(value = ["conversation_id", "created_at"])
    ]
)
data class MessageEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "conversation_id") val conversationId: String,
    @ColumnInfo(name = "sender_id") val senderId: String,
    @ColumnInfo(name = "content_type") val contentType: String,
    val content: String,
    val seq: Long,
    @ColumnInfo(name = "created_at") val createdAt: Long,
    @ColumnInfo(name = "is_revoked") val isRevoked: Boolean = false
)

// MessageDao.kt
@Dao
interface MessageDao {
    @Query("SELECT * FROM messages WHERE conversation_id = :conversationId ORDER BY seq ASC")
    suspend fun getMessagesByConversation(conversationId: String): List<MessageEntity>

    @Query("SELECT MAX(seq) FROM messages WHERE conversation_id = :conversationId")
    suspend fun getLastSeq(conversationId: String): Long?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(message: MessageEntity)

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(messages: List<MessageEntity>)

    @Query("UPDATE messages SET is_revoked = 1 WHERE id = :messageId")
    suspend fun markAsRevoked(messageId: String)

    @Query("DELETE FROM messages WHERE conversation_id = :conversationId")
    suspend fun clearConversation(conversationId: String)
}

// PIMDatabase.kt
@Database(
    entities = [
        MessageEntity::class,
        ConversationEntity::class,
        FriendEntity::class,
        GroupEntity::class
    ],
    version = 1
)
abstract class PIMDatabase : RoomDatabase() {
    abstract fun messageDao(): MessageDao
    abstract fun conversationDao(): ConversationDao
    abstract fun friendDao(): FriendDao
    abstract fun groupDao(): GroupDao

    companion object {
        fun getInstance(context: Context, tenantId: String, userId: String): PIMDatabase {
            return Room.databaseBuilder(
                context,
                PIMDatabase::class.java,
                "pim_${tenantId}_${userId}.db"
            )
                .addMigrations() // 数据库迁移
                .build()
        }
    }
}
```

#### 2.5 UI 层（Jetpack Compose）

```kotlin
// ChatScreen.kt
@Composable
fun ChatScreen(
    conversationId: String,
    viewModel: ChatViewModel = hiltViewModel()
) {
    val messages by viewModel.messages.collectAsState()
    val uiState by viewModel.uiState.collectAsState()

    LaunchedEffect(conversationId) {
        viewModel.loadMessages(conversationId)
    }

    Scaffold(
        topBar = { ChatTopBar() },
        bottomBar = { MessageInput(onSend = viewModel::sendMessage) }
    ) { padding ->
        LazyColumn(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding),
            reverseLayout = true // 从底部开始
        ) {
            items(messages, key = { it.id }) { message ->
                MessageItem(message)
            }
        }
    }
}

@Composable
fun MessageItem(message: Message) {
    val isMe = message.senderId == currentUserId

    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = if (isMe) Arrangement.End else Arrangement.Start
    ) {
        if (!isMe) Avatar(message.sender.avatar)

        Surface(
            color = if (isMe) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.surface,
            shape = RoundedCornerShape(12.dp)
        ) {
            when (message.contentType) {
                "TEXT" -> Text(message.content, modifier = Modifier.padding(12.dp))
                "IMAGE" -> AsyncImage(url = message.content, contentDescription = null)
                "FILE" -> FileMessage(message)
            }
        }

        if (isMe) Avatar(currentUser.avatar)
    }
}

@Composable
fun MessageInput(onSend: (String) -> Unit) {
    var text by remember { mutableStateOf("") }

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(8.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        IconButton(onClick = { /* 选择附件 */ }) {
            Icon(Icons.Default.AttachFile, contentDescription = null)
        }

        BasicTextField(
            value = text,
            onValueChange = { text = it },
            modifier = Modifier.weight(1f)
        )

        IconButton(
            onClick = {
                onSend(text)
                text = ""
            },
            enabled = text.isNotBlank()
        ) {
            Icon(Icons.Default.Send, contentDescription = null)
        }
    }
}
```

---

## iOS 端详细设计

### 1. 项目结构

```
PIM/
├── PIM/
│   ├── App/
│   │   ├── PIMApp.swift                   # SwiftUI App 入口
│   │   └── AppDelegate.swift              # UIKit 桥接（推送等）
│   ├── Core/                              # 核心模块
│   │   ├── Data/
│   │   │   ├── Local/                     # 本地存储
│   │   │   │   ├── CoreData/              # Core Data 模型
│   │   │   │   │   ├── PIM.xcdatamodeld
│   │   │   │   │   └── Entities/
│   │   │   │   │       ├── MessageEntity+CoreDataClass.swift
│   │   │   │   │       └── ...
│   │   │   │   └── DAO/                   # 数据访问对象
│   │   │   │       ├── MessageDAO.swift
│   │   │   │       └── ...
│   │   │   ├── Remote/                    # 远程 API
│   │   │   │   ├── API/
│   │   │   │   │   ├── AuthAPI.swift
│   │   │   │   │   ├── MessageAPI.swift
│   │   │   │   │   └── ...
│   │   │   │   ├── DTO/
│   │   │   │   │   ├── Request/
│   │   │   │   │   └── Response/
│   │   │   │   └── APIClient.swift
│   │   │   ├── WebSocket/                 # WebSocket 管理
│   │   │   │   ├── WebSocketManager.swift
│   │   │   │   ├── WebSocketEvent.swift
│   │   │   │   └── MessageSeqValidator.swift
│   │   │   └── Repository/                # Repository 实现
│   │   │       ├── MessageRepository.swift
│   │   │       └── ...
│   │   ├── Domain/                        # 业务逻辑
│   │   │   ├── Model/                     # 领域模型
│   │   │   │   ├── Message.swift
│   │   │   │   ├── Conversation.swift
│   │   │   │   └── ...
│   │   │   ├── UseCase/                   # 用例
│   │   │   │   ├── Message/
│   │   │   │   │   ├── SendMessageUseCase.swift
│   │   │   │   │   └── ...
│   │   │   │   └── ...
│   │   │   └── Repository/                # Repository 协议
│   │   │       ├── MessageRepositoryProtocol.swift
│   │   │       └── ...
│   │   └── Presentation/                  # UI 层
│   │       ├── Navigation/
│   │       │   └── AppNavigation.swift
│   │       ├── Common/                    # 通用组件
│   │       │   ├── LoadingView.swift
│   │       │   └── ...
│   │       └── Features/                  # 功能模块
│   │           ├── Auth/
│   │           │   ├── Login/
│   │           │   │   ├── LoginView.swift
│   │           │   │   └── LoginViewModel.swift
│   │           │   └── Register/
│   │           ├── Messages/
│   │           │   ├── ConversationList/
│   │           │   │   ├── ConversationListView.swift
│   │           │   │   └── ConversationListViewModel.swift
│   │           │   ├── Chat/
│   │           │   │   ├── ChatView.swift
│   │           │   │   ├── ChatViewModel.swift
│   │           │   │   └── Components/
│   │           │   │       ├── MessageRow.swift
│   │           │   │       ├── MessageInput.swift
│   │           │   │       └── ...
│   │           │   └── Settings/
│   │           ├── Friends/
│   │           ├── Groups/
│   │           ├── Profile/
│   │           └── RTC/                   # 音视频通话
│   └── Utilities/                         # 工具类
│       ├── Extensions/
│       ├── Crypto/
│       └── ...
├── PIMTests/
└── PIMUITests/
```

### 2. 核心模块实现

#### 2.1 状态管理（ObservableObject + Combine）

```swift
// ChatViewModel.swift
@MainActor
class ChatViewModel: ObservableObject {
    @Published var messages: [Message] = []
    @Published var isLoading = false
    @Published var error: String?

    private let sendMessageUseCase: SendMessageUseCase
    private let loadMessagesUseCase: LoadMessagesUseCase
    private let messageRepository: MessageRepositoryProtocol
    private var cancellables = Set<AnyCancellable>()

    init(
        conversationId: String,
        sendMessageUseCase: SendMessageUseCase,
        loadMessagesUseCase: LoadMessagesUseCase,
        messageRepository: MessageRepositoryProtocol
    ) {
        self.sendMessageUseCase = sendMessageUseCase
        self.loadMessagesUseCase = loadMessagesUseCase
        self.messageRepository = messageRepository

        observeNewMessages()
    }

    // 加载消息
    func loadMessages(conversationId: String) async {
        isLoading = true
        do {
            messages = try await loadMessagesUseCase.execute(conversationId: conversationId)
        } catch {
            self.error = error.localizedDescription
        }
        isLoading = false
    }

    // 发送消息（乐观更新）
    func sendMessage(text: String, conversationId: String) async {
        let optimisticMessage = Message.createOptimistic(text: text, conversationId: conversationId)
        messages.append(optimisticMessage)

        do {
            let serverMessage = try await sendMessageUseCase.execute(text: text, conversationId: conversationId)
            // 替换为服务端消息
            if let index = messages.firstIndex(where: { $0.id == optimisticMessage.id }) {
                messages[index] = serverMessage
            }
        } catch {
            // 标记失败
            if let index = messages.firstIndex(where: { $0.id == optimisticMessage.id }) {
                messages[index].failed = true
            }
        }
    }

    // 监听 WebSocket 新消息
    private func observeNewMessages() {
        messageRepository.observeNewMessages()
            .receive(on: DispatchQueue.main)
            .sink { [weak self] newMessage in
                self?.messages.append(newMessage)
            }
            .store(in: &cancellables)
    }
}
```

#### 2.2 Repository 模式（三层缓存）

```swift
// MessageRepository.swift
class MessageRepository: MessageRepositoryProtocol {
    private let messageAPI: MessageAPI
    private let messageDAO: MessageDAO
    private let webSocketManager: WebSocketManager

    // 内存缓存
    private var memoryCache: [String: [Message]] = [:]
    private let cacheLock = NSLock()

    // 新消息流
    private let newMessagesSubject = PassthroughSubject<Message, Never>()

    init(messageAPI: MessageAPI, messageDAO: MessageDAO, webSocketManager: WebSocketManager) {
        self.messageAPI = messageAPI
        self.messageDAO = messageDAO
        self.webSocketManager = webSocketManager

        observeWebSocketEvents()
    }

    func getMessages(conversationId: String) async throws -> [Message] {
        // 1. 先从内存缓存读取
        cacheLock.lock()
        if let cached = memoryCache[conversationId] {
            cacheLock.unlock()
            return cached
        }
        cacheLock.unlock()

        // 2. 从本地数据库读取
        let localMessages = try await messageDAO.getMessages(conversationId: conversationId)
        cacheLock.lock()
        memoryCache[conversationId] = localMessages
        cacheLock.unlock()

        // 3. 从远程 API 获取最新数据（后台）
        Task.detached {
            do {
                let remoteMessages = try await self.messageAPI.getHistory(conversationId: conversationId)

                // 更新数据库
                try await self.messageDAO.insertAll(messages: remoteMessages)

                // 更新缓存
                self.cacheLock.lock()
                self.memoryCache[conversationId] = remoteMessages
                self.cacheLock.unlock()
            } catch {
                print("Failed to fetch remote messages: \(error)")
            }
        }

        return localMessages
    }

    func sendMessage(message: Message) async throws -> Message {
        // 调用 API
        let serverMessage = try await messageAPI.send(message: message)

        // 保存到数据库
        try await messageDAO.insert(message: serverMessage)

        // 更新缓存
        cacheLock.lock()
        if var cached = memoryCache[message.conversationId] {
            cached.append(serverMessage)
            memoryCache[message.conversationId] = cached
        }
        cacheLock.unlock()

        return serverMessage
    }

    func observeNewMessages() -> AnyPublisher<Message, Never> {
        return newMessagesSubject.eraseToAnyPublisher()
    }

    private func observeWebSocketEvents() {
        webSocketManager.events
            .sink { [weak self] event in
                guard let self = self else { return }

                switch event {
                case .messageNew(let message):
                    Task {
                        // 保存到数据库
                        try? await self.messageDAO.insert(message: message)

                        // 通知订阅者
                        self.newMessagesSubject.send(message)
                    }
                default:
                    break
                }
            }
            .store(in: &cancellables)
    }
}
```

#### 2.3 WebSocket 管理器（Starscream）

```swift
// WebSocketManager.swift
class WebSocketManager: ObservableObject {
    private var webSocket: WebSocket?
    private let eventSubject = PassthroughSubject<WebSocketEvent, Never>()

    var events: AnyPublisher<WebSocketEvent, Never> {
        eventSubject.eraseToAnyPublisher()
    }

    private let messageDAO: MessageDAO
    private let messageAPI: MessageAPI

    init(messageDAO: MessageDAO, messageAPI: MessageAPI) {
        self.messageDAO = messageDAO
        self.messageAPI = messageAPI
    }

    func connect(token: String) {
        var request = URLRequest(url: URL(string: "wss://example.com/ws")!)
        request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")

        webSocket = WebSocket(request: request)
        webSocket?.delegate = self
        webSocket?.connect()

        startHeartbeat()
    }

    func disconnect() {
        webSocket?.disconnect()
    }

    private func startHeartbeat() {
        Timer.scheduledTimer(withTimeInterval: 30, repeats: true) { [weak self] _ in
            self?.webSocket?.write(string: "{\"type\":\"PING\"}")
        }
    }
}

extension WebSocketManager: WebSocketDelegate {
    func didReceive(event: Starscream.WebSocketEvent, client: Starscream.WebSocketClient) {
        switch event {
        case .text(let text):
            handleMessage(json: text)
        case .disconnected:
            scheduleReconnect()
        default:
            break
        }
    }

    private func handleMessage(json: String) {
        guard let data = json.data(using: .utf8),
              let wsMessage = try? JSONDecoder().decode(WSMessage.self, from: data) else {
            return
        }

        Task {
            switch wsMessage.type {
            case "MESSAGE_NEW":
                let message = wsMessage.data
                let conversationId = message.conversationId
                let seq = message.seq

                // 检查 seq 连续性
                let lastSeq = await messageDAO.getLastSeq(conversationId: conversationId) ?? 0

                if seq == lastSeq + 1 {
                    // 连续，直接存储
                    try? await messageDAO.insert(message: message)
                    eventSubject.send(.messageNew(message))
                } else if seq > lastSeq + 1 {
                    // 发现 Gap，触发补拉
                    let missingMessages = try? await messageAPI.getHistory(
                        conversationId: conversationId,
                        minSeq: lastSeq + 1,
                        maxSeq: seq - 1
                    )

                    if let missing = missingMessages {
                        try? await messageDAO.insertAll(messages: missing)
                    }

                    eventSubject.send(.conversationUpdated(conversationId))
                }

            case "MESSAGE_REVOKED":
                let revokeData = wsMessage.data
                try? await messageDAO.markAsRevoked(messageId: revokeData.messageId)
                eventSubject.send(.messageRevoked(revokeData))

            default:
                break
            }
        }
    }

    private func scheduleReconnect() {
        // 指数退避重连
        var attempt = 0
        Timer.scheduledTimer(withTimeInterval: pow(2.0, Double(attempt)), repeats: false) { [weak self] _ in
            self?.connect(token: getCurrentToken())
            attempt += 1
        }
    }
}

enum WebSocketEvent {
    case messageNew(Message)
    case messageRevoked(RevokeData)
    case conversationUpdated(String)
}
```

#### 2.4 本地数据库（Core Data）

```swift
// Core Data 模型（PIM.xcdatamodeld）
// MessageEntity
@NSManaged public class MessageEntity: NSManagedObject {
    @NSManaged public var id: String
    @NSManaged public var conversationId: String
    @NSManaged public var senderId: String
    @NSManaged public var contentType: String
    @NSManaged public var content: String
    @NSManaged public var seq: Int64
    @NSManaged public var createdAt: Date
    @NSManaged public var isRevoked: Bool
}

// MessageDAO.swift
actor MessageDAO {
    private let context: NSManagedObjectContext

    init(context: NSManagedObjectContext) {
        self.context = context
    }

    func getMessages(conversationId: String) async throws -> [Message] {
        let request = MessageEntity.fetchRequest()
        request.predicate = NSPredicate(format: "conversationId == %@", conversationId)
        request.sortDescriptors = [NSSortDescriptor(key: "seq", ascending: true)]

        let entities = try context.fetch(request)
        return entities.map { $0.toDomainModel() }
    }

    func getLastSeq(conversationId: String) async -> Int64? {
        let request = MessageEntity.fetchRequest()
        request.predicate = NSPredicate(format: "conversationId == %@", conversationId)
        request.sortDescriptors = [NSSortDescriptor(key: "seq", ascending: false)]
        request.fetchLimit = 1

        let result = try? context.fetch(request)
        return result?.first?.seq
    }

    func insert(message: Message) async throws {
        let entity = MessageEntity(context: context)
        entity.id = message.id
        entity.conversationId = message.conversationId
        entity.senderId = message.senderId
        entity.contentType = message.contentType
        entity.content = message.content
        entity.seq = Int64(message.seq)
        entity.createdAt = message.createdAt
        entity.isRevoked = message.isRevoked

        try context.save()
    }

    func insertAll(messages: [Message]) async throws {
        for message in messages {
            let entity = MessageEntity(context: context)
            // ... 设置属性
        }
        try context.save()
    }

    func markAsRevoked(messageId: String) async throws {
        let request = MessageEntity.fetchRequest()
        request.predicate = NSPredicate(format: "id == %@", messageId)

        if let entity = try context.fetch(request).first {
            entity.isRevoked = true
            try context.save()
        }
    }
}

// 数据库管理（按用户隔离）
class CoreDataManager {
    static func container(tenantId: String, userId: String) -> NSPersistentContainer {
        let container = NSPersistentContainer(name: "PIM")

        let storeURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
            .appendingPathComponent("pim_\(tenantId)_\(userId).sqlite")

        let description = NSPersistentStoreDescription(url: storeURL)
        container.persistentStoreDescriptions = [description]

        container.loadPersistentStores { _, error in
            if let error = error {
                fatalError("Core Data failed to load: \(error.localizedDescription)")
            }
        }

        return container
    }
}
```

#### 2.5 UI 层（SwiftUI）

```swift
// ChatView.swift
struct ChatView: View {
    let conversationId: String
    @StateObject private var viewModel: ChatViewModel

    init(conversationId: String) {
        self.conversationId = conversationId
        _viewModel = StateObject(wrappedValue: ChatViewModel(conversationId: conversationId))
    }

    var body: some View {
        VStack(spacing: 0) {
            // 消息列表
            ScrollView {
                LazyVStack(spacing: 8) {
                    ForEach(viewModel.messages) { message in
                        MessageRow(message: message)
                    }
                }
                .padding()
            }

            // 输入框
            MessageInput(onSend: { text in
                Task {
                    await viewModel.sendMessage(text: text, conversationId: conversationId)
                }
            })
        }
        .navigationTitle("聊天")
        .task {
            await viewModel.loadMessages(conversationId: conversationId)
        }
    }
}

// MessageRow.swift
struct MessageRow: View {
    let message: Message
    @EnvironmentObject var authStore: AuthStore

    var isMe: Bool {
        message.senderId == authStore.currentUserId
    }

    var body: some View {
        HStack(alignment: .top, spacing: 12) {
            if !isMe {
                AsyncImage(url: URL(string: message.sender.avatar)) { image in
                    image.resizable()
                } placeholder: {
                    Color.gray
                }
                .frame(width: 40, height: 40)
                .clipShape(Circle())
            }

            Spacer()

            // 消息气泡
            Group {
                switch message.contentType {
                case "TEXT":
                    Text(message.content)
                        .padding(12)
                        .background(isMe ? Color.blue : Color.gray.opacity(0.2))
                        .foregroundColor(isMe ? .white : .primary)
                        .cornerRadius(16)
                case "IMAGE":
                    AsyncImage(url: URL(string: message.content)) { image in
                        image.resizable()
                            .scaledToFit()
                    } placeholder: {
                        ProgressView()
                    }
                    .frame(maxWidth: 200)
                    .cornerRadius(12)
                default:
                    EmptyView()
                }
            }

            Spacer()

            if isMe {
                AsyncImage(url: URL(string: authStore.currentUser?.avatar ?? "")) { image in
                    image.resizable()
                } placeholder: {
                    Color.gray
                }
                .frame(width: 40, height: 40)
                .clipShape(Circle())
            }
        }
    }
}

// MessageInput.swift
struct MessageInput: View {
    @State private var text = ""
    let onSend: (String) -> Void

    var body: some View {
        HStack(spacing: 12) {
            Button(action: { /* 附件 */ }) {
                Image(systemName: "paperclip")
            }

            TextField("输入消息", text: $text)
                .textFieldStyle(.roundedBorder)

            Button(action: {
                onSend(text)
                text = ""
            }) {
                Image(systemName: "arrow.up.circle.fill")
                    .font(.title2)
            }
            .disabled(text.isEmpty)
        }
        .padding()
        .background(Color(UIColor.systemBackground))
    }
}
```

---

## 共性模块设计

### 1. 推送通知

#### Android（JPush + FCM）

```kotlin
// PushManager.kt
@Singleton
class PushManager @Inject constructor(
    private val context: Context
) {
    fun init() {
        // JPush 初始化
        JPushInterface.setDebugMode(BuildConfig.DEBUG)
        JPushInterface.init(context)

        // FCM 初始化
        FirebaseMessaging.getInstance().token.addOnCompleteListener { task ->
            if (task.isSuccessful) {
                val token = task.result
                uploadDeviceToken(token)
            }
        }
    }

    private fun uploadDeviceToken(token: String) {
        // 上传到后端
        apiClient.uploadDeviceToken(token)
    }
}

// MyFirebaseMessagingService.kt
class MyFirebaseMessagingService : FirebaseMessagingService() {
    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        val notification = remoteMessage.notification ?: return

        // 显示通知
        showNotification(
            title = notification.title ?: "",
            body = notification.body ?: "",
            data = remoteMessage.data
        )
    }

    private fun showNotification(title: String, body: String, data: Map<String, String>) {
        val notificationManager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

        val notification = NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle(title)
            .setContentText(body)
            .setSmallIcon(R.drawable.ic_notification)
            .setAutoCancel(true)
            .build()

        notificationManager.notify(System.currentTimeMillis().toInt(), notification)
    }
}
```

#### iOS（APNs）

```swift
// PushManager.swift
class PushManager {
    static let shared = PushManager()

    func registerForPushNotifications() {
        UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge]) { granted, _ in
            guard granted else { return }

            DispatchQueue.main.async {
                UIApplication.shared.registerForRemoteNotifications()
            }
        }
    }

    func didRegisterForRemoteNotifications(deviceToken: Data) {
        let tokenParts = deviceToken.map { data in String(format: "%02.2hhx", data) }
        let token = tokenParts.joined()

        // 上传到后端
        Task {
            try? await APIClient.shared.uploadDeviceToken(token)
        }
    }
}

// AppDelegate.swift
class AppDelegate: NSObject, UIApplicationDelegate, UNUserNotificationCenterDelegate {
    func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        PushManager.shared.didRegisterForRemoteNotifications(deviceToken: deviceToken)
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
        let userInfo = response.notification.request.content.userInfo

        // 处理推送点击
        if let conversationId = userInfo["conversation_id"] as? String {
            // 跳转到聊天页面
            NavigationManager.shared.navigate(to: .chat(conversationId))
        }

        completionHandler()
    }
}
```

### 2. 音视频通话（Agora）

#### Android

```kotlin
// AgoraManager.kt
@Singleton
class AgoraManager @Inject constructor() {
    private var rtcEngine: RtcEngine? = null
    private var channel: RtcChannel? = null

    fun init(context: Context) {
        val config = RtcEngineConfig()
        config.mContext = context
        config.mAppId = AGORA_APP_ID
        config.mEventHandler = object : IRtcEngineEventHandler() {
            override fun onUserJoined(uid: Int, elapsed: Int) {
                // 远端用户加入
            }

            override fun onUserOffline(uid: Int, reason: Int) {
                // 远端用户离开
            }
        }

        rtcEngine = RtcEngine.create(config)
    }

    suspend fun joinChannel(token: String, channelName: String, uid: Int): Result<Unit> {
        return try {
            rtcEngine?.joinChannel(token, channelName, null, uid)
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    fun leaveChannel() {
        rtcEngine?.leaveChannel()
    }

    fun muteLocalAudio(muted: Boolean) {
        rtcEngine?.muteLocalAudioStream(muted)
    }

    fun switchCamera() {
        rtcEngine?.switchCamera()
    }
}
```

#### iOS

```swift
// AgoraManager.swift
class AgoraManager: NSObject {
    private var agoraKit: AgoraRtcEngineKit?

    func initialize() {
        let config = AgoraRtcEngineConfig()
        config.appId = AGORA_APP_ID
        agoraKit = AgoraRtcEngineKit.sharedEngine(with: config, delegate: self)
    }

    func joinChannel(token: String, channelName: String, uid: UInt) async throws {
        let option = AgoraRtcChannelMediaOptions()
        option.channelProfile = .communication

        let result = agoraKit?.joinChannel(
            byToken: token,
            channelId: channelName,
            uid: uid,
            mediaOptions: option
        )

        if result != 0 {
            throw AgoraError.joinChannelFailed
        }
    }

    func leaveChannel() {
        agoraKit?.leaveChannel(nil)
    }

    func muteLocalAudio(_ muted: Bool) {
        agoraKit?.muteLocalAudioStream(muted)
    }

    func switchCamera() {
        agoraKit?.switchCamera()
    }
}

extension AgoraManager: AgoraRtcEngineDelegate {
    func rtcEngine(_ engine: AgoraRtcEngineKit, didJoinedOfUid uid: UInt, elapsed: Int) {
        // 远端用户加入
    }

    func rtcEngine(_ engine: AgoraRtcEngineKit, didOfflineOfUid uid: UInt, reason: AgoraUserOfflineReason) {
        // 远端用户离开
    }
}
```

### 3. 文件上传（OSS 直传）

#### Android

```kotlin
// OSSManager.kt
@Singleton
class OSSManager @Inject constructor(
    private val uploadApi: UploadApi
) {
    suspend fun uploadImage(file: File): Result<String> {
        return try {
            // 1. 获取预签名 URL
            val presignedUrl = uploadApi.getPresignedUrl(
                filename = file.name,
                contentType = "image/jpeg"
            ).data.url

            // 2. 直传到 OSS
            val response = OkHttpClient().newCall(
                Request.Builder()
                    .url(presignedUrl)
                    .put(file.asRequestBody("image/jpeg".toMediaType()))
                    .build()
            ).execute()

            if (response.isSuccessful) {
                Result.success(extractUrlFromPresigned(presignedUrl))
            } else {
                Result.failure(Exception("Upload failed"))
            }
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    private fun extractUrlFromPresigned(url: String): String {
        return url.substringBefore("?")
    }
}
```

#### iOS

```swift
// OSSManager.swift
class OSSManager {
    func uploadImage(image: UIImage) async throws -> String {
        guard let imageData = image.jpegData(compressionQuality: 0.8) else {
            throw OSSError.invalidImageData
        }

        // 1. 获取预签名 URL
        let presignedResponse = try await UploadAPI.getPresignedUrl(
            filename: "image_\(UUID().uuidString).jpg",
            contentType: "image/jpeg"
        )

        // 2. 直传到 OSS
        var request = URLRequest(url: URL(string: presignedResponse.url)!)
        request.httpMethod = "PUT"
        request.httpBody = imageData
        request.setValue("image/jpeg", forHTTPHeaderField: "Content-Type")

        let (_, response) = try await URLSession.shared.data(for: request)

        guard let httpResponse = response as? HTTPURLResponse, httpResponse.statusCode == 200 else {
            throw OSSError.uploadFailed
        }

        // 返回去掉查询参数的 URL
        return presignedResponse.url.components(separatedBy: "?").first ?? presignedResponse.url
    }
}
```

### 4. 数据加密

#### Android（Android Keystore + Tink）

```kotlin
// CryptoManager.kt
@Singleton
class CryptoManager @Inject constructor(
    private val context: Context
) {
    private val keysetHandle: KeysetHandle

    init {
        AeadConfig.register()

        val masterKeyUri = "android-keystore://master_key"
        keysetHandle = AndroidKeysetManager.Builder()
            .withSharedPref(context, "keyset", "pref_name")
            .withKeyTemplate(AeadKeyTemplates.AES256_GCM)
            .withMasterKeyUri(masterKeyUri)
            .build()
            .keysetHandle
    }

    fun encrypt(plaintext: String): String {
        val aead = keysetHandle.getPrimitive(Aead::class.java)
        val ciphertext = aead.encrypt(plaintext.toByteArray(), null)
        return Base64.encodeToString(ciphertext, Base64.DEFAULT)
    }

    fun decrypt(ciphertext: String): String {
        val aead = keysetHandle.getPrimitive(Aead::class.java)
        val encrypted = Base64.decode(ciphertext, Base64.DEFAULT)
        val decrypted = aead.decrypt(encrypted, null)
        return String(decrypted)
    }
}
```

#### iOS（Keychain + CryptoKit）

```swift
// CryptoManager.swift
import CryptoKit

class CryptoManager {
    private let symmetricKey: SymmetricKey

    init() {
        // 从 Keychain 加载或生成密钥
        if let keyData = KeychainManager.load(key: "encryption_key") {
            symmetricKey = SymmetricKey(data: keyData)
        } else {
            symmetricKey = SymmetricKey(size: .bits256)
            KeychainManager.save(key: "encryption_key", data: symmetricKey.withUnsafeBytes { Data($0) })
        }
    }

    func encrypt(plaintext: String) throws -> String {
        let data = Data(plaintext.utf8)
        let sealedBox = try AES.GCM.seal(data, using: symmetricKey)
        return sealedBox.combined!.base64EncodedString()
    }

    func decrypt(ciphertext: String) throws -> String {
        let data = Data(base64Encoded: ciphertext)!
        let sealedBox = try AES.GCM.SealedBox(combined: data)
        let decryptedData = try AES.GCM.open(sealedBox, using: symmetricKey)
        return String(data: decryptedData, encoding: .utf8)!
    }
}

// KeychainManager.swift
class KeychainManager {
    static func save(key: String, data: Data) {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecValueData as String: data
        ]
        SecItemDelete(query as CFDictionary)
        SecItemAdd(query as CFDictionary, nil)
    }

    static func load(key: String) -> Data? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecReturnData as String: true
        ]

        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)

        return status == errSecSuccess ? result as? Data : nil
    }
}
```

---

## 核心功能实现要点

### 1. 消息发送流程（乐观更新）

```
用户输入 → 立即创建临时消息（is_sending: true）→ 插入列表顶部
         ↓
      （可选）上传文件（显示进度）
         ↓
      调用 API 发送
         ↓
   成功：替换为服务端消息（带 seq）
   失败：标记失败（failed: true）+ 显示重试按钮
```

### 2. 消息接收流程（seq 校验 + Gap 补拉）

```
WebSocket 收到消息 → 提取 seq
         ↓
   查询本地 lastSeq
         ↓
   seq == lastSeq + 1？
     ├─ YES → 连续消息
     │        ↓
     │     保存到数据库 → 通知 UI 刷新
     │
     └─ NO → seq > lastSeq + 1
              ↓
          检测到 Gap（消息缺失）
              ↓
          HTTP 补拉 [lastSeq+1, seq-1] 区间
              ↓
          批量保存到数据库 → 通知 UI 刷新
```

### 3. 离线消息同步流程

```
用户登录 / App 启动
     ↓
连接 WebSocket
     ↓
从本地 DB 加载 lastSyncTime
     ↓
调用 /sync/data?since=lastSyncTime
     ↓
后端返回增量数据（conversations/friends/groups）
     ↓
批量写入本地 DB
     ↓
更新 lastSyncTime
     ↓
UI 从 DB 加载最新数据
```

### 4. Token 刷新流程（无感知）

```
请求 API → 401 Unauthorized
     ↓
拦截器捕获 → 暂停当前请求
     ↓
调用 /auth/refresh（使用 refresh_token）
     ↓
获取新的 access_token
     ↓
更新内存 + 持久化存储
     ↓
重试原请求（自动注入新 token）
     ↓
刷新失败 → 清除所有认证信息 → 跳转登录页
```

### 5. 音视频通话流程

```
发起方：点击呼叫按钮
     ↓
调用 /rtc/initiate-call（获取 Agora 频道信息）
     ↓
服务端通过 WS 向接收方推送 RTC_CALL_INVITE
     ↓
接收方：显示来电弹窗（铃声 + 振动）
     ↓
接收方点击接听
     ↓
调用 /rtc/accept-call
     ↓
双方获取 Agora token 和频道名
     ↓
agoraKit.joinChannel()
     ↓
建立音视频流 → 通话进行中
     ↓
任一方挂断 → leaveChannel() → 服务端通知对方
```

---

## 开发路线图

### Phase 1: 基础架构搭建（2 周）

#### Android
- [x] 项目创建（Jetpack Compose + Hilt）
- [x] 分层架构搭建（Data/Domain/Presentation）
- [x] Room Database 设计（Entity + DAO）
- [x] Retrofit API 封装（ApiClient + Interceptor）
- [x] WebSocket 管理器（OkHttp WebSocket）
- [x] 依赖注入配置（Hilt Module）

#### iOS
- [ ] 项目创建（SwiftUI + Swinject）
- [ ] 分层架构搭建（Data/Domain/Presentation）
- [ ] Core Data 设计（Entity + DAO）
- [ ] URLSession API 封装（APIClient + Interceptor）
- [ ] WebSocket 管理器（Starscream）
- [ ] 依赖注入配置（Swinject Container）

### Phase 2: 认证与用户模块（1 周）

- [x] 登录/注册页面
- [x] Token 管理（存储 + 刷新）
- [x] 用户状态管理（AuthStore）
- [x] 个人中心页面
- [x] 头像上传（OSS 直传）

### Phase 3: 消息核心功能（3 周）

- [x] 会话列表页面
- [x] 聊天页面（虚拟滚动列表）
- [x] 发送文本消息（乐观更新）
- [x] 接收实时消息（WebSocket）
- [x] seq 校验 + Gap 补拉
- [x] 消息撤回
- [x] 消息已读标记
- [x] 会话设置（置顶/免打扰/清空）

### Phase 4: 多媒体消息（2 周）

- [x] 图片消息（拍照/相册 + 预览）
- [x] 文件消息（上传 + 下载）
- [x] 语音消息（录音 + 播放）
- [x] 视频消息（录制 + 播放）
- [x] 名片消息

### Phase 5: 好友与群组（2 周）

- [x] 好友列表（拼音分组）
- [x] 添加好友
- [x] 好友请求管理
- [x] 群组列表
- [x] 创建群组
- [x] 群详情（成员管理）
- [x] 群设置

### Phase 6: 音视频通话（1.5 周）

- [x] Agora SDK 集成
- [x] 音频通话（呼叫/接听/挂断）
- [x] 视频通话（摄像头切换/静音）
- [x] 来电通知 UI
- [x] 通话中 UI

### Phase 7: 推送与通知（1 周）

- [x] 推送服务集成（JPush/APNs）
- [x] 推送权限请求
- [x] 本地通知（前台消息）
- [x] 推送点击跳转

### Phase 8: 数据同步与离线（1 周）

- [x] 增量同步服务
- [x] 离线消息加载
- [x] 网络状态监听
- [x] 断线重连

### Phase 9: 性能优化与测试（2 周）

- [x] 列表性能优化（懒加载/虚拟滚动）
- [x] 内存优化（图片缓存/数据库清理）
- [x] 网络优化（请求合并/缓存）
- [ ] 单元测试（Repository/UseCase）
- [ ] UI 测试
- [ ] 集成测试

### Phase 10: 发布准备（1 周）

- [ ] 混淆配置（Android ProGuard/iOS Obfuscation）
- [ ] 应用签名
- [ ] 图标与启动页
- [ ] 应用商店截图与描述
- [ ] Beta 测试（TestFlight/Google Play Internal Testing）

---

## 技术债务与注意事项

### Android

1. **内存泄漏风险**
   - ViewModel 中避免持有 Context 引用
   - 正确使用 `viewModelScope` 管理协程生命周期
   - 及时取消订阅（Flow.collect）

2. **线程安全**
   - Room 操作强制在后台线程
   - 使用 `Mutex` 或 `synchronized` 保护共享状态

3. **ProGuard 配置**
   - 保留 Retrofit/OkHttp 相关类
   - 保留 Room Entity 和 DAO
   - 保留 WebSocket 事件类

### iOS

1. **内存管理**
   - 使用 `[weak self]` 避免循环引用
   - 及时取消 Combine 订阅（存储在 `cancellables`）

2. **Core Data 并发**
   - 使用 `actor` 或 `@MainActor` 保证线程安全
   - 避免跨 context 传递 `NSManagedObject`

3. **App Store 审核注意**
   - 推送权限说明（Info.plist）
   - 相机/麦克风权限说明
   - 网络请求使用 HTTPS（除非配置 ATS 例外）

---

## 总结

本架构规划基于 Web 前端的成熟实践，采用原生技术栈为 Android 和 iOS 平台设计了清晰的分层架构。核心设计理念：

1. **复用 Web 核心逻辑**：状态管理、API 封装、WebSocket 机制、数据同步等
2. **原生体验优先**：充分利用平台特性（Jetpack Compose/SwiftUI）
3. **离线优先**：本地数据库作为权威存储，保证流畅体验
4. **可靠性保证**：seq 校验、Gap 补拉、自动重连、Token 刷新

预计开发周期：**16.5 周**（约 4 个月），双端并行开发可缩短至 **2.5-3 个月**。

---

*文档版本：v1.0*
*最后更新：2026-03-11*
