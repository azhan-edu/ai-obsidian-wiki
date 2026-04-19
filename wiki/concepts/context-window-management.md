# Context Window Management

The context window is the total amount of information Claude can hold in a single session. As a session grows longer, older details become harder to retrieve — a phenomenon called **context fading** (sometimes "contextro").

## Symptoms of context fading
- Claude starts missing or misremembering earlier instructions or results
- Responses become less coherent with the overall task history
- Claude itself may prompt you to clear or compact context

## Mitigation strategies

**Context compaction** (`/compact`): Claude Code summarizes the conversation history and replaces raw chat history with a compressed summary. You can supply a custom summarization prompt to control what is preserved:
```
/compact focus on current architecture and latest API changes
```
Only use when you genuinely need earlier context but the chat has grown too large. Avoid using it as a routine habit — it signals the task was too complex for one session.

**Context clearing**: Wipes the session context entirely. Useful when starting a truly independent task.

**Parallel terminals with `-w`**: Each terminal gets a clean context window. Independent tasks don't pollute each other. The most reliable way to avoid context fading altogether for unrelated work. See [[concepts/claude-code-agent-patterns]].

**Subagents**: Claude Code can offload subtasks to subagents, each with their own isolated context window. Reduces load on the main agent's context.

## Practical rule
For any session expected to run long or touch many files, prefer the Operator pattern (multiple terminals) or Subagent pattern over a single growing session.

## See also
- [[concepts/claude-code-agent-patterns]]
- [[concepts/claude-code-practical-tips]]
- [[sources/top-4-ways-manage-claude-code-agents]]
- [[sources/claude-code-guide-hacks-techniques-secrets]]
