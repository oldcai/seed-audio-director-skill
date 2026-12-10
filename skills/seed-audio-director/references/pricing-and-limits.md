# Prices and limits

> **原文 2026 年 11 月下旬早测版的情况，以产品当前页面为准。** / As tested in the article's late-November 2026 early-access build (whitelist test, 27–28 November); check the product's current page.
>
> Source: huangserva (@servasyy_ai), appendix and sections 2.1, 7.2, 8.2 of https://x.com/servasyy_ai/status/2127949818421223855 . Credits are Jimeng member prices at the time; the author converted at about **19 credits per RMB 1** on the standard membership.

## Per-mode rates

| What | Rate in the test | Per minute | Approx. RMB |
|---|---|---|---|
| 「全能配音」 with a video | ~1 credit / s | ~60 | ~3 |
| 「全能配音」 text only (no video) | ~0.2 credit / s | ~12 | ~0.6 |
| a ~6 s sound vignette, text only | 1 credit per take | — | ~0.05 |
| 「文本朗读」 SeedTTS 3.0 | ~2 credits per ~12 s | ~10 | ~0.5 |
| 「音频分离」 | ~8 credits per 30 s | ~16 | ~0.8 |
| 「视频翻译」 | ~0.8 credit / s **per language** (the 58 s test clip: 46 per language) | ~48 per language | ~2.5 |
| digital human, ~17 s (typed lines or uploaded audio) | 34 credits | ~120 | — |
| Seedance 2.0 mini video, 720P, 10 s | 60 credits | — | ~3 |
| Seedream 5.5 image | 4 credits each | — | ~0.2 |

Other 「文本朗读」 models in the same menu, same short passage in the test: MiniMax Speech 2.8 HD 1 credit, Labs V4 2 credits.

## How to estimate

- Video dub: seconds × 1.
- Text-only audio: seconds × 0.2, rounded to the nearest credit; the article's 6 s vignette cost 1 credit per take, so count very short clips as 1.
- SeedTTS 3.0: (seconds ÷ 12, rounded up) × 2. Estimate seconds from the script: plan on about 5 Chinese characters a second for calm narration, up to about 7 for brisk delivery (the article's narration test), plus roughly 0.5–1 s per sigh, laugh or pause; these are working estimates.
- Separation: (seconds ÷ 30, rounded up) × 8. The article only gives "about 8 per 30 s"; rounding a 10 s clip up to one 30 s block is our assumption for a safe estimate.
- Translation: seconds × 0.8 × number of languages.
- Add re-rolls: for vignettes and tagged lines, plan for 2–3 takes; for video dubs, optional.
- The up-front hold applies to **「全能配音」 without a video**. The article doesn't say whether 「文本朗读」 holds credits the same way; don't claim it does.
- Always end with 「以实际扣费为准」 / "the actual charge is what counts".

Worked example (made up): a 12 s subway-platform clip dubbed (12), then separated to check (8), then translated into English and Japanese (12 × 0.8 × 2 ≈ 19) → about 39 credits, roughly RMB 2.

## Billing behaviour seen in the test

- **Text-only jobs hold the maximum first.** A no-video generation holds credits for the 6-minute maximum (72) and refunds the difference when it finishes. A large deduction right after submitting is expected.
- **Don't press submit twice while queued.** At peak times a short job queued for about 20 minutes; a second press charges again.
- **Failed separations refund** automatically; resubmit.

## Hard limits seen in the test

| Limit | Value | Notes from the test |
|---|---|---|
| spoken line in the prompt | required | effect-only requests failed, even with a gunshot reference |
| reference clips | ≤ 30 s each, ≤ 6 clips | a 30.04 s clip was rejected; 29.9 s passed |
| 「我的音色」 recording | 10–60 s of dry voice | a 9 s recording was rejected; padding silence to 10.3 s worked |
| one generation | ≤ 6 min | a ~5 min audiobook went through in one take |
| 「视频翻译」 source language | Chinese or English | |
| output sample rate | below typical pro / game libraries | fine for everyday video and prototypes |
