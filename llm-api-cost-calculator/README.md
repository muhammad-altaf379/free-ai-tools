# LLM API Cost Calculator

Estimates what an LLM workload costs per month across the major providers, so you can compare models on price before you build.

**Live tool:** https://aitechtrack.com/free-ai-tools/llm-api-cost-calculator/
**Run it here:** open `llm-api-cost-calculator.html` in any browser.

## Key features

- **Models from six providers** — OpenAI, Anthropic, Google, DeepSeek, Mistral and xAI — priced per million tokens (input/output), with the pricing held in a JSON block inside the file, stamped with the date it was checked (2026-11-28).
- Enter your requests and token volumes and get a **monthly estimate**, plus a **per-1,000-requests** figure.
- **Comparison table** across models with each model's cost relative to the cheapest, and a copyable table.
- **Shareable links** — your inputs are encoded in the URL, with a Copy link button, so a comparison can be sent to someone else exactly as you set it up.
- A "ways to lower this bill" strip with practical levers (model choice, prompt size, caching-style usage).

## How the output works

Plain arithmetic on published per-token prices: requests × tokens × the provider's rates. The formula is printed on the tool itself. Prices change — the JSON block carries dated price-change entries, and the checked date is shown so you know how fresh the numbers are.
