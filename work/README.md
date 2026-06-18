# work/

每个需求一个子目录。四个环节的 agent 都在这里读写；挑刺 agent 只读此处。

```
work/<需求名>/
├── knowledge/          ① 信息收集产物：带 F-ID 的可靠 fact + index.md 索引
│   └── index.md
├── intent.md           ② 开头与用户定的需求意图（设计靶子，从 templates/intent.md 起）
├── design.md           ② 产品设计产物（ASCII 原型 + mermaid 流程）
├── decisions.md        ③ 挑刺循环产物：决策记录（从 templates/decision-record.md 起）
└── PRD.md              ④ 文档编写产物
```

`_sample_债券估值核算/` 是一个最小样例（含 `knowledge/index.md`），可用来空跑、验证挑刺隔离是否生效。
