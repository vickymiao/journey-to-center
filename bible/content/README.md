# 内容即数据(Content as Data)

这是本框架最"AI-dev-first"的约定:**所有内容写成结构化数据,不是散文。**

- 一个敌人是一段 `stats:`,不是"一只凶猛的地下蝾螈"。
- 一个关卡层是一个 `.yaml`,引擎能直接加载,AI 能批量生成、人能 diff 审阅。

## 为什么

| 散文写法 ❌ | 数据写法 ✅ |
|---|---|
| 只有人能读,机器要重新理解 | 引擎直接 load,AI 直接 emit |
| 改一个数值要重写一段话 | 改一个字段 |
| 无法校验 | 可 schema 校验、可测试 |
| AI"铺量"会跑偏 | AI 照模板填,风格受控 |

## 怎么用

1. 新层 → 复制 `_TEMPLATE.layer.yaml` → `layers/NN-名字.yaml`。
2. 填字段;每个 `room` 是核心循环里的一个"室"(见 `core-loop.md`)。
3. 引用素材时用 `art-bible.md` 里登记的资源名。
4. AI 生成新层时:读 `core-loop.md` + 本模板,产出符合 schema 的 yaml,**不要**自由发挥结构。

## 目录

- `_TEMPLATE.layer.yaml` —— 层模板(权威 schema)
- `layers/01-crystal-descent.yaml` —— 垂直切片用的层(已填,见 `specs/001-vertical-slice`)
