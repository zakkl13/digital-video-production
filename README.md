# Digital Video Production

A Claude skill that enables digital video production e.g., polished short demo videos. HTML/CSS visuals → Playwright capture → Remotion edit → ffmpeg deliverables (MP4 / WebM / GIF + poster).

https://github.com/user-attachments/assets/c99c5088-2aee-48bf-bcec-c8f98caaf24c

> **The trailer above was produced by this skill.** It made itself.

<sub>▶ Not playing? [MP4](media/trailer.mp4) · [WebM](media/trailer.webm) · [poster](media/poster.png)</sub>

## Install

```bash
npx skills add zakkl13/digital-video-production
```

## What it does

- Builds visuals as deterministic HTML/CSS/JS — chat threads, product UI, device frames, terminals, charts.
- Captures them with Playwright, edits with Remotion, tunes deliverables with ffmpeg.
- Outputs silent, loop-ready **MP4 + WebM** (GIF fallback) plus a **poster** frame — README- and social-friendly.

See [SKILL.md](SKILL.md) for the full workflow.
