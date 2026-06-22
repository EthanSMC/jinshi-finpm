# 上手 · 跑一遍金石

> 照着做就能走完一个需求。配套样例：`work/_sample_债券估值核算/`。
> 原则贯穿全程：人做决策、证据可追溯、实质大于形式。

## 谁写什么（单写者，先记住这张表）
| 文件 | 谁写 | 形态 |
|---|---|---|
| `knowledge/`（共享底座 + 每需求） | ① fin-research | subagent |
| `intent.md` | ② fin-design | skill（主线程，跟你交互） |
| `design.md` | ② fin-design | skill |
| `decisions.md` | ② fin-design（记你拍板的） | skill |
| `PRD.md` | ④ fin-compile | subagent |

挑刺 ③ **只读、不写**——它提问，你拍板，fin-design 落笔。

---

## 步骤

### 0. 建目录
`work/<需求名>/`。

### 1. ① 信息收集 → `knowledge/`
派 `fin-research`（subagent）：按 `templates/source-list.md` 的信源，收真实可靠材料，写成带 **F-ID** 的索引（`F-ID｜结论｜源｜源类型｜asOf｜现行性｜可达性`）。通用监管/准则进共享底座 `jinshi/knowledge/`，需求特有的进 `work/<需求>/knowledge/`。
> 它抓不到的（内部持仓/科目/接口时点）会列成清单，**你来补**——不许臆造。

### 2. ② 定意图 → `intent.md`
调起 `fin-design`（skill），先和它一起定 `intent.md`：一句话需求、要解决的问题、目标、**范围与明确不做**、关键约束。这是设计的靶子。意图没立清不往下走。

### 3. ② 设计 → `design.md`（建设性 brainstorming，参考 superpowers）
出设计前先 brainstorm：**一次一个澄清问题**（多选优先）→ 重大选择**提 2–3 方案 + 领头推荐**让你选/改/否 → **分节呈现、逐节批准** → 收敛后落 design.md（原型 ASCII、流程 mermaid）。
- 大需求先判要不要**拆模块**；再小的需求也走、只是**缩短不跳过**。
- 你拍的记进 `decisions.md`（来源 `用户主动选`/`认可推荐`/`改推荐为X`）。口径挂 `〔F-xx〕`。
- 这是**建设性**搭设计；对抗性挑刺在 ③（别在这步自己跟自己对抗）。

### 4. ③ 挑刺（循环 2–3 轮）
派 `fin-challenger`（subagent，**只给 work 目录路径，别传对话**）。它读 `intent/design/decisions/knowledge`，从"是否跑题 + 开发/测试/业务多角色 + 可追溯"挑，返回**提问清单**。
- 挑刺返回的问题**按严重度、每条带 strawman**；fin-design **一次一个 grill** 给你（不一股脑甩）→ 你逐条拍板 → 记进 `decisions.md`（来源 `挑刺逼出→用户拍板`，挂 `〔F-xx〕`）→ 更新 `design.md`。
- 回到第 4 步再挑一轮。

### 5. 判收敛 → 进成文
满足：无"高"未决 + `decisions.md` 无"待确认/默认采纳AI(待确认)" + 连续 1–2 轮没新缺失 + 你认可。

### 6. ④ 成文 → `PRD.md`
派 `fin-compile`（subagent）。前置门：decisions 还有未确认就拒绝。它汇总 design + decisions 成 **PRD.md 草稿**（按功能模块组织、每段挂 `〔D-xx〕`）。
- **强制复挑闸**：成文后**必派 `fin-challenger`（复挑模式）审 PRD**——查夹带（没决策背书的内容）、断链、DoD 够不够。有"高"→ 退回补、重走。（实跑证明 ④ 会夹带，光自检会漏。）
- 你再按 `templates/prd-acceptance-checklist.md`（DoD）**逐段 check**。**复挑 + 人 check 双过**才定稿。
- 交下游技术设计 / 高保真设计。

### 7. facts 保鲜（随时）
监管/数据变了，再派 `fin-research` 复核：更新 fact、bump asOf、失效置标，并 `grep〔F-xx〕→〔D-xx〕` 出**受影响清单**（哪些决策/PRD 段要重看）。

---

## 追溯（任何时候）
PRD 某段 `〔D-07〕` → `grep D-07 decisions.md` → 其 `〔F-012〕` → `grep F-012 knowledge` → 源 + asOf。引用即索引。

## 全流程人做决策的三处
② 开头的 intent ｜ ② 设计中的重大选择 ｜ ③ 循环里答挑刺。①④ 不产生决策。
