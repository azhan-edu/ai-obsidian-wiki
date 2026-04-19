# Claude Code Subscription Plans

Claude Code can run in two modes: via **API key** (pay-per-token) or via an **Anthropic subscription** (monthly flat fee with rate limits).

## API key mode
- Pay only for tokens actually consumed
- Can be configured to use any LLM with a Claude-compatible API (or OpenAI-format with an adapter)
- **Not recommended for heavy use** — Opus-class models can cost $20+ in 20 minutes on a complex task
- Best for: occasional, simple tasks

## Subscription mode

| Plan | Price | Limits | Best for |
|---|---|---|---|
| Pro | $20/mo | Moderate — Sonnet only, resets every 5h | Light to moderate daily coding |
| Pro+ (estimated) | $100/mo | ~5× Pro | Full project coding without interruptions; Opus access with care |
| Max | $200/mo | ~4× Pro+ | Continuous professional use; unlimited-feeling on any model |

**Sonnet** (currently Sonnet 4.5/4.6) is the top benchmark model for coding. The $20 plan is sufficient unless sessions exceed ~5 hours.

**Opus** is much larger and more expensive — the $100 plan can hit Opus limits; the $200 plan is needed for unconstrained Opus use.

**Practical note from source**: author uses $20/mo normally and upgrades temporarily for large projects or experiments, then downgrades again.

## Competitors (alternative tools)

| Tool | Cost | Model | Notes |
|---|---|---|---|
| Codex CLI | Free with ChatGPT Plus ($20) | GPT-5, GPT-5 Codex High | Good if already on ChatGPT; weaker for heavy coding |
| Gemini CLI | Free | Gemini 2.5 Pro | Best free option; recommended for first-time vibecoders |
| Qwen Code (Qncode) | Free | Qwen | Slightly below Gemini; fallback if Gemini is inaccessible |

## See also
- [[concepts/claude-code-practical-tips]]
- [[sources/claude-code-guide-hacks-techniques-secrets]]
