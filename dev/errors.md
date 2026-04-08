# 开发文档 - 错误码与响应格式

> 更新时间：2026-03-11

## 5. 错误码与响应格式（固定）
### 5.1 响应格式
{ "code": 0, "message": "ok", "data": {} }

### 5.2 错误码

| 码 | 常量 | 含义 |
|----|------|------|
| 0 | OK | 成功 |
| 40001 | BAD_REQUEST | 请求参数错误 |
| 40101 | UNAUTHORIZED | 未授权 |
| 40301 | FORBIDDEN | 禁止访问 |
| 40311 | REQUIRE_FRIEND | 需要先添加好友 |
| 40312 | BLOCKED_OR_DELETED | 已被拉黑或已删除 |
| 40321 | GROUP_PERMISSION_DENY | 群权限不足 |
| 40331 | RECALL_TIME_EXPIRED | 撤回时间已过 |
| 40401 | NOT_FOUND | 资源不存在（跨私域统一返回） |
| 42901 | RATE_LIMITED | 请求过于频繁 |
| 50001 | INTERNAL_ERROR | 服务器内部错误 |

### 5.3 错误处理规范

- 跨私域访问统一返回 `NOT_FOUND`（40401），不暴露真实存在性
- 服务端内部错误不向客户端透传 `err.Error()`，使用通用错误消息
- `record not found` → 40401；DB 连接异常/超时 → 50001
- 客户端响应 message 不包含 SQL、连接串、内部堆栈信息
