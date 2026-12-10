# What the article measured

These are the article author's own tests (huangserva, @servasyy_ai, https://x.com/servasyy_ai/status/2127949818421223855), run on the whitelist early-access build on 27–28 November 2026, about 921 credits in total. Quote them as **"in the article's test"**, never as a promise. Each scene is summarised here, not reproduced; the author's prompts are in the original post.

| Test (article section) | Setup, in brief | What happened |
|---|---|---|
| Rainy-night phone booth (2.2) | 10 s generated clip: tram passes, cut to a booth, a man on the phone, a woman answers | tram loudest at 4.2–5.9 s, matching the picture; the woman spoke on time at 8 s; the man's first line came early, around 3 s; the phone voice was filtered while the woman's voice was full; the music stem was almost empty; inside the booth the rain got quieter but not muffled enough |
| 58 s game footage, "Night Tide" (3.1) | shooter gameplay, effects + four radio lines at given times | three of four lines within 1 s of the requested time, the third 6 s late; grenades matched, rapid bursts didn't match shot by shot; good enough for a trailer |
| Sparse clips → effect library (3.2) | 7 clips, one action each, gaps between actions, a fixed radio line per clip | gunshots 35–49 dB above the background (only ~8 dB in busy footage); big actions synced within tens of milliseconds (two or three frames at 30 fps); a knife swing was matched 1 time out of 4; 42 WAVs plus 15 radio lines for about 200 credits (~RMB 10) |
| Reference vs. text (4.1) | same rifle clip, five variants (none, realistic ref, laser ref + "realistic", laser ref + "follow the reference") | it follows references, but when text and reference conflict, text wins |
| Own-voice narration (4.2) | 205-character tech script, 「我的音色」, generated in one go | pitch range rose from 2.59 to 4.06 semitones (target 4.21); pauses 0.29 s, same as the target; the 31 s final take cost 6 credits after the hold was refunded; stacking several references plus a video made the pitch go up and an English product name get misread |
| Five-minute audiobook (5.1) | ~1000-character story, requirements written before the text | 4 min 59 s in one take, nearly word-perfect; background about 20 dB under the voice; music stayed flat (±1.5 dB) instead of following the story; **one extra sentence the text didn't have, at the end**; 60 credits |
| Six-second vignette (5.2) | sounds outside a hotel-room door, line asked for at 3.5 s | the "behind a door" takes sounded clearly duller and farther than a no-door control; no music added; all three takes spoke at 1–2 s instead of 3.5 s; how muffled it was varied between takes |
| Stem separation (6.1) | the phone-booth clip | the phone voice stayed muffled on its own; music stem near silent; occasional failed jobs refunded automatically |
| Video translation (6.2) | the 58 s game clip into English and Japanese | natural military phrasing, not word-for-word; effects kept; same-sounding commander; both versions **added shouts in the final silent 8 seconds** |
| Talking avatar (6.3) | portrait → Chinese lines in own voice → translate → redo lip-sync | translation alone kept the Chinese mouth shapes; re-uploading the English track fixed the lips; four steps ~94 credits; English voice drifted slightly more than Japanese |
| SeedTTS 3.0 tags (7.1) | four tagged sentences | tags worked but restrained: laugh and softness came through, the opening sigh didn't; typed Chinese tags turn into English tag blocks (for example 疲惫 → tired, 轻笑 → chuckles) |
| Three TTS models (7.2) | same untagged text, same 「我的音色」 | all read correctly; on likeness to the real speaker SeedTTS 3.0 came last, MiniMax Speech 2.8 HD and Labs V4 closer |

## What it does reliably, what it doesn't (8.1)

Reliable in the test: one pass for dialogue, effects and ambience while watching the picture (including telling a phone voice from a room voice); moving toward a reference; up to 6 minutes without stitching; dubbing, separation, translation and avatars in one place.

Not yet: effect-only requests; exact seconds; mouths in translation; extra material at the end; one-sound-per-action in busy footage.
