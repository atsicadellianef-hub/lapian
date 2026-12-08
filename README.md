# lapian · 拉片 · 复刻改编军师

[English](README_EN.md) · 中文

![License](https://img.shields.io/badge/license-MIT-blue) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-orange) ![Codex](https://img.shields.io/badge/Codex-skill-black)

> **丢一条短剧进去，约 3 分钟拿到导演级拉片表；再把它换皮改编成你自己的剧本和 Seedance 分段提示词。**

一个给 AI 编程助手（Claude Code、Codex 等）用的 Agent Skill。它像导演拉片一样把一条视频拆到每一刀，然后帮你**学走机制、换掉内容**：

| 你说 | 它给你 |
|---|---|
| "拉片这条视频" | 逐镜拉片表：景别、机位、运镜、表演、光影、这一刀的作用 |
| "反推剧本" | 逐句台词还原到时间轴，标说话人、语气、语速 |
| "这条为什么火" | 一句话机制公式 + 秒级节拍表 + 能学走的 5 件事 |
| "改成我的两个角色" | 换皮四步法改编剧本：只留机制，人物、事件、台词全换 |
| "写成 Seedance 2.5 提示词" | 按模型单段上限分段、首尾衔接的导演提示词 |
| "抽成模板" | 以后能套任何题材的爆款模板 |

它来自作者在 Codex 里用了两个多月、拆过五十多条短剧和短视频的一段对话。每一次被纠正的地方（"台词没写全""节奏不对""你没看清月饼里夹的是什么"），都写成了技能里的硬规则。

## 效果

用作者自己的 AI 短剧《为师修的是无情道》第 1 集（2 分 28 秒，竖屏 4K）实测，工具约 3 分钟跑完：

**联系表**：每镜取中间一帧，标好镜号和时间码

![联系表](docs/demo_sheet.jpg)

**剪辑节奏**：58 个镜头，平均镜长 2.56 秒，每分钟 23 刀

![剪辑节奏](docs/demo_rhythm.png)

**响度曲线**：绿底是有人说话的区间，红点是声音突然掉下去的地方（配乐掐断、全场安静）

![响度曲线](docs/demo_loudness.png)

数据只是第一步。技能会让 AI 对照联系表逐镜填完拉片表，再写出导演级分析，最后按你要的模式出稿。

## 安装

```bash
# Claude Code
git clone https://github.com/atsicadellianef-hub/lapian ~/.claude/skills/lapian

# Codex
git clone https://github.com/atsicadellianef-hub/lapian ~/.codex/skills/lapian
```

其他支持 Agent Skills（`SKILL.md`）格式的工具同理。

**依赖**

- [ffmpeg](https://ffmpeg.org/)（含 ffprobe），加入 PATH
- Python 3.9+，`pip install -r requirements.txt`
- 台词转写用 [faster-whisper](https://github.com/SYSTRAN/faster-whisper)，第一次运行自动下载模型；不装也能跑，只是跳过转写

## 怎么用

装好后直接跟 AI 说：

- "拉片这条视频 `D:/videos/xxx.mp4`"
- "复刻这个视频的剧本，改成我的两个角色：霸总和小助理"
- "学一下这条视频的剪辑和配乐，给我一张配乐表"
- "拆解这条视频，写成 Seedance 2.5 提示词，每段 15 秒以内"
- "这条为什么火？抽成一个以后能套的模板"

也可以单独跑工具：

```bash
python scripts/lapian.py all video.mp4 --out work/video --model small
# 台词要求高：--model large-v3；切点太多或太少：--threshold 0.2~0.4
```

输出：`info.json`、`shots.json`、`sheet_*.jpg`、`transcript.srt/json`、`audio.json`、`chart_rhythm.png`、`chart_loudness.png`、`timeline.md`（拉片表骨架）。

## 里面有什么

```
lapian/
├── SKILL.md                     # 技能主文件：流程、五种输出、复刻改编硬规则
├── scripts/lapian.py            # 拉片工具：体检、切点、联系表、转写、响度、图表、拉片表
└── references/
    ├── 01_拉片表.md              # 拉片表每一列怎么填
    ├── 02_导演级拆解清单.md       # 故事机制六问、镜头语法、表演、光影五维、剪辑声音
    ├── 03_复刻与改编.md          # 剧本还原格式、换皮四步、竖改横、扩写压缩
    ├── 04_视频提示词.md          # Seedance 2.5 等模型的分段提示词骨架
    └── 05_剪辑与配乐.md          # 节奏和配乐数据怎么读
```

## 几条硬规则

- 先看再写，不凭标题猜内容；看不清、听不清就标出来
- "完美复刻"要逐句、逐拍对齐原片，不能只概括
- 镜头按原片真实切点排；台词按每秒 4–5 个字安排
- 生成提示词默认不引用原视频、无字幕、无背景音乐
- 改编时只保留机制，人物、事件、台词全部换掉

## 和 rea-video 的关系

[JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) 擅长**制作方式取证**：判断每个镜头是实拍、AI 生成还是代码渲染，分离人声/配乐/音效，提取字幕花字。

lapian 专注**导演和编剧那一层**：拉片表、故事机制、逐句剧本、换皮改编、视频模型提示词。

两者可以一起用：装了 rea-video 时，lapian 会把它的拆解结果当输入继续做导演级分析；没装也完全不影响使用。

> 本项目早期版本曾用名 `rea-video`，与上面的项目同名但无代码关系，已改名避免混淆。

## 版权说明

逐句复刻是用来学习拉片的。要发布的作品请用改编模式，只借鉴结构和机制，不要搬运原作的台词、角色和独特设定。下载和使用他人视频请遵守平台规则和当地法律。

## License

MIT · 作者：碎碎白冰 · X [@Cyrusmax519](https://x.com/Cyrusmax519)

觉得有用的话，点个 ⭐ 让更多做 AI 短剧的人看到。
