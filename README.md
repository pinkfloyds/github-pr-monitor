# github-pr-monitor

Cursor / Grok Build Agent Skill：监控 GitHub 仓库的 PR，CI 结束后自动评审——能合就 squash 合，不能合就写评论；失败先判 flake 再重跑或评论。

依赖本机已登录的 `gh`，以及对话里的 `cursor-subscriptions`（`subscribe_github_pr` / `subscribe_github_ci`）。

## 安装

把本仓放进你的 skills 目录，目录名保持 `github-pr-monitor`：

```bash
# 个人 Agent Store（Grok Build 示例路径，按你本机 store 调整）
git clone https://github.com/pinkfloyds/github-pr-monitor.git \
  "$HOME/.grok/agent-host-daemon/cursor_agent_stores/<your-user-store>/files/skills/github-pr-monitor"

# 或 Cursor 用户 skills
git clone https://github.com/pinkfloyds/github-pr-monitor.git ~/.cursor/skills/github-pr-monitor
```

已有目录时：

```bash
cd /path/to/github-pr-monitor && git pull
```

## 用法

在对话里点名 skill，例如：

> 按 github-pr-monitor，开始监控 `owner/repo`，模式 auto-squash

Agent 会先确认仓与合入模式，再订 PR/CI 订阅并按 `SKILL.md` 处理事件。

仓库专属门禁可放 `profiles/`（公开仓只用脱敏样例 `profiles/example.md`）。没有 profile 时 agent 用 `gh` 现场查 ruleset；真实私有细节写本会话规则文件，别推进公开 skill。

## 合入模式

| 模式 | 行为 |
|------|------|
| `auto-squash` | 清单全满足就 squash 合 |
| `comment-only` | 只评论，永不 merge |
| `ask-first` | 能合先问你 |

## 不做的事

- 不合 draft
- 不自动发预发/生产
- 不替作者复杂 rebase / 强推其分支（除非你明确说）
- 不把 admin bypass 当日常直推 main

## 许可

MIT
