---
name: github-pr-monitor
description: >-
  Monitor a GitHub repo's pull requests with cursor-subscriptions, review when CI
  finishes, rerun flaky checks, squash-merge when safe, or post a review comment
  when not. Use when the user asks to monitor PRs, auto-review merges, babysit CI
  flakes, or start/stop a PR watch on a GitHub repository.
disable-model-invocation: true
---

# GitHub PR 监控自动评审

用 `cursor-subscriptions` 盯仓库 PR 与分支 CI，检查结束后评审：能合就 squash 合，不能合就评论；检查失败先判 flake 再决定重跑或评论。

## 启动前先问清（缺一不可）

1. **仓**：`owner/repo`（默认只盯用户点名的仓）
2. **合入模式**（三选一）
   - `auto-squash`：能合就合，不问
   - `comment-only`：只评论不合
   - `ask-first`：能合先问用户再合
3. **合入方式**：默认 `squash`；跟仓约定不一致时听用户的
4. **部署**：默认**不**自动发预发/生产；用户显式说「发预发/发生产」才动
5. **规则文件**：在本会话 agent store 写一份 `*-pr-monitor-rules.md`，把仓、模式、必需检查名记死，后续事件按这份执行

用户没说合入模式时，**不要开监控**，先问一句。

## 启动步骤

1. 写/更新规则文件（见上）
2. 订仓库 PR：`cursor-subscriptions` → `subscribe_github_pr`，`options: { scope: "repo", repo: "owner/repo" }`，`expiresInSeconds` 建议 `2592000`
3. 列出开着的非 draft PR，对每个 **head 分支**订 CI：`subscribe_github_ci`，`options: { repo: "owner/repo", branch: "<headRefName>" }`
4. draft 可先订 CI（可选），但**不合**；draft → ready 时务必补订 CI
5. 向用户确认：已监控、模式、不做的事；然后结束本轮，等事件唤醒

`subscribe_github_ci` **必须**带 `options.repo` + `options.branch`。不要订 default branch（`main`）当常驻监控——那种订阅是一次性的。

## 事件处理（每次唤醒）

先判事件类型，再动手。自己发的评论/自己合入的回声，**安静结束**，别再刷一轮。

### A. 新开 / synchronize / ready_for_review

1. 读 PR：`isDraft`、`headRefName`、`mergeable`、`mergeStateStatus`、files、迁移号
2. 确保该 head 的 CI 订阅还在；没有就补订
3. draft → 不合，安静等
4. 非 draft 且 CI 已终态 → 走 B 或 C
5. 合入后若其它开着 PR 变 `CONFLICTING`：评论要求 rebase，**不**替作者做复杂语义 rebase / 强推（除非用户明确说）

### B. CI 失败

1. 拉失败 job 日志（`gh run view` / `gh api` job logs）
2. 判断是否 **flake / 基础设施偶发**：与本 diff 无关、同流水线其它 PR 曾绿、短时超时、沙箱/runner 抖
3. **像 flake**：`gh run rerun <run_id> --failed`（或失败 job），告知用户已重跑，等下次终态
4. **不像 flake**（类型/契约/断言/配置）：PR 评论写清检查名、原因摘要、建议改法；**不合**
5. 同一失败已重跑仍红 → 当实锤问题评论，停止空转重跑

### C. CI 成功

1. 再读一遍 PR 与 checks（防过期）
2. 按下方「能合清单」判定
3. `auto-squash` 且全满足 → `gh pr merge <n> --squash`（可加 `--delete-branch`）；合完清理该分支 CI 订阅；用户侧一句话：PR 号 + squash sha
4. 不能合 → 按评论模板贴结论；用户侧一句话：链接 + 结论
5. `ask-first` → 只汇报「可以合」并等用户
6. `comment-only` → 永不 `gh pr merge`

## 能合清单（须全部满足）

- 非 draft
- `MERGEABLE`，且 `CLEAN`（或仅 `BEHIND` 且无实质冲突；`DIRTY`/`CONFLICTING` 不合）
- 门禁相关检查全绿：规则文件里的 required checks + 该 PR 实际触发的相关检查；`FAILURE` / 进行中不合；路径过滤导致的 `SKIPPED` 且 GitHub 仍报可合 → 可接受
- 相对当前 base 无冲突
- 无未解「必须修」（见评审要点）
- 不与同批其它开着 PR 抢同一迁移号或必撞重文件；互斥时只合一个，另一个评论要求 rebase / 错开
- 作者正文写了合入顺序（如「先 #71 再 #74 再本 PR」）→ **遵守**，除非作者评论改口

## 评审要点（读 diff / 正文 / 已有审查评论）

按仓特点调整；通用底线：

- **必须修**：迁移撞号或账本不可逆破坏；鉴权/授权缺口；错误 GRANT；不可逆误删；并发/租约语义硬伤；启动路径会打挂生产
- **建议修**：非阻塞体验、降级、测试缺口
- **生产注意**：要不要多平面同发、迁移顺序、回滚约束——写进评论，**不要**因此自动部署

生产兼容另遵用户/工作区「代码评审：生产环境兼容」规则。

## 评论模板

```markdown
## 监控评审

**结论：** 可以合 / 有条件合 / 别合

### 必须修
- …

### 建议修
- …

### 生产注意
- 迁移 / 多平面 / 回滚：…

### 与其它 PR
- 与 #<n> 错开 / 请 rebase 到 `main` @ <sha>
```

失败专用可更短：检查名 + 原因摘要 + 建议改法。

## 合入后清理

- PR 已 merge/close：取消该 **head 分支** 的 `subscribe_github_ci`（`unsubscribe`）
- **保留** 仓级 `subscribe_github_pr`
- 不要取消用户明确要求继续盯的订阅

## 明确不做

- 不合 draft
- 不替作者复杂语义 rebase / force-push 其分支（除非用户明确授权）
- 不自动发预发/生产
- 不改仓 ruleset / 分支保护
- 不把 admin bypass 当「可以直推 main」的日常路径；有保护就走 PR
- 不为噪音事件刷用户消息；无动作就安静结束

## 会话事件礼仪

- 订阅后说明在等什么，然后 **结束本轮**
- 唤醒后：有实质结果（合入、评论、重跑、冲突）再跟用户说；纯回声/draft 更新 → 安静
- 自己的评论触发的 PR 事件 → 安静

## 仓库配置

点名某个仓的固定门禁、迁移惯例、合入顺序时，读 [profiles/](profiles/) 下对应文件；没有就现场用 `gh` 查 ruleset / 开着的 PR，并写进**本会话**规则文件（可含私有细节，勿提交进公开 skill 仓）。

脱敏样例：[profiles/example.md](profiles/example.md)。真实私有仓配置放本机 / 私有处，不要当作公开样例。
