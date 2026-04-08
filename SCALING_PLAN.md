# Go IM 十万人并发优化方案

> 最后更新: 2026-03-21

## 消息语义定义（硬约束）

在所有优化工作开始之前，明确不可违反的语义约束：

| 约束 | 定义 | 代码依据 |
|------|------|----------|
| **DB 为真相源** | 消息写入 DB 成功 = 消息存在；DB 无记录 = 消息不存在 | `message_service.go` 事务内 `tx.Create(msg)` |
| **同会话 seq 严格有序** | 同 `conversation_id` 内 seq 单调递增，由 DB 事务内 `UPDATE ... RETURNING last_seq` 分配 | `message_service.go:373-384` |
| **投递保证** | 升级到 at-least-once（当前为 best-effort via Redis Pub/Sub） | `pubsub.go` PublishToCluster |
| **幂等** | 客户端 `client_id` 去重 + Hub 投递层去重 + 消费端去重 | `message_service.go:362-369` |

**禁止方案**：
- ❌ "先投递后落库"——违反 DB 真相源，崩溃时客户端收到但 DB 无记录
- ❌ seq 在应用内存分配——违反同会话顺序保证，多实例时无法保证全局单调
- ❌ 跳过 DB 事务直接广播——消息可能已推送但事务回滚

---

## 阶段 0：可观测性 + 基准压测

**目标**：先看清瓶颈再动手，避免盲目改造。

### 0.1 三段延迟指标

用同一 `message_id` 打点，避免跨 goroutine 统计错位：

| 指标名 | 含义 | 打点位置 |
|--------|------|----------|
| `im_msg_enqueue_seconds` | 请求进入 → DB 事务提交（含 seq 分配 + 写入） | `SendMessage()` 事务前后 |
| `im_msg_broadcast_seconds` | DB 事务提交 → 本地 Hub 投递完成 | `notifyMessageNew()` 中 `SendToUsers` 前后 |
| `im_msg_delivery_seconds` | 本地投递 → 客户端 ACK 确认（端到端） | ACKTracker `Expect()` → `Acknowledge()` 时间差 |

### 0.2 资源指标

| 指标名 | 含义 | 采集方式 |
|--------|------|----------|
| `im_ws_active_connections` | WebSocket 连接总数 | `hub.ConnectionCount()` |
| `im_ws_online_users` | 在线用户数（去重） | `hub.OnlineUserCount()` |
| `im_send_channel_backlog` | send channel 积压（按 shard 分） | 遍历 shard 统计 `len(client.send)` |
| `im_notify_channel_backlog` | notifyCh 队列使用率 | `len(s.notifyCh)` |
| `im_db_pool_in_use` | DB 连接池活跃连接数 | `db.Stats().InUse` |
| `im_db_pool_idle` | DB 连接池空闲连接数 | `db.Stats().Idle` |
| `im_redis_pool_active` | Redis 连接池活跃数 | `redis.PoolStats().ActiveCount` |
| `im_ack_pending_count` | 等待 ACK 的推送任务数 | `ACKTracker.PendingCount()` |

### 0.3 压测计划

使用 k6（WebSocket 模块）进行阶梯压测：

| 阶段 | 并发连接 | 每连接 msg/s | 总 msg/s | 观察目标 |
|------|---------|-------------|---------|---------|
| 1 | 1,000 | 1 | 1,000 | 基线延迟、资源占用 |
| 2 | 10,000 | 1 | 10,000 | DB 连接池饱和点 |
| 3 | 50,000 | 0.5 | 25,000 | 内存增长曲线、GC 停顿 |
| 4 | 100,000 | 0.2 | 20,000 | 系统极限、瓶颈定位 |

**产出**：基准报告，包含各阶段的 P50/P95/P99 延迟、资源使用率、瓶颈定位。

---

## 阶段 1：Outbox 模式 + 可靠广播

**目标**：在不破坏一致性语义的前提下，将跨实例广播从 best-effort 升级为 at-least-once。

### 1.1 Outbox 表结构

```sql
CREATE TABLE message_outbox (
    id              BIGSERIAL PRIMARY KEY,
    message_id      BIGINT NOT NULL,
    conversation_id BIGINT NOT NULL,
    payload         BYTEA NOT NULL,           -- 序列化后的广播内容
    status          SMALLINT NOT NULL DEFAULT 0, -- 0=pending, 1=published, 2=failed
    retry_count     SMALLINT NOT NULL DEFAULT 0,
    next_retry_at   TIMESTAMPTZ,              -- 指数退避重试时间
    last_error      VARCHAR(256),             -- 最近一次错误（排查用）
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_outbox_pending ON message_outbox (status, next_retry_at)
    WHERE status IN (0, 2);
```

### 1.2 事务内写入 Outbox

修改 `SendMessage()` 的事务块，在同一事务内追加 outbox 记录：

```go
// message_service.go SendMessage() 事务内
err = s.db.Transaction(func(tx *gorm.DB) error {
    // 1. 原子取号 + 写消息（现有逻辑不变）
    // ...existing code...

    // 2. 写 outbox（同一事务，原子性保证）
    outbox := &model.MessageOutbox{
        MessageID:      msg.ID,
        ConversationID: msg.ConversationID,
        Payload:        serializeForBroadcast(msg, sender),
        Status:         OutboxPending,
    }
    return tx.Create(outbox).Error
})
```

**关键点**：outbox 与消息在同一事务内，DB 事务成功 = 消息存在 + outbox 存在，原子保证。

### 1.3 Outbox Worker

后台轮询 outbox 表，发布到广播通道：

```go
func (w *OutboxWorker) processBatch(ctx context.Context) {
    // SELECT ... WHERE status IN (0, 2)
    //   AND (next_retry_at IS NULL OR next_retry_at <= NOW())
    //   ORDER BY id LIMIT 100
    //   FOR UPDATE SKIP LOCKED
    rows := w.repo.FetchPending(ctx, 100)

    for _, row := range rows {
        // 发布到 Redis Pub/Sub（阶段 1）或 NATS JetStream（阶段 3）
        err := w.publisher.Publish(row.ConversationID, row.Payload, row.MessageID)
        if err != nil {
            row.Status = OutboxFailed
            row.RetryCount++
            row.LastError = truncate(err.Error(), 256)
            row.NextRetryAt = time.Now().Add(backoff(row.RetryCount))
            continue
        }
        row.Status = OutboxPublished
    }

    w.repo.BatchUpdate(ctx, rows)
    // 清理已发布超过 1 小时的 outbox 记录
    w.repo.CleanupOld(ctx, time.Hour)
}

// 指数退避：1s, 2s, 4s, 8s, 16s（上限 30s）
func backoff(retryCount int16) time.Duration {
    d := time.Second << retryCount
    if d > 30*time.Second {
        d = 30 * time.Second
    }
    return d
}
```

**SKIP LOCKED**：允许多 worker 并行消费不同行，不阻塞。

### 1.4 即时投递 + Outbox 兜底（双写不双投）

```
发送消息
  │
  ├── DB 事务（消息 + outbox）
  │
  ├── 本地即时投递（SendToUsers，非关键路径）
  │   └── 失败不影响正确性
  │
  └── Outbox Worker（后台）
      ├── 发布到 Redis Pub/Sub → 其他实例的 Hub 收到并投递
      └── 本实例收到时通过 SourceInstance 判断跳过（避免双投）
```

SourceInstance 通过消息 header 传递（非 payload），消费端缺失时默认"非本机"，保证安全降级：

```go
type BroadcastMessage struct {
    InstanceID string   `json:"instance_id"` // 来源实例 ID
    MessageID  uint64   `json:"message_id"`  // 用于投递层去重
    UserIDs    []uint64 `json:"user_ids"`
    Payload    []byte   `json:"payload"`
}
```

### 1.5 Hub 投递层幂等去重（LRU Cache）

使用 `hashicorp/golang-lru/v2` 的 expirable 版本，替代无限膨胀的 `sync.Map`：

```go
import lru "github.com/hashicorp/golang-lru/v2/expirable"

// 容量 = 5 分钟内最大消息数估算
// 假设峰值 10,000 msg/s × 300s = 3,000,000，取 500,000（hub 层仅本实例消息）
const deduplicateCapacity = 500_000
const deduplicateTTL = 5 * time.Minute

type HubDeduplicator struct {
    cache *lru.LRU[uint64, struct{}] // key: messageID
}

func NewHubDeduplicator() *HubDeduplicator {
    return &HubDeduplicator{
        cache: lru.NewLRU[uint64, struct{}](deduplicateCapacity, nil, deduplicateTTL),
    }
}

func (d *HubDeduplicator) IsDuplicate(messageID uint64) bool {
    _, ok := d.cache.Get(messageID)
    if ok {
        return true
    }
    d.cache.Add(messageID, struct{}{})
    return false
}
```

### 1.6 三层幂等链条

| 层级 | 去重机制 | 覆盖场景 |
|------|----------|----------|
| **Outbox Worker** | 幂等发布（同一 messageID 不重复发布） | Worker 重启后重新消费 pending 记录 |
| **Hub 投递层** | LRU cache（messageID, 5min TTL） | 即时投递 + Outbox 广播的重叠 |
| **客户端** | `conversation_id + seq` 去重（现有机制） | 最终兜底 |

### 1.7 阶段 1 验证标准

- [ ] 压测对比：改造前后消息丢失率（目标：从 >0% 降至 0%）
- [ ] Outbox 表增长稳定（published 行被及时清理）
- [ ] 消息端到端延迟无显著退化（P99 增加 < 50ms）
- [ ] DB 事务延迟无显著增加（outbox 写入开销 < 1ms）

---

## 阶段 2：DB 层优化（按压测数据决策）

### 2.1 连接池调优（低风险，可立即做）

当前配置 vs 推荐值：

| 参数 | 当前值 | 推荐值 | 依据 |
|------|--------|--------|------|
| `max_open_conns` | 200 | 按压测数据调整（参考 500） | DB `InUse` 指标 > 80% 时扩容 |
| `max_idle_conns` | 50 | max_open / 4 | 平衡连接复用与资源占用 |
| `conn_max_lifetime` | 1800s | 保持 | 避免长连接问题 |

Redis 连接池：

| 参数 | 当前值 | 推荐值 |
|------|--------|--------|
| `pool_size` | 10（默认） | 100 |
| `min_idle_conns` | 未配置 | 30 |

### 2.2 读写分离（当压测确认 DB 读是瓶颈时）

**必须走主库**（一致性要求）：
- `SendMessage()` 事务内所有操作（seq 分配、消息写入、outbox 写入）
- 消息撤回检查（2 分钟窗口判断）
- 好友/群关系验证（影响权限判断）
- 撤回后立即查询（避免从库延迟导致"已撤回但仍可见"）

**可以走从库**（容忍秒级延迟）：
- 历史消息分页（`GetHistory`）
- 会话列表
- 用户资料查询
- 收藏列表
- 搜索消息

### 2.3 消息表分区（当单表超过 1 亿行时）

推荐按时间范围分区（运维更简单，可自动化创建未来分区）：

```sql
CREATE TABLE messages (...) PARTITION BY RANGE (created_at);
CREATE TABLE messages_2026_03 PARTITION OF messages
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
```

**不提前做**，等实际数据量上亿后再评估。

---

## 阶段 3：JetStream 替换 Redis Pub/Sub

**前提**：阶段 1 Outbox 模式已验证正确，此阶段仅替换 Outbox Worker 的发布目标。

### 3.1 为什么选 NATS JetStream

| 维度 | Redis Pub/Sub | NATS JetStream | Kafka |
|------|---------------|----------------|-------|
| 消息持久化 | ❌ | ✅ | ✅ |
| at-least-once | ❌ | ✅ | ✅ |
| 运维复杂度 | 低 | 低（单二进制） | 高（ZK/KRaft + Broker） |
| Go 生态 | 成熟 | **原生**（零 CGO） | 需 CGO 或纯 Go 客户端 |
| 延迟 | < 1ms | < 1ms | 5-10ms |
| 部署 | 已有 | 新增单二进制 | 新增多组件 |

### 3.2 消费模型

```go
// 每个 IM 实例作为独立消费者（非 queue group）
// 因为广播需要所有实例都收到（非负载均衡）
sub, _ := js.Subscribe(
    "im.broadcast.>",
    func(msg *nats.Msg) {
        var bm BroadcastMessage
        // 解析 + SourceInstance 判断 + Hub 去重 + 投递
        msg.Ack()
    },
    nats.Durable("im-instance-"+instanceID),
    nats.AckExplicit(),
    nats.MaxDeliver(3),
    nats.AckWait(5*time.Second),
)
```

### 3.3 回滚方案

Outbox Worker 通过接口抽象发布目标，可一键切回 Redis Pub/Sub：

```go
type BroadcastPublisher interface {
    Publish(conversationID string, payload []byte, messageID uint64) error
}

// 实现 1：Redis Pub/Sub（阶段 1）
type RedisPubSubPublisher struct { ... }

// 实现 2：NATS JetStream（阶段 3）
type JetStreamPublisher struct { ... }
```

---

## 阶段 4：网络层 + 并发优化（按监控数据决策）

### 4.1 Protobuf 协议（收益确定，可并行推进）

通过首字节区分协议版本，平滑迁移：

```
0x00 = JSON（现有协议，保持兼容）
0x01 = Protobuf（新协议）
```

客户端在连接时声明支持的协议版本，服务端据此选择编码。

### 4.2 WebSocket 压缩（需基于消息大小分布数据）

| 消息平均大小 | 建议 |
|-------------|------|
| < 128 bytes | 不压缩（CPU 开销 > 带宽节省） |
| 128B - 1KB | 需压测对比，看 CPU 增加 vs 带宽减少 |
| > 1KB | 压缩收益明显 |

先通过 `im_ws_message_size_bytes` 指标收集消息大小分布，再决定。

### 4.3 Redis Pipeline（低风险，立即可做）

批量查询在线状态、批量更新未读数时使用 Pipeline，减少网络往返。

### 4.4 在线状态 ZSET 优化

```
ZADD im:online <timestamp> <user_id>     -- 心跳更新
ZRANGEBYSCORE im:online (now-30) +inf    -- 查询在线
ZREMRANGEBYSCORE im:online -inf (now-35) -- 定期清理
```

替代当前的 per-user key + SET 方案，减少 Redis key 数量。

### 4.5 动态 Worker（带保护机制）

- 基础 worker 数 = `runtime.NumCPU() * 2`
- 最大 worker 数 = 基础 × 4
- 扩容条件：`notifyCh` 使用率 > 80%
- 不主动缩容：依赖 context 取消自然退出
- 配合 `im_notify_channel_backlog` 指标监控

---

## 落地顺序总结

```
阶段 0（1 周）—— 可观测性 + 压测基线
├── Prometheus 指标埋点（三段延迟 + 资源指标）
├── k6 WebSocket 压测脚本
├── 产出基准报告（确认瓶颈点）
└── 低风险调优：连接池扩容 + Redis Pipeline

阶段 1（2-3 周）—— Outbox + Redis Pub/Sub 可靠广播
├── Outbox 表 + Migration
├── 事务内写 Outbox
├── Outbox Worker（发布到 Redis Pub/Sub）
├── Hub 投递层 LRU 去重
├── 压测验证（消息丢失率 → 0%）
└── 即时投递 + SourceInstance 跳过

阶段 2（按需）—— DB 优化
├── 连接池调优（阶段 0 可提前做）
├── 读写分离（压测确认读瓶颈后）
└── 消息表分区（数据量上亿后）

阶段 3（按需）—— JetStream 替换
├── Outbox Worker 发布目标切换
├── NATS JetStream 部署 + 消费者
└── 回滚方案验证

阶段 4（按需）—— 网络 + 并发
├── Protobuf 协议
├── 压缩（有数据支撑后）
├── ZSET 在线状态
└── 动态 Worker
```

**原则**：每个阶段完成后用压测数据说话，确认实际承载能力和下一步瓶颈。不做无数据支撑的结论。

---

## 当前代码关键文件索引

| 文件 | 职责 | 优化涉及 |
|------|------|----------|
| `internal/ws/hub.go` | Hub 分片 + 连接管理 | 阶段 0 指标、阶段 1 去重 |
| `internal/ws/client.go` | WebSocket 连接生命周期 | 阶段 0 指标、阶段 4 协议 |
| `internal/ws/pubsub.go` | Redis Pub/Sub 跨实例广播 | 阶段 1 Outbox、阶段 3 JetStream |
| `internal/ws/ack_tracker.go` | ACK 超时推送 | 阶段 0 延迟指标 |
| `internal/service/message_service.go` | 消息发送核心逻辑 | 阶段 1 Outbox 事务 |
| `internal/model/migrate.go` | DB 迁移 | 阶段 1 Outbox 表 |
| `config.yaml` | 连接池等配置 | 阶段 0/2 调优 |
