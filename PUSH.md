# 推送通知功能文档

## 概述

推送通知功能集成了 APNs（iOS）和极光推送（Android），支持新消息通知、系统通知等推送场景。

## 支持的推送平台

### 1. iOS - APNs (Apple Push Notification service)
- **认证方式**: Token-based (.p8 密钥文件)
- **支持环境**: Development / Production
- **推送内容**: 标题、正文、角标、声音、自定义数据

### 2. Android - 极光推送 (JPush)
- **认证方式**: AppKey + MasterSecret
- **API 版本**: REST API v3
- **推送方式**: 别名推送、Registration ID 推送
- **批量限制**: 单次最多 1000 个设备

## 配置

在 `config.yaml` 中配置推送参数:

```yaml
push:
  # iOS APNs 配置
  apns:
    key_path: ./certs/apns.p8        # .p8 密钥文件路径
    key_id: your-key-id               # 密钥 ID
    team_id: your-team-id             # 团队 ID
    bundle_id: com.pim.app            # Bundle ID
    production: false                 # 是否生产环境

  # Android 极光推送配置
  jpush:
    app_key: your-jpush-app-key           # 极光 App Key
    master_secret: your-jpush-master-secret # 极光 Master Secret
    production: false                      # 是否生产环境
```

## API 接口

### 1. 注册设备

注册设备的推送 Token，使设备能够接收推送通知。

**接口**: `POST /api/v1/push/device`

**请求头**:
```
Authorization: Bearer {token}
```

**请求体**:
```json
{
  "device_id": "device-unique-id",
  "device_type": "ios",
  "push_token": "device-push-token",
  "device_name": "iPhone 13 Pro"
}
```

**参数说明**:
- `device_id`: 设备唯一标识（必填）
- `device_type`: 设备类型，可选值: `ios`, `android`, `web`（必填）
- `push_token`: 推送 Token（必填）
  - iOS: APNs Device Token
  - Android: JPush Registration ID 或 Alias
- `device_name`: 设备名称（可选）

**响应**:
```json
{
  "code": 200,
  "message": "成功"
}
```

### 2. 注销设备

清除设备的推送 Token，设备将不再接收推送通知。

**接口**: `DELETE /api/v1/push/device`

**请求头**:
```
Authorization: Bearer {token}
```

**请求体**:
```json
{
  "device_id": "device-unique-id"
}
```

**响应**:
```json
{
  "code": 200,
  "message": "成功"
}
```

### 3. 测试推送

发送测试推送到当前用户的所有离线设备。

**接口**: `POST /api/v1/push/test`

**请求头**:
```
Authorization: Bearer {token}
```

**请求体**:
```json
{
  "title": "测试标题",
  "body": "测试内容"
}
```

**响应**:
```json
{
  "code": 200,
  "message": "成功",
  "data": {
    "message": "推送已发送"
  }
}
```

## 推送策略

### 1. 智能推送策略

系统采用智能推送策略，避免重复推送：

- **在线设备**: 通过 WebSocket 实时推送，不使用推送通知
- **离线设备**: 使用 APNs/JPush 推送通知
- **无 Token 设备**: 自动跳过

### 2. 消息推送场景

#### 单聊消息
```
标题: {发送者昵称}
内容: {消息预览}
```

#### 群聊消息
```
标题: {发送者昵称} ({群名})
内容: {消息预览}
```

#### 消息类型处理
- **文本消息**: 显示前50字符
- **图片消息**: 显示 "[图片]"
- **视频消息**: 显示 "[视频]"
- **语音消息**: 显示 "[语音]"
- **文件消息**: 显示 "[文件] 文件名"
- **名片消息**: 显示 "[名片]"

## 架构设计

### 1. 模块结构

```
internal/
├── pkg/push/           # 推送工具层
│   ├── apns.go        # APNs 客户端
│   ├── jpush.go       # 极光推送客户端
│   └── push.go        # 统一推送服务
├── service/
│   └── push_service.go # 推送业务逻辑
└── handler/
    └── push_handler.go # 推送 API 接口
```

### 2. 推送流程

```
用户发送消息
    ↓
MessageService 保存消息
    ↓
WebSocket 推送在线用户
    ↓
PushService 推送离线用户
    ↓
根据设备类型选择推送通道
    ↓
iOS → APNs
Android → JPush
```

### 3. 核心组件

#### APNs 客户端
```go
// 初始化
InitAPNs(cfg *config.APNSConfig) error

// 单设备推送
PushNotification(deviceToken, title, body string, badge int, extra map[string]interface{}) error

// 批量推送
PushToMultipleDevices(deviceTokens []string, title, body string, badge int, extra map[string]interface{}) error
```

#### 极光推送客户端
```go
// 初始化
InitJPush(cfg *config.JPushConfig) error

// 单用户推送（别名）
PushNotification(alias, title, body string, extra map[string]interface{}) error

// 批量推送（别名）
PushToMultipleUsers(aliases []string, title, body string, extra map[string]interface{}) error

// Registration ID 推送
PushByRegistrationID(registrationIDs []string, title, body string, extra map[string]interface{}) error
```

## 集成示例

### 1. 客户端集成

#### iOS 客户端

```swift
// 1. 请求推送权限
UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge]) { granted, error in
    if granted {
        DispatchQueue.main.async {
            UIApplication.shared.registerForRemoteNotifications()
        }
    }
}

// 2. 获取 Device Token
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    let token = deviceToken.map { String(format: "%02.2hhx", $0) }.joined()

    // 3. 注册到服务器
    APIClient.registerDevice(
        deviceId: UIDevice.current.identifierForVendor?.uuidString ?? "",
        deviceType: "ios",
        pushToken: token,
        deviceName: UIDevice.current.name
    )
}
```

#### Android 客户端

```kotlin
// 1. 初始化极光推送 SDK
JPushInterface.init(this)

// 2. 获取 Registration ID
val registrationId = JPushInterface.getRegistrationID(this)

// 3. 设置别名（使用用户ID）
JPushInterface.setAlias(this, 0, userId)

// 4. 注册到服务器
APIClient.registerDevice(
    deviceId = Settings.Secure.getString(contentResolver, Settings.Secure.ANDROID_ID),
    deviceType = "android",
    pushToken = registrationId,
    deviceName = Build.MODEL
)
```

### 2. 服务端集成

推送通知已自动集成到消息发送流程，无需额外调用。

如需手动推送:

```go
pushService := service.NewPushService()

// 推送给单个用户
err := pushService.PushToUser(
    userID,
    "标题",
    "内容",
    map[string]interface{}{
        "conversation_id": 123,
        "message_id": 456,
    },
)

// 批量推送
err := pushService.PushToMultipleUsers(
    []uint64{1, 2, 3},
    "标题",
    "内容",
    extra,
)
```

## 极光推送 REST API

### API 端点
```
https://api.jpush.cn/v3/push
```

### 认证方式
```
Authorization: Basic base64(appKey:masterSecret)
```

### 请求格式

```json
{
  "platform": "all",
  "audience": {
    "alias": ["user-123", "user-456"]
  },
  "notification": {
    "alert": "新消息",
    "android": {
      "alert": "新消息",
      "title": "标题",
      "extras": {
        "conversation_id": 123
      }
    },
    "ios": {
      "alert": "新消息",
      "extras": {
        "conversation_id": 123
      }
    }
  },
  "options": {
    "apns_production": false
  }
}
```

## 错误处理

### 常见错误

| 错误码 | 描述 | 解决方案 |
|-------|------|---------|
| 400 | 请求参数错误 | 检查请求格式 |
| 401 | 认证失败 | 检查 AppKey 和 MasterSecret |
| 404 | 设备不存在 | 检查设备 Token 是否正确 |
| 500 | 推送服务异常 | 检查配置和网络连接 |

### 推送失败处理

- **设备 Token 无效**: 自动清除设备记录
- **网络超时**: 记录日志，不影响消息发送
- **推送服务未初始化**: 降级处理，仅使用 WebSocket

## 监控与统计

### 推送指标

- 推送发送数
- 推送成功率
- 推送失败原因
- 设备在线率
- Token 有效率

### 日志记录

```
[Push] Sending notification to user 123 (iOS)
[Push] Push succeeded: message_id=abc123
[Push] Push failed: invalid token
```

## 性能优化

### 1. 批量推送
- 批量推送最多 1000 个设备
- 自动分批处理大量设备

### 2. 异步推送
- 推送操作在 goroutine 中异步执行
- 不阻塞消息发送流程

### 3. 智能过滤
- 自动跳过在线设备
- 自动跳过无 Token 设备
- 避免重复推送

## 安全考虑

### 1. 认证
- API 需要 Bearer Token 认证
- 只能操作当前用户的设备

### 2. 数据隔离
- 设备数据按租户隔离
- 用户只能看到自己的设备

### 3. Token 保护
- Device Token 仅存储加密后的值
- 不在日志中输出完整 Token

## 测试

### 1. 单元测试
```bash
cd server
go test ./internal/pkg/push/... -v
go test ./internal/service/push_service_test.go -v
```

### 2. API 测试

在 `test/api.http` 中添加:

```http
### 注册设备
POST http://localhost:8080/api/v1/push/device
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "device_id": "test-device-001",
  "device_type": "ios",
  "push_token": "test-token-123",
  "device_name": "Test iPhone"
}

### 测试推送
POST http://localhost:8080/api/v1/push/test
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "title": "测试推送",
  "body": "这是一条测试消息"
}

### 注销设备
DELETE http://localhost:8080/api/v1/push/device
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "device_id": "test-device-001"
}
```

## 常见问题

### Q: 为什么收不到推送？
A: 检查以下几点:
1. 设备是否已注册 Token
2. 设备是否在线（在线设备不推送）
3. 推送服务是否正确配置
4. APNs/JPush 配置是否正确
5. 设备 Token 是否有效

### Q: iOS 推送需要什么证书？
A: 需要 .p8 格式的 APNs 认证密钥，在 Apple Developer 后台生成。

### Q: Android 如何获取极光的 AppKey？
A: 在极光推送控制台创建应用后，可以获取 AppKey 和 Master Secret。

### Q: 推送是否支持富文本？
A: 当前版本支持标题、正文和自定义数据，后续版本将支持图片、按钮等富文本推送。

### Q: 如何测试推送功能？
A: 使用 `/push/test` 接口向自己发送测试推送，需要先注册设备 Token 并确保设备离线。

## 扩展功能

### 即将支持

- [ ] 推送统计报表
- [ ] 富文本推送（图片、按钮）
- [ ] 定时推送
- [ ] 推送模板管理
- [ ] 推送优先级设置
- [ ] 静默推送
- [ ] 推送撤回
- [ ] 多语言推送
- [ ] 推送 A/B 测试
- [ ] 推送失败重试

## 相关文档

- [极光推送官方文档](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push/)
- [APNs 官方文档](https://developer.apple.com/documentation/usernotifications)
- [配置文档](../config.yaml)
- [API 测试](../test/api.http)

---

*更新时间: 2026-03-11*
*版本: v1.0*
