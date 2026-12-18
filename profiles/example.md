# Profile: example-org/example-app（样例，可复制改）

把文件名改成真实仓名（如 `acme-api.md`），填下面占位符。**不要**把真实内网域名、密钥、生产主机、私有路径细节提交进公开 skill 仓；那些写在本机会话规则文件里即可。

合入：`squash`  
默认模式：由用户启动监控时指定（`auto-squash` / `comment-only` / `ask-first`）  
部署：不自动；需用户显式说「发预发 / 发生产」

## 必需状态检查

从仓库 ruleset / branch protection 抄过来，例如：

- `build`
- `test`
- `lint`

另：该 PR 实际触发的相关检查也要绿。路径过滤导致的 `SKIPPED`，且 GitHub 仍报 `CLEAN` → 可接受。

## 迁移（若有）

- 路径模式：`db/migrations/NNN_*.sql`（按你们仓改）
- 同批开着的 PR 不得抢同一 `NNN`；撞号只合一个，另一个评论改号 / rebase
- 作者正文写了合入顺序 → 遵守

## 已知互斥热点（可选）

列出经常撞车的路径，例如：

- `src/app/settings.ts`
- `db/migrations/`

## Flake 经验（可选）

- 某 job 与本 diff 无关却偶发红 → 优先 `gh run rerun <run_id> --failed`
- 同 workflow 其它无关 job 绿、本 diff 不碰该子系统 → 倾向重跑

## main 保护备忘（可选）

- 是否必须经 PR、必需检查名、是否要求解决 review thread
- 有 admin bypass 也不要当日常直推路径

## 发布提醒（仅评论，不自动发）

例如：前端改动需发 `web`；API 改动需发 `api`。按你们实际服务名填写。
