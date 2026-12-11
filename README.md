English | [简体中文](README.zh-CN.md)

# seed-audio-director-skill

An agent writes the sound you want as a **sound storyboard**: a prompt that ByteDance's **Seed Audio 1.5** can follow in the Jimeng (即梦) web app. When every sentence's emotion matters, it writes **SeedTTS 3.0** lines with inline tags instead. Each answer comes with an operation card (which mode, what to upload, what to tick), a credit estimate and an acceptance checklist.

The method and test data come from huangserva ([@servasyy_ai](https://x.com/servasyy_ai)), 《Seed Audio 1.5满足了我所有对声音的梦想：配齐影视、口播、数字人、游戏和有声书的声音，保姆级完全文档》. Original post:

https://x.com/servasyy_ai/status/2127949818421223855

This repo is an independent, reorganised write-up of the method in that public article, not a translation or copy of it, and not affiliated with the author or with ByteDance.

Companion explainer videos, the two-lesson series 「Seed Audio 1.5」 (in Chinese; playlist: https://www.youtube.com/playlist?list=PLAoPd6_V-DHE):
- Lesson 1, one formula to direct sound with text: https://youtu.be/WmrGddSwYXo
- Lesson 2, long-form in one pass, then SeedTTS 3.0 tags for every line: https://youtu.be/NB7ZR2EMMLk

## The formula

**One line of dialogue + sound field / timing / occlusion + what to leave out.**

1. **A spoken line**, word for word, with who says it and what it passes through (a phone, a radio, a car window). The early-access build refused effect-only requests, so if nobody speaks, the agent adds a radio call or an off-screen voice and tells you why.
2. **Where the listener is, what happens roughly when, what's in between.** Times are written as "about X seconds", because they're only followed roughly.
3. **What to leave out.** By default: no background music, no narrator, don't read the instructions aloud.

Two rules on top: **text beats reference** (to follow a reference clip, write fewer style words), and when something sounds wrong, **change only the matching part** of the prompt.

## Prices and limits are dated

Every price, credit figure, limit and mode name in this repo is **what the article measured in the late-November 2026 early-access build (27–28 November). Check the product's current page.** The skill repeats this whenever it quotes a number and recomputes if you tell it the page says otherwise.

## Eight scenarios

| Scenario | You want | Mode |
|---|---|---|
| `video_dub` | full sound for a clip | 「全能配音」 with the video |
| `game_sfx` | one-action effects for a game engine | sparse clips → 「全能配音」 → 「音频分离」 → cut by frame |
| `reference_style` | "sound like this clip" | 「全能配音」 + up to 6 references |
| `my_voice_narration` | voice-over in your own voice | 「全能配音」, no video, 「我的音色」 |
| `text_only_long` | audiobook, radio drama | 「全能配音」, no video |
| `sound_vignette` | a few seconds of sound | 「全能配音」, no video, several takes |
| `tts_tagged` | sighs, laughs, pauses per sentence | 「文本朗读」 · SeedTTS 3.0 |
| `translate_avatar` | the video in English or Japanese, talking avatar | 「视频翻译」, then redo lip-sync |

## What's in the repo

```
skills/
  seed-audio-director/
    SKILL.md                        boundaries, inputs, Steps 1-6, rules per scenario
    templates/output-card.md        prompt + operation card + credits + checklist (Chinese + English)
    templates/examples.md           one new example prompt per scenario
    templates/tts-tags.md           SeedTTS 3.0 tag rules, the five tags the article confirms, an example
    references/method.md            formula, two models, four modes, six traps, which tool when
    references/pricing-and-limits.md  credit rates, how to estimate, billing behaviour, hard limits
    references/field-notes.md       what the article measured, scene by scene
```

## Install

Clone the repo first:

```bash
git clone https://github.com/oldcai/seed-audio-director-skill ~/seed-audio-director-skill
```

**Claude Code:** globally in `~/.claude/skills/`, or for one project in `.claude/skills/`.

```bash
# global
mkdir -p ~/.claude/skills
cp -R ~/seed-audio-director-skill/skills/seed-audio-director ~/.claude/skills/

# or just the current project
mkdir -p .claude/skills
cp -R ~/seed-audio-director-skill/skills/seed-audio-director .claude/skills/
```

**Google Antigravity:** put the skill in your workspace's `.agents/skills/`.

```bash
cd ~/my-sound-project        # replace with your own folder
mkdir -p .agents/skills
cp -R ~/seed-audio-director-skill/skills/seed-audio-director .agents/skills/
```

Then open a new conversation and ask "Which skills are loaded?" to confirm `seed-audio-director` is there.

## Getting started

Describe the clip and what you hear in your head: "12 seconds, a subway platform, the train comes in at about 5 seconds, a PA announcement, one guy mutters that it's late; no music." The agent picks the scenario, checks the hard limits, and hands back a prompt to paste, where to click, roughly what it costs and what to listen for. Generate, listen, and tell it what's off; it changes only that part.

## Limitations

- The skill writes prompts; it doesn't call any API or touch your Jimeng account.
- Prices, limits, menus and model behaviour are from one early-access test and can change at any time.
- The measured results are the article author's, on their clips; yours will differ.
- Exact-second timing isn't reliable in the tested build; plan to nudge things in an editor.
- Clone only your own voice or one you have permission to use.

## License

MIT, see [LICENSE](LICENSE).
