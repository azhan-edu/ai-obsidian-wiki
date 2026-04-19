# Source: Claude Code's AI Coding Guide: Hacks, Techniques, and Secrets
- **Type**: YouTube video transcript
- **Author**: Oleg (Webcoder channel)
- **Topic**: Practical Claude Code usage — setup, workflow, agents, MCP, pricing

## Summary
A hands-on guide to Claude Code based on ~3 months of real project usage across ~50 pet projects and enterprise deployments. Covers everything from installation to advanced agent configuration, MCP integration, and subscription cost optimization.

## Key takeaways
- Use `@file` references in prompts to give Claude precise context; without them Claude guesses
- Keep a `CLAUDE.md` rules file — it's appended to every prompt automatically; use `init` to generate from code
- Break complex tasks into the smallest possible subtasks; don't rely on Claude to decompose for you
- Use Planning Mode (Shift+Tab) before complex prompts to preview the implementation plan
- Enable Thinking Mode (Tab, or keywords like "think hard", "ultra think") for hard tasks — costs more tokens
- Never let Claude run the dev server — add `never run npm run dev` to CLAUDE.md, use `npm run build` for error checking instead
- `compact` command summarizes the chat to reclaim context; you can write a custom summarization prompt
- Agents live in `.claude/agents/` — configure manually, not with auto-config; assign tools explicitly
- API key mode is expensive for heavy use; $20/mo subscription is sufficient for moderate sessions on Sonnet
- Top recommended MCPs: Context7 (docs), Postgres (read-only DB access), TestSprite (automated testing), Supabase (full DB ops)

## Pages updated / created
- [[sources/claude-code-guide-hacks-techniques-secrets]] (this page)
- [[concepts/claude-code-mcp-servers]] (new)
- [[concepts/claude-code-subscription-plans]] (new)
- [[concepts/claude-code-practical-tips]] (new)
- [[concepts/claude-code-agent-patterns]] (updated — agent config details)
- [[concepts/context-window-management]] (updated — compact command detail)
