# Go IM vs Java IM 架构对比（证据驱动版）

> 最后更新: 2026-03-21
> 状态: 设计分析 + 待验证清单（非最终结论）
> 所有量化数据均为设计目标或理论估算，待压测后替换为实测值。

---

## 一、对比范围

| 项目 | Go IM | Java IM |
|------|-------|---------|
| 代码路径 | `D:\code\new-im-1.0\new-im-1.0` | `D:\code\im-java` |
| 框架 | Gin + gorilla/websocket + GORM | Spring Cloud Alibaba + Netty + MyBatis Plus |
| 部署模型 | 单体二进制 | 微服务（im-server + im-platform + gateway + nacos） |
| DB | PostgreSQL | MySQL (Polardb) |
| 消息队列 | Redis Pub/Sub | Kafka |

---

## 二、消息可靠性

### 2.1 投递确认（ACK）

| 维度 | Go IM | Java IM |
|------|-------|---------|
| 状态 | **已落地** | **无此机制** |

**Go 侧证据**：
- ACKTracker 定义：`ws/ack_tracker.go:36-41` — `pending map[string]*pendingPush`
- Expect 注册等待：`ws/ack_tracker.go:64-98` — 超时后触发 PushFunc 回调
- Acknowledge 取消：`ws/ack_tracker.go:102-118` — 客户端 ACK 后停止 timer
- 客户端 ACK 处理：`ws/client.go:119-136` — readPump 解析 MESSAGE_ACK 帧
- 跨实例 ACK 广播：`ws/pubsub.go:26-36` — PublishACK 到 Redis im:ack 通道

**Java 侧证据**：
- `WebSocketMessageSender.java:48`：`ctx.channel().writeAndFlush(...)` 无 addListener/sync/await
- `PrivateMessageProcessor.java:45`、`GroupMessageProcessor.java:42`：同样的 fire-and-forget 模式
- 全项目搜索 `addListener`/`MESSAGE_ACK`：im-server 模块中无客户端 ACK 处理逻辑
- 投递结果通过 Redis List 轮询（`PrivateMessageProcessor.java:74-75`），但这是服务端间结果反馈，非客户端 ACK

**结论**：Go 侧具备完整的客户端 ACK → 超时 Push 回退链路；Java 侧依赖 TCP 层可靠性，应用层无确认机制。**此为代码事实，非推测。**

---

### 2.2 Outbox 模式（可靠广播）

| 维度 | Go IM | Java IM |
|------|-------|---------|
| 状态 | **已落地** | **无此机制** |

**Go 侧证据**：
- 事务内写 Outbox：`message_service.go:443-451` — 与消息在同一 DB 事务
- Outbox 模型：`model/outbox.go:17-27` — status/retry_count/next_retry_at/last_error
- Worker 轮询：`ws/outbox_worker.go:64-109` — FetchPending + broadcastFn 回调
- SKIP LOCKED：`repository/outbox_repo.go:30-38` — 多 Worker 并行安全
- 正常路径标记完成：`outbox_repo.go:62-69` — `status IN (pending, failed)` 终止重试
- Worker 回调实现：`service/outbox_broadcast.go:19-78` — DB 加载 → 构建 → 投递

**Java 侧证据**：
- Kafka 消费者 offset 策略：`application.yaml:104` — `auto-offset-reset: latest`
- consumer group 使用随机 UUID：`KafkaPrivateMessageListener.java:25` — `groupId = "...#{T(java.util.UUID).randomUUID().toString()}"`
- **含义**：每次 im-server 重启生成新 groupId，Kafka 从 latest 开始消费，重启期间的消息不会被补消费

**结论**：Go 侧 Outbox 保证「DB 事务成功 → 消息必被广播」；Java 侧依赖 Kafka 持久化但 latest offset + 随机 groupId 导致重启时可能跳过积压消息。**此为代码事实。**

---

### 2.3 投递去重

| 维度 | Go IM | Java IM |
|------|-------|---------|
| 机制 | LRU 50 万条，5min TTL，全局 | Guava Cache 1 万条，10min TTL，单实例 |

**Go 侧证据**：
- `ws/dedup.go:10-11`：`dedupCapacity = 500000`，`dedupTTL = 5 * time.Minute`
- `ws/dedup.go:17`：`expirable.NewLRU[uint64, struct{}]`
- 集成点 1：`ws/pubsub.go:91-94` — Redis 订阅消费端去重
- 集成点 2：`service/outbox_broadcast.go:20-23` — Worker 回调去重
- 集成点 3：`service/message_service.go:1106-1109` — 正常路径标记

**Java 侧证据**：
- `WebSocketMessageSender.java:24-28`：
  ```java
  CacheBuilder.newBuilder()
      .expireAfterWrite(10, TimeUnit.MINUTES)
      .maximumSize(10000)
      .build();
  ```
- **限制**：Guava Cache 为 JVM 进程内，不跨实例共享

**结论**：Go 侧去重容量为 Java 侧的 50 倍，且覆盖三条投递路径。**此为代码事实。**

---

### 2.4 可靠性综合评估

| 能力 | Go IM（事实） | Java IM（事实） |
|------|--------------|----------------|
| 客户端 ACK | ✅ 已落地 | ❌ 无 |
| 广播持久化保障 | ✅ Outbox（DB 事务内） | ⚠️ Kafka 持久化，但 latest offset + 随机 groupId |
| 投递去重 | ✅ 全局 LRU 50 万 | ⚠️ 单实例 Guava 1 万 |
| 消息顺序 | ✅ DB 事务内 seq 分配 | ⚠️ Kafka 分区内有序，跨分区无保证（**假设，需验证 topic 分区策略**） |

**措辞修正**：
- Go 侧保证 **at-least-once 投递**（可检测、可重试、可追溯），**不等于 0% 丢失**
- 可能存在重复投递（LRU 淘汰后），由客户端 `conversation_id + seq` 去重兜底
- Java 侧在 TCP 连接健康时投递可靠，弱网/重启场景下的丢失率**需压测验证**

---

## 三、监控可观测性

| 维度 | Go IM（事实） | Java IM（事实） |
|------|--------------|----------------|
| 自定义指标数 | **20 个**（代码证据：`metrics/metrics.go:L11-L179`） | **0 个**（代码证据：im-server 模块无 @Timed/@Counter 注解） |
| 指标框架 | Prometheus promauto 自动注册 | Micrometer + Prometheus registry 已引入但**未使用** |
| 三段延迟 | ✅ enqueue/broadcast/delivery | ❌ 无 |
| 连接级指标 | ✅ 连接/断连/消息体积/缓冲区丢弃 | ⚠️ 仅 `getConnectedCount()` 静态方法 |
| DB 连接池 | ✅ InUse/Idle 实时采集 | ⚠️ Druid 慢 SQL 日志（>100ms），非指标暴露 |
| 暴露端点 | `:9100/metrics`（`main.go:120-129`） | Actuator `/actuator`（`application.yaml` management 配置） |

**Go 指标明细**（Histogram 5 + Gauge 8 + Counter 6 + CounterVec 1 = 20）：

| 类型 | 变量名 | 行号 |
|------|--------|------|
| Histogram | MsgEnqueueDuration | L11 |
| Histogram | MsgBroadcastDuration | L20 |
| Histogram | MsgDeliveryDuration | L29 |
| Histogram | MsgDbWriteDuration | L38 |
| Histogram | WsMessageSize | L81 |
| Gauge | WsActiveConnections | L49 |
| Gauge | WsOnlineUsers | L57 |
| Gauge | SendChannelBacklog | L92 |
| Gauge | NotifyChannelBacklog | L100 |
| Gauge | NotifyChannelCapacity | L108 |
| Gauge | DbPoolInUse | L116 |
| Gauge | DbPoolIdle | L124 |
| Gauge | AckPendingCount | L132 |
| Counter | WsConnectTotal | L65 |
| Counter | WsDisconnectTotal | L73 |
| Counter | MsgSendErrors | L148 |
| Counter | SendChannelDrops | L156 |
| Counter | OutboxProcessed | L166 |
| Counter | OutboxErrors | L174 |
| CounterVec | MsgSendTotal (by type) | L140 |

**Java 侧证据**：
- Micrometer 依赖：`yudao-spring-boot-starter-monitor/pom.xml:63-65` — `micrometer-registry-prometheus`
- im-server 模块无自定义指标：grep `@Timed`/`@Counter`/`@Gauge`/`Counter.builder`/`Gauge.builder` 结果为空

---

## 四、WS 连接层

| 维度 | Go IM | Java IM |
|------|-------|---------|
| 框架 | gorilla/websocket | Netty NIO |
| 序列化 | JSON | Protobuf 3 |
| 连接存储 | Hub 16 分片 RWMutex（`hub.go:16,26-29`） | ConcurrentHashMap（`UserChannelCtxMap.java`） |
| 心跳 | PingPong 30s（`client.go:14`） | IdleStateHandler 60s（`WebSocketServerInitializer.java:47`） |
| 多端策略 | 同类型互斥（`hub.go:63-112`） | Terminal 互斥（`LoginProcessor.java`） |

**假设（需压测验证）**：

| 指标 | Go（理论估算） | Java（理论估算） | 依据 |
|------|---------------|-----------------|------|
| 每连接内存 | ~10-15 KB | ~5-8 KB | Go: 2 goroutine + buffer；Java: Netty Channel + ByteBuf 池化。**均为理论值** |
| 10 万连接内存 | ~1-1.5 GB | ~0.5-0.8 GB | 上述单连接内存 × 100K。**需实测** |
| 编解码 CPU 开销 | 较高（JSON 反射） | 较低（Protobuf 零拷贝） | **通用认知，需本项目 profiling 确认** |

---

## 五、跨实例广播

| 维度 | Go IM | Java IM |
|------|-------|---------|
| 机制 | Redis Pub/Sub + Outbox 补偿 | Kafka topic |
| 持久化 | Pub/Sub 不持久，Outbox DB 补偿 | Kafka 原生持久化 |
| 运维依赖 | PostgreSQL + Redis（已有） | MySQL + Redis + Kafka（额外组件） |

**假设（需压测验证）**：

| 指标 | Go（估算） | Java（估算） | 说明 |
|------|-----------|-------------|------|
| 广播延迟 | 亚毫秒级 | 毫秒到十毫秒级 | Redis 内存操作 vs Kafka 磁盘+网络。**环境相关，需本机实测** |
| 吞吐上限 | 万级 msg/s | 十万级 msg/s | Redis 单实例 vs Kafka 多分区。**需压测确认** |

---

## 六、部署运维

| 维度 | Go IM（事实） | Java IM（事实） |
|------|--------------|----------------|
| 部署物 | 1 个二进制 | 5+ 微服务 JAR + Gateway + Nacos |
| 外部依赖 | PostgreSQL + Redis | MySQL + Redis + Kafka + Nacos |
| DB 连接池 | GORM（配置在 config.yaml） | Druid max-active: 20（`application-local.yaml:47`） |

**假设（需实测）**：

| 指标 | Go | Java | 说明 |
|------|-----|------|------|
| 启动时间 | < 1s | 30-60s | Go 无运行时初始化 vs Spring 上下文加载。**需实测** |
| 空载内存 | ~50-100 MB | ~300-500 MB/服务 | 估算值。**需实测** |
| GC 停顿 | 亚毫秒级 | 毫秒到十毫秒级（G1/ZGC） | **环境与负载相关，不做绝对断言** |

---

## 七、综合评估矩阵

用三级标记：**事实**（代码/配置证据）、**假设**（理论推导）、**待验证**（需压测数据）。

| 维度 | Go 优势/劣势 | 证据级别 | 关键证据 |
|------|-------------|---------|---------|
| ACK 确认机制 | Go 有，Java 无 | **事实** | `ack_tracker.go` vs `WebSocketMessageSender.java:48` |
| Outbox 可靠广播 | Go 有，Java 无 | **事实** | `outbox_worker.go` + `message_service.go:443-451` |
| 投递去重容量 | Go 50x | **事实** | `dedup.go:10` vs `WebSocketMessageSender.java:27` |
| 自定义监控指标 | Go 20个，Java 0个 | **事实** | `metrics.go` vs im-server 无 @Timed |
| 部署复杂度 | Go 更简单 | **事实** | 1 二进制 vs 5+ 微服务 |
| 连接层内存效率 | Java 可能更优 | **假设** | Netty ByteBuf 池化 vs goroutine 栈 |
| 编解码效率 | Java 更优 | **假设** | Protobuf vs JSON，需 profiling |
| 广播延迟 | Go 可能更低 | **假设** | Redis 内存 vs Kafka 磁盘，需实测 |
| 广播吞吐上限 | Java 可能更高 | **假设** | Kafka 多分区 vs Redis 单实例，需实测 |
| 端到端丢失率 | Go 可检测可重试 | **待验证** | at-least-once ≠ 0%，需压测量化 |
| P99 延迟 | 未知 | **待验证** | 需压测数据 |
| 10 万连接稳定性 | 未知 | **待验证** | 需压测数据 |

---

## 八、待验证清单（压测驱动）

### 8.1 需要的压测环境

| 项目 | 规格 |
|------|------|
| 压测工具 | k6 WebSocket 模块（或自研 Go 客户端） |
| 服务器 | 待定（建议 4C8G × 2 实例） |
| 数据库 | PostgreSQL（Go）/ MySQL Polardb（Java） |
| 网络 | 内网（排除公网抖动） |

### 8.2 待验证数据项

| # | 数据项 | 当前状态 | 验证方法 |
|---|--------|---------|---------|
| 1 | 单连接内存占用 | 理论估算 | 空连接 × 10K/50K/100K，观察 RSS 增量 |
| 2 | 消息投递 P50/P95/P99 延迟 | 无数据 | Prometheus histogram 三段延迟指标 |
| 3 | 消息丢失率 | 理论 at-least-once | 发送 N 条消息，客户端统计接收数，对比差异 |
| 4 | 消息重复率 | 理论可能重复 | 客户端按 messageID 统计重复接收次数 |
| 5 | DB 事务延迟（含 Outbox） | 无数据 | MsgEnqueueDuration 指标 |
| 6 | Outbox 额外写入开销 | 理论 < 1ms | 对比有/无 Outbox 的事务延迟差 |
| 7 | LRU 去重命中率 | 无数据 | 新增 dedup_hit/dedup_miss counter |
| 8 | Redis Pub/Sub 广播延迟 | 理论亚毫秒 | MsgBroadcastDuration 指标 |
| 9 | Kafka 消费延迟（Java） | 理论毫秒级 | Java 侧需加埋点 |
| 10 | GC 停顿时间 | 环境相关 | Go: GODEBUG=gctrace=1；Java: -Xlog:gc |
| 11 | Outbox Worker 处理速率 | 无数据 | OutboxProcessed counter 增长率 |
| 12 | 10 万连接下 CPU/内存曲线 | 无数据 | 阶梯压测 + Grafana 面板 |

### 8.3 Java 侧待确认事项

| # | 待确认项 | 当前判断依据 | 需要的证据 |
|---|---------|-------------|-----------|
| 1 | Kafka topic 分区策略 | 未查看 producer 配置 | im-platform 的 KafkaTemplate 分区逻辑 |
| 2 | 消息顺序保证范围 | 假设为分区内有序 | producer key 策略（是否按 conversationID 分区） |
| 3 | Kafka 重启后消息补消费 | latest + 随机 groupId 推断跳过 | 需实际重启实验验证 |
| 4 | Netty 内存池化效率 | 通用认知 | 需 profiling 实测 |

---

## 九、结论（证据驱动措辞）

**基于代码证据可确认的结论**：

1. Go 版在消息投递可靠性方面具备**更完整的设计闭环**（ACK + Outbox + 三路去重），保证 at-least-once 语义，投递状态可检测、可重试、可追溯。Java 版应用层无 ACK 确认，依赖 TCP 层可靠性。
2. Go 版可观测性**显著领先**（20 个自定义指标 vs 0 个），具备三段延迟追踪能力，可直接对接 Grafana 面板。Java 版 Micrometer 已引入但未使用。
3. Go 版部署运维**更简单**（1 二进制 + 2 外部依赖 vs 5+ 微服务 + 4 外部依赖）。
4. Java 版在序列化（Protobuf）和连接层（Netty NIO）方面**理论上更高效**，但在 10 万人场景下的实际差距**需压测量化**。

**不做如下断言（因缺少压测数据）**：
- ❌ 不断言具体延迟数值（P99 < 50ms 等）
- ❌ 不断言具体内存占用（1.5GB vs 0.8GB 等）
- ❌ 不断言丢失率为 0%（at-least-once ≠ 零丢失）
- ❌ 不断言 Go GC < 1ms（环境相关）
- ❌ 不断言 Redis 延迟 ~1ms（环境相关）

**下一步**：执行 SCALING_PLAN.md 阶段 0 压测，用实测数据替换本文档中所有「假设」和「待验证」项。

---

*Java 侧代码证据采集自 `D:\code\im-java` 项目，基于代码静态分析，非运行时验证。*
