---
name: digital-video-production
description: Produce polished short product/demo videos from code-native visuals. Use when asked to make or iterate on hero videos, README videos, app-demo clips, social/product loops, or any workflow involving HTML/CSS/JS mockups, or live browser reference capture, Playwright video recording, Remotion editing/rendering, ffmpeg postprocessing, MP4/WebM/GIF/poster deliverables, or video embed snippets.
---

# Digital Video Production

## Overview

Build videos as deterministic software artifacts: HTML/CSS/JS creates the visuals, Playwright records them, Remotion edits the footage, and ffmpeg tunes the deliverables. Prefer a staging directory inside the active workspace so every source, preview, render, and handoff file is inspectable and repeatable.

## Workflow

1. Define the video contract.
   - Confirm duration, aspect ratio, target placement, outputs, and any approval checkpoint. For README heroes, default to a silent 8-12 second loop, 1200-1280px wide, MP4/WebM primary, GIF fallback, and PNG poster/final frame.
   - Write a tiny timeline before building. Include what appears at each beat, what changes, and how the loop ends.
   - Preserve the project story in one glance. A good app-building demo should make "plain English -> working app" obvious without narration.

2. Create a staging workspace.
   - Use a self-contained directory such as `video-assets-staging/` unless the user requests another path.
   - Keep source visuals, capture scripts, Remotion source, output media, and embed snippets in the staging directory.
   - Do not mutate unrelated project files unless the user asks to install/embed the final video.

Recommended structure:

```text
video-assets-staging/
  mockups/
    hero.html
    styles.css
    hero.js
  scripts/
    preview.mjs
    capture.mjs
    postprocess.mjs
  src/
    index.ts
    Root.tsx
    HeroVideo.tsx
  public/
  capture/
  output/
  package.json
  remotion.config.ts
```

3. Build visuals in HTML/CSS/JS.
   - Use HTML mockups for chat threads, product UI, generated app UI, phone/browser frames, screenshots, charts, cursors, progress indicators, and animation states.
   - Make the mockup deterministic. Support `?time=<ms>` or an equivalent clock override so preview screenshots can target exact moments.
   - Prefer CSS/JS reconstruction over live-screen dependency. Use live captures only as reference or source footage when that is truly better.
   - Keep the final visual free of dev artifacts such as `localhost`, `127.0.0.1`, raw browser chrome, terminal noise, placeholder framework names, or status text that would not exist in the real app.
   - For app demos, visualizing the app inside a phone or device frame is often stronger than showing a local browser address bar.
   - Make text fit at the target resolution; inspect every major frame for overlaps, clipped labels, unreadable small type, and dead space.

4. Use live browser or Telegram references when useful.
   - If the user provides a signed-in browser/session, use Chrome DevTools, the in-app Browser, or Computer Use to inspect real UI details, timing, copy, spacing, screenshots, or screen recordings.
   - For Little Living Apps Telegram demos, the live reference may be `https://web.telegram.org/k/#@LilLivinAppBot`.
   - Treat live Telegram content as reference material. Avoid exposing private messages, tokens, user IDs, or unrelated chats in final assets.
   - Do not make the final render depend on a live web service unless the user explicitly wants a real recording.

5. Capture with Playwright.
   - Serve the HTML mockups from a tiny local static server rather than opening files directly; this keeps asset paths and video capture reliable.
   - Use Playwright `recordVideo` at the final viewport size, commonly `1280x720` at `deviceScaleFactor: 1`.
   - Generate preview screenshots at important timestamps before rendering the full video. Show the user the preview frames or contact sheet when approval is part of the task.
   - Save the Playwright recording into `capture/`, copy the selected source video into `public/` for Remotion, and remove raw temporary recording names.
   - If headless Chromium is blocked by local macOS/sandbox permissions, rerun the capture with the environment's approved escalation path instead of rewriting the pipeline.

6. Compose and render with Remotion.
   - Use Remotion for final timing, fades, overlays, crop/scale, format control, and repeatable MP4/WebM renders.
   - A simple composition can load the Playwright source via `OffthreadVideo` and `staticFile()`, then add only the polish that belongs in the edit.
   - Set explicit duration and fps. For a 10 second loop, use 300 frames at 30 fps.
   - Render MP4 H.264 and WebM. Tune CRF for a sharp but README-friendly file size.

7. Postprocess with ffmpeg.
   - Strip audio tracks even if the source should be silent: final README/social hero videos should be video-only unless the user requested sound.
   - Extract a poster/final-frame PNG from the hold near the end.
   - Generate a GIF fallback only as a fallback, not as the primary asset.
   - Check metadata after rendering: duration, dimensions, fps, codec, stream count, and file size.

8. Iterate before expensive rerenders.
   - When the user is refining copy, timing, layout, or visual framing, update HTML/CSS/JS first and show preview frames/final frame.
   - Only rerun the full capture/render/postprocess chain after the user approves the visual direction or the requested change requires motion review.
   - After approval, rebuild all deliverables from source so MP4, WebM, GIF, poster, and embed snippet agree.

## Implementation Notes

- Use local dependencies inside the staging directory when the host project should not own video tooling:

```bash
npm install --prefix video-assets-staging remotion @remotion/cli react react-dom @ffmpeg-installer/ffmpeg
```

- Typical package scripts:

```json
{
  "scripts": {
    "preview": "node scripts/preview.mjs",
    "capture": "node scripts/capture.mjs",
    "render:mp4": "remotion render src/index.ts HeroVideo output/hero.mp4 --codec=h264 --crf=18 --overwrite",
    "render:webm": "remotion render src/index.ts HeroVideo output/hero.webm --codec=vp8 --crf=20 --overwrite",
    "postprocess": "node scripts/postprocess.mjs",
    "build": "npm run capture && npm run render:mp4 && npm run render:webm && npm run postprocess"
  }
}
```

- Prefer `@ffmpeg-installer/ffmpeg` when system ffmpeg is missing or when the staging project should be portable.
- If the final video is for GitHub Markdown, provide an embed snippet using `<video autoplay loop muted playsinline poster="...">` with MP4 and WebM sources, plus concise alt/fallback text.
- In Codex desktop, show local preview images or video with Markdown media tags using absolute filesystem paths.

## Quality Checklist

- The core message is clear without audio.
- The loop has an end-frame hold and does not feel jittery when repeated.
- MP4 and WebM are the primary outputs; GIF is fallback only.
- Final files are silent or video-only unless audio was requested.
- No private data, access tokens, unrelated chats, dev URLs, or accidental framework/tool labels appear onscreen.
- Text is readable, aligned, and not clipped at the final resolution.
- Motion is purposeful: speed-ramp dull build/scaffold sections, keep human-visible interactions readable.
- Preview frames, final poster, and video metadata have been verified.
- If repository files were touched, run the repository's normal checks and report any unrelated dirty files left untouched.

## Handoff

Report the key output paths, formats, dimensions, duration, file sizes when useful, and the validation performed. Keep source assets in staging so the user can request targeted changes without rebuilding the concept from scratch.
