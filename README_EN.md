# lapian · Director-grade video breakdown & adaptation skill

English · [中文](README.md)

![License](https://img.shields.io/badge/license-MIT-blue) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-orange) ![Codex](https://img.shields.io/badge/Codex-skill-black)

> **Drop in a short drama. Get a shot-by-shot director's breakdown in about 3 minutes. Then turn it into your own script and Seedance-ready video prompts.**

*Lapian* (拉片) is what film students call studying a film frame by frame. This is an Agent Skill for Claude Code, Codex and other tools that support `SKILL.md`. It breaks a video down cut by cut, works out **why** it holds attention, and helps you keep the mechanism while replacing everything else.

| You say | You get |
|---|---|
| "Break down this video" | A shot list: shot size, angle, camera move, performance, lighting, and what each cut is *for* |
| "Extract the script" | Every line on a timeline, with speaker, tone and speaking rate |
| "Why did this go viral?" | A one-line story formula, a second-by-second beat sheet, and 5 things worth stealing |
| "Rewrite it for my two characters" | An adapted script: same mechanism, new characters, events and dialogue |
| "Write Seedance 2.5 prompts" | Segmented director prompts sized to the model's clip limit, with matching start/end frames |
| "Make it a template" | A reusable formula you can apply to any genre |

It grew out of two months of real work in Codex: more than 50 short dramas and short videos broken down. Every correction along the way ("you dropped a line", "the rhythm is off", "you didn't see what was inside the mooncake") became a hard rule in the skill.

> The skill's reference docs are written in Chinese. The agent reads them and answers in whatever language you ask in.

## Demo

Tested on episode 1 of the author's own AI short drama *为师修的是无情道* (2:28, vertical 4K). The tool finished in about 3 minutes.

**Contact sheet**: one mid-shot frame per cut, labelled with shot number and timecode

![Contact sheet](docs/demo_sheet.jpg)

**Editing rhythm**: 58 shots, average shot length 2.56 s, 23 cuts per minute

![Editing rhythm](docs/demo_rhythm.png)

**Loudness curve**: green = dialogue, red dots = sudden drops (music cut-outs, dead silence)

![Loudness](docs/demo_loudness.png)

The numbers are only step one. The skill then has the agent fill in the shot list against the contact sheet, write the director-level analysis, and produce whatever output you asked for.

## Install

```bash
# Claude Code
git clone https://github.com/atsicadellianef-hub/lapian ~/.claude/skills/lapian

# Codex
git clone https://github.com/atsicadellianef-hub/lapian ~/.codex/skills/lapian
```

**Requirements**

- [ffmpeg](https://ffmpeg.org/) (with ffprobe) on PATH
- Python 3.9+, `pip install -r requirements.txt`
- Optional: [faster-whisper](https://github.com/SYSTRAN/faster-whisper) for transcription. Without it, everything except the transcript still runs.

## Usage

Just talk to your agent:

- "Break down `D:/videos/xxx.mp4`"
- "Recreate this script, but with my two characters: a CEO and his assistant"
- "Study the editing and music in this video and give me a music cue sheet"
- "Turn this into Seedance 2.5 prompts, max 15 s per segment"
- "Why did this one blow up? Extract a reusable template"

Or run the tool on its own:

```bash
python scripts/lapian.py all video.mp4 --out work/video --model small
# better transcripts: --model large-v3; too many/few cuts: --threshold 0.2~0.4
```

Outputs: `info.json`, `shots.json`, `sheet_*.jpg`, `transcript.srt/json`, `audio.json`, `chart_rhythm.png`, `chart_loudness.png`, `timeline.md` (shot-list skeleton).

## Hard rules

- Watch before writing. Never guess from a title. Mark anything you can't see or hear.
- A "perfect remake" matches the original line by line and beat by beat. A summary isn't a remake.
- Shots follow the original's real cut points. Dialogue is timed at 4–5 Chinese characters per second.
- Generated prompts by default: no reference to the source video, no on-screen text, no background music.
- Adaptations keep only the mechanism. Characters, events and dialogue are all replaced.

## Relationship to rea-video

[JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) does **production forensics**: whether each shot is filmed, AI-generated or code-rendered, plus stem separation and subtitle/sticker extraction.

lapian focuses on the **director and screenwriter layer**: shot lists, story mechanics, script extraction, adaptation, and video-model prompts.

They work well together. If rea-video is installed, lapian uses its breakdown as input. If not, lapian works fine on its own.

> Earlier versions of this repo were also called `rea-video`. The two projects share no code, so this one was renamed to avoid confusion.

## Copyright

Line-by-line recreation is for study. For anything you publish, use adaptation mode: borrow structure and mechanism, never the original's dialogue, characters or distinctive settings. Follow platform rules and local law when downloading other people's videos.

## License

MIT · by Baibing (碎碎白冰) · X [@Baibing1001](https://x.com/Baibing1001) (EN) · [@Cyrusmax519](https://x.com/Cyrusmax519) (中文)

If it helps, a ⭐ helps other AI filmmakers find it.
