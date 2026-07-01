# 设计笔记 16 · fin-runner 入口与门禁

> 用户确认：最大缺口不是再加一个模板，而是缺一个入口来防止跳步。`fin-runner` 是薄调度 skill：识别阶段、检查门禁、派发 named agents 到 ①②③④。

## 为什么要有入口

RUNBOOK 写得再清楚，也挡不住用户或 AI 直接说“写 PRD”。金石的质量链靠顺序成立：①证据 → ②设计 → ③挑刺 → ④成文 → 复挑 + 人 check。缺入口时，门禁靠自觉。

## fin-runner 做什么

1. 看 `.jinshi/work/<需求>/` 当前文件，判断阶段。
2. 检查硬门：证据、业务知识、intent、挑刺、决策、产品级链路、复挑。
3. 只给下一步：派发 `fin-research` / `fin-design` / `fin-challenger` / `fin-compile`，或要求用户补业务知识。

它不写设计、不替用户决策、不直接成文。

## 业务知识怎么归位

`business-intake.md` 不是第五环节，是 ①→② 的门禁材料。公开抓不到、但会影响设计的内部流程/岗位/例外/时点，先放这里。确认后的结论再进入 `knowledge/index.md` 成为 `L-Fxxx`；未确认的不能当 fact 用。
