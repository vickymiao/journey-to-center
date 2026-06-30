---
type: audio-bible
status: draft
owner: human
updated: 2026-06-26
---

# 音频圣经 · Audio Bible

> 同样是**提示词种子源**。生成音乐/音效前取对应 `seed:`。
> 在本游戏里,声音比画面承担更多叙事 —— 大部分时间画面是暗的,耳朵在带路。

## 风格一句话

幽深、空旷、矿物般的回响。极简的音乐,丰富的环境声。安静是默认状态,声音是事件。

## 不可违反的规则

1. **静默是基线**:没有持续配乐铺底。长时间只有环境声(滴水、远处轰鸣、自己的脚步与呼吸)。
2. **音乐只在奇观时进入**:抵达安息台 / 奇观展开时,一段克制的旋律升起,然后再次退回静默。
3. **空间感**:一切带洞穴混响。声音的远近 = 空间的大小,服务"崇高感"。
4. **光有声音**:灯的状态用声音表达 —— 燃烧的微响,灯油将尽时火苗的颤抖与变调(给玩家无 UI 的预警)。

## 音乐提示词种子

```yaml
ambient_music_seed: >
  minimal dark ambient, deep cavernous reverb, sparse low drone, subtle mineral
  resonance, no percussion, vast empty underground space, lonely and awe-inspiring,
  slow evolving texture, cinematic, 80-100 bpm or rhythmless

wonder_cue_seed: >
  {ambient_music_seed}, but a single fragile beautiful melody emerges (solo cello
  or glass harmonica), brief moment of awe and release, swelling then receding

tension_cue_seed: >
  dark ambient, rising low-frequency unease, heartbeat-like pulse, dwindling light,
  no melody, claustrophobic, breath
```

## 音效种子与清单

| 音效 | 用途 | seed 关键词 | 状态 |
|---|---|---|---|
| footstep_rock | 脚步(随地表变化) | dry footstep on stone, cave reverb | 待生成 |
| lantern_burn_loop | 灯持续燃烧底噪 | soft warm flame loop, intimate | 待生成 |
| lantern_low_warning | 灯油将尽预警 | flickering dying flame, anxious sputter | 待生成 |
| refuel | 补充灯油 | warm whoosh, flame reignites bright | 待生成 |
| mark_discover | 发现 Saknussemm 记号 | soft resonant chime, discovery, hopeful | 待生成 |
| wonder_reveal | 奇观展开 | low swelling awe drone + sparkle | 待生成 |
| water_drip | 环境滴水 | single echoing water drip in vast cave | 待生成 |

## 工具

- 音乐:Ludo.ai / Sprixen(选曲风+情绪+BPM)。
- 音效:免费库优先(Kenney、OpenGameArt)+ AI 补缺。
- 生成后登记到上表,并标注授权。
