# Source: Top 4 Ways to Manage Claude Code Agents (And When)
- **Type**: YouTube video transcript
- **URL**: https://www.youtube.com/watch?v=9sWQ7meCqC4
- **Topic**: Claude Code multi-agent orchestration patterns

## Summary
A practical walkthrough of four progressively advanced patterns for running Claude Code agents. The core argument: most people use Claude Code sequentially in one session, but parallel and collaborative agent setups save enormous amounts of time.

## Key takeaways
- Single-session sequential work is the least efficient approach at scale
- Parallel terminals (with `-w` worktree flag) are a fast, low-overhead way to parallelize independent tasks
- Claude Code's built-in subagent system handles parallelism automatically within a single session (max 10 at once)
- Agent Teams is a new experimental feature (released with Opus 4.6) enabling agents to communicate via a shared task list — but costs 5–7× more tokens

## Pages updated
- [[concepts/claude-code-agent-patterns]]
- [[concepts/context-window-management]]
