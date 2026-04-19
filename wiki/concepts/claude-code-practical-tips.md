# Claude Code Practical Tips

Hands-on techniques for working effectively with Claude Code day-to-day.

## CLAUDE.md rules file
A `CLAUDE.md` file in your project root is appended to every prompt automatically. Use it for:
- Repeating instructions that apply to all tasks ("never run npm run dev")
- Build verification: `run npm run build after any code change` — catches compilation errors without starting the server
- Stack description, main pages, architecture notes

Generate a starter file from your existing code:
```bash
claude init
```

## File referencing with `@`
Always use `@filename` in prompts to point Claude at specific files. Without it, Claude guesses which files to look at — slower and less precise.

```
@src/components/Timer.tsx Refactor this to use a custom hook
```

## Task decomposition
Break every complex task into the smallest independent subtasks. Run them one at a time. Claude's built-in decomposition is unreliable for large tasks — it may miss steps or implement parts incorrectly.

Rule of thumb: if you were doing the task yourself, could you do it without asking any clarifying questions? If not, add that context to the prompt.

## Prompt quality
Write prompts as if briefing a hired programmer:
- Describe the full flow when reporting a bug: what was launched, where was clicked, what error appeared
- Don't paste raw logs without explanation
- If Claude misunderstands, roll back (chat + code) and try again with more detail — don't patch on top

## Planning Mode
Press **Shift+Tab** before writing a prompt to enter Planning Mode. Claude produces a step-by-step implementation plan without writing any code. Review and approve before proceeding.

## Thinking Mode
Two ways to enable:
1. Press **Tab** — toggles thinking on/off (shown as "thinking on" label)
2. Use keywords in the prompt: `think`, `think hard`, `ultra think`

Higher thinking intensity = more tokens. Use for genuinely complex tasks; turn off for simple ones. `ultra think` is the most expensive — don't use by default.

Approximate cost order: `off` < `think` < `think hard` < `ultra think`

## Context management
- **`/clear`**: wipe session context before a new independent task. Prevents old task context from polluting new prompts.
- **`/compact`**: AI-summarizes the current chat, replaces it with a compressed version. Add a custom prompt to control what's preserved:
  ```
  /compact focus on current architecture and latest API changes
  ```
  Use only when you genuinely need earlier context but the chat is too large. See [[concepts/context-window-management]].

## Image input
Paste screenshots directly into Claude Code with **Ctrl+V** (copy screen region first on Mac: Ctrl+Cmd+Shift+4). Useful for fixing visual bugs without describing them in text.

## Resuming a closed session
```bash
claude --continue
```
Picks up the last session where it left off.

## Git workflow
- Commit frequently — before and after significant changes
- Use git as the rollback mechanism, not Claude's built-in `rewind` command (rewind is opaque and can lose history on important projects)
- Generate `.gitignore` via Claude: `Please generate a gitignore for a Next.js project`

## Preventing runaway dev servers
Add to CLAUDE.md:
```
never run npm run dev
run npm run build after any code change to check for compilation errors
```
Prevents accumulation of orphaned server processes on different ports.

## See also
- [[concepts/context-window-management]]
- [[concepts/claude-code-agent-patterns]]
- [[concepts/claude-code-mcp-servers]]
- [[concepts/claude-code-subscription-plans]]
- [[sources/claude-code-guide-hacks-techniques-secrets]]
