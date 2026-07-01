# 金石 Plugin 测试目录

这个目录用于隔离测试 Claude 调用 `jinshi` plugin。

详细测试步骤见 [`TEST_MANUAL.md`](TEST_MANUAL.md)。

## 推荐用法

1. 在 Claude 里把当前工作目录切到本目录：

   `/Users/ethancc/Documents/加油打工人！/Chapter 3 Guozhi/Projects/PM/gz_pm/jinshi/plugin-test`

2. 启用或挂载上级仓库的 plugin：

   `/Users/ethancc/Documents/加油打工人！/Chapter 3 Guozhi/Projects/PM/gz_pm/jinshi`

3. 测试时从 `/jinshi` 开始，并要求 Claude 只读写本目录：

   `/jinshi 请只在当前目录 plugin-test 内运行金石流程，不要改上级仓库文件。`

   正常应看到 `[fin-runner] 派发：fin-research`、`[fin-runner] 派发：fin-design` 等 named-agent 边界。

## 目录约定

```text
plugin-test/
├── .jinshi/
│   ├── knowledge/   # 测试用共享事实索引
│   └── work/        # 测试需求目录，每个需求一个子目录
└── prd/
    └── <需求名>/PRD.md  # PM 可见 PRD 交付件
```

测试新需求时，在 `.jinshi/work/<需求名>/` 下生成：

```text
business-intake.md
intent.md
design.md
decisions.md
PRD.md
knowledge/index.md
```

其中 `business-intake.md` 只在有内部业务知识缺口时需要；`fin-runner` 会判断是否阻断进入设计。

最终 PRD 不只藏在 `.jinshi/work/<需求名>/PRD.md`；还应同步导出到 `prd/<需求名>/PRD.md`，方便直接打开和发给下游。

## 注意

- 这里是测试沙盒，不存放 plugin 本体。
- plugin 本体仍在上级 `jinshi/` 仓库中。
- 如果要验证不会污染正式样例，检查 `plugin-test/.jinshi/work/` 和 `plugin-test/prd/` 即可。
