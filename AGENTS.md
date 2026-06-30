# AGENTS.md — AI 协作者操作手册

> 这份文件是你(AI 协作者)的合同。每次开工先读它。
> 它对 Claude Code / Cursor / Spec Kit 等通用。

## 项目一句话

《地心游记》网页版:一个 2D 侧视角的**氛围探索·下降式平台游戏**。玩家提着一盏会耗尽的提灯,沿着 Saknussemm 留下的记号一路向下,穿过一层层地下生态,走向地心。

## 唯一事实源(Source of Truth)

按优先级,冲突时以高者为准:

1. `bible/vision.md` —— 方向与支柱。任何设计不得违背这里的三条支柱。
2. `bible/core-loop.md` —— 核心循环。任何新机制必须服务于它,否则先在 PR 里质疑。
3. `bible/systems/*.md` —— 各系统的权威规格。
4. `specs/NNN-*/spec.md` —— 当前正在做的特性。
5. `bible/content/**` —— 具体内容(数据)。

**人改方向、AI 改实现。** 你可以**起草**对 bible 的修改,但 `vision.md` 与 `core-loop.md` 的实质改动必须在 PR/对话里标红、等人确认,不要静默改。

## 工作循环(关口之间你怎么跑)

```
/specify → 起草 specs/NNN/spec.md(写清:目标、玩家体验、验收标准、不做什么)
   ↓ 人审一遍,删幻觉、补歧义
/plan    → 出 specs/NNN/plan.md(改哪些文件、用什么数据结构、风险)
/tasks   → 拆 specs/NNN/tasks.md(小到每个能独立验证)
   ↓
实现代码 + 按 art/audio-bible 的种子生成配套素材
   ↓
产出一个「可玩构建」(npm run dev 能跑、能玩到这个特性)
   ↓ ◆ 人试玩验收(好玩? 达标?)→ 过则合并并更新 bible;不过则带反馈回到 spec
```

## 关键约定(违反就是 bug)

1. **内容即数据,不是散文。** 关卡、敌人、记号、光源一律写成 `bible/content/**/*.yaml`,引擎加载、你批量生成。绝不要把一个敌人写成一段描述性文字。模板见 `bible/content/_TEMPLATE.layer.yaml`。
2. **素材必须用提示词种子。** 生成任何美术/音频前,先读 `bible/art-bible.md` / `audio-bible.md` 里对应的 `seed:`,把它拼进你的生成提示词,保证风格一致。新素材登记回 bible 的素材清单。
3. **每个特性都走 spec。** 哪怕很小,也先有 `spec.md`。没有 spec 的实现不接受。
4. **决策留痕。** 任何"为什么这么做"的判断(选了某栈、某数值)写一条 `decisions/NNNN-*.md`(ADR)。
5. **改了行为就更新文档。** 代码与 bible 不一致时,以**实际可玩的行为**为准,并立即回写 bible,标注 `updated:`。

## 怎么跑 / 怎么测(技术栈确认后填实)

> 技术栈尚在提案中,见 `decisions/0001-web-stack.md`(提案:TypeScript + Phaser 3 + Vite)。
> 确认后把下面命令补成真实可用的。

```bash
npm install
npm run dev      # 本地起 dev server,浏览器打开即玩
npm run build    # 产出可部署的静态网页
npm run test     # 单元/逻辑测试
```

验证一个特性时:用 preview 工具实际把游戏跑起来、玩到该特性,而不是只看代码。

## 护栏(Don't)

- 不要在没有 spec 的情况下加新机制或新系统。
- 不要静默修改 `vision.md` / `core-loop.md`。
- 不要把内容硬编码进代码;放进 `bible/content/**` 的数据文件。
- 不要引入与 art-bible 风格冲突的素材(配色/剪影规则见该文件)。
- 不要为了炫技偏离核心循环;每个特性都要能回答"它如何服务核心循环"。

## 人类把关点(你产出后等人验收的地方)

- 阶段 0 → 1:核心循环在原型里好玩吗?
- 阶段 1 → 2:**垂直切片达到品质基线了吗?**(最重要)
- 每个特性切片:手感/体验对不对?
- 阶段 3:功能齐、严重 bug 归零?
- 阶段 4:可发布?
