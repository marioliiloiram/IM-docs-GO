# Messages 巨石治理 Phase2（Web）

> 状态：Stage 2A 已完成，Stage 2B/2C 待执行（Claude 执行，Codex 验收）  
> 更新时间：2026-03-11

## 1. 当前基线与目标

当前基线（Stage 2A 执行前）：
- `web/src/pages/Messages/index.tsx` 7134 行
- `useState` 约 50+，`useEffect` 10，`handle*` 70+
- WS 事件处理仍集中在单一超大 `useEffect`

当前状态（2026-02-08）：
- `web/src/pages/Messages/index.tsx` 5695 行（-1439，-20.2%）
- 已新增：`web/src/pages/Messages/hooks/useMessageSend.ts`、`web/src/pages/Messages/system-message.ts`
- `P1-2` 与 `P1-4` 已并入 Stage 2A 收敛并通过验收

Phase2 目标：
- 让 `Messages` 从“巨石函数组件”变为“容器 + 模块 + Hook”结构
- 引入懒加载与局部渲染更新，降低首屏和切换会话开销
- 在不改后端协议的前提下保持行为等价

## 2. 可行性结论（收敛版）

- 高可行：发送链路 Hook 化、WS 事件 Hook 化、组件拆分、系统消息格式化提取
- 中可行：懒加载与局部渲染优化（需做兼容回归）
- 高风险，后置：`Messages/Conversations` 全量迁移 Zustand（不纳入本轮 Phase2）

## 3. 范围定义

本轮纳入：
- `useMessageSend`（统一 optimistic 发送、上传、重试/取消）
- `useMessageEvents`（拆分 WS 大 effect，放在 Stage 2B 实施）
- `ConversationSidebar` / `ChatPane` / `SettingsPanel` 模块化
- 非首屏模块懒加载（设置、成员管理、搜索、转发、安全信息、公告详情）
- 局部渲染优化（`React.memo` + `useMemo` + `useCallback`）
- 虚拟列表兼容加固（跳转定位、新消息提示、回到底部）

本轮不纳入：
- `Groups/Friends` 巨石拆分
- 全量 Zustand 迁移（与 `TASKS.md` 的 `P2-2` 保持）

## 4. 分阶段执行（2A 已完成，继续 2B/2C）

### Stage 2A：逻辑解耦（已完成）

- 提取 `useMessageSend`，收敛 text/image/video/audio/file/contact 发送链路
- 提取系统消息格式化工具 `system-message.ts`，合并预览与正文重复逻辑
- `P1-2`：`getMyRole` 改 `useMemo`
- `P1-4`：`Math.max(...spread)` 改 `reduce`，`index.tsx` 内零残留

阶段门禁：
- `index.tsx` 行数目标：`<= 5800`（已达成：5695）
- `npx tsc --noEmit`（已通过）
- `npm run build`（已通过）

### Stage 2B：渲染树拆分（核心）

- 提取 `useMessageEvents`，拆解超大 WS effect
- 拆 `ConversationSidebar`、`ChatPane`、`SettingsPanel`
- 会话项/消息项组件 memo 化，收敛不必要重渲染

阶段门禁：
- `index.tsx` 行数目标：`<= 4600`
- 切换会话时，非当前会话消息项不重渲染（Profiler 记录）

### Stage 2C：懒加载与性能收口

- 非首屏功能 `React.lazy` + `Suspense`
- 完成虚拟列表兼容加固（消息跳转/高亮/回底部）

阶段门禁：
- `index.tsx` 行数目标：`<= 3500`
- 主 chunk 体积较基线下降（目标 `>= 20%`）
- 关键交互无回归

## 5. 风险与缓解

- 风险：WS 事件拆分后重复订阅/漏订阅
  - 缓解：统一订阅注册表，切会话仅更新 handler 引用，不重建全量订阅
- 风险：虚拟列表与消息跳转冲突
  - 缓解：统一“消息锚点 -> index 映射”策略，补跳转回归脚本
- 风险：发送链路抽 Hook 后重试/失败态回归
  - 缓解：先做行为对照用例，再替换调用点
- 风险：懒加载首开延迟
  - 缓解：关键弹窗加骨架与预加载触发点

## 6. 回归矩阵（执行必测）

- 消息发送：text/image/video/audio/file/contact
- 消息操作：撤回、转发、引用、搜索、表态
- 群能力：成员管理、公告、禁言、设管通知可见性
- 实时链路：16 类 WS 事件（含会话未读、群成员变更、Reaction）
- UI 行为：消息跳转、返回底部、新消息提示、设置抽屉、弹窗懒加载

## 7. 交付物

- 代码：
  - `web/src/pages/Messages/index.tsx`（瘦身）
  - `web/src/pages/Messages/*` 新拆分组件
  - `web/src/pages/Messages/hooks/useMessageSend.ts`（Stage 2A 已完成）
  - `web/src/pages/Messages/system-message.ts`（Stage 2A 已完成）
  - `web/src/pages/Messages/hooks/useMessageEvents.ts`（Stage 2B 计划）
- 文档：
  - `TASKS.md`（阶段状态与门禁）
  - `AI_REPORTS.md`（变更与回归记录）
