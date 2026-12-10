# The method, in brief

Summarised in our own words from huangserva (@servasyy_ai), https://x.com/servasyy_ai/status/2127949818421223855 . Section numbers in brackets point to the article. Everything about the product describes the late-November 2026 early-access build; check the product's current page.

## The idea (article 1.1)

Video models now produce convincing pictures, but the sound they generate is only "roughly right", and sound is hard to describe in words. The article's claim: with Seed Audio 1.5 you can direct sound with text. You don't need audio engineering; you need to write a "sound storyboard" and be able to hear what's off.

**The formula:** one spoken line + sound field / timing / occlusion + what to leave out.

- the spoken line, because the early build refuses effect-only requests;
- the sound field (where the listener is), the timing (what happens roughly when) and the occlusion (what the sound passes through);
- the exclusions written out (no background music, no narrator).

Every scenario in the article is a variation on this. The other rule that holds throughout: **text beats reference** (4.1).

## Two models, two jobs (1.2)

| | Seed Audio 1.5 | SeedTTS 3.0 |
|---|---|---|
| Public release (per the article) | 30 November 2026 | 1 December 2026 |
| Job | the whole soundtrack of a clip | the delivery of each sentence |
| Notable | watches the picture; up to 6 reference clips; up to 6 minutes per generation; stem separation; video translation | 1000+ voices, 100+ languages, 17 Chinese dialects, 80+ inline tags (sighs, laughs, pauses) |

The author's tests ran on 27–28 November, on a whitelist early-access build before those public release dates.

## Where things are (2.1)

- Jimeng web app → left sidebar **SeedAudio 1.5**, or 「创作」→「音频生成」.
- The **third button under the input box** opens the mode menu; the hint text changes with the mode.
- **「音色库」** holds ready-made voices; **「创建音色」** turns a 10–60 s dry recording into 「我的音色」, reusable in dubbing, narration and avatars.
- Picture generation (Seedance), portrait images (Seedream) and avatar lip-sync are on the same site. An outside editor (CapCut / 剪映 or similar) is only needed to export an audio track, cut single effects or assemble the final edit.

## The four modes (2.1)

| Mode | You give | You get |
|---|---|---|
| 「全能配音」 all-in-one dubbing | optional video, optional references (≤ 6), a prompt | the video with sound, or audio only if no video |
| 「文本朗读」 text reading | text and a voice; model can be switched to SeedTTS 3.0 | narration audio |
| 「视频翻译」 video translation | a Chinese- or English-speaking video, target languages ticked | one new video per language |
| 「音频分离」 stem separation | any audio or video | three WAVs: voice, effects, background music |

Prices per mode: `pricing-and-limits.md`.

## Three things before starting (2.1)

1. Put a spoken line in every prompt (a voice off-screen, a radio, a phone), even if nobody talks on screen.
2. Videos and images made in Jimeng can be dragged straight into the input box.
3. Upload a video and you get a video back. For audio only, separate the stems or export the track in an editor.

## Text beats reference (4.1)

The model does listen to reference audio, but when the prompt's words and the reference disagree, the words win. In the article's test, a sci-fi laser reference with a prompt that only said "follow the reference" pulled a realistic rifle clearly toward sci-fi; the same reference with "realistic military shooting" in the prompt barely moved it. So: to follow a reference, say less about style; choose a reference that fits the picture; don't pile several references on top of a video.

## Six traps and the way around each (8.2)

| Trap | Way around |
|---|---|
| effects only, no dialogue → the request fails | add one line through a radio, phone or off-screen voice |
| busy footage → single effects can't be cut out | one action per clip, silent gaps, separate stems, cut by frame |
| exact seconds not followed | tie the line to a visible action, or generate it alone with SeedTTS 3.0 and place it in an editor |
| translation changes the voice, not the mouth | export the translated track, redo lip-sync in the avatar mode with 「上传音频」 |
| extra material at the end (a sentence, a shout) | check line by line, listen to start and end, cut extras |
| length limits and peak-time queues | references ≤ 30 s; voice recordings 10–60 s; don't resubmit while queued (it charges again); text-only jobs hold extra credits up front and refund later |

The fallback for all six: when unsure, separate the stems and listen to each one.

## Which tool when (appendix, regrouped)

| Goal | Use |
|---|---|
| full sound for a clip | Audio 1.5 · 「全能配音」 with the video, sound-storyboard prompt |
| a particular flavour of sound | Audio 1.5 + reference; few style words |
| narration in your own voice | Audio 1.5 + 「我的音色」, whole script in one go |
| multilingual talking avatar | avatar + 「视频翻译」 + redo lip-sync |
| game effects | Audio 1.5 + 「音频分离」: sparse clips → generate → separate → cut by frame |
| audiobook, radio drama | Audio 1.5, no video: requirements first, text after |
| one video in several languages | 「视频翻译」, tick several languages at once |
| a few seconds of sound | Audio 1.5, no video: position, order, occlusion, exclusions; several takes |
| emotion in every sentence | SeedTTS 3.0 · 「文本朗读」 with inline tags; stack or re-roll for stronger effect |
| a line on an exact second | SeedTTS 3.0 for that line alone, placed in an editor |
