# Free AI Tools — built by Muhammad Altaf

A collection of free, in-browser AI tools that run live on [AI Tech Track](https://aitechtrack.com/free-ai-tools/) — 61 tools in total. This repo holds the flagship builders: the prompt generators for image, video and music, the general-purpose prompt builders, an LLM API cost calculator, and a YouTube title generator.

Every tool here runs **entirely in the browser**. There is no server, no API key and no AI model behind them — each one is a carefully built vocabulary/template assembler in vanilla JavaScript that turns structured choices into a ready-to-paste output. Open any tool's `.html` file in a browser and it works, exactly as it does on the live site.

## Tools in this repo

| Tool | What it does | Live tool |
|---|---|---|
| [AI Image Prompt Builder](ai-image-prompt-builder/) | Builds image prompts shaped for Gemini (Nano Banana), Midjourney, DALL·E, Stable Diffusion and Flux — plus an edit-my-photo mode, one-click preset scenes and build history | [Use it live](https://aitechtrack.com/free-ai-tools/ai-image-prompt-builder/) |
| [AI Video Prompt Builder](ai-video-prompt-builder/) | Builds video prompts in cinematography order for Veo 3, Sora, Runway, Kling, Hailuo (MiniMax), Luma and Pika — with preset shots, an image-to-video mode and optional JSON output | [Use it live](https://aitechtrack.com/free-ai-tools/ai-video-prompt-builder/) |
| [Suno AI Music Prompt Builder](suno-ai-music-prompt-builder/) | Assembles a Suno style prompt and a structured lyrics sheet (verse/chorus tags, BPM, vocals, instruments, exclusions) from pick-lists | [Use it live](https://aitechtrack.com/free-ai-tools/suno-ai-music-prompt-builder/) |
| [AI Prompt Generator](ai-prompt-generator/) | A template builder that assembles a complete AI prompt from profession, task, tone and output-format choices, with a worked example and download | [Use it live](https://aitechtrack.com/free-ai-tools/ai-prompt-generator/) |
| [Writing Prompt Generator](writing-prompt-generator/) | Draws from a built-in bank of 75 original writing prompts organised by grade band and five prompt types, with a fresh prompt on every click | [Use it live](https://aitechtrack.com/free-ai-tools/writing-prompt-generator/) |
| [LLM API Cost Calculator](llm-api-cost-calculator/) | Estimates monthly LLM API spend across OpenAI, Anthropic, Google, DeepSeek, Mistral and xAI models, with a comparison table and shareable links | [Use it live](https://aitechtrack.com/free-ai-tools/llm-api-cost-calculator/) |
| [YouTube Title Generator](youtube-title-generator/) | Generates title ideas from proven formulas, each with a character-count check and a phone-truncation preview, plus per-title copy and copy-all | [Use it live](https://aitechtrack.com/free-ai-tools/youtube-title-generator/) |

## Tech notes

- **Vanilla JavaScript, zero dependencies** — no frameworks, no build step, no network calls.
- Each tool is a single self-contained HTML file (inline CSS + JS), the same block that runs inside its WordPress page.
- All state is in-page only; nothing is stored or sent anywhere.
- Pricing data for the cost calculator lives in a JSON block inside the file, stamped with the date it was last checked.

## Author

**Muhammad Altaf** — Generative AI Developer & SEO Expert
Founder of [AI Tech Track](https://aitechtrack.com) · [LinkedIn](https://www.linkedin.com/in/muhammad-altaf379)
