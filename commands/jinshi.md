---
description: Run the 金石 FinPM workflow with visible named-agent handoffs
disable-model-invocation: false
---

Run the 金石 workflow for the current project. You are the orchestrator only.

Hard rule: do not silently simulate the specialist agents yourself. Whenever a stage requires specialist work, launch the named Claude Code subagent through the agent/Task mechanism and show the handoff in the conversation.

Use these named agents:

- `subagent_type: fin-research` for ①资料理解/证据归一.
- `subagent_type: fin-design` for ②产品设计/design.md, including functionality carrier, user journey, ASCII pages, operations, buttons.
- `subagent_type: fin-challenger` for ③设计挑刺 and ④后 PRD 复挑.
- `subagent_type: fin-compile` for ④公司业务规格说明书 PRD 草稿, writing both `.jinshi/work/<需求>/PRD.md` and visible `prd/<需求>/PRD.md`.

Visible handoff format:

```text
[fin-runner] 当前进度：{{stage}}
[fin-runner] 派发：{{agent-name}}，任务：{{one-line task}}
```

When the subagent returns, summarize:

```text
[{{agent-name}}] 返回：{{one-line result}}
[fin-runner] 需要你确认：{{one business question or 暂无}}
```

Stage rules:

1. First identify the requirement name and current `.jinshi/work/<需求>/` state.
2. If raw materials need processing, dispatch `fin-research`. Do not write the research output yourself.
3. Before design, confirm scope and explicit out-of-scope with the user in business language.
4. Dispatch `fin-design` to write/update `design.md`. Do not draft design in the main thread.
5. Dispatch `fin-challenger` to review `design.md`. The main thread asks the user one high-severity question at a time and records the answer by dispatching `fin-design` again.
6. Only after high-severity design issues are resolved and decisions have no pending/default-AI items, dispatch `fin-compile`; require it to export the visible PRD to `prd/<需求>/PRD.md`, not only the hidden `.jinshi` copy.
7. After PRD draft, dispatch `fin-challenger` again in PRD review mode.
8. Keep PM-facing language business-friendly. Internal files, Fact IDs, and D-xx are backend mechanics unless the user asks to debug.

Never bypass a named agent to make the flow feel faster. The purpose of this command is to make agent boundaries visible and real.
