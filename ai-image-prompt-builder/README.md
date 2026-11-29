# AI Image Prompt Builder

Builds a finished image prompt from your subject plus pick-list banks — composition, lens, medium, lighting, colour palette, mood and detail — and shapes the output for the model you pick.

**Live tool:** https://aitechtrack.com/free-ai-tools/ai-image-prompt-builder/
**Run it here:** open `ai-image-prompt-builder.html` in any browser.

## Key features

- **Five model outputs** — Gemini (Nano Banana), Midjourney, DALL·E, Stable Diffusion and Flux, each with its own output shape: Midjourney gets its parameter flags (aspect ratio, stylize, negative terms), Stable Diffusion gets a separate negative prompt, Gemini gets a natural-language instruction.
- **"Edit my own photo" mode** — builds an edit instruction for Gemini with "keep unchanged" chips, so the parts of your photo you name stay untouched.
- **One-click preset scenes** that fill every bank and build instantly.
- **Live output** that rebuilds as you change any pick, a **Surprise me** randomiser, and a **build history** (this visit only) with copy and restore.
- **Aspect ratio** for every model, and a length/token readout (a rough estimate for Stable Diffusion).

## How the output works

It is a vocabulary assembler, not an AI: your subject opens the prompt, then the chosen banks are joined in a fixed order and translated into the target model's syntax. Nothing is generated and nothing leaves the browser.
