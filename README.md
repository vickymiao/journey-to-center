# 地心游记 · Journey to the Center of the Earth(网页版)

一个基于儒勒·凡尔纳《地心游记》的氛围探索类网页游戏。
本仓库同时是 **Spec-to-Play** 框架的一个实例 —— 一套「AI 执行、人把关」的游戏开发流程与文档体系。

---

## 这套框架一句话

> 把领先工作室的**里程碑关口**,当成规格驱动开发(SDD)里的**人类审批断点**。
> AI 在关口之间跑完整循环(规格 → 实现 → 生成素材 → 可玩构建),人只在关口上回答:**好不好玩 / 达不达标。**

```
AI 执行轨 ▸  规格 → 实现 → 生成素材 → 可玩构建
            概念 → 垂直切片 → 量产 → 测试稳定 → 上线运营
人把关轨 ◆  好玩? 达标? → 过关才进下一阶段
```

## 仓库地图

| 路径 | 是什么 | 谁维护 |
|---|---|---|
| `bible/` | 活的 GDD(设计圣经),拆成小文件,**唯一事实源** | 人定方向,AI 维护 |
| `bible/vision.md` | 1 页愿景:支柱、核心幻想、什么让它好玩 | 人 |
| `bible/core-loop.md` | 核心循环规格(最重要的一张纸) | 人 |
| `bible/systems/` | 每个机制一个文件 | AI 起草 → 人审 |
| `bible/content/` | 关卡/敌人/道具,写成**数据**不是散文 | AI 生成 |
| `bible/art-bible.md` `audio-bible.md` | 风格 + 给 AI 素材工具的**提示词种子** | 人定调,AI 用 |
| `specs/` | 规格驱动:每个特性一个 `spec → plan → tasks` | AI 起草 → 人审 |
| `decisions/` | ADR 决策日志(为什么选了 X) | 人拍板,AI 记录 |
| `playtest/` | 试玩报告(好玩度的人类判决) | 人 |
| `AGENTS.md` | AI 的操作手册(约定、怎么跑、护栏) | 人 |

## 现在走到哪了

- [x] **阶段 0 概念** — `bible/vision.md` + `bible/core-loop.md` 已成稿(待你验收)
- [x] **阶段 1 垂直切片规格** — `specs/001-vertical-slice/spec.md` 已成稿(待你验收)
- [ ] 选定并确认技术栈 — 见 `decisions/0001-web-stack.md`(提案中)
- [ ] 跑 `/plan` `/tasks` 生成实现计划 → 做出可玩切片 → 试玩验收

## 怎么接上 GitHub Spec Kit(不造轮子)

本仓库的 `specs/` 目录刻意按 Spec Kit 约定组织,装上即用:

```bash
# 1) 安装 Spec Kit(需要 uv / Python)
uvx --from git+https://github.com/github/spec-kit.git specify init --here --ai claude

# 2) 之后在 Claude Code 里直接用三个命令:
#    /specify  起草特性规格   → 落到 specs/NNN-xxx/spec.md
#    /plan     出技术方案     → plan.md
#    /tasks    拆可执行任务   → tasks.md
```

没装 Spec Kit 也能用:`specs/_TEMPLATE/` 里有同结构的手写模板,AI 照着填即可。

## 给 AI 协作者

开工前先读 `AGENTS.md`,它定义了事实源、循环、约定和护栏。
