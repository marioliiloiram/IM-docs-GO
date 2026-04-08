# SEQ 机制设计文档

> 版本：1.2
> 最后更新：2026-03-11
> 审核状态：✅ Claude Opus 4.5 提出 → Codex 审核修正 → 方案定稿

---

## 1. 概述

SEQ（Sequence Number）是消息系统的核心机制，用于：
- 消息排序与去重
- 增量同步与 Gap 检测
- 消息可见性隔离（入群前/清空后）
- 已读回执计算

---

## 2. SEQ 存储位置

| 表/模型 | 字段 | 类型 | 说明 |
|---------|------|------|------|
| `messages` | `seq` | int64 | 会话内递增序号，消息排序/同步 |
| `conversations` | `last_seq` | int64 | 会话最后消息序号（权威序列源） |
| `conversation_user_settings` | `join_seq` | int64 | 入群序号（消息隔离起点） |
| `conversation_user_settings` | `cleared_seq` | int64 | 清空游标（用户清空后的隔离点） |
| `conversation_user_settings` | `last_read_seq` | int64 | 最后已读序号（已读回执） |
| `conversation_user_settings` | `unread_count` | int | 未读计数（递增累计，非实时计算） |

---

## 3. SEQ 生成机制

### 3.1 当前实现（存在风险）

**文件**：`server/internal/repository/message_repo.go:59-69`

```go
func (r *MessageRepository) GetNextSeq(conversationID uint64) (int64, error) {
    var maxSeq int64
    err := r.db.Model(&model.Message{}).
        Where("conversation_id = ?", conversationID).
        Select("COALESCE(MAX(seq), 0)").
        Scan(&maxSeq).Error
    return maxSeq + 1, nil
}
```

**风险**：
1. 无 `(conversation_id, seq)` 唯一约束，高并发时可能产生重复 seq
2. 取号与写消息分离，失败会留下序号空洞

### 3.2 优化方案（Codex 修正后）

#### 方案 A：UPDATE RETURNING + 事务（推荐）

**关键点**：
- 使用 `RETURNING last_seq` 原子取号
- 事务包裹"取号 + 写消息"，失败时回滚防止 seq 空洞
- GORM 需要 `Clauses(clause.Returning{})` 或 `Raw`

```go
// message_service.go - 事务包裹消息发送
func (s *MessageService) SendMessageAtomic(tenantID, userID uint64, req *dto.SendMessageRequest) (*dto.MessageResponse, error) {
    var msg *model.Message
    var seq int64

    err := s.db.Transaction(func(tx *gorm.DB) error {
        // 1. 原子取号（UPDATE RETURNING）
        result := tx.Raw(`
            UPDATE conversations
            SET last_seq = last_seq + 1
            WHERE id = ?
            RETURNING last_seq
        `, req.ConversationID).Scan(&seq)
        if result.Error != nil {
            return result.Error
        }

        // 2. 写入消息
        msg = &model.Message{
            TenantID:       tenantID,
            ConversationID: req.ConversationID,
            Seq:            seq,
            SenderID:       userID,
            Type:           model.MessageType(req.Type),
            Content:        req.Content,
        }
        if err := tx.Create(msg).Error; err != nil {
            return err // 事务回滚，seq 不会空洞
        }

        // 3. 更新 last_msg_at
        return tx.Model(&model.Conversation{}).
            Where("id = ?", req.ConversationID).
            Update("last_msg_at", time.Now()).Error
    })

    if err != nil {
        return nil, err
    }
    // ... 后续通知逻辑
}
```

#### 方案 B：唯一索引 + 重试（兜底）

```go
// model/message.go - 添加唯一约束
type Message struct {
    ConversationID uint64 `gorm:"index:idx_conv_seq,unique,priority:1;not null"`
    Seq           int64  `gorm:"index:idx_conv_seq,unique,priority:2;not null"`
}
```

**注意**：
- 需要设置重试上限（建议 3 次）
- 需要正确判断唯一约束冲突错误
- 性能开销较高

#### 必须补充（无论选哪个方案）

```sql
-- 给 messages 表添加唯一索引
CREATE UNIQUE INDEX idx_messages_conv_seq ON messages(conversation_id, seq);
```

**决策**：选择方案 A + 唯一索引双重保障。

---

## 4. 消息发送流程（修正后）

```
1. 开启事务
2. UPDATE conversations SET last_seq = last_seq + 1 RETURNING last_seq → seq
3. 写入 messages 表
4. 更新 conversations.last_msg_at
5. 提交事务（失败则回滚，seq 不会空洞）
6. 对其他成员 IncrementUnreadCount
7. WebSocket 广播 MESSAGE_NEW + 离线推送
```

---

## 5. 消息可见性规则

### 5.1 核心公式

```
可见消息：seq > max(cleared_seq, join_seq)
```

### 5.2 历史消息获取（✅ 已正确实现）

**文件**：`server/internal/service/message_service.go:239-244`

```go
minVisibleSeq := setting.ClearedSeq
if setting.JoinSeq > minVisibleSeq {
    minVisibleSeq = setting.JoinSeq
}
messages, err := s.msgRepo.GetHistory(req.ConversationID, req.BeforeSeq, minVisibleSeq, limit+1)
```

### 5.3 会话列表 last_message（⚠️ 待修复）

**文件**：`server/internal/service/conversation_service.go:97-160`

**当前实现**：
```go
messages, err := s.msgRepo.GetHistory(conv.ID, 0, setting.ClearedSeq, 10)
```

**修复方案**：
```go
// 使用 max(cleared_seq, join_seq)
minVisibleSeq := setting.ClearedSeq
if setting.JoinSeq > minVisibleSeq {
    minVisibleSeq = setting.JoinSeq
}
messages, err := s.msgRepo.GetHistory(conv.ID, 0, minVisibleSeq, 10)
```

---

## 6. WebSocket Gap 检测（Codex 修正后）

### 6.1 检测规则

| 条件 | 动作 |
|------|------|
| `seq == lastSeq + 1` | 连续，正常入库 |
| `seq > lastSeq + 1` | Gap 检测，触发补拉 |
| `seq <= lastSeq` | 重复/旧消息，忽略 |

### 6.2 当前问题

- `saveMessage` 强制 seq 连续，Gap 场景会拒写
- 若强行放开，`lastSeq` 变大后，补拉的旧 seq 可能被当成"重复"忽略

### 6.3 方案 A：保持连续性（推荐）

```typescript
// ws-manager.ts - Gap 时缓存当前消息，补拉后一次入库
private pendingMessages: Map<number, Message[]> = new Map() // convId -> pending

private async handleNewMessage(message: Message) {
    const { conversation_id, seq } = message
    const lastSeq = this.conversationLastSeq.get(conversation_id) || 0

    if (seq === lastSeq + 1) {
        // 连续，正常入库
        this.saveMessage(message)
        this.conversationLastSeq.set(conversation_id, seq)
        this.emit('message', message)
    } else if (seq > lastSeq + 1) {
        // Gap 检测：缓存当前消息，触发补拉
        this.addPendingMessage(conversation_id, message)
        await this.fillGapAndFlush(conversation_id, lastSeq + 1, seq)
    }
    // seq <= lastSeq: 重复消息，忽略
}

private async fillGapAndFlush(convId: number, fromSeq: number, toSeq: number) {
    try {
        // 补拉缺口消息（使用 before_seq，API 没有 after_seq）
        const gapMessages = await messagesApi.getHistory(convId, {
            before_seq: toSeq + 1,
            limit: toSeq - fromSeq + 100
        })

        // 过滤出缺口范围内的消息
        const filtered = gapMessages.filter(m => m.seq >= fromSeq && m.seq <= toSeq)

        // 合并 pending 消息
        const pending = this.pendingMessages.get(convId) || []
        const allMessages = [...filtered, ...pending].sort((a, b) => a.seq - b.seq)

        // 一次性入库
        this.saveMessages(allMessages)

        // 更新 lastSeq 到最大值
        const maxSeq = Math.max(...allMessages.map(m => m.seq))
        this.conversationLastSeq.set(convId, maxSeq)

        // 广播消息
        allMessages.forEach(m => this.emit('message', m))

        // 清空 pending
        this.pendingMessages.delete(convId)
    } catch (e) {
        console.error('Gap fill failed:', e)
    }
}
```

### 6.4 方案 B：允许非连续写入（复杂度高，不推荐）

需要同时修改：
1. `saveMessage` 放开 seq 连续校验
2. `lastSeq` 更新逻辑必须取最大 seq
3. 接收 `seq ≤ lastSeq` 时仍要尝试入库（去重依赖唯一索引）

**风险**：复杂度高，容易出错。

### 6.5 API 参数说明

**当前 API**：`GET /messages/history?conversation_id=10&before_seq=999&limit=50`

- `before_seq`：获取 seq < before_seq 的消息
- **没有** `after_seq` 参数
- 补拉时使用 `before_seq = receivedSeq + 1` + 足够大的 `limit`

---

## 7. 未读数机制

### 7.1 当前实现

**递增方式**（实际使用）：
```go
// message_service.go:539
_ = s.settingRepo.IncrementUnreadCount(conversationID, setting.UserID)
```

### 7.2 清零时机

- 清空会话：`ClearConversation` 设置 `unread_count = 0`
- 标记已读：`UpdateLastReadSeq` 设置 `unread_count = 0`

---

## 8. 已读回执

### 8.1 单聊已读

```go
// conversation_service.go:79-82
if peerSetting, err := s.settingRepo.FindByConversationAndUser(setting.ConversationID, peerUserID); err == nil {
    item.PeerLastReadSeq = peerSetting.LastReadSeq
}
```

**判断逻辑**：对方 `last_read_seq >= msg.seq` 表示已读。

### 8.2 群聊已读

当前不存储详细已读回执，`message_read_receipts` 表未使用。

---

## 9. 实施计划（修正后）

| 优先级 | 问题 | 方案 | 改动文件 | 状态 |
|--------|------|------|----------|------|
| P0 | 并发 SEQ | UPDATE RETURNING + 事务 | `message_service.go` | ✅ 已实施 |
| P0 | 唯一索引 | 添加 `idx_messages_conv_seq` | `migrate.go` | ✅ 已实施 |
| P1 | JoinSeq 预览 | 统一过滤 | `conversation_service.go:100` | ✅ 已实施 |
| P1 | Gap 入库 | 缓存 + 补拉 + 批量入库 | `ws-manager.ts` | ✅ 已实施 |

---

## 10. 审核记录

| 日期 | 审核人 | 状态 | 备注 |
|------|--------|------|------|
| 2026-01-31 | Claude Opus 4.5 | 提出 | 初版方案 |
| 2026-01-31 | Codex | 修正 | 指出原子性问题、Gap 入库问题、API 参数错误 |
| 2026-01-31 | Claude Opus 4.5 | 定稿 | 采纳 Codex 修正，更新方案 |
| 2026-01-31 | Claude Opus 4.5 | 实施 | 完成 4 项修复，编译验证通过 |

### 10.1 审核意见（落地前必确认）

**必须满足（不满足视为未通过）**
1. **原子取号 + 事务**：取号/写消息/更新 last_msg_at 必须在同一事务内完成，失败回滚防止 seq 空洞。
2. **唯一索引落迁移**：`messages(conversation_id, seq)` 必须建唯一索引；上线前需检查历史重复数据。
3. **Gap 入库策略**：保持“先补拉后批量入库 + flush pending”，避免当前消息落库失败导致刷新丢失。
4. **JoinSeq 预览修复**：会话列表 last_message 过滤使用 `max(cleared_seq, join_seq)`。
5. **API 参数对齐**：补拉仅使用 `before_seq`（无 `after_seq`），实现不得偏离文档。

**建议验证**
- 并发发消息压测：确认 seq 不重复、last_seq 单调递增
- Gap 场景：补拉完成后刷新不丢消息
- 新成员入群：会话列表预览不出现入群前消息

---

## 附录：关键代码位置

| 功能 | 文件 | 行号 |
|------|------|------|
| SEQ 生成 | `message_repo.go` | 59-69 |
| 消息发送 | `message_service.go` | 60-224 |
| 历史消息 | `message_service.go` | 227-340 |
| 会话列表 | `conversation_service.go` | 36-171 |
| 未读递增 | `message_service.go` | 539 |
| 已读回执 | `conversation_service.go` | 79-82 |
| 清空会话 | `conversation_service.go` | 327-362 |

---

## 附录：数据库迁移脚本

```sql
-- 添加消息唯一索引（防止重复 seq）
CREATE UNIQUE INDEX IF NOT EXISTS idx_messages_conv_seq
ON messages(conversation_id, seq);
```

```go
// migrate.go - GORM 自动迁移
func CreateIndexes(db *gorm.DB) error {
    return db.Exec(`
        CREATE UNIQUE INDEX IF NOT EXISTS idx_messages_conv_seq
        ON messages(conversation_id, seq)
    `).Error
}
```

---

## 附录：部署指南

详细部署步骤、检查清单、回滚方案请参考：[部署.md](../../../部署.md)
