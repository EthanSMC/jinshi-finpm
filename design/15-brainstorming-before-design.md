# 设计笔记 15 · brainstorming 在"出设计之前"（参考 superpowers）

> 用户纠偏：**brainstorming 是建设性的、在出设计之前（②前段）；Grill Me 是对抗性的、在挑刺（③）。** 上次融 Grill Me 时我把 grill 错塞进了②做决策，本轮归位。

## 两段不要混
| | ② 出设计之前 | ③ 挑刺 |
|---|---|---|
| 性质 | **建设性**：和用户一起搭出设计 | **对抗性**：攻击写下来的设计 |
| 参考 | superpowers brainstorming | Grill Me |
| 做法 | 一次一个澄清问题 → 提 2–3 方案 + 领头推荐 → 分节呈现逐节批准 | **主审 `design.md`**：一次一个尖锐质疑 + strawman 让人驳 + 顺矛盾深钻；`decisions.md` 只作辅助对照 |
| 谁做 | fin-design（主线程，和用户来回） | fin-challenger（隔离 subagent）→ 主线程把提问一次一个端给用户 |

两者都"一次一个"，但一个是"帮你想清楚要做什么"，一个是"攻击你做出来的东西"。塞混了，②就变成自己跟自己对抗（没意义），③就变成替用户搭设计（丢了对抗纯粹）。

## 从 superpowers brainstorming 融进②的三点
1. **建设性问法**：一次一个澄清问题（多选优先）→ 提 2–3 方案 + 领头推荐 → **分节呈现、逐节批准**（不憋一大版最后才给，分歧早暴露）。
2. **大需求先拆**：若需求是多个独立模块（核算+定价+风控），先提议拆成子需求各走一遍——金融系统常多模块，一份 PRD 装不下。
3. **缩短而非跳过**：再小的需求也走全套，只把澄清/设计缩到几句。解了"全套对小需求过重"的张力——不开绕过闸门的快速通道，而是缩。

## 落点
- `fin-design`：第一步"定意图 + 大需求先拆"；新"出设计之前：brainstorming"段（superpowers 式）；"写 design.md"段；明确"②建设性 / ③对抗性"分工；来源枚举改 `认可推荐`/`改推荐为X`。
- `fin-challenger` / `challenge-rubric`：保留 Grill Me 的 strawman + 严重度排序（属③），且明确③主要挑刺 `design.md`，不是主要挑 `decisions.md`。
- `RUNBOOK` ②步改建设性 brainstorming；③步保留 grill。
- design/14 加归位说明。
