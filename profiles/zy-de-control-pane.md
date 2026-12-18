# Profile: zgine/zy-de-control-pane

合入：`squash`  
默认模式（用户已授权监控时）：`auto-squash`  
部署：不自动；预发/生产需用户显式说

## 必需状态检查（ruleset `protect-main`）

- `review-workbench`
- `lane-profile`
- `warehouse-contracts`
- `warehouse-image`
- `build`

另：该 PR 实际触发的 warehouse / review 相关检查也要绿。`SKIPPED`（路径过滤）且 GitHub `CLEAN` 可接受。

## 迁移

- 路径：`integration/database/warehouse/NNN_*.sql`
- 同批开着的 PR 不得抢同一 `NNN`；撞号只合一个，另一个评论改号/rebase
- 加载允许跳号，但作者正文写了顺序就遵守
- 合入顺序经验：先无迁移/小修复 → 再按迁移号递增；同文件互斥优先安全/鉴权

## 已知互斥热点

- `integration/frontend/warehouse/Chat.tsx`
- `integration/backend/warehouse/agent/chat.ts` / `worker.ts`
- `integration/backend/bff/proxy/warehouse-proxy.ts`
- `docs/planning/052-warehouse-knowledge-access.md`
- 并发/问数配置页与路由

## Flake 经验

- `warehouse-mysql` 在只动前端/UI 测的 PR 上失败 → 优先当 flake 重跑
- 同 workflow 其它无关 job 绿、本 diff 不碰该子系统 → 倾向重跑

## main 保护备忘

- Ruleset `protect-main` active：须经 PR；禁删分支；禁非快进
- 须解决 review thread；`required_approving_review_count=0`
- admin 可 bypass —— **日常仍走 PR，不直推 main**

## 发布平面（仅评论提醒，不自动发）

Warehouse 前端/API/Access/Agent 变更常需 `warehouse`；静态页经 Console 时常需 `bff`。`control` / Multica 默认不动。
