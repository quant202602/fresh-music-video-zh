# SOFT LIGHT (fresh) — Chinese-subtitle music video

142.42 s hand-painted animated music video, 1920x1080 at 24 fps, with 17 burned
simplified Chinese lyric subtitles. The opening title (`SOFT LIGHT` / fresh) and
end-card text stay in English. Audio is the mastered song: AAC 48 kHz stereo.

**▶ Watch online: https://quant202602.github.io/fresh-music-video-zh/**

The player is a static HTML/CSS page served by GitHub Pages. It streams the MP4
from the release asset; the MP4 has its `moov` atom at the front (`+faststart`),
so playback starts quickly and seeking works.

## Player files

| Piece | Role |
|---|---|
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame (86.5 s, with the Chinese lyric subtitles) |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |
| Release asset [`fresh_full_music_video_1080p_zh.mp4`](https://github.com/quant202602/fresh-music-video-zh/releases/latest/download/fresh_full_music_video_1080p_zh.mp4) | 1920×1080 H.264/AAC master (142.42 s, 132.3 MB), streamed from GitHub's release asset URL |

The video lives as a GitHub **Release asset** (2 GiB per-file limit) instead of
inside the repository (100 MiB per-file limit), so the repo stays small while
GitHub's CDN serves the stream.

## Download

- Direct MP4: https://github.com/quant202602/fresh-music-video-zh/releases/download/v1.0.0/fresh_full_music_video_1080p_zh.mp4
- Release page: https://github.com/quant202602/fresh-music-video-zh/releases/tag/v1.0.0

The MP4 is 132,259,625 bytes (132.3 MB), which is above GitHub's 100 MiB limit
for files stored in Git history. It is attached to the `v1.0.0` release instead.

## File facts

| Item | Value |
|---|---|
| File | `fresh_full_music_video_1080p_zh.mp4` |
| Size | 132,259,625 bytes (132.3 MB) |
| Video | H.264 High@4.1, yuv420p, 1920x1080, 24 fps, 3418 frames, 142.416667 s, 7.43 Mb/s |
| Audio | AAC LC, 48 kHz stereo, 259,556 bps |
| Faststart | Yes (`moov` before `mdat`) |
| Loudness | -14.0 LUFS integrated, true peak -1.0 dBFS |
| Subtitle font | Noto Serif CJK SC, 46 px |

SHA-256:

```text
117947c055be3316655125c5123f5ba7cdd3afe582491bb8818e3775ad270fcf
```

## Checks

The final file passed 11 of 11 automated checks: streams, frame count,
faststart, loudness, audio/video duration match, motion, end text, and contact
sheet. All 17 subtitle cue midpoints were extracted and inspected by eye; each
shows the intended two lines of Chinese. The original English-subtitled video is
unchanged and kept in the local project.
