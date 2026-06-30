---
type: art-bible
status: draft
owner: human
updated: 2026-06-26
---

# 美术圣经 · Art Bible

> 本文件不只是风格描述,更是 **给 AI 素材工具的提示词种子源**。
> 生成任何美术前,先取对应 `seed:`,拼进你的提示词(Scenario / Ludo / Recraft 等),保证一致性。

## 风格一句话

冷色调矿物世界里的一束暖光。剪影优先、氛围优先。介于 *Limbo* 的黑色剪影与 *Gris* 的水彩光晕之间,带 19 世纪铜版画的质感。

## 不可违反的规则(Hard Rules)

1. **剪影必须可读**:前景角色与地形以暗剪影呈现,靠轮廓识别,不靠细节。
2. **光是唯一的暖色**:画面整体冷(蓝/青/紫/黑),只有光源(灯、岩浆、磷光)是暖色(琥珀/橙)。暖光面积 < 15%。
3. **景深三层**:近景剪影(最暗)/ 中景可玩层 / 远景奇观(最亮、最朦胧)。
4. **不用纯黑死黑**:暗部用极深的蓝紫(`#0B1026`)而非 `#000`,保留矿物冷感。
5. **比例衬托渺小**:奇观尺度要大到让角色像一个像素 —— 服务"崇高感"。

## 全局调色板(Master Palette)

| 角色 | 名称 | Hex |
|---|---|---|
| 最深阴影 | abyss | `#0B1026` |
| 主冷调 | basalt-blue | `#1B2A4A` |
| 中景岩 | slate | `#33415C` |
| 冷高光 | mineral-cyan | `#5FB0C9` |
| 暖光源(主) | lantern-amber | `#F2A65A` |
| 暖光源(强) | lava-glow | `#E2683C` |
| 磷光(奇观) | phosphor | `#7CF2C9` |

> 每个生态层可在此基础上偏移一个**点缀色**(见各层数据 `palette:` 字段),但冷暖结构不变。

## 提示词种子(Prompt Seeds)—— 直接拿去拼

```yaml
global_seed: >
  2D side-scrolling game art, dark moody silhouette style, cold mineral cave,
  deep blue-violet shadows (#0B1026, #1B2A4A), single warm amber light source only,
  high contrast rim light, atmospheric depth fog, 19th-century copperplate engraving
  texture, painterly, no text, no UI, cinematic, sense of vast scale

character_seed: >
  {global_seed}, lone explorer holding a glowing lantern, small fragile human
  silhouette, backlit, simple readable outline, no facial detail, period explorer
  coat and pack

prop_seed: >
  {global_seed}, single game prop on transparent background, readable silhouette,
  lit by warm amber lantern from one side

biome_seed_template: >
  {global_seed}, wide cavern environment, {biome_descriptor}, distant glowing
  wonder in the background, layered parallax depth, accent color {accent}
```

## 各生态层种子(填 biome_seed_template)

| 层 | `biome_descriptor` | `accent`(点缀色) |
|---|---|---|
| 火山管道(入口) | basalt tube, cooling lava cracks, descending shaft | lava-glow `#E2683C` |
| 晶洞(切片层) | giant translucent crystals, refracted cyan light, geode walls | mineral-cyan `#5FB0C9` |
| 巨菌森林 | colossal bioluminescent mushrooms, spore haze | phosphor `#7CF2C9` |
| 地下海 | vast black underground sea, distant horizon, faint waves | mineral-cyan `#5FB0C9` |

## 素材清单(AI 生成后登记到这里)

| 资源 | 类型 | 用了哪个 seed | 工具 | 状态 |
|---|---|---|---|---|
| explorer_idle | sprite sheet | character_seed | — | 待生成 |
| lantern_glow | light texture | — | — | 待生成 |
| crystal_cavern_bg | parallax bg | biome(crystal) | — | 待生成 |
| saknussemm_mark | prop | prop_seed | — | 待生成 |

## 路线 B(已选 2026-06-27):画出来的背景

风格升级为**画出来的写实氛围**(非纯剪影)。背景大图用 AI 出图工具生成,角色作为单独贴图叠在上面;游戏里用视差滚动 + 交互元素(洞口/人物/光束)叠在画上。

**开场·火山口 主提示词(英文,直接粘进出图网站):**
```
Cinematic painterly concept art, interior bottom of an Icelandic volcanic crater,
a massive basalt rock wall with three dark cave openings, one dramatic shaft of warm
golden sunlight beaming down from the distant crater mouth high above and striking the
CENTER cave opening, volumetric god rays, floating dust, cold blue-grey volcanic stone,
deep atmospheric shadows, warm amber highlights, misty depth, immense sense of scale,
lonely and awe-inspiring, 19th century Jules Verne mood, Journey to the Center of the
Earth, no people, no text, no UI, wide horizontal side-scroller game background --ar 16:9
```
要点:中间洞口被光打亮(保住"线索"!)、`no people`(人物另出)、宽幅(给视差滚动)。
工具:Leonardo.ai / Scenario / Bing Image Creator 任一。生成 → 挑一张 → 拼进游戏。

## UI 与字体

- UI 极简、近乎隐形。HUD 只有一个**灯油环**(暖色),其余靠画面叙事。
- 字体:衬线、带年代感(配合铜版画基调)。少用文字。
