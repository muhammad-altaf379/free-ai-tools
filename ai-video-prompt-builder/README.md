# AI Video Prompt Builder

Builds a video prompt in cinematography order — subject and action first, then shot, camera movement, lighting, style, mood and speed — and shapes it for the video model you pick.

**Live tool:** https://aitechtrack.com/free-ai-tools/ai-video-prompt-builder/
**Run it here:** open `ai-video-prompt-builder.html` in any browser.

## Key features

- **Seven models** — Veo 3 / Google Flow, Sora, Runway, Kling, Hailuo (MiniMax), Luma and Pika, each with per-model defaults for duration and aspect ratio.
- **Per-model negative handling** — models with a negative field (Veo 3, Kling, Runway, Pika) get a separate negative prompt; models without one (Sora, Luma, Hailuo) get the exclusions folded into the prompt as an "Avoid …" line. Hailuo camera moves are written as `[bracket]` commands, and Pika's aspect ratio is shown as a setting to apply in Pika.
- **Audio/dialogue line** for Veo and Sora.
- **Preset shots** that fill every bank and build instantly, an **image-to-video mode** ("Animate this image…"), a **Surprise me** randomiser, **live output**, **build history**, and a word/character readout.
- **Optional JSON output** — the same build as a structured object (model, subject, action, shot, camera, lighting, style, mood, speed, duration, aspect ratio, audio, avoid list).

## How the output works

It is a vocabulary assembler, not an AI: your own words for subject and action open the prompt, the pick-list banks follow in a fixed cinematography order, and the result is translated into the selected model's conventions. Everything runs client-side.
