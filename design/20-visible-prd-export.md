# 20 · Visible PRD export

## 问题

`.jinshi/` 是隐藏目录，适合放后台台账、证据、设计、决策和追溯状态。但 PRD 是给 PM、业务、技术、高保真、测试读者看的交付物；如果只产出到 `.jinshi/work/<需求>/PRD.md`，用户在 Finder/编辑器里很容易找不到，也会误以为 PRD 被系统藏起来了。

## 决策

PRD 成文阶段采用双落盘：

1. `.jinshi/work/<需求>/PRD.md`：后台工作副本，用于复挑、追溯、增量更新。
2. `prd/<需求>/PRD.md`：PM 可见交付件，用于打开、审阅、发送下游。

两份由 `fin-compile` 同时写入；`fin-runner` 和 `fin-challenger` 要把可见交付件缺失视为成文未完成或复挑高风险。

## 原则

- `.jinshi` 继续隐藏中间产物，避免让 PM 维护 Fact ID、D-xx、intent、decisions。
- PRD 不隐藏；PM 默认打开 `prd/<需求>/PRD.md`。
- 不把 PRD 写进插件包，仍写当前项目工作区，避免污染插件本体。
- 如果两份 PRD 不一致，先派 `fin-compile` 重新导出，再复挑。
