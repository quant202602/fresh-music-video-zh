# 柔光 · SOFT LIGHT (fresh) · 水彩动画音乐视频

A dependency-free web player for a 142-second hand-painted watercolour music video: one woman moves through a luminous day of small skincare rituals by the sea, from dawn glass and water through golden afternoon and sunset to a moonlit close. The 17 burned lyric subtitles in the player cut are simplified Chinese; the opening title and end-card text stay in English. The release also holds the original English-subtitle cut.

**▶ Watch online: https://quant202602.github.io/fresh-music-video-zh/**

## How it works

| Piece | Role |
| --- | --- |
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame extracted from the master (86.5 s, with Chinese lyric subtitles) |
| [Release asset `fresh_full_music_video_1080p_zh.mp4`](https://github.com/quant202602/fresh-music-video-zh/releases/latest/download/fresh_full_music_video_1080p_zh.mp4) | Chinese-subtitle cut: 1920×1080 H.264/AAC master (142.42 s, 132.3 MB), streamed with HTTP Range requests from GitHub's release CDN |
| [Release asset `fresh_full_music_video_1080p.mp4`](https://github.com/quant202602/fresh-music-video-zh/releases/download/v1.0.0/fresh_full_music_video_1080p.mp4) | Original English-subtitle cut: 1920×1080 H.264/AAC master (142.42 s, 133.2 MB), with 17 burned English lyric cues and the same picture, grade and audio as the Chinese cut |

Both cuts live as GitHub **Release assets** (2 GiB per-file limit) instead of inside the repository (100 MiB per-file limit), so the repo stays tiny while GitHub's CDN serves the stream. The page uses `preload="metadata"` on the Chinese cut, and both files are encoded with `+faststart`, so playback starts quickly and seeking works. The `v1.0.0` release also has a [release page](https://github.com/quant202602/fresh-music-video-zh/releases/tag/v1.0.0).

## Shot list

27 LTX-Video clips and one still end card: 28 segments, 3418 frames at 24 fps (142.42 s). Durations are approximate (frames ÷ 24, rounded to 0.01 s; the frame-exact total is 3418 frames = 142.42 s). Section cuts sit on the sung section starts (`12.92`, `29.92`, `41.36`, `48.98`, `66.68`, `78.74`, `96.68`, `107.28` s); the other cuts split the intro, sung sections and instrumental blocks into holds of 3.3–6.1 s.

| # | Shot | Scene | Engine | Duration |
| --- | --- | --- | --- | --- |
| 1 | `s01` | Dawn window, curtains, glass, serum bottle, sea (title overlay) | LTX-Video 0.9.8 2B (i2v) | 4.42 s |
| 2 | `s02` | Water droplet, stone basin ripples, petals | LTX-Video 0.9.8 2B (i2v) | 4.58 s |
| 3 | `s03` | Glass carafe, golden caustics on wall | LTX-Video 0.9.8 2B (i2v) | 3.92 s |
| 4 | `s04` | Woman by window, eyes closed, morning glow (re-roll) | LTX-Video 0.9.8 2B (i2v) | 5.17 s |
| 5 | `s05` | Hands under flowing water | LTX-Video 0.9.8 2B (i2v) | 5.21 s |
| 6 | `s06` | Woman walking down curtained hallway, back view | LTX-Video 0.9.8 2B (i2v) | 3.25 s |
| 7 | `s07` | Woman on terrace over sea, breeze in hair and dress | LTX-Video 0.9.8 2B (i2v) | 3.38 s |
| 8 | `s09` | Golden backlight portrait | LTX-Video 0.9.8 2B (i2v) | 4.08 s |
| 9 | `s10` | Droplet on white petal, glass of water | LTX-Video 0.9.8 2B (i2v) | 3.71 s |
| 10 | `s12` | Sunset balcony silhouette, curtains, golden sea | LTX-Video 0.9.8 2B (i2v) | 3.67 s |
| 11 | `s13` | Serum dropper macro, golden drop | LTX-Video 0.9.8 2B (i2v) | 3.79 s |
| 12 | `s14` | Silver water ripples, petals | LTX-Video 0.9.8 2B (i2v) | 3.83 s |
| 13 | `s15` | Clean airy room, woman at vanity, billowing curtains | LTX-Video 0.9.8 2B (i2v) | 5.92 s |
| 14 | `s16` | Profile, eyes closed, fingertips on cheek (ritual) | LTX-Video 0.9.8 2B (i2v) | 5.67 s |
| 15 | `s17` | Hand lifting serum bottle to window light | LTX-Video 0.9.8 2B (i2v) | 6.12 s |
| 16 | `s20` | Golden oil swirling in glass, suspended droplet | LTX-Video 0.9.8 2B (i2v) | 5.92 s |
| 17 | `s22` | Golden-hour terrace, woman back view, curtains | LTX-Video 0.9.8 2B (i2v) | 6.12 s |
| 18 | `s23` | Shoulder/collarbone close-up, gold necklace, hand | LTX-Video 0.9.8 2B (i2v) | 6.00 s |
| 19 | `s26` | Serene portrait, eyes closed, hair in breeze, sea bokeh | LTX-Video 0.9.8 2B (i2v) | 6.00 s |
| 20 | `s27` | Cupped hands holding water, petal, sunset reflection | LTX-Video 0.9.8 2B (i2v) | 6.00 s |
| 21 | `s28` | Final chorus: woman turns toward camera, golden sea | LTX-Video 0.9.8 2B (i2v) | 5.29 s |
| 22 | `s30` | Golden sea terrace, woman back view, petals in air | LTX-Video 0.9.8 2B (i2v) | 5.29 s |
| 23 | `s32` | Breakdown: golden water surface, petals, sun glitter | LTX-Video 0.9.8 2B (i2v) | 5.83 s |
| 24 | `s33` | Serum bottle on marble ledge at sunset | LTX-Video 0.9.8 2B (i2v) | 5.83 s |
| 25 | `s34` | Golden room, billowing curtains, petals in sunbeams | LTX-Video 0.9.8 2B (i2v) | 5.83 s |
| 26 | `s35` | Soft light through sheer curtains, bottle close | LTX-Video 0.9.8 2B (i2v) | 5.83 s |
| 27 | `s36` | Moonlit terrace silhouette over silver sea | LTX-Video 0.9.8 2B (i2v) | 5.88 s |
| 28 | `end_card` | Serum bottle on dawn windowsill, end text and fade out | FLUX.2-klein-4B still | 5.92 s |

## Production

- **Stills:** 27 keyframes generated with local FLUX.2-klein-4B (Q8 GGUF) in ComfyUI 0.42, mostly at 1024×576, 4 steps, euler, cfg 1.0 (`s01` and `s04` at 1280×720). Five face-forward shots (`s04`, `s09`, `s16`, `s26`, `s28`) use reference-latent edits of `stills/char_ref.png` to keep the same woman, cream silk slip dress, dark chestnut hair and gold necklace. Palette: warm cream, honey gold, sage green, pale sea blue; watercolour and gouache with ink linework.
- **Animation:** LTX-Video 2B 0.9.8 distilled through ComfyUI at 1024×576 / 65 frames / 24 fps / 8 steps / cfg 1.0 on a GTX 1080 (8 GB). Each 65-frame clip is slowed to its shot length (0.442–0.833×); `s04` was re-rolled to keep the serene closed-eye expression, and the first take is kept in `clips/rejected/`.
- **Assembly:** `scripts/timeline.py` and `scripts/build_video.py` — 27 clips plus a still end card, frame-exact cuts, Lanczos upscale to 1920×1080 with mild unsharp and a highlight shoulder, opening title ("SOFT LIGHT" / fresh), end-card text ("Stay with me tonight" / fresh), 17 burned lyric cues through libass, 0.9 s fade-out, `+faststart`.
- **Subtitles:** `assets/lyrics_zh.ass` in Noto Serif CJK SC 46 px, bottom-centre, same timings as the English cues in `assets/lyrics.ass` (`\fad(350,350)`). The Chinese cut reuses the conformed segments, overlays, grade and master audio; build with `python3 tools/minimax_music/video/scripts/build_video.py --skip-segments --lang zh`. Only the 17 burned lyric cues differ between the two files.
- **Music:** MiniMax Music 3 song `fresh_full_master.wav`, mastered to -14.0 LUFS integrated and -1.0 dBFS true peak; muxed as AAC 48 kHz stereo at 259,556 bps. The Chinese cut's AAC stream has the same decoded PCM MD5 as the English cut (`86738b3dc74ac94d093b2cf7710e8594`).
- **Encode:** H.264 High@4.1, yuv420p, 1920×1080, 24 fps, 3418 frames, 142.416667 s; AAC LC 48 kHz stereo; `moov` before `mdat` (`+faststart`). Chinese cut: 7.43 Mb/s, 132,259,625 bytes. English cut: 7.48 Mb/s, 133,190,250 bytes.

## Checks

`verify_video.py` passed 11 of 11 checks: streams, frame count, faststart, loudness, A/V duration match, motion, end text, and contact sheet. Measured: -14.0 LUFS integrated, LRA 6.9 LU, true peak -1.0 dBFS; A/V duration difference 0.0007 s; lowest per-shot motion 0.42 (`s20`), no frozen shot. All 17 Chinese cue midpoint frames were extracted and inspected; each shows the intended two lines of Chinese. The English cut passed the same 11 checks, and its contact sheet and sampled frames show the English lyric cues. In the live player, the page, poster and release stream loaded; seeking and playback worked.

SHA-256:

```text
117947c055be3316655125c5123f5ba7cdd3afe582491bb8818e3775ad270fcf  fresh_full_music_video_1080p_zh.mp4
76a35291f669eea55933fef673a403b126e8453c909496f004f11566bd5ef877  fresh_full_music_video_1080p.mp4
```

## Notes

- All imagery, music and Chinese lyrics are AI-generated; the woman is fictional.
- The opening title and end-card text stay in English; the 17 sung lyric cues are simplified Chinese.
- The online player streams the Chinese-subtitle cut. The release also holds the original English-subtitle cut; both use the same picture, grade and master audio and differ only in the 17 burned lyric cues.
- Nobody watched the master in full playback or listened to the audio in real time. Checks are measurements, sampled frames, and a short browser playback test.
