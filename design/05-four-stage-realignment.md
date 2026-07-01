# 设计笔记 05 · 对齐到用户的四环节架构（重大纠偏）

> 之前几轮我把"静态决策清单 + 主持人按清单逐项走"当成主轴，跑偏了。用户澄清了真正的架构：四个环节、每个一个 agent，心脏是"设计↔挑刺"循环。本笔记把它定下来。

## 四环节（每环节一个 agent）

1. **① 信息收集 `fin-research`**：收集真实可靠材料，更新维护、建立索引，沉淀一个**可追溯、分级可信的信息源**。命门是真实可核实、绝不臆造、拿不准就显式标注不确定。产物：`knowledge/` + `index.md`。
2. **② 产品设计 `fin-design`（brainstorming）**：和用户头脑风暴，产出**产品大概设计 + 交互设计**，写成 `design.md`——原型图 **ASCII**、流程图 **mermaid**。原则：**实质大于形式、不冗长、信息量高**。
3. **③ 挑刺 `fin-challenger`**：另一个 agent 读取**全部设计**，带开发/测试/业务等多领域知识背景做文档审查，challenge 缺失、**向用户提问**，形成**决策记录** `decisions.md`。受限工具只读、全新上下文（隔离）。**②↔③ 循环 2–3 轮**。
4. **④ 文档编写 `fin-compile`**：用户和 AI 都觉得够完善了，**汇总设计 + 决策记录成 PRD**。可读、供下游技术/高保真/测试设计接手，人逐段 check，过 DoD。

## 我之前错在哪（纠正）
- **主轴错**：以为是"走决策清单"。实际主轴是 **②设计 ↔ ③挑刺** 循环；决策在挑刺/提问里**长出来**，不是照清单填。
- **①太单薄**：以为是二期才做的研究员 + 手工 brief。实际①第一环就立，是**被维护、带索引的可靠信息源**，是整条证据链的根。
- **②被弱化**：以为 AI 不创作设计、只投影。实际②就是 **AI 和用户一起产出设计**（ASCII/mermaid），挑刺再锤它。

## 结构变更
- 删 `skills/fin-decide`（旧"走清单"主持人）。
- 新增 ①② 对应能力（后续 Claude Code 版本演进为 `agents/fin-research.md`、`agents/fin-design.md`，②协议参考放入 `skills/fin-design-protocol/SKILL.md`）。
- `agents/fin-challenger`③ 重写为多角色文档审查 + 提问 → 决策记录。
- `skills/fin-compile`④ 重写为汇总 design + decisions 成文。
- `decision-ledger.md` → `decision-record.md`（决策记录，是③的产物，不是预写主清单）。
- `decision-checklist.md` + `challenge-rubric.md` **降级**为③挑刺的"防漏背景知识"，不再是主轴。
- 样例 `brief.md` → `knowledge/index.md`。

## 仍待用户确认 / 后续
- 决策清单/七维：本轮按"降为③背景"处理，可回退或弃用，待用户最终定。
- ①信息源是每需求一份，还是跨需求共享的底座？（当前按 .jinshi/work/<需求>/knowledge 每单一份起步。）
