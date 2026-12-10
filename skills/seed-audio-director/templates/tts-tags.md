# SeedTTS 3.0 inline tags / 行内标签

## How tags work (per the article, section 7.1)

- Mode 「文本朗读」 → model menu → **SeedTTS 3.0** (marked New in the test). Voice: a stock voice or 「我的音色」.
- The **「音频标签」** button under the input box opens the tag panel: in the test about 33 emotion tags, 30-odd interjection tags and 19 voicing tags, 80+ in all.
- Put the tag in square brackets **right before** the sentence it should change. Typed Chinese tags are converted into English tag blocks by the app.
- Effects are restrained. If one doesn't come through: stack two tags pointing the same way, or generate again (each try is about 2 credits per ~12 s; see `references/pricing-and-limits.md`, dated to the early-access test).

## Tags confirmed in the article

| Tag | Shown as | Seen in the test |
|---|---|---|
| `[疲惫]` | tired | slowed the pace |
| `[叹气]` | (sigh) | didn't come through on its first use |
| `[若有所思]` | (thoughtful) | |
| `[轻笑]` | chuckles | a short natural laugh |
| `[轻声]` | (soft voice) | longer pause, quieter ending |

Only these five appear in the article. For anything else (angry, whisper, crying, a dialect...), open the panel and use the exact name shown there; if you suggest a tag without seeing the panel, mark it **(check the panel for this name)**.

## Writing pattern

One sentence per line, tags first, plain words after:

```
[疲惫]（这一句要累）
[若有所思]（这一句在想事情）
[轻笑]（这一句带一点笑）
[轻声]（这一句压低收尾）
```

Example, new text (not from the article): a shop owner closing up on the last night before the shop shuts for good.

```
[疲惫][叹气]卷帘门拉到一半，又卡住了。
[若有所思]二十年，每天就是这个声音开始，这个声音结束。
[轻笑]隔壁老王说，明早他还会习惯性地来买包烟。
[轻声]那就……留一包在门口吧。
```

Notes on this example:

- Line 1 stacks two same-direction tags, because a single sigh was too subtle in the article's test.
- `……` gives a natural pause without spending a tag.
- If one line must sit on an exact second of a video, generate that line alone and place it in an editor.
