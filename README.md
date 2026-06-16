# Digital Video Production

A Claude skill that turns code into polished short demo videos — HTML/CSS visuals → Playwright capture → Remotion edit → ffmpeg deliverables (MP4 / WebM / GIF + poster).

<video src="https://raw.githubusercontent.com/zakkl13/digital-video-production/main/media/trailer.mp4" poster="https://raw.githubusercontent.com/zakkl13/digital-video-production/main/media/poster.png" autoplay loop muted playsinline width="100%"></video>

> **The trailer above was produced by this skill.** It made itself.

▶ If the player doesn't load, [watch the trailer](media/trailer.mp4) (or the [WebM](media/trailer.webm)).

## Install

```bash
npx skills add zakkl13/digital-video-production
```

## What it does

- Builds visuals as deterministic HTML/CSS/JS — chat threads, product UI, device frames, terminals, charts.
- Captures them with Playwright, edits with Remotion, tunes deliverables with ffmpeg.
- Outputs silent, loop-ready **MP4 + WebM** (GIF fallback) plus a **poster** frame — README- and social-friendly.

See [SKILL.md](SKILL.md) for the full workflow.
