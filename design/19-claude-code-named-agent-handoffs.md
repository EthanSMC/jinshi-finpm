# 19 · Claude Code named-agent handoffs

## 问题

Claude Code 插件版本里，用户反馈"没有分 agent 的感觉"。根因不是四环节设计不存在，而是运行时表达还不够硬：

- `fin-runner` 只说"调用 agent/skill"，没有强制使用 Claude Code 的 named subagent。
- ②仍被 README/RUNBOOK 描述为主线程 skill，和①③④的 subagent 形态不一致。
- 前台只输出"当前进度/下一步"，用户看不到真实的派发与返回边界。

## 决策

Claude Code 版本同时做两层分工：

1. **真实运行边界**：主线程只做 `fin-runner`，四个环节都必须派 named agent。
   - `fin-research`：资料理解/证据归一。
   - `fin-design`：产品设计、`intent.md`、`design.md`、`decisions.md` 落笔。
   - `fin-challenger`：设计挑刺和 PRD 复挑。
   - `fin-compile`：公司业务规格说明书 PRD 草稿。
2. **用户可见边界**：每次派发前后固定显示：

```text
[fin-runner] 当前进度：{{阶段}}
[fin-runner] 派发：{{agent-name}}，任务：{{一句话任务}}
[{{agent-name}}] 返回：{{一句话结果}}
[fin-runner] 需要你确认：{{一个业务问题或 暂无}}
```

## ②的定位

②仍然是和 PM 密切互动的设计环节，但互动不等于主线程落笔：

- 主线程负责问用户、给 2-3 个方案、拿确认。
- `fin-design` named agent 负责把已确认内容写入 `intent.md/design.md/decisions.md`。
- `skills/fin-design-protocol/SKILL.md` 保留为设计协议参考，不再代表运行时由主线程直接写设计。

## 验收

测试时必须看到 `/jinshi` 触发以下派发：

- `[fin-runner] 派发：fin-research`
- `[fin-runner] 派发：fin-design`
- `[fin-runner] 派发：fin-challenger`
- `[fin-runner] 派发：fin-compile`

若主线程直接完成资料理解、设计、挑刺或 PRD 成文，即使最终文件看起来正确，也不算通过 Claude Code 插件版本的分工验收。
