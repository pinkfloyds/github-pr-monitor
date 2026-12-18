---
name: github-pr-monitor
description: >-
  Watch a GitHub repo's PRs via cursor-subscriptions: on CI done, review and
  squash-merge or comment; on CI fail, rerun flakes or explain in a PR comment.
  Use when asked to monitor PRs, auto-review, or babysit CI.
disable-model-invocation: true
---

# GitHub PR 监控自动评审

盯仓库 PR 与分支 CI：绿了评审（能合就 squash，不能合就评论）；红了先判 flake 再重跑或评论。

## 启动前问清

1. **仓**：`owner/repo`
2. **合入模式**：`auto-squash`（能合就合）/ `comment-only`（只评不合）/ `ask-first`（能合先问）
3. **合入方式**：默认 `squash`
4. **部署**：默认不自动发；用户显式说才动

没说合入模式就先问，别开监控。本会话写一份规则文件记下仓、模式、必需检查名。

## 启动

1. 订仓级 PR：`subscribe_github_pr` → `{ scope: "repo", repo: "owner/repo" }`（`expiresInSeconds` 可用 `2592000`）
2. 对每个开着 PR 的 **head 分支**订 CI：`subscribe_github_ci` → `{ repo, branch }`（必须带这两项；别订 default branch 当常驻）
3. draft 可订 CI，但不合；ready 后务必有 CI 订阅
4. 跟用户确认已开监控，结束本轮等事件

## 事件处理

先判类型。自己的评论/合入回声 → 安静结束。

**新开 / 同步 / ready**  
补订 head CI。draft → 等。非 draft 且 CI 终态 → 走失败或成功分支。合入后别人变冲突 → 评论请 rebase，不替作者复杂 rebase/强推（除非用户明确说）。

**CI 失败**  
看日志。像 flake（与 diff 无关、短时超时、runner 抖）→ `gh run rerun <run_id> --failed`，等下次。实锤问题 → 评论检查名/原因/改法，不合。同失败重跑仍红 → 当问题评论，别空转。

**CI 成功**  
再读 PR 与 checks。`auto-squash` 且满足清单 → `gh pr merge <n> --squash`，清该分支 CI 订阅，一句话报 PR+sha。不能合 → 评论。`ask-first` 只报可合；`comment-only` 永不 merge。

## 能合清单（全满足）

- 非 draft；`MERGEABLE` + `CLEAN`（仅 `BEHIND` 且无实质冲突也可；`DIRTY`/`CONFLICTING` 不合）
- 规则里的必需检查 + 本 PR 相关检查全绿（进行中/失败不合；路径 `SKIPPED` 且仍可合 → 可）
- 无冲突；无未解「必须修」
- 不与同批 PR 抢同一迁移号/必撞文件；互斥只合一个，另一个评 rebase
- 作者写了合入顺序 → 遵守，除非其评论改口

## 评审底线

- **必须修**：破坏性迁移、鉴权缺口、不可逆误删、并发语义硬伤、会打挂启动/生产的改动
- **建议修**：体验、降级、测试缺口
- **生产注意**：迁移顺序、回滚、多服务同发——只写评论，不自动部署

## 评论模板

```markdown
## 监控评审

**结论：** 可以合 / 有条件合 / 别合

### 必须修
- …

### 建议修
- …

### 生产注意
- …

### 与其它 PR
- 与 #<n> 错开 / 请 rebase 到 base @ <sha>
```

失败可更短：检查名 + 原因 + 建议。

## 清理与不做

- merge/close 后 `unsubscribe` 该 head 的 CI；保留仓级 PR 订阅
- 不合 draft；不自动部署；不改 ruleset；不用 admin bypass 日常直推
- 无实质动作不刷用户；订阅后说明在等什么并结束本轮

## 仓库配置

有 profile 读 `profiles/`；没有就用 `gh` 查门禁，细节写**本会话**规则文件。公开样例：[profiles/example.md](profiles/example.md)。真实私有配置别推进公开 skill。
