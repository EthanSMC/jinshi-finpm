# 设计笔记 06 · 四环节模型的质量控制链 + agent 边界（取代 01 的对应部分）

> design/01 的质量链与边界表是按旧模型（主持人/书记员/台账）写的，已过时。这里按四环节模型重写。01 保留作历史。

## 一、质量控制链：每个属性的唯一担保者

最终目的：格式可控、质量可控、供下游技术设计与高保真设计直接用的 PRD。拆成可被某一环节担保的属性：

| 质量属性 | 担保环节 | 机制 | 失守表现 |
|---|---|---|---|
| **证据可靠 / 不臆造**（根） | ① fin-research | 只收可核实真实材料，建索引、可追溯，绝不臆造 | 口径是编的，后面全错 |
| **设计有据** | ② fin-design | 设计口径挂 `knowledge/index`，挂不上标"待①补" | 设计拍脑袋，下游无依据 |
| **完整 / 无遗漏** | ③ fin-challenger + ②↔③循环 | 多角色审查 + 决策清单/七维防漏背景，循环到收敛 | 上线才发现整片没设计 |
| **抗辩性 / 自完备** | ③ 隔离 | 只读写下来的 design.md，读不到 brainstorm | 设计者"心里有没写"的漏洞 |
| **决策真实** | 用户（③提问→拍板） | AI 只问，用户答，记入 `decisions.md` | PRD 是 AI 平均化想象 |
| **表达保真** | ④ fin-compile | 只汇总 design+decisions，逐段挂钩，人 check | AI 夹带未决内容进 PRD |
| **下游可用** | ④ DoD | 技术设计/高保真两消费者自检 | 下游拿到还得回来追问 |
| **可读（含 AI 可读）** | ②④ | ASCII/mermaid、实质>形式、按功能模块组织 | 又长又空、读不懂 |

链条逻辑：① 保证证据真 → ② 据真证据出设计 → ③ 逼出设计的漏并由人拍板补全 → ④ 忠实成文且够下游用。任一环塌，乘积归零。

## 二、Agent 边界契约（输入 / 产出 / 绝不做）

形态：只有 ② 必须与用户实时 brainstorm，做 **skill（主线程）**；①③④ 隔离、只靠文件传递，做 **subagent**，主线程派出、读写文件后返回小结。

| Agent | 形态 | 输入 | 产出 | 绝不做 |
|---|---|---|---|---|
| ① fin-research | 隔离 subagent | source-list、需求 | `knowledge/`（共享底座+每需求）+ index | 臆造材料、下产品结论、做设计 |
| ② fin-design | skill（主线程） | knowledge/index、需求 | `design.md`（ASCII+mermaid） | 替用户定方向、写 PRD 成文、引无源口径不标注 |
| ③ fin-challenger | 受限只读 subagent | design.md、knowledge、防漏背景 | 提问清单 + 缺失小结 | 改设计、替用户答、读 brainstorm 对话、写文件 |
| ④ fin-compile | 隔离 subagent | design.md、decisions.md、knowledge | `PRD.md` 草稿 | 新增未决内容、定稿不经人 check |

> 为什么这么分：隔离对③是命门（读不到 brainstorm 才能逼出"没写下来"的漏）、对①④无害（自主收集/成文）；但对②是妨碍（必须和用户来回）。所以按"要不要隔离"分 skill/subagent，不是按环节数。

## 三、单写者纪律（防 agent 抢文件）

每个产物只有一个写者，避免 pm-skills 那种"复杂度长在调用关系上"：
- `knowledge/` ← 只 fin-research（subagent）写
- `design.md` ← 只 fin-design（主线程 skill）写
- `decisions.md` ← 主线程（fin-design 会话）在用户回答挑刺后写入；**挑刺 subagent 只读、只提议，不写**
- `PRD.md` ← 只 fin-compile（subagent）写草稿；定稿由用户 check 后在主线程确认

> 主线程 = fin-design 这个 skill 跑的地方，也是和用户交互、派出三个 subagent、记录 decisions.md 的地方。三个 subagent 各自读写自己那份文件，互不抢。

## 四、两处边界张力，定解

1. **decisions.md 谁写**：挑刺是只读 subagent，不能写。它**提议**条目（提问+缺失），用户回答后由主流程（fin-design 会话或人）落进 `decisions.md`。挑刺只负责"问对问题"。
2. **②↔③ 何时收敛进④**：由**用户 + AI 共同判断"设计够扎实了"**触发，非机器条件。fin-compile 不在设计还在迭代时抢着成文。

## 五、本轮其它
- 信息源粒度定为**共享底座 `jinshi/knowledge/` + 每需求 `work/<需求>/knowledge/` 回引**（默认，可按场景退回每单独立）。
