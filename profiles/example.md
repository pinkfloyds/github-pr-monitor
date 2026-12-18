# Profile: example-org/example-app

复制改名后填写。内网域名、密钥、生产主机、私有路径写本机会话规则，别推进公开 skill。

- 合入：`squash`
- 模式：启动时由用户指定
- 部署：不自动

## 必需检查

从 ruleset / branch protection 抄，例如 `build`、`test`、`lint`。本 PR 实际触发的相关检查也要绿；路径 `SKIPPED` 且仍 `CLEAN` 可接受。

## 迁移（若有）

- 路径：`db/migrations/NNN_*.sql`
- 同批 PR 不抢同一 `NNN`；作者写了顺序就遵守

## 可选

- **互斥热点**：常撞车的路径
- **Flake**：与 diff 无关的偶发红 → `gh run rerun <run_id> --failed`
- **发布提醒**（只评论）：例如前端发 `web`、API 发 `api`
