# 文档中心导航索引

> 更新时间：2026-04-08

## 技术专题文档

| 文件 | 中文名 | 说明 |
|------|--------|------|
| `DATABASE.md` | 数据库设计 | 完整 DB Schema、表结构、索引、迁移 |
| `WEBSOCKET_ARCHITECTURE.md` | WebSocket 架构 | 直连模式、32 种事件、seq 校验、Gap 补拉、IndexedDB |
| `SEQ_MECHANISM.md` | 消息序号机制 | SEQ 分配策略、连续性校验、Gap 检测与修复 |
| `PUSH.md` | 推送通知 | APNs + JPush 推送通道、离线策略、设备管理 |
| `FILE_UPLOAD.md` | 文件上传 | 阿里云 OSS STS 直传、类型校验、大小限制 |
| `DEVELOPMENT.md` | Web 前端开发指南 | React 18 + Vite 项目结构、组件规范、状态管理 |
| `TESTING.md` | 测试指南 | 单元测试、集成测试、基准测试、覆盖率 |
| `ANDROID_DEV_PLAN.md` | Android 开发计划 | 10 阶段开发路线图、依赖配置、代码模板 |
| `MOBILE_ARCHITECTURE.md` | 移动端架构设计 | Clean Architecture、MVVM、Room、WebSocket 集成 |
| `SCALING_PLAN.md` | 扩容方案 | 水平扩展、分库分表、缓存策略、性能优化 |
| `DEPLOYMENT_BASELINE.md` | 部署基线 | 生产域名、Nginx 配置、端口矩阵、回滚策略 |

## 子目录

| 目录 | 中文名 | 说明 |
|------|--------|------|
| `product/` | 产品文档 | 各端产品需求与交互规范（含 `README.md` 索引） |
| `dev/` | 开发文档 | 各端开发规范与技术实现（含 `README.md` 索引） |

## 快速查找

**按关注点查找**：

- 想了解数据库表结构 → `DATABASE.md`
- 想了解实时通信 → `WEBSOCKET_ARCHITECTURE.md` + `SEQ_MECHANISM.md`
- 想了解文件上传 → `FILE_UPLOAD.md`
- 想了解推送通知 → `PUSH.md`
- 想了解前端开发 → `DEVELOPMENT.md` + `dev/web.md`
- 想了解 Android 开发 → `ANDROID_DEV_PLAN.md` + `MOBILE_ARCHITECTURE.md` + `dev/mobile.md`
- 想了解管理后台 → `dev/admin.md` + `product/admin.md`
- 想了解业务规则 → `product/rules.md` + `product/common.md`
- 想了解角色权限 → `product/roles.md`
- 想了解错误码 → `dev/errors.md`
- 想了解部署运维 → `DEPLOYMENT_BASELINE.md` + `SCALING_PLAN.md`
- 想了解测试 → `TESTING.md`
