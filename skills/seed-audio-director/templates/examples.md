# Example prompts, one per scenario / 各场景示例提示词

All scenes below are new, written for this repo; none is the article's. They show the shape of a good prompt; always rebuild from the user's own scene. Credit figures follow `references/pricing-and-limits.md` (原文 2026 年 11 月下旬早测版的情况，以产品当前页面为准).

本文件里的场景都是本仓库新写的，不是原文的。只用来示范结构，实际一定按用户自己的画面重写。

---

## `video_dub`: 地铁站台，列车进站（12 秒视频）

```
约 7 秒，站台广播里一个女声，带公共广播的扩音和回声、略失真，平静地说：“列车即将进站，请站在黄线以内。”约 10 秒，一个年轻男人在镜头近处小声嘀咕：“又晚了三分钟。”声音干、近、清楚。

监听位置在站台中段，靠近镜头里的男人。全程是地下站台空旷的低频嗡声和远处模糊的人声。约 2 秒隧道深处传来低沉的轰鸣，由远及近越来越响；约 5 秒列车车头冲出隧道，带起一阵风声，刹车发出长长的尖啸；约 9 秒列车停稳，气压门嘶的一声打开，提示音响两下。广播声来自头顶、偏远，男人的声音在最前面。

不要背景音乐，不要旁白，不要念出这些说明。
```

Credits: 12 s × 1 ≈ 12.

---

## `game_sfx`: 奇幻游戏，拉弓放箭（单动作片段，约 14 秒）

Recording plan first: only bow shots in this clip; 4–5 shots with 2 s of stillness between them; note the frame of each release; record a second clip of the same if any shot gets no sound.

```
画面开始约 1 秒，耳边一个女声向导，冷静、简短，略带头盔内通话的质感，只说这一句：“目标在前方，自由射击。”

只要每一次拉弓和放箭的声音：弓弦拉紧时木头轻微的吱嘎，松手时弓弦的一声脆响，箭离弦的短促风声。空旷户外，几乎没有混响。

每两次拉弓之间完全静下来，没有环境底噪；不加背景音乐，不要旁白，这些说明不要读出来。
```

After generating: 「音频分离」→ cut each release at the noted frames → `bow/release_01.wav` ... Credits: 14 + separation 8 ≈ 22 per clip.

---

## `reference_style`: 像素风跳跃音效，参考一段 8-bit 音效

Upload: the silent platformer clip + one reference clip under 30 s of chiptune effects.

```
画面开始约 1 秒，画外一个小男孩的声音，开心地说：“跳！”

根据画面给角色每一次起跳、落地和吃到金币配音效，声音的质感和颗粒感照着上传的参考音频来。

不加背景音乐，不要旁白，这些说明不要读出来。
```

Note what's missing on purpose: no 「复古」, 「电子」, 「清脆」. Style words compete with the reference; the reference does that job.

---

## `my_voice_narration`: 家常菜教程口播（约 40 秒，不传视频）

Option: voice = 「我的音色」 (built from a 10–60 s dry recording).

```
整段都用「我的音色」来念，不换别的声音。

像在厨房里边做边跟朋友说话，轻松、实在、不播音腔。语速中等，约每秒 5 个字，句子之间只停一下，句尾往下收、不上扬。“XO 酱”读作“X O 酱”。全程只有说话声，配乐和音效都不加。下面的文案一字不改地念，不多不少；这段要求本身不要读出来。

（这里粘贴完整文案）
```

Generate the whole script once; don't do it sentence by sentence. Credits: 40 s × 0.2 ≈ 8 (72 held up front, the rest refunded).

---

## `text_only_long`: 三分钟睡前故事（不传视频）

```
一段约 3 分钟的儿童睡前故事朗读。年轻女声，温柔、慢，像坐在床边讲。第 1–2 段：铺一层很轻的八音盒旋律，加窗外细细的虫鸣；第 3 段小狐狸迷路时：八音盒停下，只留风吹树叶的声音；第 4 段找到家以后：八音盒回来，比开头更轻，最后慢慢淡出。配乐和环境声始终压在人声下面。

下面是正文：照原文一字一句读，上面的声音要求不要读出来；正文最后一句读完就停，不要自己续写。

（这里粘贴故事正文）
```

Check the last lines against the text after generating. Credits: 180 s × 0.2 ≈ 36.

---

## `sound_vignette`: 地下停车场，车里听见的 5 秒

```
约 3 秒，车窗外一个男人敲了两下玻璃，隔着关紧的车窗压低声音说：“师傅，你的车灯没关。”

5 秒的纯声音片段。听的人始终坐在一辆关着窗的车里，驾驶座上。地下停车场空旷的低频回声，远处一扇铁门哐的一声关上。先是皮鞋踩在水泥地上的脚步由远及近，在车门外停下，然后敲窗、说话，说完脚步走远。车外的一切都隔着车窗玻璃，闷、带一点停车场的回声。

除了上面这些声音什么都不加：没有配乐，没有旁白，场景描述不要读出来。
```

Expect the order to hold and the seconds to drift; generate 2–3 takes (1 credit each) and keep the best.

---

## `tts_tagged`

See `templates/tts-tags.md`.

---

## `translate_avatar`: 数字人产品演示视频出英文、日文版

No prompt. Mode 「视频翻译」, drag in the Chinese-speaking avatar video, tick English and Japanese. A 30 s video: 30 × 0.8 × 2 ≈ 48 credits.

If the speaker is a Jimeng digital human (made from a portrait) and the face fills the frame: export the English track in an editor → avatar mode → same portrait → 「上传音频」 → generate again (in the test, 17 s cost 34 credits). Listen to the start and end of each language version for shouts or words the original didn't have.
