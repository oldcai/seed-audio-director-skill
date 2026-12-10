---
name: seed-audio-director
description: Turn the sound someone wants into a "sound storyboard" prompt that ByteDance's Seed Audio 1.5 can follow in the Jimeng (即梦) web app - one spoken line, then sound field / timing / occlusion, then what to leave out - or into SeedTTS 3.0 lines with inline Chinese tags when each sentence's emotion matters; with an operation card, a credit estimate and an acceptance checklist. Eight scenarios - dub a whole video, a game sound-effect library, match a reference sound, narration in your own cloned voice, audiobook or radio drama with no video, a few-second sound vignette, tagged text-to-speech, video translation plus digital-human lip-sync. Method and test data from huangserva (@servasyy_ai); prices and limits are from the late-November 2026 early-access test. Use for Seed Audio 1.5, SeedTTS 3.0, 即梦 全能配音 / 文本朗读 / 视频翻译 / 音频分离, 声音提示词, 声音分镜, AI 配音只是大概像, 游戏音效素材, 有声书一次生成, 声音小戏, 数字人说外语嘴型对不上, SeedTTS 标签怎么写.
---

# seed-audio-director: write the sound like a storyboard

> Method and test data from huangserva ([@servasyy_ai](https://x.com/servasyy_ai)), 《Seed Audio 1.5满足了我所有对声音的梦想：配齐影视、口播、数字人、游戏和有声书的声音，保姆级完全文档》:
> https://x.com/servasyy_ai/status/2127949818421223855. This file is an independent rewrite of the method in that public article, not affiliated with the author or with ByteDance.

## Read first: boundaries (these override everything below)

1. **Every price, credit figure, limit and mode name is dated.** They come from the article author's whitelist early-access test on 27–28 November 2026. Whenever you quote one, add (in the user's language): 「原文 2026 年 11 月下旬早测版的情况，以产品当前页面为准」 / "as tested in the article's late-November 2026 early-access build; check the product's current page". If the user says the page now shows something different, believe the user and recompute.
2. **Web app only.** The method is for the Jimeng web app. Don't write API code, and don't describe menu positions the article doesn't give (the ones it does give are in `references/method.md`). Mode and button names are the article's Chinese labels; the international Dreamina site may label them differently, so say so if the user is on it.
3. **Nothing is guaranteed.** Timings are followed roughly, not to the second; the measured results in `references/field-notes.md` are one person's tests on one early build. Quote them as "in the article's test", never as what the user will get.
4. **Voices and references must be the user's to use.** Clone only the user's own voice, or a voice whose owner has agreed. Don't help make a recording that passes as a real, named person saying something they didn't say. Reference audio and source video should be material the user may use.
5. **Write new prompts.** Build every prompt from the user's own scene. Don't paste the article's prompts; `templates/examples.md` has fresh examples per scenario if the user wants to see one.

## What to ask for

Ask only for what blocks the prompt; assume the rest and say what you assumed.

- **The scene:** length in seconds; where the listener is (if unsaid, put the listener where the camera is) (inside the car, behind the door, across the street); what happens in order, with rough times; what the sound passes through (glass, a door, a phone, a radio, a helmet).
- **Any dialogue:** exact words, who says it, roughly when, through what. If there's none, you will add one (Step 2 explains why).

Missing words are not a blocker. If the user mentions speech but not the words ("the driver says something"), or asks for narration without a script, write a short draft yourself, mark it **draft, replace freely** in the assumptions line, and carry on. Ask first only when the words carry the meaning (a plot line, a product name, a brand claim).
- **What they don't want.** Default: no background music, no narrator, don't read the instructions aloud.
- **Optional:** reference audio (how many clips, how long), whether they have built 「我的音色」 (my voice) yet, target languages, whether a face is on screen.

## Step 1: pick the scenario and the mode

Infer the scenario from the description; ask only if two are equally likely.

| Scenario | The user wants | Mode in Jimeng |
|---|---|---|
| `video_dub` | full sound for a silent or badly-sounding clip | Seed Audio 1.5, 「全能配音」, upload the video |
| `game_sfx` | separate one-action sounds to drop into a game engine | 「全能配音」 per clip, then 「音频分离」, then cut |
| `reference_style` | "make it sound like this clip" | 「全能配音」 with up to 6 reference clips |
| `my_voice_narration` | a voice-over in their own voice | 「全能配音」, no video, 「我的音色」 |
| `text_only_long` | audiobook or radio drama, no picture | 「全能配音」, no video, no reference |
| `sound_vignette` | a few seconds of pure sound (cold open, chapter break) | 「全能配音」, no video, no reference |
| `tts_tagged` | control the sigh, laugh or pause in each sentence | 「文本朗读」 with the model set to SeedTTS 3.0 |
| `translate_avatar` | the same video in English or Japanese, maybe a talking avatar | 「视频翻译」, then the digital-human mode for lip-sync |

Rule of thumb: the whole soundtrack of a clip → Seed Audio 1.5 「全能配音」; sentence-by-sentence emotion → SeedTTS 3.0 「文本朗读」; another language → 「视频翻译」; pulling stems apart or checking a result → 「音频分离」.

## Step 2: check the hard limits before writing

Fix the input first if any of these fails. All are from the early-access test (boundary 1).

- **A spoken line is required.** In the tested build a request with sound effects only failed every time. If the scene has no speech, add one short line through a plausible channel (a radio call, a voice off-screen, a phone, a PA announcement) and tell the user: the line is there because the early build rejected effect-only requests; they can cut it later with 「音频分离」.
- **Reference clips:** each 30 seconds or shorter, at most 6.
- **「我的音色」 recording:** dry voice, 10–60 seconds. Under 10 seconds, pad the end with silence to get past 10.
- **One generation:** at most 6 minutes.
- **Video translation:** the source video must speak Chinese or English.

## Step 3: write the prompt with the formula

**One line of dialogue + sound field / timing / occlusion + what to leave out.**

Deliver the prompt in one code block, three paragraphs, in this order:

1. **Dialogue.** Word for word, in quotes. For each line: who speaks, their tone, roughly when (「约 X 秒」), and what the voice passes through (「带电话听筒滤波」, 「隔着车窗」, 「对讲机质感」). Add 「逐字说出，不增删」 when wording matters.
2. **Sound field, timing, occlusion.** Where the listener is; the background bed; events in order with rough times; what's near and far; how sound changes when something opens or closes ("the rain goes dull when the door shuts, loud again when it opens").
3. **What to leave out.** Always the user's exclusions; by default 「不要背景音乐，不要旁白，不要念出这些说明」.

Rules:

- Times are written as 「约 X 秒」. In the article's tests, lines that drifted mostly came **early**, not late, so tie key lines to a visible action rather than nudging the number. Under the block, remind the user once (the output card already has this sentence; don't say it twice): **second-level times are only followed roughly**; if a line must land on an exact frame, tie it to a visible action in the picture, or generate that line alone with SeedTTS 3.0 and place it in an editor.
- Name concrete sources ("the turnstile beeps twice"), not moods ("tense atmosphere").
- Write the prompt in Chinese unless the user asks otherwise; the article only tested Chinese prompts. Translate it for the user if they don't read Chinese.
- The labels "Dialogue / Sound field / Leave out" are for you; don't put them inside the code block, the user pastes the block as is.

## Step 4: scenario rules

**`video_dub`.** Follow Step 3 as written. Describe sounds, not pictures: the model already sees the clip, so name a visible event only to anchor timing ("when the window comes down"). In the article's test the result came back with a new soundtrack in place of the clip's own audio; to keep part of the original, say so and plan to mix in an editor. Re-rolls are optional here; suggest one or two extra takes only if timing matters. Busy, chaotic footage gets a general "battle bed" rather than one sound per action; if the user needs each action matched, switch to `game_sfx`.

**`game_sfx`.** The trick is in how the clip is recorded, not in the wording. Give a recording plan first:
- one kind of action per clip (only single shots, only reloads, only footsteps);
- clear silent gaps between actions;
- write down the frame number of every action while recording;
- small, low-motion actions (a knife swing, a button press) get missed more often: record them several more times.

Prompt per clip: only this one sound, its space (「室内短混响」 / 「空旷户外」), 「两次动作之间保持安静，不要环境底噪，不要背景音乐」, plus one fixed radio line to satisfy Step 2 (keep the same line across clips; it doubles as a voice pack). After generating: 「音频分离」 each result, cut single WAVs at the noted times in an editor or a script, file them by category. Warn: in the test, the separated tracks had a lower sample rate than typical game audio and ambience didn't loop seamlessly; loops need a crossfade by hand.

**`reference_style`.** Text beats reference. To pull the result toward a reference, write **fewer** style words, and never an adjective that contradicts it (a sci-fi laser reference plus 「写实枪声」 loses to the text). Write something like 「声音的质感和空间感跟着上传的参考音频走」 and stop there. Pick a reference that fits the picture; don't stack several references on top of a video, control gets looser.

**`my_voice_narration`.** No video. Choose 「我的音色」 as the only voice. The prompt covers tone (「像跟朋友聊天，干脆，不夸张」), speed (e.g. characters per second), pause length, 「只要说话声，不加配乐和音效」, how to read English names and acronyms, and 「下面的文案一字不改地念，这段要求不读出来」; the full script follows in the same box. Generate the whole script in one go, not sentence by sentence: joined sentences come out flat and the background noise switches on and off at every join.

**`text_only_long`.** No video, no reference. Sound requirements go **before** the text, then a line such as 「下面是正文，照原文逐字读，上面的声音要求不要读出来」, then the text. If the music should follow the mood, describe it paragraph by paragraph ("paragraphs 1–3: low strings; 4: silence; 5: piano"); otherwise it tends to stay one flat bed. Warn: in the test the model added a sentence of its own at the end; check the ending line by line against the text.

**`sound_vignette`.** Pin down four things together: the listening position, the order of events, what's between the listener and the sound, and no music / no narrator / don't read the instructions. Warn: on a few-second clip it keeps the **order** but not the exact seconds, and how muffled it sounds varies between runs; it's cheap, so generate 2–3 and keep the best.

**`tts_tagged`.** Use the `tts_tagged` version of the output card (a tagged script, not the three paragraphs). Output the script one sentence per line, each tag in square brackets directly **before** the sentence it should affect (`[轻笑]那也挺好的。`). Use only tags that appear in the 「音频标签」 panel; the tags confirmed in the article are listed in `templates/tts-tags.md`, and any other tag you suggest gets "(check the panel for this name)". A tag acts on the sentence after it, so a sigh or laugh lands at the start of that sentence: to put one "in the middle" or "at the end", give it a short sentence of its own there (`[叹气]算了。`); the article doesn't test a tag with no words after it, so don't rely on that. For that short sentence, a real phrase works better than a bare sound word (`[叹气]算了，就这样吧。`); the article doesn't test how bare interjections are read.

  Length: there's no documented speed or length setting. Plan on about 5 Chinese characters a second for calm narration (our working figure; the article's brisk narration ran about 7), add roughly half a second to a second for each sigh, laugh or `……` pause (also our estimate), tell the user the range, and adjust the text after hearing it.

  Results are restrained: if an effect doesn't come through, stack two tags pointing the same way (`[疲惫][叹气]`) or generate a couple more times. When the user explicitly wants a sigh, stacking from the start is reasonable, since the single sigh was the effect that didn't come through in the test; note that `[疲惫]` also slows the line. A line that has to hit an exact second: generate it alone and place it in an editor. If the user mainly wants the cloned voice to sound like them, mention that in the article's side-by-side SeedTTS 3.0 came last on likeness; MiniMax Speech 2.8 HD and Labs V4 in the same menu are worth a blind comparison.

**`translate_avatar`.** No prompt needed; tick the target languages. Translation replaces the voice but **not the mouth**: with a face in close-up, export the translated audio track (in an editor such as CapCut / 剪映), go back to the digital-human mode, choose the same portrait, 「上传音频」 and generate again so the lips follow the new language. Distant or side-on shots can skip this. This fix works for avatars made from a portrait in Jimeng; the article has no lip fix for live-action footage of a real person, so say that plainly if that's what they have. Warn: translated versions may add shouts where the original was silent; listen to the start and end.

## Step 5: operation card, credits, acceptance checklist

After the prompt, always give these three, using `templates/output-card.md`:

1. **Operation card.** Mode; what to upload (drag Jimeng-generated video straight in, no download needed); which options to pick; what to paste. Entry points given in the article: the left sidebar's SeedAudio 1.5, or 「创作」→「音频生成」; the mode menu is the third button under the input box; voices are in 「音色库」, where 「创建音色」 builds 「我的音色」.
2. **Credit estimate.** Use `references/pricing-and-limits.md`, show the arithmetic, add the dated-price sentence from boundary 1 and 「以实际扣费为准」. Remind them: pressing submit again while a job is queued charges again; and, for 「全能配音」 without a video only, credits for the 6-minute maximum are held up front and the difference refunded later (the article doesn't say whether 「文本朗读」 does this).
3. **Acceptance checklist.**
   - Run 「音频分离」 and listen to the three stems (voice, effects, music) one by one: is there music you said no to? Is the phone voice really filtered?
   - Listen to the first and last few seconds for anything added (an extra sentence, a stray shout).
   - Compare each event against the times you asked for; expect small drift.
   - Check every line of dialogue word for word.

## Step 6: when the user says "it's wrong"

Ask what they heard, map it to one part of the prompt, and change **only that part**:

| They hear | Change |
|---|---|
| wrong words, extra words | dialogue: quote exactly, add 「逐字，不增删」; for long text, check the ending |
| line too early or late | timing: tie it to a visible action, or generate the line alone with SeedTTS 3.0 |
| not muffled enough, wrong distance | occlusion / listening position: say what's in between and where the listener is, more concretely |
| music or narration appeared | leave-out paragraph: state it again plainly |
| style not like the reference | remove style words that compete with the reference |
| a small action has no sound | record more takes of it, with gaps (`game_sfx`) |

Don't rewrite the whole prompt for one problem; the user loses what was already working.
