# 测试文档

## 概述

本项目采用完整的测试策略，包括单元测试、集成测试和性能基准测试。

## 测试结构

```
server/
├── internal/
│   ├── pkg/testutil/       # 测试工具包
│   │   ├── db.go           # 测试数据库工具
│   │   └── http.go         # HTTP测试工具
│   ├── repository/         # Repository 层单元测试
│   │   ├── user_repo_test.go
│   │   ├── friend_repo_test.go
│   │   └── message_repo_bench_test.go
│   ├── service/            # Service 层单元测试
│   │   ├── user_service_test.go
│   │   └── message_service_bench_test.go
│   ├── middleware/         # Middleware 单元测试
│   │   └── auth_test.go
│   └── handler/            # Handler 集成测试
│       └── auth_handler_test.go
└── test/
    └── api.http            # 手动 API 测试
```

## 测试依赖

需要安装 testify 断言库：

```bash
go get github.com/stretchr/testify/assert
```

## 运行测试

### 运行所有测试

```bash
cd server
go test ./...
```

### 运行特定模块测试

```bash
# Repository 层测试
go test ./internal/repository/...

# Service 层测试
go test ./internal/service/...

# Handler 层测试
go test ./internal/handler/...

# Middleware 测试
go test ./internal/middleware/...
```

### 显示详细输出

```bash
go test -v ./...
```

### 运行单个测试

```bash
go test -v -run TestUserRepository_Create ./internal/repository/
```

### 查看测试覆盖率

```bash
# 生成覆盖率报告
go test -cover ./...

# 生成详细覆盖率报告
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out -o coverage.html
```

## 性能基准测试

### 运行所有基准测试

```bash
go test -bench=. ./...
```

### 运行特定基准测试

```bash
# 消息服务性能测试
go test -bench=BenchmarkMessageService ./internal/service/

# 消息仓库性能测试
go test -bench=BenchmarkMessageRepository ./internal/repository/
```

### 基准测试参数

```bash
# 运行次数
go test -bench=. -benchtime=10s ./...

# 内存分配统计
go test -bench=. -benchmem ./...

# CPU性能分析
go test -bench=. -cpuprofile=cpu.prof ./...
go tool pprof cpu.prof
```

## 测试数据库

### 配置

测试使用独立的数据库 `IM_test`，配置在 `internal/pkg/testutil/db.go`：

```go
// DSN 配置参见 internal/pkg/testutil/db.go（凭据不在文档中存放）
```

### 测试数据管理

- 每个测试前自动迁移数据库
- 每个测试后自动清理数据
- 使用 `TRUNCATE TABLE CASCADE` 清理

## 测试工具

### testutil.SetupTestDB

创建测试数据库连接：

```go
db := testutil.SetupTestDB(t)
defer testutil.CleanupTestDB(t, db)
testutil.MigrateTestDB(t, db)
```

### testutil.CreateTestTenant

创建测试租户：

```go
tenant := testutil.CreateTestTenant(t, db)
```

### testutil.CreateTestUser

创建测试用户：

```go
user := testutil.CreateTestUser(t, db, tenant.ID, "TS10000001")
```

### testutil.MakeRequest

创建 HTTP 测试请求：

```go
w := testutil.MakeRequest(t, "POST", "/api/v1/auth/login", loginReq, nil)
```

## 测试覆盖范围

### ✅ 已实现

| 模块 | 测试类型 | 覆盖率 |
|------|---------|--------|
| User Repository | 单元测试 | ✅ |
| Friend Repository | 单元测试 | ✅ |
| User Service | 单元测试 | ✅ |
| Auth Middleware | 单元测试 | ✅ |
| Auth Handler | 集成测试 | ✅ |
| Message Service | 基准测试 | ✅ |
| Message Repository | 基准测试 | ✅ |

### 📋 待扩展

- [ ] Conversation Service 单元测试
- [ ] Message Service 单元测试
- [ ] Group Service 单元测试
- [ ] Friend Service 单元测试
- [ ] 更多 Handler 集成测试
- [ ] WebSocket 连接测试
- [ ] 端到端测试

## 测试最佳实践

### 1. 测试命名

- 测试函数：`Test<Function>_<Scenario>`
- 基准测试：`Benchmark<Function>_<Scenario>`

示例：
```go
func TestUserRepository_Create(t *testing.T) {...}
func BenchmarkMessageService_SendMessage(b *testing.B) {...}
```

### 2. 测试隔离

每个测试都应该：
- 独立运行
- 不依赖其他测试
- 自己清理数据

### 3. 使用 testify 断言

```go
assert.NoError(t, err)
assert.NotNil(t, user)
assert.Equal(t, expected, actual)
```

### 4. 测试数据

- 使用有意义的测试数据
- 避免硬编码
- 使用 testutil 工具函数

## CI/CD 集成

### GitHub Actions 示例

```yaml
name: Test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-go@v2
        with:
          go-version: 1.21
      - name: Run tests
        run: |
          cd server
          go test -v -cover ./...
```

## 常见问题

### 测试数据库连接失败

确保测试数据库存在：

```sql
CREATE DATABASE IM_test;
```

### 测试运行缓慢

- 使用并行测试：`go test -parallel 4 ./...`
- 优化测试数据清理
- 使用事务回滚代替 TRUNCATE

### 测试覆盖率低

- 添加更多边界条件测试
- 测试错误处理路径
- 增加集成测试

---

*最后更新: 2026-03-11*
