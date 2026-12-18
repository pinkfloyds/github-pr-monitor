# github-pr-monitor

Agent skill：监控 GitHub PR，CI 结束后评审——能合 squash，不能合评论；失败先判 flake 再重跑或说明。

依赖：`gh`、对话里的 `cursor-subscriptions`。

## 安装

```bash
git clone https://github.com/pinkfloyds/github-pr-monitor.git ~/.cursor/skills/github-pr-monitor
```

或把本仓放到你用的 skills 目录，目录名保持 `github-pr-monitor`。更新：`git pull`。

## 用法

> 按 github-pr-monitor，开始监控 `owner/repo`，模式 auto-squash

合入模式：`auto-squash` / `comment-only` / `ask-first`。仓专属门禁见 `profiles/`（公开仓只用 `example.md`）；私有细节写本会话规则，别推进公开 skill。

## 不做

不合 draft；不自动部署；不替作者强推分支；不把 admin bypass 当日常直推。

## 许可

MIT
