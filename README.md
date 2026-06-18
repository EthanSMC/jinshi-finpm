# 金石 · FinPM

> 金，金融；石，证据。言之有据，金石为证。

决策驱动的金融 PRD 形成系统，打包为 Claude Code Plugin。**面向给银行 / 保险 / 券商 / 资管做系统的产品经理**（企业级金融系统，非 C 端互联网金融），覆盖**核算 / 簿记、定价、风控**等模块。

**核心命题**：PRD 不是"写"出来的，是"问"出来的。AI 管理文档的形成过程——收集可靠证据、和人一起做设计、对设计反复挑刺逼出缺失、最后汇总成文——**设计与决策由人主导，证据绝对可靠，没有臆造**。

完整设计见上级目录 `../finpmresearchplan.md`；**照着跑见 [`RUNBOOK.md`](RUNBOOK.md)**；演进笔记见 `design/`。

---

## 四个环节（每个环节一个 agent）

```
① 信息收集 ───→ ② 产品设计 ⇄ ③ 挑刺 ───→ ④ 文档编写 ───→ PRD
  fin-research    fin-design   fin-challenger   fin-compile      供下游技术/高保真设计
  可靠信息源+索引   design.md     多角色文档审查    汇总成文
                  (ASCII+mermaid) →决策记录        (复挑闸+人check+DoD)
                       └────循环 2–3────┘
```

| 环节 | agent | 形态 | 干什么 | 产物 |
|---|---|---|---|---|
| ① 信息收集 | `fin-research` | 隔离 subagent | 收集真实可靠材料，建索引，维护一个绝对可靠的信息源 | `knowledge/` + `index.md` |
| ② 产品设计 | `fin-design` | **skill（主线程交互）** | 和用户 brainstorm，产出大概设计 + 交互设计（实质>形式） | `design.md`（ASCII 原型 + mermaid 流程） |
| ③ 挑刺 | `fin-challenger` | 受限工具 subagent | 读全部设计，带多领域背景从开发/测试/业务多角色审查缺失、提问 | 提问清单 → `decisions.md` |
| ④ 文档编写 | `fin-compile` | 隔离 subagent | 设计打磨够了，汇总设计 + 决策记录成文 | `PRD.md` 草稿 |

> 结构按"要不要隔离"分：只有②必须和你实时 brainstorm，做 skill；①③④ 隔离、只靠文件传递，做 subagent，由主线程派出、各自读写文件后返回小结。

**②↔③ 是系统心脏**：设计 → 挑刺逼出缺失 → 用户拍板 → 更新设计，循环 2–3 轮收敛，再进 ④。

## 为什么挑刺是受限工具的 subagent
角色隔离不靠"自觉"，靠"够不着"。挑刺 agent 只有 Read、跑在全新上下文，读不到设计阶段的对话——它只审**写下来的 design.md**，设计者想清楚但没写的，对它就是缺失，正好逼出来。

## 怎么用（手动流程）
1. `work/<需求>/` 建目录。
2. **① fin-research**：建 `knowledge/` 可靠信息源 + 索引。
3. **② fin-design**：先和用户定 `intent.md`（需求靶子），再 brainstorm 出 `design.md`（ASCII 原型 + mermaid 流程，实质>形式）。
4. **③ fin-challenger**（子代理，只读 work 目录）：审查设计 → 提问 → 回填 `decisions.md`。回 ② 更新设计，循环。
5. 用户和 AI 都觉得够了（含技术详设硬前提"域 G 数据模型/接口契约"已定）→ **④ fin-compile**：汇总成 `work/<需求>/PRD.md` 草稿 → **强制复挑闸**（必派 fin-challenger 审夹带/断链/DoD）→ 人逐段 check。复挑 + 人 check 双过才可交下游。

## 目录结构
```
jinshi/
├── .claude-plugin/plugin.json
├── skills/
│   └── fin-design/SKILL.md         ② 产品设计 brainstorming（主线程交互）
├── agents/                         隔离 subagent（只靠文件传递）
│   ├── fin-research.md             ① 信息收集
│   ├── fin-challenger.md           ③ 挑刺（只读）
│   └── fin-compile.md              ④ 文档编写
├── templates/
│   ├── intent.md                   需求意图模板（②开头定，设计靶子 + 收敛边界）
│   ├── source-list.md              信源清单 + 可达性分级（①用）
│   ├── decision-record.md          决策记录模板（③产物）
│   ├── decision-checklist.md       决策域参考（③挑刺的防漏背景，非主轴）
│   ├── challenge-rubric.md         多维度挑刺背景
│   ├── prd-template.md             PRD 模板（④用，可读规格）
│   └── prd-acceptance-checklist.md PRD 验收清单 DoD（④交付门）
├── knowledge/                      ① 共享信息源底座（跨需求复用，fin-research 维护）
│   └── index.md
├── design/                         设计演进笔记
└── work/                           每个需求一个子目录（design.md / decisions.md / PRD.md / knowledge/）
```

> 信息源分两层：`jinshi/knowledge/` 共享底座（监管/准则/同业，长期维护）+ `work/<需求>/knowledge/` 该需求特有取证并回引底座。

## 不在当前范围
研究员的自动抓取（一期信息源可半人工）、失效检测、原型走查——见 `../finpmresearchplan.md` 路线图。
