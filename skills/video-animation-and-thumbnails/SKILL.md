---
name: video-animation-and-thumbnails
description: Generic creative skill for producing short-form vertical explainer videos, animated business-flow diagrams, talking-head backgrounds and high-impact portrait or widescreen thumbnails using reusable templates, reference photos and single-pass quality checks.
---

# Creative Skill: Video, Animation and Thumbnails

Use this skill to produce short-form animated explainers, process-flow visuals, talking-head background videos and scroll-stopping thumbnails for social media, course marketing or presentations. Replace bracketed placeholders with your brand style.

## Part 1: Animated Videos and Talking-Head Backgrounds

### Core Design Principles
- **Format**: 9:16 vertical (`1080x1920`, 30fps, H.264 MP4) for Reels, TikTok, Shorts and LinkedIn vertical video, or 16:9 landscape (`1920x1080`) for YouTube and slide decks.
- **Talking-head safe zone**: When the animation sits behind a talking-head speaker, keep the bottom third completely clear (clean background only, no text, icons or connectors) so the speaker never covers key information.
- **Visual style**: High-contrast, clean layout matching `[Brand Style]` (for example: bright flat sticker-collage cards on a light textured background, or bold dark-mode editorial). Avoid decorative elements overlapping headlines.
- **Fast pacing**: Keep transitions brisk so viewers stay hooked (roughly 1.5 to 2 seconds per step, around 15 to 20 seconds total for a 6 to 7 step flow, rather than slow 40-second animations).
- **Audio**: Use subtle, clean sound effects (soft clicks and pops timed to each step reveal) with no background music when the video sits behind a voiceover or talking head.

### Reusable Production Workflow
1. **Lock the brief first (4 quick decisions)**: Aspect ratio, talking-head safe zone (bottom third clear or full frame), visual style and palette and audio (clicks and pops only, voiceover ready or silent).
2. **Script and step breakdown**: Distil the process into 5 to 7 short steps with punchy titles (2 to 4 words) and short subtitles (4 to 7 words). Pair with a strong 1-sentence hook, crisp walkthrough and clear call to action if a talking-head script is needed.
3. **Template-driven rendering**: Keep a reusable template folder containing `template.html` (data-driven HTML/SVG layout), `render_flow.py` (CLI script for parallel frame capture, timed sound synthesis and `ffmpeg` muxing) and a small `config.json` per video so new videos render quickly without rebuilding from scratch.
4. **Single-pass QA**: Inspect a mid-animation still and the final-frame still to confirm crisp typography, visible directional arrows and a completely clear bottom-third safe zone, then verify the final MP4 plays smoothly at target duration and audio level.

## Part 2: Thumbnails and Cover Visuals

### Core Thumbnail Principles
- **Define one repeatable house style**: Consistency makes your content recognisable in a feed. For example:
  - **Aspect ratio**: 3:4 portrait (for LinkedIn, TikTok and Reels covers) or 16:9 widescreen (for YouTube).
  - **Background**: Clean, high-contrast solid or subtly lit studio background (such as plain black) so the headline and subject pop immediately.
  - **Headline**: Large, bold condensed uppercase text stacked top left in white, with 1 to 2 key hook words highlighted in `[Accent Colour]` (such as yellow or orange, with an optional subtle underline). Keep headlines to 3 to 6 words max.
  - **Subject**: High-quality photoreal portrait on the right (such as a studio or podcast-microphone shot in a solid-colour outfit), always generated or composed from real reference photos of the speaker rather than inventing their likeness.
- **No clutter**: Avoid tiny body text, busy borders or competing logos. The thumbnail should be readable at mobile feed size in under one second.

### Thumbnail Workflow
1. Gather the video topic, 3 to 6 word hook headline and the speaker's approved reference photo folder.
2. Generate or compose the thumbnail following `[Thumbnail House Style]`.
3. Check legibility at small mobile scale, spelling and likeness accuracy.
4. Use **Canva** if needed to resize or adapt the approved cover for secondary channels.

## Connected Tools That Help
- **Canva**: Resize approved thumbnails, create matching social carousels and build branded slides to promote the finished video.
- **Google Drive**: Store reference photos, reusable animation templates, finished MP4s and thumbnail exports in a shared creative folder.
