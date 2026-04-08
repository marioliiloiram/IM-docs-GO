# Android 端开发实施计划

> 基于原生 Kotlin + Jetpack Compose 的 IM 客户端开发计划

**项目名称：** 私域 IM - Android 客户端
**技术栈：** Kotlin + Jetpack Compose + MVVM + Clean Architecture
**开发周期：** 16.5 周
**当前进度：** ~99% 完成（仅剩安全设备列表 UI）
**最后更新：** 2026-03-24

---

## 📋 目录

1. [项目初始化](#项目初始化)
2. [Phase 1: 基础架构搭建](#phase-1-基础架构搭建)
3. [Phase 2: 认证与用户模块](#phase-2-认证与用户模块)
4. [Phase 3: 消息核心功能](#phase-3-消息核心功能)
5. [Phase 4: 多媒体消息](#phase-4-多媒体消息)
6. [Phase 5: 好友与群组](#phase-5-好友与群组)
7. [Phase 6: 音视频通话](#phase-6-音视频通话)
8. [Phase 7: 推送与通知](#phase-7-推送与通知)
9. [Phase 8: 数据同步与离线](#phase-8-数据同步与离线)
10. [Phase 9: 性能优化与测试](#phase-9-性能优化与测试)
11. [Phase 10: 发布准备](#phase-10-发布准备)

---

## 项目初始化

### 创建项目

```bash
# 使用 Android Studio 创建新项目
- Project name: PIM-Android
- Package name: com.example.pim
- Language: Kotlin
- Minimum SDK: API 26 (Android 8.0)
- Build configuration: Kotlin DSL
```

### 项目结构

```
PIM-Android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/pim/
│   │   │   │   ├── PIMApplication.kt
│   │   │   │   ├── di/                    # Hilt 依赖注入
│   │   │   │   ├── data/                  # 数据层
│   │   │   │   ├── domain/                # 业务逻辑层
│   │   │   │   ├── presentation/          # UI 层
│   │   │   │   └── util/                  # 工具类
│   │   │   ├── res/                       # 资源文件
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                          # 单元测试
│   │   └── androidTest/                   # UI 测试
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

### 依赖配置（build.gradle.kts）

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.dagger.hilt.android")
    id("kotlin-kapt")
    id("kotlin-parcelize")
}

android {
    namespace = "com.example.pim"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.pim"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }

    buildFeatures {
        compose = true
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.8"
    }
}

dependencies {
    // Kotlin
    implementation("org.jetbrains.kotlin:kotlin-stdlib:1.9.22")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")

    // AndroidX Core
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.7.0")
    implementation("androidx.activity:activity-compose:1.8.2")

    // Jetpack Compose
    implementation(platform("androidx.compose:compose-bom:2024.02.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.navigation:navigation-compose:2.7.6")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.7.0")

    // Hilt 依赖注入
    implementation("com.google.dagger:hilt-android:2.50")
    kapt("com.google.dagger:hilt-android-compiler:2.50")
    implementation("androidx.hilt:hilt-navigation-compose:1.1.0")

    // Room Database
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")

    // Retrofit + OkHttp
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

    // Coil 图片加载
    implementation("io.coil-kt:coil-compose:2.5.0")

    // DataStore (替代 SharedPreferences)
    implementation("androidx.datastore:datastore-preferences:1.0.0")

    // Gson JSON 解析
    implementation("com.google.code.gson:gson:2.10.1")

    // Agora RTC SDK
    implementation("io.agora.rtc:full-sdk:4.3.0")

    // JPush + FCM
    implementation("cn.jiguang.sdk:jpush:5.2.3")
    implementation("com.google.firebase:firebase-messaging:23.4.1")

    // Timber 日志
    implementation("com.jakewharton.timber:timber:5.0.1")

    // 测试依赖
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
    testImplementation("androidx.arch.core:core-testing:2.2.0")
    testImplementation("com.google.truth:truth:1.1.5")
    testImplementation("io.mockk:mockk:1.13.9")

    androidTestImplementation("androidx.test.ext:junit:1.1.5")
    androidTestImplementation("androidx.test.espresso:espresso-core:3.5.1")
    androidTestImplementation(platform("androidx.compose:compose-bom:2024.02.00"))
    androidTestImplementation("androidx.compose.ui:ui-test-junit4")

    debugImplementation("androidx.compose.ui:ui-tooling")
    debugImplementation("androidx.compose.ui:ui-test-manifest")
}
```

---

## Phase 1: 基础架构搭建（2 周）

### 任务清单

#### 1.1 项目配置与依赖（1 天）

- [x] 创建 Android 项目
- [x] 配置 `build.gradle.kts`（添加所有依赖）
- [x] 配置 `proguard-rules.pro`（混淆规则）
- [x] 配置 `AndroidManifest.xml`（权限声明）
- [x] 创建 `.gitignore`

**权限声明（AndroidManifest.xml）：**

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

#### 1.2 Hilt 依赖注入配置（2 天）

**文件清单：**
- `di/AppModule.kt` - 应用级依赖
- `di/NetworkModule.kt` - 网络相关依赖
- `di/DatabaseModule.kt` - 数据库依赖
- `di/RepositoryModule.kt` - Repository 依赖

**示例代码：**

```kotlin
// di/AppModule.kt
@Module
@InstallIn(SingletonComponent::class)
object AppModule {
    @Provides
    @Singleton
    fun provideContext(@ApplicationContext context: Context): Context = context

    @Provides
    @Singleton
    fun provideGson(): Gson = GsonBuilder()
        .setDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'")
        .create()
}

// di/NetworkModule.kt
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides
    @Singleton
    fun provideOkHttpClient(
        authInterceptor: AuthInterceptor,
        tokenRefreshInterceptor: TokenRefreshInterceptor
    ): OkHttpClient {
        return OkHttpClient.Builder()
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .addInterceptor(authInterceptor)
            .addInterceptor(tokenRefreshInterceptor)
            .addInterceptor(HttpLoggingInterceptor().apply {
                level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY
                else HttpLoggingInterceptor.Level.NONE
            })
            .build()
    }

    @Provides
    @Singleton
    fun provideRetrofit(okHttpClient: OkHttpClient, gson: Gson): Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://your-api-domain.com/api/v1/")
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create(gson))
            .build()
    }

    @Provides
    @Singleton
    fun provideAuthApi(retrofit: Retrofit): AuthApi =
        retrofit.create(AuthApi::class.java)

    @Provides
    @Singleton
    fun provideMessageApi(retrofit: Retrofit): MessageApi =
        retrofit.create(MessageApi::class.java)
}

// di/DatabaseModule.kt
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides
    @Singleton
    fun provideDatabase(
        @ApplicationContext context: Context,
        // tenantId 和 userId 从 AuthStore 获取
    ): PIMDatabase {
        return Room.databaseBuilder(
            context,
            PIMDatabase::class.java,
            "pim_database.db" // 登录后动态切换数据库
        )
            // 增量 Migration（v1→v9，共 8 个 Migration，禁止 destructive fallback）
            .addMigrations(*ALL_MIGRATIONS)
            .build()
    }

    @Provides
    fun provideMessageDao(database: PIMDatabase): MessageDao =
        database.messageDao()

    @Provides
    fun provideConversationDao(database: PIMDatabase): ConversationDao =
        database.conversationDao()
}
```

#### 1.3 Room Database 设计（3 天）

**文件清单：**
- `data/local/PIMDatabase.kt`
- `data/local/entities/MessageEntity.kt`
- `data/local/entities/ConversationEntity.kt`
- `data/local/entities/FriendEntity.kt`
- `data/local/entities/GroupEntity.kt`
- `data/local/dao/MessageDao.kt`
- `data/local/dao/ConversationDao.kt`
- `data/local/dao/FriendDao.kt`
- `data/local/dao/GroupDao.kt`

**示例代码：**

```kotlin
// data/local/entities/MessageEntity.kt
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
    @ColumnInfo(name = "sender_name") val senderName: String,
    @ColumnInfo(name = "sender_avatar") val senderAvatar: String?,
    @ColumnInfo(name = "content_type") val contentType: String,
    val content: String,
    val seq: Long,
    @ColumnInfo(name = "created_at") val createdAt: Long,
    @ColumnInfo(name = "is_revoked") val isRevoked: Boolean = false,
    @ColumnInfo(name = "is_read") val isRead: Boolean = false,
    @ColumnInfo(name = "is_sending") val isSending: Boolean = false,
    val failed: Boolean = false
)

// data/local/dao/MessageDao.kt
@Dao
interface MessageDao {
    @Query("SELECT * FROM messages WHERE conversation_id = :conversationId ORDER BY seq ASC")
    fun getMessagesByConversation(conversationId: String): Flow<List<MessageEntity>>

    @Query("SELECT * FROM messages WHERE conversation_id = :conversationId ORDER BY seq DESC LIMIT :limit")
    suspend fun getRecentMessages(conversationId: String, limit: Int = 50): List<MessageEntity>

    @Query("SELECT MAX(seq) FROM messages WHERE conversation_id = :conversationId")
    suspend fun getLastSeq(conversationId: String): Long?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(message: MessageEntity)

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(messages: List<MessageEntity>)

    @Query("UPDATE messages SET is_revoked = 1 WHERE id = :messageId")
    suspend fun markAsRevoked(messageId: String)

    @Query("UPDATE messages SET is_read = 1 WHERE conversation_id = :conversationId")
    suspend fun markAllAsRead(conversationId: String)

    @Query("DELETE FROM messages WHERE conversation_id = :conversationId")
    suspend fun clearConversation(conversationId: String)

    @Query("SELECT COUNT(*) FROM messages WHERE conversation_id = :conversationId AND is_read = 0")
    suspend fun getUnreadCount(conversationId: String): Int
}

// data/local/PIMDatabase.kt
@Database(
    entities = [
        MessageEntity::class,
        ConversationEntity::class,
        FriendEntity::class,
        GroupEntity::class
    ],
    version = 1,
    exportSchema = false
)
abstract class PIMDatabase : RoomDatabase() {
    abstract fun messageDao(): MessageDao
    abstract fun conversationDao(): ConversationDao
    abstract fun friendDao(): FriendDao
    abstract fun groupDao(): GroupDao

    companion object {
        fun createDatabase(context: Context, tenantId: String, userId: String): PIMDatabase {
            return Room.databaseBuilder(
                context,
                PIMDatabase::class.java,
                "pim_${tenantId}_${userId}.db"
            )
                // 增量 Migration（v1→v9，禁止 destructive fallback）
                .addMigrations(*ALL_MIGRATIONS)
                .build()
        }
    }
}
```

#### 1.4 Retrofit API 封装（3 天）

**文件清单：**
- `data/remote/api/AuthApi.kt`
- `data/remote/api/MessageApi.kt`
- `data/remote/api/ConversationApi.kt`
- `data/remote/api/FriendApi.kt`
- `data/remote/api/GroupApi.kt`
- `data/remote/api/UploadApi.kt`
- `data/remote/dto/request/*` - 请求 DTO
- `data/remote/dto/response/*` - 响应 DTO
- `data/remote/interceptor/AuthInterceptor.kt`
- `data/remote/interceptor/TokenRefreshInterceptor.kt`
- `data/remote/interceptor/DecryptionInterceptor.kt`

**示例代码：**

```kotlin
// data/remote/api/MessageApi.kt
interface MessageApi {
    @POST("messages/send")
    suspend fun send(@Body request: SendMessageRequest): ApiResponse<MessageDto>

    @GET("messages/history")
    suspend fun getHistory(
        @Query("conversation_id") conversationId: String,
        @Query("min_seq") minSeq: Long? = null,
        @Query("max_seq") maxSeq: Long? = null,
        @Query("limit") limit: Int = 50
    ): ApiResponse<List<MessageDto>>

    @POST("messages/{id}/revoke")
    suspend fun revoke(@Path("id") messageId: String): ApiResponse<Unit>

    @POST("messages/read")
    suspend fun markAsRead(@Body request: MarkReadRequest): ApiResponse<Unit>
}

// data/remote/dto/ApiResponse.kt
data class ApiResponse<T>(
    val code: Int,
    val message: String,
    val data: T?
)

// data/remote/interceptor/AuthInterceptor.kt
class AuthInterceptor @Inject constructor(
    private val authStore: AuthStore
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        val token = authStore.accessToken

        return if (token != null) {
            val newRequest = request.newBuilder()
                .addHeader("Authorization", "Bearer $token")
                .addHeader("X-Accept-Encrypted", "true")
                .build()
            chain.proceed(newRequest)
        } else {
            chain.proceed(request)
        }
    }
}

// data/remote/interceptor/TokenRefreshInterceptor.kt
class TokenRefreshInterceptor @Inject constructor(
    private val authStore: AuthStore,
    private val authApi: AuthApi
) : Interceptor {
    private val requestQueue = mutableListOf<Request>()
    private val lock = ReentrantLock()

    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        val response = chain.proceed(request)

        if (response.code == 401 && !request.url.encodedPath.contains("/auth/refresh")) {
            response.close()

            lock.lock()
            try {
                // 尝试刷新 Token
                val refreshToken = authStore.refreshToken
                if (refreshToken != null) {
                    val result = runBlocking {
                        authApi.refreshToken(RefreshTokenRequest(refreshToken))
                    }

                    if (result.code == 0 && result.data != null) {
                        // 更新 Token
                        authStore.updateTokens(result.data.accessToken, result.data.refreshToken)

                        // 重试原请求
                        val newRequest = request.newBuilder()
                            .header("Authorization", "Bearer ${result.data.accessToken}")
                            .build()
                        return chain.proceed(newRequest)
                    } else {
                        // 刷新失败，清除认证信息
                        authStore.clearAuth()
                        throw UnauthorizedException("Token refresh failed")
                    }
                } else {
                    authStore.clearAuth()
                    throw UnauthorizedException("No refresh token")
                }
            } finally {
                lock.unlock()
            }
        }

        return response
    }
}
```

#### 1.5 WebSocket 管理器（3 天）

**文件清单：**
- `data/websocket/WebSocketManager.kt`
- `data/websocket/WebSocketEvent.kt`
- `data/websocket/MessageSeqValidator.kt`

**示例代码：**

```kotlin
// data/websocket/WebSocketManager.kt
@Singleton
class WebSocketManager @Inject constructor(
    private val okHttpClient: OkHttpClient,
    private val messageDao: MessageDao,
    private val messageApi: MessageApi,
    private val gson: Gson
) {
    private var webSocket: WebSocket? = null
    private val _events = MutableSharedFlow<WebSocketEvent>(replay = 0, extraBufferCapacity = 64)
    val events: SharedFlow<WebSocketEvent> = _events.asSharedFlow()

    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())
    private var heartbeatJob: Job? = null
    private var reconnectAttempt = 0

    companion object {
        private const val MAX_RETRY = 5
        private const val HEARTBEAT_INTERVAL = 30_000L // 30 秒
    }

    fun connect(url: String, token: String) {
        Timber.d("Connecting to WebSocket: $url")

        val request = Request.Builder()
            .url(url)
            .addHeader("Authorization", "Bearer $token")
            .build()

        webSocket?.close(1000, "Reconnecting")
        webSocket = okHttpClient.newWebSocket(request, createWebSocketListener())

        startHeartbeat()
    }

    fun disconnect() {
        Timber.d("Disconnecting WebSocket")
        heartbeatJob?.cancel()
        webSocket?.close(1000, "Normal closure")
        webSocket = null
        reconnectAttempt = 0
    }

    private fun createWebSocketListener() = object : WebSocketListener() {
        override fun onOpen(webSocket: WebSocket, response: Response) {
            Timber.d("WebSocket connected")
            reconnectAttempt = 0
            scope.launch {
                _events.emit(WebSocketEvent.Connected)
            }
        }

        override fun onMessage(webSocket: WebSocket, text: String) {
            scope.launch {
                handleMessage(text)
            }
        }

        override fun onFailure(webSocket: WebSocket, t: Throwable, response: Response?) {
            Timber.e(t, "WebSocket failure")
            scope.launch {
                _events.emit(WebSocketEvent.Disconnected)
                scheduleReconnect()
            }
        }

        override fun onClosed(webSocket: WebSocket, code: Int, reason: String) {
            Timber.d("WebSocket closed: $code - $reason")
            scope.launch {
                _events.emit(WebSocketEvent.Disconnected)
            }
        }
    }

    private suspend fun handleMessage(json: String) {
        try {
            val wsMessage = gson.fromJson(json, WSMessage::class.java)

            when (wsMessage.type) {
                "PONG" -> Timber.d("Received PONG")

                "MESSAGE_NEW" -> {
                    val data = gson.fromJson(
                        gson.toJson(wsMessage.data),
                        MessageData::class.java
                    )
                    handleNewMessage(data)
                }

                "MESSAGE_REVOKED" -> {
                    val data = gson.fromJson(
                        gson.toJson(wsMessage.data),
                        RevokeData::class.java
                    )
                    messageDao.markAsRevoked(data.messageId)
                    _events.emit(WebSocketEvent.MessageRevoked(data))
                }

                "CONVERSATION_UPDATED" -> {
                    val data = gson.fromJson(
                        gson.toJson(wsMessage.data),
                        ConversationUpdatedData::class.java
                    )
                    _events.emit(WebSocketEvent.ConversationUpdated(data.conversationId))
                }

                else -> Timber.w("Unknown WebSocket event type: ${wsMessage.type}")
            }
        } catch (e: Exception) {
            Timber.e(e, "Error handling WebSocket message")
        }
    }

    private suspend fun handleNewMessage(data: MessageData) {
        val conversationId = data.conversationId
        val seq = data.seq

        // 检查 seq 连续性
        val lastSeq = messageDao.getLastSeq(conversationId) ?: 0

        if (seq == lastSeq + 1) {
            // 连续消息，直接存储
            messageDao.insert(data.toEntity())
            _events.emit(WebSocketEvent.MessageNew(data))
        } else if (seq > lastSeq + 1) {
            // 发现 Gap，触发补拉
            Timber.w("Gap detected: lastSeq=$lastSeq, newSeq=$seq")
            _events.emit(WebSocketEvent.GapDetected(conversationId, lastSeq, seq))

            try {
                val missingMessages = messageApi.getHistory(
                    conversationId = conversationId,
                    minSeq = lastSeq + 1,
                    maxSeq = seq - 1
                )

                if (missingMessages.code == 0 && missingMessages.data != null) {
                    // 批量存储
                    messageDao.insertAll(missingMessages.data.map { it.toEntity() })
                    _events.emit(WebSocketEvent.ConversationUpdated(conversationId))
                }
            } catch (e: Exception) {
                Timber.e(e, "Failed to fetch missing messages")
            }
        }
    }

    private fun startHeartbeat() {
        heartbeatJob?.cancel()
        heartbeatJob = scope.launch {
            while (isActive) {
                delay(HEARTBEAT_INTERVAL)
                webSocket?.send("""{"type":"PING"}""")
            }
        }
    }

    private fun scheduleReconnect() {
        if (reconnectAttempt >= MAX_RETRY) {
            Timber.e("Max reconnect attempts reached")
            return
        }

        val delay = (2.0.pow(reconnectAttempt) * 1000).toLong()
        reconnectAttempt++

        scope.launch {
            delay(delay)
            // TODO: 从 AuthStore 获取最新 token 并重连
            // connect(url, token)
        }
    }
}

// data/websocket/WebSocketEvent.kt
sealed class WebSocketEvent {
    object Connected : WebSocketEvent()
    object Disconnected : WebSocketEvent()
    data class MessageNew(val data: MessageData) : WebSocketEvent()
    data class MessageRevoked(val data: RevokeData) : WebSocketEvent()
    data class ConversationUpdated(val conversationId: String) : WebSocketEvent()
    data class GapDetected(
        val conversationId: String,
        val lastSeq: Long,
        val newSeq: Long
    ) : WebSocketEvent()
}
```

#### 1.6 Domain 层设计（2 天）

**文件清单：**
- `domain/model/Message.kt`
- `domain/model/Conversation.kt`
- `domain/model/User.kt`
- `domain/repository/IMessageRepository.kt`
- `domain/repository/IConversationRepository.kt`
- `domain/usecase/message/SendMessageUseCase.kt`
- `domain/usecase/message/LoadMessagesUseCase.kt`

**示例代码：**

```kotlin
// domain/model/Message.kt
data class Message(
    val id: String,
    val conversationId: String,
    val senderId: String,
    val senderName: String,
    val senderAvatar: String?,
    val contentType: String,
    val content: String,
    val seq: Long,
    val createdAt: Long,
    val isRevoked: Boolean = false,
    val isRead: Boolean = false,
    val isSending: Boolean = false,
    val failed: Boolean = false
) {
    companion object {
        fun createOptimistic(
            conversationId: String,
            senderId: String,
            senderName: String,
            senderAvatar: String?,
            contentType: String,
            content: String
        ): Message {
            return Message(
                id = "temp_${System.currentTimeMillis()}_${UUID.randomUUID()}",
                conversationId = conversationId,
                senderId = senderId,
                senderName = senderName,
                senderAvatar = senderAvatar,
                contentType = contentType,
                content = content,
                seq = 0,
                createdAt = System.currentTimeMillis(),
                isSending = true
            )
        }
    }
}

// domain/usecase/message/SendMessageUseCase.kt
class SendMessageUseCase @Inject constructor(
    private val messageRepository: IMessageRepository
) {
    suspend operator fun invoke(
        conversationId: String,
        contentType: String,
        content: String
    ): Result<Message> {
        return messageRepository.sendMessage(conversationId, contentType, content)
    }
}
```

#### 1.7 Presentation 层基础（2 天）

**文件清单：**
- `presentation/MainActivity.kt`
- `presentation/navigation/NavGraph.kt`
- `presentation/theme/Color.kt`
- `presentation/theme/Theme.kt`
- `presentation/theme/Type.kt`
- `presentation/common/LoadingView.kt`
- `presentation/common/ErrorView.kt`

**示例代码：**

```kotlin
// presentation/MainActivity.kt
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            PIMTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    PIMApp()
                }
            }
        }
    }
}

@Composable
fun PIMApp() {
    val navController = rememberNavController()

    NavHost(
        navController = navController,
        startDestination = "splash"
    ) {
        composable("splash") {
            SplashScreen(navController)
        }
        composable("login") {
            LoginScreen(navController)
        }
        composable("main") {
            MainScreen()
        }
    }
}

// presentation/theme/Theme.kt
@Composable
fun PIMTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) {
        darkColorScheme()
    } else {
        lightColorScheme()
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

---

## Phase 2: 认证与用户模块（1 周）

### 任务清单

#### 2.1 登录页面（2 天）

**文件清单：**
- `presentation/feature/auth/login/LoginScreen.kt`
- `presentation/feature/auth/login/LoginViewModel.kt`
- `presentation/feature/auth/login/LoginUiState.kt`

#### 2.2 注册页面（1 天）

**文件清单：**
- `presentation/feature/auth/register/RegisterScreen.kt`
- `presentation/feature/auth/register/RegisterViewModel.kt`

#### 2.3 用户状态管理（1 天）

**文件清单：**
- `data/local/AuthStore.kt` - DataStore 持久化
- `domain/repository/IAuthRepository.kt`
- `data/repository/AuthRepository.kt`

#### 2.4 个人中心页面（2 天）

**文件清单：**
- `presentation/feature/profile/ProfileScreen.kt`
- `presentation/feature/profile/ProfileViewModel.kt`
- `presentation/feature/profile/EditProfileScreen.kt`

#### 2.5 头像上传（1 天）

**文件清单：**
- `util/image/ImagePicker.kt`
- `util/image/ImageCompressor.kt`
- `data/repository/UploadRepository.kt`

---

## Phase 3: 消息核心功能（3 周）

### 任务清单

#### 3.1 会话列表页面（3 天）

**文件清单：**
- `presentation/feature/messages/conversation_list/ConversationListScreen.kt`
- `presentation/feature/messages/conversation_list/ConversationListViewModel.kt`
- `presentation/feature/messages/conversation_list/components/ConversationItem.kt`

#### 3.2 聊天页面（5 天）

**文件清单：**
- `presentation/feature/messages/chat/ChatScreen.kt`
- `presentation/feature/messages/chat/ChatViewModel.kt`
- `presentation/feature/messages/chat/components/MessageItem.kt`
- `presentation/feature/messages/chat/components/MessageInput.kt`
- `presentation/feature/messages/chat/components/ChatTopBar.kt`

#### 3.3 发送文本消息（2 天）

- 乐观更新实现
- 消息发送队列
- 错误处理与重试

#### 3.4 接收实时消息（2 天）

- WebSocket 事件订阅
- UI 自动刷新
- 未读计数更新

#### 3.5 seq 校验 + Gap 补拉（2 天）

- MessageSeqValidator 实现
- Gap 检测逻辑
- 批量补拉机制

#### 3.6 消息撤回（1 天）

#### 3.7 消息已读标记（1 天）

#### 3.8 会话设置（2 天）

**文件清单：**
- `presentation/feature/messages/settings/ConversationSettingsScreen.kt`
- 置顶/免打扰/清空消息功能

---

## Phase 4: 多媒体消息（2 周）

### 任务清单

#### 4.1 图片消息（3 天）

- 相机拍照
- 相册选择
- 图片压缩
- 图片预览

#### 4.2 文件消息（2 天）

- 文件选择
- 文件上传（带进度）
- 文件下载

#### 4.3 语音消息（3 天）

- 录音功能
- 音频播放
- 波形动画

#### 4.4 视频消息（3 天）

- 视频录制
- 视频播放
- 缩略图生成

#### 4.5 名片消息（1 天）

---

## Phase 5: 好友与群组（2 周）

### 任务清单

#### 5.1 好友列表（2 天）

- 拼音分组
- 搜索功能

#### 5.2 添加好友（2 天）

#### 5.3 好友请求管理（2 天）

#### 5.4 群组列表（2 天）

#### 5.5 创建群组（2 天）

#### 5.6 群详情（3 天）

- 成员管理
- 群设置

---

## Phase 6: 音视频通话（1.5 周）

### 任务清单

#### 6.1 Agora SDK 集成（2 天）

#### 6.2 音频通话（2 天）

#### 6.3 视频通话（2 天）

#### 6.4 来电通知 UI（1 天）

---

## Phase 7: 推送与通知（1 周）

### 任务清单

#### 7.1 JPush + FCM 集成（2 天）

#### 7.2 推送权限请求（1 天）

#### 7.3 本地通知（1 天）

#### 7.4 推送点击跳转（1 天）

---

## Phase 8: 数据同步与离线（1 周）

### 任务清单

#### 8.1 增量同步服务（3 天）

#### 8.2 离线消息加载（2 天）

#### 8.3 网络状态监听（1 天）

#### 8.4 断线重连（1 天）

---

## Phase 9: 性能优化与测试（2 周）

### 任务清单

#### 9.1 列表性能优化（2 天）

#### 9.2 内存优化（2 天）

#### 9.3 网络优化（2 天）

#### 9.4 单元测试（3 天）

#### 9.5 UI 测试（2 天）

#### 9.6 集成测试（3 天）

---

## Phase 10: 发布准备（1 周）

### 任务清单

#### 10.1 混淆配置（1 天）

#### 10.2 应用签名（1 天）

#### 10.3 图标与启动页（1 天）

#### 10.4 应用商店资料（2 天）

#### 10.5 Beta 测试（2 天）

---

## 开发注意事项

### 代码规范

1. **命名规范**
   - 类名：PascalCase
   - 函数名：camelCase
   - 常量：UPPER_SNAKE_CASE

2. **文件组织**
   - 一个文件一个类
   - 相关文件放在同一目录

3. **注释规范**
   - 复杂逻辑必须注释
   - 公共 API 添加 KDoc

### Git 提交规范

```
feat: 新功能
fix: 修复 Bug
refactor: 重构
docs: 文档
test: 测试
chore: 构建/工具
```

### 性能优化要点

1. **列表优化**
   - 使用 LazyColumn
   - 合理使用 key
   - 避免过度重组

2. **内存优化**
   - 及时释放资源
   - 使用 WeakReference
   - 图片缓存管理

3. **网络优化**
   - 请求合并
   - 数据缓存
   - 离线优先

---

*文档版本：v1.0*
*最后更新：2026-03-11*
