# 开发文档索引（Development Docs）

> 更新时间：2026-04-08

本目录包含各端开发规范与技术实现文档。

## 文档清单

| 文件 | 中文名 | 说明 |
|------|--------|------|
| `common.md` | 共性开发规则 | 跨端通用的开发约定、编码规范 |
| `auth.md` | 鉴权与中间件 | JWT 认证流程、中间件链、Token 刷新机制 |
| `errors.md` | 错误码定义 | 全局错误码枚举与使用规范 |
| `models.md` | 数据模型设计 | DB 表结构、字段约束、索引设计 |
| `web.md` | Web 端开发规范 | React + TypeScript 前端开发要点 |
| `mobile.md` | 移动端开发要点 | Android Kotlin 开发规范、已完成/待完成功能清单 |
| `admin.md` | 管理后台开发 | 后台 API 与前端实现规范 |
| `port-separation.md` | 端口分离蓝图 | Web/Admin 端口隔离实施方案 |
| `messages-phase2.md` | 消息模块重构 | Web Messages 巨石治理 Phase2 计划 |
| `admin-tenant-node-binding-rectification.md` | 租户节点绑定整改 | 租户创建前置节点绑定整改（已完成） |
| `center-node-rectification.md` | 中心节点逻辑整改 | 中心服务器与子节点规则定义（已完成） |

## 关联文档

- 产品文档：`docs/product/`
- 技术专题：`docs/` 根目录（DATABASE / WEBSOCKET / PUSH / SEQ 等）
- 各模块 claude.md：`server/internal/*/claude.md`
