# 金石 · FinPM

> 金，金融；石，证据。言之有据，金石为证。

决策驱动的金融 PRD 形成系统，打包为 Claude Code Plugin。**面向给银行 / 保险 / 券商 / 资管做系统的产品经理**（企业级金融系统，非 C 端互联网金融），覆盖**核算 / 簿记、定价、风控**等模块。

**核心命题**：PRD 不是"写"出来的，是"问"出来的。AI 管理文档的形成过程——收集可靠证据、和人一起做设计、对设计反复挑刺逼出缺失、最后汇总成文——**设计与决策由人主导，证据可追溯、分级可信，不臆造**。

**用户体验原则**：产品经理只需要提供材料、确认范围、回答关键拍板问题、审 PRD。`knowledge/index.md`、`intent.md`、`decisions.md`、Fact ID、D-xx 是后台机制，用来让 agent 不胡编、不断链；默认不把这些当成用户要维护的交付物。

完整设计见上级目录 `../finpmresearchplan.md`；**照着跑见 [`RUNBOOK.md`](RUNBOOK.md)**；演进笔记见 `design/`。Claude Code 里推荐从 `/jinshi` 入口启动，它会显示 `[fin-runner] 派发/返回`，并强制走 named subagent。

---

## 入口 + 四个环节

所有需求默认先走 `/jinshi` 或 `fin-runner`：它只判断阶段、检查门禁、派发正确 named agent，不直接写设计或 PRD。这样避免用户或 AI 跳过①信息源、②意图、③挑刺、④复挑。

```
/jinshi 或 fin-runner（主线程）
   │ 识别阶段 + 检查门禁 + 可见派发
   ▼
① 信息收集 ───→ ② 产品设计 ⇄ ③ 挑刺 ───→ ④ 文档编写 ───→ PRD
  fin-research    fin-design   fin-challenger   fin-compile      供下游技术/高保真设计
  named agent     named agent  named agent       named agent
  可靠信息源+索引   design.md     多角色文档审查    汇总成文
  +业务知识门       (ASCII+mermaid) →决策记录        (复挑闸+人check+DoD)
                         └────循环 2–3────┘
```

| 环节 | agent | 形态 | 干什么 | 产物 |
|---|---|---|---|---|
| 入口 | `fin-runner` | **skill（主线程调度）** | 识别当前阶段、检查门禁、派发到 ①②③④；阻止跳步 | 阶段判断 + 下一步 |
| ① 信息收集 | `fin-research` | 隔离 subagent | 收集真实可靠材料，建索引，维护一个可追溯、分级可信的信息源；业务知识来自公开监管/同业资料 + 机构内部制度/流程/接口 + 用户访谈补充 | `.jinshi/knowledge/` + `.jinshi/work/<需求>/knowledge/` + `business-intake.md` |
| ② 产品设计 | `fin-design` | 隔离 subagent | 基于主线程确认的范围和用户拍板，产出产品设计 + 交互设计（实质>形式） | `intent.md` + `design.md`（ASCII 原型 + mermaid 流程） + `decisions.md` |
| ③ 挑刺 | `fin-challenger` | 受限工具 subagent | **主审 `design.md`**，带多领域背景从开发/测试/业务多角色审查设计缺失、提问；`decisions.md` 只作已决对照和追溯检查 | 提问清单 → 用户拍板 → `decisions.md` → 更新 `design.md` |
| ④ 文档编写 | `fin-compile` | 隔离 subagent | 设计打磨够了，汇总设计 + 决策记录成文 | `.jinshi/work/<需求>/PRD.md` 后台工作副本 + `prd/<需求>/PRD.md` 可见交付件 |

> Claude Code 版本按"运行边界"分：`fin-runner` 留在主线程做调度和用户确认；①②③④ 都是 named subagent。②仍然和你 brainstorm，但主线程只负责问、确认和派发，真正落 `intent.md/design.md/decisions.md` 的是 `fin-design` agent。`skills/fin-design-protocol/SKILL.md` 只是②的设计协议参考，不再代表主线程直接写设计。

**②↔③ 是系统心脏**：`design.md` → 挑刺主审设计文档、逼出缺失 → 用户拍板 → 记 `decisions.md` → 回写 `design.md`，循环 2–3 轮收敛，再进 ④。

从用户视角，这一段不是"维护中间文档"，而是：

1. AI 说清它理解的资料和范围。
2. AI 给出设计草案和推荐方案，并在 ② 就定下 ASCII 原型、页面要素、用户旅程、可操作项和按钮。
3. AI 挑出最需要拍板的问题，每次只问一个。
4. 用户选、改或否。
5. AI 自动把拍板落到账里并更新设计。

## 薄而有效

金石不新增第五环节。`fin-runner` 是入口，`business-intake.md` 是 ①→② 门禁材料，④ 后复挑是 ③ 的复用模式，都不是新环节。

**有效**不是把 PRD 写成技术详设，而是让读者沿着一条清楚链路走完：目标/范围 → 业务规则/口径 → 数据来源与时点 → 状态/异常归宿 → 验收与追溯。数据与接口只写到**产品级契约**：业务对象、关键口径、责任系统、时点、失败处理、验收口径；表结构、字段类型、API URL、错误码、存储方案留给技术详设，除非它们本身就是业务/监管决策。

## 为什么挑刺是受限工具的 subagent
角色隔离不靠"自觉"，靠"够不着"。挑刺 agent 只有 Read、跑在全新上下文，读不到设计阶段的对话——它主要审**写下来的 design.md**，设计者想清楚但没写的，对它就是缺失，正好逼出来。`decisions.md` 不是主审对象，只用来避免重复问已决项、检查设计是否真的落实了已决项。

## 怎么用（PM 视角）
0. **上传/提供资料**：旧 PRD、会议纪要、截图、流程说明、接口/字段说明、制度摘录都可以；也可以声明"本次不联网，只用我给的资料"。
1. **资料理解**：AI 先告诉你它理解的目标、角色、流程、规则、数据和异常，并列出冲突/缺口。
2. **范围确认**：AI 用业务语言确认这次做什么、不做什么、成功标准是什么。
3. **设计草案**：AI 给出产品设计和交互草案，重大选择给 2–3 个方案和推荐；每个核心功能要说明承载什么、有哪些页面、用户如何走、能点哪些按钮，并用 ASCII 定下页面骨架。
4. **挑刺拍板**：AI 从开发/测试/业务/合规视角挑设计文档，每次只抛一个关键问题，你选、改或否。
5. **PRD 草稿**：AI 按公司"业务规格说明书"模板成文；正文面向读者，追溯信息放附录/后台验收。你从 `prd/<需求>/PRD.md` 打开，不需要去隐藏的 `.jinshi` 目录找。
6. **复挑 + 人 check**：AI 复审 PRD 是否夹带、断链、过度技术化；你逐段确认后才算可交下游。

## 怎么用（实现视角）
0. **入口 fin-runner**：在项目工作区运行，让它判断阶段、检查门禁、告诉下一步派发谁。
1. 后台运行产物写入当前项目 `.jinshi/work/<需求>/`，不要写进插件安装目录；PM 可见 PRD 同步导出到当前项目 `prd/<需求>/PRD.md`。
2. **① fin-research**：建 `.jinshi/knowledge/` 共享底座 + `.jinshi/work/<需求>/knowledge/` 本需求索引；公开材料自动抓，机构内部业务口径/流程/接口由用户或业务专家人工补，缺口进入 `business-intake.md` 或列成“待业务补充清单”。
3. **② fin-design**：主线程先和用户确认范围、方案和拍板，再派 `fin-design` named agent 维护 `intent.md/design.md/decisions.md`。前台必须能看到 `[fin-runner] 派发：fin-design`。
4. **③ fin-challenger**（子代理，只读当前项目 `.jinshi/` 的相关文件 + 插件模板）：主审 `design.md`，辅读 `intent.md/decisions.md/knowledge/` → 提问 → 回填 `decisions.md`。回 ② 更新设计，循环。
5. 用户和 AI 都觉得够了（产品级链路已清楚，足够技术设计/测试接手，但不越界写底层 schema/API）→ **④ fin-compile**：汇总成 `.jinshi/work/<需求>/PRD.md` 后台工作副本，并同步导出 `prd/<需求>/PRD.md` 可见草稿 → **强制复挑闸**（必派 fin-challenger 审夹带/断链/DoD）→ 人逐段 check。复挑 + 人 check 双过才可交下游。

## 插件包结构
```
jinshi/
├── .claude-plugin/plugin.json
├── commands/
│   └── jinshi.md                   推荐入口：可见 named-agent handoff
├── skills/
│   ├── fin-runner/SKILL.md         入口：阶段判断 + 门禁 + 派发
│   └── fin-design-protocol/SKILL.md ② 设计协议参考（运行时由 agent 执行）
├── agents/                         named subagent（只靠文件传递）
│   ├── fin-research.md             ① 信息收集
│   ├── fin-design.md               ② 产品设计
│   ├── fin-challenger.md           ③ 挑刺（只读）
│   └── fin-compile.md              ④ 文档编写
├── templates/
│   ├── intent.md                   需求意图模板（②开头定，设计靶子 + 收敛边界）
│   ├── business-intake.md          业务知识补充模板（①→② 门禁）
│   ├── source-list.md              信源清单 + 可达性分级（①用）
│   ├── decision-record.md          决策记录模板（③产物）
│   ├── decision-checklist.md       决策域参考（③挑刺的防漏背景，非主轴）
│   ├── challenge-rubric.md         多维度挑刺背景
│   ├── prd-template.md             PRD 模板（④用，可读规格）
│   └── prd-acceptance-checklist.md PRD 验收清单 DoD（④交付门）
├── design/                         设计演进笔记
└── examples/                       样例与 dry-run 产物（只读参考，不是运行目录）
```

## 项目运行目录

后台运行产物写在**当前项目工作区**的 `.jinshi/`，不是插件包里；最终 PRD 另有一份可见导出：

```text
.jinshi/
├── knowledge/                      项目级共享信息源底座，Fact ID 用 G-Fxxx
│   └── index.md
└── work/
    └── <需求>/
        ├── knowledge/index.md      本需求信息源，Fact ID 用 L-Fxxx
        ├── business-intake.md      业务知识补充与缺口
        ├── intent.md
        ├── design.md
        ├── decisions.md
        └── PRD.md
prd/
└── <需求>/
    └── PRD.md                      PM 可见交付件，供审阅/发送下游
```

> 信息源分两层：`.jinshi/knowledge/` 项目级共享底座（监管/准则/同业，长期维护，Fact ID 用 `G-Fxxx`）+ `.jinshi/work/<需求>/knowledge/` 该需求特有取证并回引底座（Fact ID 用 `L-Fxxx`）。禁止裸 `F-xxx`，避免跨需求撞号。

## 不在当前范围
研究员的自动抓取（一期信息源可半人工）、失效检测、原型走查——见 `../finpmresearchplan.md` 路线图。
