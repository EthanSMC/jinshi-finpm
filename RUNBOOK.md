# 上手 · 跑一遍金石

> 照着做就能走完一个需求。配套样例：`examples/work/_sample_债券估值核算/`。
> 原则贯穿全程：人做决策、证据可追溯、实质大于形式。
> 薄而有效：只保留四环节；PRD 说清产品级链路，不替技术写表结构/API 细节。

## PM 只需要做什么

产品经理用户不需要维护中间文件。正常体验是：

1. 提供原始资料或说明本次只用哪些资料。
2. 确认 AI 对资料、目标、范围、不做项的理解。
3. 对关键设计问题拍板：选、改或否。
4. 审 PRD 草稿。

`knowledge/index.md`、`intent.md`、`decisions.md`、Fact ID、D-xx 都是后台台账，用来保证不胡编、可追溯、可复挑。除非在测试插件或排错，不要把它们作为 PM 的操作任务。

Claude Code 里推荐从 `/jinshi` 开始。你应该能看到类似 `[fin-runner] 派发：fin-research`、`[fin-research] 返回：...` 的边界；如果主线程直接把四个环节都自己写完，就不是本插件的目标运行形态。

## 谁写什么（后台单写者）
| 文件 | 谁写 | 形态 |
|---|---|---|
| 阶段判断/门禁 | 入口 `fin-runner` | skill（主线程） |
| `.jinshi/knowledge/` + `.jinshi/work/<需求>/knowledge/` | ① fin-research | subagent |
| `business-intake.md` | ① fin-research 起草缺口；用户/业务专家补；fin-runner 卡门 | 文件 |
| `intent.md` | ② fin-design | named subagent |
| `design.md` | ② fin-design | named subagent |
| `decisions.md` | ② fin-design（记你拍板的） | named subagent |
| `.jinshi/work/<需求>/PRD.md` | ④ fin-compile | subagent 后台工作副本 |
| `prd/<需求>/PRD.md` | ④ fin-compile | subagent 可见交付件 |

挑刺 ③ **只读、不写**——它提问，你拍板，主线程再派 `fin-design` 落笔。

---

## 步骤

### 0. 入口：先跑 `/jinshi` 或 `fin-runner`
给 `/jinshi` 或 `fin-runner` 一个需求名或 `.jinshi/work/<需求>/` 路径。它先判断当前阶段、检查门禁、给出下一步。不要直接跳到 ②/③/④。

运行时要有可见派发：

```text
[fin-runner] 当前进度：资料待整理
[fin-runner] 派发：fin-research，任务：整理 raw 资料并产出业务化资料理解
```

若目录不存在，在**当前项目工作区**建 `.jinshi/work/<需求名>/`。不要写进插件安装目录。

### 1. ① 资料理解 → 后台事实索引
派 `fin-research`（subagent）：按插件包里的 `templates/source-list.md` 信源，收真实可靠材料，写成带 **Fact ID** 的索引（`Fact ID｜结论｜源｜源类型｜asOf｜现行性｜可达性`）。通用监管/准则进当前项目 `.jinshi/knowledge/`，用 `G-Fxxx`；需求特有的进 `.jinshi/work/<需求>/knowledge/`，用 `L-Fxxx`。禁止裸 `F-xxx`，避免跨目录撞号。
> 业务知识分三类进来：公开可核的监管/同业/行业资料由 ① 抓；机构内部流程、岗位分工、审批链、接口时点、主数据、限额政策等由你/业务专家/内部文档补；仍抓不到的列成**待业务补充清单**。不许臆造。
> 若业务知识会影响设计（流程、岗位、审批链、主数据、接口、限额、例外场景），`fin-runner` 会要求补 `business-intake.md`，或让你显式接受“本期按假设推进”。未确认且未接受假设，不进 ②。
> 对 PM 的返回不是 Fact 表，而是"我理解了什么、哪里冲突、哪里需要你确认、是否可以进入范围确认"。

### 2. ② 范围确认 → 后台 `intent.md`
主线程先用业务语言确认：一句话需求、要解决的问题、目标、**范围与明确不做**、关键约束。用户确认后，派 `fin-design` named subagent 写成 `intent.md`，但不要让 PM 填模板。意图没立清不往下走。

### 3. ② 设计 → `design.md`（建设性 brainstorming，参考 superpowers）
出设计前先 brainstorm：**一次一个澄清问题**（多选优先）→ 重大选择**提 2–3 方案 + 领头推荐**让你选/改/否 → **先定功能承载与 ASCII** → **分节呈现、逐节批准** → 收敛后派 `fin-design` named subagent 落 design.md（原型 ASCII、流程 mermaid）。
- 大需求先判要不要**拆模块**；再小的需求也走、只是**缩短不跳过**。
- ASCII 必须在 ② 定下来，不留到 ④ 补。每个核心功能都要说清：承载什么业务任务、完成什么结果、有哪些页面/组件、用户旅程怎么走、用户可做哪些操作、有哪些按钮/入口/提示/反馈。
- 设计不能只停在粗模块，也不能只堆字段/规则细节；中间必须有"每个功能具体承载什么、页面如何完成它"这一层。
- 你拍的后台由 `fin-design` 记进 `decisions.md`（来源 `用户主动选`/`认可推荐`/`改推荐为X`）。对 PM 只说"已记录这个拍板"。
- 这是**建设性**搭设计；对抗性挑刺在 ③（别在这步自己跟自己对抗）。

### 4. ③ 挑刺（循环 2–3 轮）
派 `fin-challenger`（subagent，**只给当前项目 `.jinshi/work/<需求>/`、必要的 `.jinshi/knowledge/` 和插件模板，别传对话**）。它**主审 `design.md`**：读设计文档本身能不能扛住真实评审；同时辅读 `intent.md/decisions.md/knowledge/`，用来查是否跑题、是否重复问已决项、已决项是否真正落回设计、口径能否追溯。返回**针对设计文档的提问清单**。
- 挑刺返回的问题**按严重度、每条带 strawman**；`fin-runner` **一次一个 grill** 给你（不一股脑甩）→ 你逐条拍板 → 再派 `fin-design` 把结论记进 `decisions.md`（来源 `挑刺逼出→用户拍板`，挂 `〔G-Fxxx〕` / `〔L-Fxxx〕`）→ **更新 `design.md`**。
- `decisions.md` 不是挑刺主靶子；它是用户拍板台账和追溯桥。③ 可以挑“design 没落实 decisions / design 与 decisions 矛盾”，但核心仍是把 `design.md` 里没写清、扛不住、下游无法开工的缺失逼出来。
- 回到第 4 步再挑一轮。

### 5. 判收敛 → 进成文
满足：无"高"未决 + `decisions.md` 无"待确认/默认采纳AI(待确认)" + 产品级链路清楚（目标/范围→规则/口径→数据/时点→状态/异常→验收/追溯）+ 连续 1–2 轮没新缺失 + 你认可。

> 注意：产品级链路清楚 ≠ PRD 写成技术详设。字段类型、表结构、API URL、错误码、存储方案等留给下游；除非它们本身是业务/监管约束。

### 6. ④ 成文 → 可见 `prd/<需求>/PRD.md`
派 `fin-compile`（subagent）。前置门：decisions 还有未确认就拒绝。它汇总 design + decisions 成 **PRD.md 草稿**，并同时写两份：
- `.jinshi/work/<需求>/PRD.md`：后台工作副本，用于复挑、追溯、增量更新。
- `prd/<需求>/PRD.md`：PM 可见交付件，用于打开、审阅、发给下游。

正文按公司业务规格说明书格式给读者看；追溯链放附录/后台验收，不把 D-xx/Fact 变成正文负担。不要让 PM 去隐藏的 `.jinshi` 目录找最终 PRD。
- **强制复挑闸**：成文后**必派 `fin-challenger`（复挑模式）审 PRD**——查夹带（没决策背书的内容）、断链、DoD 够不够。有"高"→ 退回补、重走。（实跑证明 ④ 会夹带，光自检会漏。）
- 你再按 `templates/prd-acceptance-checklist.md`（DoD）**逐段 check**。**复挑 + 人 check 双过**才定稿。
- 交下游技术设计 / 高保真设计 / 测试设计。

### 7. facts 保鲜（随时）
监管/数据变了，再派 `fin-research` 复核：更新 fact、bump asOf、失效置标，并沿 `〔G-Fxxx〕/〔L-Fxxx〕→D-xx→PRD 附录 A / 内部追溯表` 出**受影响清单**（哪些决策/PRD 章节要重看）。

---

## 追溯（任何时候）
PRD 章节 → 附录 A / 内部追溯表找到 `D-07` → `grep D-07 .jinshi/work/<需求>/decisions.md` → 其 `〔G-F012〕` / `〔L-F012〕` → `grep G-F012 .jinshi/knowledge` 或 `grep L-F012 .jinshi/work/<需求>/knowledge` → 源 + asOf。正文不必显示内部编号，但后台必须追得上。

## 全流程人做决策的三处
② 开头的 intent ｜ ② 设计中的重大选择 ｜ ③ 循环里答挑刺。①④ 不产生决策。
