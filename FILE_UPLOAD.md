# 文件上传功能文档

## 概述

文件上传功能集成了阿里云 OSS，支持图片、视频、音频和普通文件的上传。提供两种上传方式：

1. **STS 临时凭证直传**（唯一推荐）：客户端使用 STS 凭证直传 OSS（需配置 RAM 角色）
2. **服务端中转**：文件经服务端转发到 OSS（兼容旧接口）

> ⚠️ **注意**：预签名 URL 直传接口（`/upload/presign`）已废弃，返回 410 Gone。

## 上传方式对比

| 方式 | 安全性 | 性能 | 适用场景 |
|------|--------|------|----------|
| STS 临时凭证 | ✅ 高（临时凭证） | ✅ 高（直传） | 主链路，支持前端 SDK、进度、取消 |
| 服务端中转 | ✅ 高 | ⚠️ 中（经服务端） | 兼容旧版本 |

## 支持的文件类型

### 1. 图片 (Image)
- **支持格式**: JPG, JPEG, PNG, GIF, WEBP
- **最大大小**: 10MB

### 2. 视频 (Video)
- **支持格式**: MP4, AVI, MOV, WMV, FLV, MKV
- **最大大小**: 100MB

### 3. 音频 (Audio)
- **支持格式**: MP3, WAV, AAC, M4A, OGG
- **最大大小**: 20MB

### 4. 普通文件 (File)
- **支持格式**: 不限
- **最大大小**: 50MB

## API 端点

> 所有 `/api/v1/upload/*` 接口均要求登录态（Bearer Token），匿名请求会被鉴权中间件拒绝。

### 1. 获取 STS 临时凭证（唯一推荐）

```http
GET /api/v1/upload/sts
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "access_key_id": "STS.xxx",
    "access_key_secret": "xxx",
    "security_token": "xxx",
    "expiration": "2026-01-27T12:00:00Z",
    "bucket": "wd-im-fls",
    "region": "accelerate",
    "endpoint": "oss-accelerate.aliyuncs.com",
    "base_url": "https://wd-im-fls.oss-accelerate.aliyuncs.com"
  }
}
```

**注意**：STS 方式需要配置 RAM 角色；未配置时返回 503。

### 2. 预签名 URL（已废弃）

```http
POST /api/v1/upload/presign
```

**响应**：
```json
{
  "error": "此接口已废弃",
  "message": "请使用 STS 直传接口 GET /upload/sts"
}
```

**HTTP 状态码**：410 Gone

### 3. 服务端中转上传

| 端点 | 文件类型 |
|------|----------|
| `POST /api/v1/upload/image` | 图片 |
| `POST /api/v1/upload/video` | 视频 |
| `POST /api/v1/upload/audio` | 音频 |
| `POST /api/v1/upload/file` | 普通文件 |

**请求**：
```http
POST /api/v1/upload/image
Authorization: Bearer {token}
Content-Type: multipart/form-data

file: [binary data]
```

**响应**：
```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "url": "https://wd-im-fls.oss-accelerate.aliyuncs.com/image/2026/01/27/uuid.jpg",
    "filename": "原始文件名.jpg",
    "size": 102400,
    "type": "image",
    "mime_type": "image/jpeg"
  }
}
```

## 配置

### config.yaml

```yaml
oss:
  provider: aliyun
  endpoint: oss-accelerate.aliyuncs.com
  access_key_id: YOUR_ACCESS_KEY_ID
  access_key_secret: YOUR_ACCESS_KEY_SECRET
  bucket: your-bucket-name
  region: accelerate
  base_url: https://your-bucket.oss-accelerate.aliyuncs.com
  # STS 临时凭证配置（必须）
  sts_endpoint: sts.aliyuncs.com
  role_arn: "acs:ram::1816062226319146:role/wd-oss-upload-role"  # RAM 角色 ARN
```

### OSS CORS 配置

在阿里云 OSS 控制台配置 CORS 规则：

| 项目 | 值 |
|------|-----|
| **来源** | `http://localhost:3000`, `http://192.168.x.x:3000`, `https://your-domain.com` |
| **允许方法** | PUT, GET, HEAD |
| **允许 Headers** | `Content-Type`, `x-oss-*` |
| **暴露 Headers** | `ETag` |
| **缓存时间** | 300 |

### STS RAM 角色配置（必须）

在阿里云 RAM 控制台创建角色：

1. 创建 RAM 角色，信任策略允许当前 AccessKey 调用 AssumeRole
2. 授予角色 `oss:PutObject` 和 `oss:GetObject` 权限
3. 将角色 ARN 配置到 `config.yaml` 的 `role_arn` 字段

## 前端使用

### 使用统一 uploadApi 上传（STS 直传，支持进度和取消）

```typescript
import { uploadApi, UploadTask } from '@/api/upload'

// 上传文件（支持进度回调和取消）
const file = inputElement.files[0]
const uploadTask: UploadTask = uploadApi.uploadFile(file, (progress) => {
  console.log(`上传进度: ${progress}%`)
})

// 取消上传
uploadTask.abort()

// 等待上传完成
try {
  const result = await uploadTask.promise
  console.log('上传成功:', result.url)
} catch (error) {
  if (error.message === '上传已取消') {
    console.log('用户取消了上传')
  }
}
```

### API 封装

```typescript
// web/src/api/upload.ts
export interface UploadTask {
  promise: Promise<UploadResponse>
  abort: () => void
}

export type UploadProgressCallback = (progress: number) => void

export const uploadApi = {
  uploadImage: (file: File, onProgress?: UploadProgressCallback): UploadTask,
  uploadVideo: (file: File, onProgress?: UploadProgressCallback): UploadTask,
  uploadAudio: (file: File, onProgress?: UploadProgressCallback): UploadTask,
  uploadFile: (file: File, onProgress?: UploadProgressCallback): UploadTask,
  getSTSCredentials,  // 高级用法
  clearSTSCache       // 切换账号时清除缓存
}
```

### STS 缓存管理

前端会缓存 STS 凭证并在过期前 5 分钟自动刷新。切换账号/租户时需要清除缓存：

```typescript
import { clearSTSCache } from '@/api/upload'

// 在退出登录或切换账号时调用
clearSTSCache()
```

## 文件存储结构

```
{bucket}/
  ├── image/
  │   └── 2026/01/27/
  │       └── {uuid}.jpg
  ├── video/
  │   └── 2026/01/27/
  │       └── {uuid}.mp4
  ├── audio/
  │   └── 2026/01/27/
  │       └── {uuid}.mp3
  └── file/
      └── 2026/01/27/
          └── {uuid}.pdf
```

- **目录结构**: `{type}/{year}/{month}/{day}/{uuid}{ext}`
- **唯一性**: 每个文件使用 UUID 命名
- **日期分组**: 按日期分组，便于管理和清理

## 安全考虑

### 1. STS 临时凭证安全性
- 凭证有效期限制（默认 1 小时）
- 最小权限原则（只授予 PutObject/GetObject）
- 资源范围限制（只能操作指定 bucket）
- 前端自动缓存管理，提前 5 分钟刷新

### 2. 文件类型验证
- 服务器端验证文件扩展名
- 检查 MIME 类型
- 防止恶意文件上传

## 错误处理

| 错误码 | 描述 | 解决方案 |
|-------|------|---------|
| 400 | 参数错误 | 检查请求参数 |
| 400 | 不支持的文件格式 | 检查文件扩展名 |
| 400 | 文件大小超限 | 压缩文件或选择更小的文件 |
| 401 | 未授权 | 检查 Token |
| 403 | CORS 错误 | 配置 OSS CORS 规则 |
| 410 | 接口已废弃 | 使用 STS 直传接口 |
| 500 | OSS 上传失败 | 检查 OSS 配置和网络 |
| 503 | STS 未配置 | 配置 RAM 角色 |

## 扩展功能

### 已实现
- ✅ STS 临时凭证（前后端主链路）
- ✅ 服务端中转上传
- ✅ 文件类型验证
- ✅ 文件大小限制
- ✅ 上传进度回调（XMLHttpRequest + onprogress）
- ✅ 取消上传（XMLHttpRequest.abort()）
- ✅ STS 凭证缓存和自动刷新

### 计划中
- [ ] 分片上传（大文件）
- [ ] 断点续传
- [ ] 图片自动生成缩略图
- [ ] 视频转码
- [ ] 图片水印

---

*更新时间: 2026-03-11*
*版本: v2.0 (STS-only)*
