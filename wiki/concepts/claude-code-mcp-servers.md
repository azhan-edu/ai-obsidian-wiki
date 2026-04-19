# Claude Code MCP Servers

MCP (Model Context Protocol) is a protocol for providing external tools to LLMs. In Claude Code, MCP servers give the model access to databases, documentation, testing services, and other external systems beyond the filesystem.

## Adding an MCP server

```bash
claude mcp add <name> <command>
# example:
claude mcp add blender uvx blender-mcp
```

Check connected servers and their available actions:
```bash
claude mcp
```

Any JSON config from an MCP server's docs can be converted to Claude Code format manually. Search for configs with `<tool-name> MCP` on GitHub or mcp.so repositories.

## Recommended servers for AI/dev work

### Context7
Provides up-to-date library documentation to the model. Drastically reduces hallucinated API calls and outdated code patterns. Essential for projects using less-common or fast-moving libraries.
- Add to CLAUDE.md rules or agent prompts: "Use Context7 if you need library documentation or code examples"
- Optional: register on context7.com for higher rate limits and an API key

### Postgres MCP
Connects to a Postgres database in **read-only mode**. Lets the model query and reason over production data without risk of writes. Useful for analysis when the schema is large and complex.

### TestSprite MCP
Acts as an automated outsourced tester. Generates test cases, runs them, and returns a report. Supports both frontend and backend testing. Can be triggered automatically via CLAUDE.md rules or agent prompts after any code change.
- Input: code diff + PRD (Product Requirements Document)
- Output: test report with pass/fail per case and generated test code
- Has a free starter plan (1 month)

### Supabase MCP
Full read-write access to a Supabase (Postgres-based) project — tables, functions, row-level security, etc. Enables very fast Next.js + Supabase development.
- **Caution**: unlike Postgres MCP this allows writes. Do not use against production without explicit safeguards.

### Blender MCP
Allows Claude Code to create and modify 3D models in Blender in real time. Requires the Blender MCP add-on installed and the server running inside Blender.

## Scope

MCPs can be configured at two levels:
- **Project level**: only available in the current project
- **Global level**: available across all projects

## See also
- [[concepts/claude-code-agent-patterns]]
- [[concepts/claude-code-practical-tips]]
- [[sources/claude-code-guide-hacks-techniques-secrets]]
