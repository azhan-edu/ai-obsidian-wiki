# Claude Code Agent Patterns

Four patterns for orchestrating Claude Code agents, ordered from simplest to most powerful. Each has a different token cost, coordination overhead, and appropriate use case.

## Pattern 1 — Sequential Flow
Single terminal, single session. Tasks build on each other in shared context. Claude Code internally spawns subagents to offload work, but from the user's perspective it's one dialog.

**When to use**: Simple, dependent tasks where each step relies on the previous result.  
**Limit**: Context window fills over long sessions, leading to context fading (the model starts missing earlier details). Resolved by context compaction. See [[concepts/context-window-management]].

## Pattern 2 — Operator (Parallel Terminals)
User opens multiple terminal sessions, each running an independent Claude Code instance. Use the `-w` flag to create isolated git worktrees so instances don't interfere.

```bash
claude -w "implement onboarding flow"
claude -w "fix bug on settings page"
```

Each terminal has its own clean context window and its own branch. The human acts as the orchestrator — decides what goes into each terminal and merges results.

**When to use**: Independent tasks with no shared state. No inter-agent communication needed.  
**Limit**: Human must manually coordinate, copy results, and decide what to merge.

## Pattern 3 — Subagent Pattern
Within a single session, Claude Code automatically breaks a task into subtasks and distributes them across parallel subagents (defined in the `.claude/` folder). Each subagent has its own context window.

- Maximum **10 subagents in parallel**; extras are queued.
- Subagents **cannot communicate with each other** — they only report back to the main agent.
- The main agent acts as the decision center, passing context up and down.

**When to use**: Complex tasks that can be decomposed into independent pieces without requiring inter-agent coordination.  
**How to trigger**: Either Claude decides automatically based on subagent descriptions, or you specify in the prompt which subagents to use. **Important**: Claude often skips agents unless you explicitly name them in the prompt — always mention them by name.

### Configuring agents
Agents live in `.claude/agents/` — one file per agent. Use **manual configuration** (not auto-config, which generates low-quality prompts). Each agent config defines:
- System prompt (role + instructions)
- Trigger condition (when Claude should invoke it)
- Allowed tools (read files, run commands, etc.) — assign only what the agent actually needs

Example agents from practice: a **tester** (tools: read files + run commands, runs `npm run build` and interprets results) and a **frontend developer** (tools: read + edit files only). Agents can run in parallel when tasks are independent; otherwise they queue automatically.

Add MCP servers to specific agent prompts when those agents need documentation access (e.g., give the frontend agent access to Context7).

## Pattern 4 — Agent Teams (Experimental)
Multiple full Claude Code instances share a common task list and can pass context directly to each other — not just to a team leader. Released with Opus 4.6; must be enabled via a flag in the JSON settings file (environment variable).

**Token cost**: ~5–7× higher than a single session due to constant context exchange via the shared task list.  
**When to use**: Only for complex projects where subagents or single sessions genuinely can't handle the coordination required.  
**Status**: Experimental as of April 2026.

## Decision guide

| Situation | Pattern |
|---|---|
| Tasks depend on each other | Sequential Flow |
| Tasks are independent, you want control | Operator |
| Tasks can be parallelized, let Claude coordinate | Subagent |
| Agents need to share findings with each other | Agent Teams |

## See also
- [[concepts/context-window-management]]
- [[concepts/claude-code-practical-tips]]
- [[concepts/claude-code-mcp-servers]]
- [[sources/top-4-ways-manage-claude-code-agents]]
- [[sources/claude-code-guide-hacks-techniques-secrets]]
