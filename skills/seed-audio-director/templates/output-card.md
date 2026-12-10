# Output card / 输出卡

Fill this after every prompt. Write it in the user's language; both versions are below.
每次给完提示词都按这张卡交付，用用户的语言写。

---

## 中文版

**场景：** `video_dub` / `game_sfx` / `reference_style` / `my_voice_narration` / `text_only_long` / `sound_vignette` / `tts_tagged` / `translate_avatar`
**我替你假设了：** ___（没问到的信息，写明按什么假设）

### 1. 提示词（整块复制粘贴）

```
（第一段：台词。谁说、什么语气、约几秒、隔着什么，引号里逐字写）

（第二段：声场 / 时间 / 遮挡。听的人在哪、底层环境声、按时间排的事件、远近、开门关门前后的变化）

（第三段：不要什么。默认：不要背景音乐，不要旁白，不要念出这些说明。）
```

> 时间点写的是「约 X 秒」：秒级只会大致照排。要卡准某一秒，就让这句台词落在画面里动作最明显的那一刻，或者把这一句单独交给 SeedTTS 3.0 生成，再到剪辑软件里摆位置。

（如果台词是为满足「必须有人声」补的：说明原因，以及可以用「音频分离」去掉。）

### 2. 操作卡

1. 入口：即梦网页版左侧栏 SeedAudio 1.5，或「创作」→「音频生成」。
2. 模式：输入框下方第三个按钮 → ___
3. 上传：___（即梦里生成的视频可以直接拖进输入框）
4. 选项：___（例如：音色选「我的音色」/ 模型选 SeedTTS 3.0 / 勾选英语、日语）
5. 粘贴上面的提示词，提交一次，排队时不要重复点。

### 3. 积分估算

___ = ___ 积分（约 ___ 元，按 1 元约 19 积分）
原文 2026 年 11 月下旬早测版的情况，以产品当前页面为准；以实际扣费为准。
（只在「全能配音」不传视频时写这句：会先按 6 分钟预扣，完成后退回差额。）

### 4. 验收清单

- [ ] 用「音频分离」分出人声 / 音效 / 背景音乐三条音轨，一条一条听：有没有你说了不要的配乐？该闷的声音是不是真的闷？
- [ ] 听开头和结尾几秒：有没有多出来的话、喊叫或声音？
- [ ] 对照要求的时间点，每个事件大概在哪一秒（允许小偏差）。
- [ ] 台词逐字核对。
- 哪里不对，告诉我你听到的，我只改对应的那一段。

### `tts_tagged` 用这一版替换第 1、4 部分

**1. 带标签的台词（整块复制粘贴）**

```
[标签]第一句。
[标签]第二句。
……
```

> 标签只管它后面那一句。想让叹气或轻笑落在某个位置，就在那里起一个短句，把标签放在短句前。没有定时长的开关：按字数估算时长（平静的旁白按每秒约 5 个字，每个叹气、轻笑、停顿再加 0.5–1 秒，都是估算），生成后再增删文字。

**4. 验收清单**

- [ ] 每个标签的效果听出来了吗？没听出来：同方向叠两个标签，或者多生成一两次。
- [ ] 总时长和你要的差多少？差得多就增删文字。
- [ ] 开头和结尾有没有多出来的声音？
- [ ] 台词逐字核对。
- （纯朗读没有配乐和音效，不需要「音频分离」。）

---

## English version

**Scenario:** ___
**What I assumed for you:** ___

### 1. Prompt (paste the whole block)

```
(paragraph 1: dialogue, word for word, who / tone / about when / through what)

(paragraph 2: sound field, timing, occlusion)

(paragraph 3: leave out; default: no background music, no narrator, don't read these instructions aloud)
```

> Times are "about X seconds": they're followed roughly. For an exact second, put the line on a visible action, or generate that line alone with SeedTTS 3.0 and place it in an editor.

### 2. Operation card

1. Entry: Jimeng web app, left sidebar SeedAudio 1.5, or 「创作」→「音频生成」 (labels may differ on the international site).
2. Mode: third button under the input box → ___
3. Upload: ___
4. Options: ___
5. Paste the prompt, submit once; don't press again while it queues.

### 3. Credit estimate

___ = ___ credits (about RMB ___, at roughly 19 credits per RMB 1).
As tested in the article's late-November 2026 early-access build; check the product's current page. The actual charge is what counts. (Only for 「全能配音」 without a video: credits for 6 minutes are held first and the difference refunded.)

### 4. Acceptance checklist

- [ ] Separate the stems and listen to voice, effects and music on their own.
- [ ] Listen to the first and last few seconds for anything added.
- [ ] Check each event against the time you asked for.
- [ ] Check the dialogue word for word.
- Tell me what sounds wrong; I'll change only that part of the prompt.

### For `tts_tagged`

Replace part 1 with the tagged script (one sentence per line, tags first, nothing else in the box) and part 4 with: did each tag come through (stack or re-roll if not); is the length close (edit the text); anything extra at the start or end; words checked. No stem separation needed for plain narration.
