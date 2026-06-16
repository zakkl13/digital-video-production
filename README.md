# Digital Video Production

A Claude skill that turns code into polished short demo videos — HTML/CSS visuals → Playwright capture → Remotion edit → ffmpeg deliverables (MP4 / WebM / GIF + poster).

[![Watch the trailer — click to play](media/poster.png)](media/trailer.mp4)

> **The trailer above was produced by this skill.** It made itself. ▶ [Click the poster to play](media/trailer.mp4) (or the [WebM](media/trailer.webm)).

## Install

```bash
npx skills add zakkl13/digital-video-production
```

## What it does

- Builds visuals as deterministic HTML/CSS/JS — chat threads, product UI, device frames, terminals, charts.
- Captures them with Playwright, edits with Remotion, tunes deliverables with ffmpeg.
- Outputs silent, loop-ready **MP4 + WebM** (GIF fallback) plus a **poster** frame — README- and social-friendly.

See [SKILL.md](SKILL.md) for the full workflow.
