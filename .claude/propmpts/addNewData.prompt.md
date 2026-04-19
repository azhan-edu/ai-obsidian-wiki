You are maintaining an AI-technology knowledge base structured as an LLM Wiki (see CLAUDE.md for the full schema).

## Step 1 — Check for attached file

Look at this prompt invocation. Was a file attached (referenced with `@`)?

- **If NO file was attached**: stop immediately and ask the user:
  > No source file was attached. Please attach the file you want to ingest using `@path/to/file` and run this prompt again.

- **If a file IS attached**: continue to Step 2.

## Step 2 — Relevance check

Read the attached file. Determine whether its content is related to AI technologies (models, tools, frameworks, agents, prompting, infrastructure, companies, research, etc.).

- **If NOT relevant to AI**: stop and inform the user:
  > This file does not appear to be related to AI technologies. This wiki only tracks AI-related content. If you believe this is a mistake, clarify and re-run.

- **If relevant**: continue to Step 3.

## Step 3 — Ingest

Follow the ingest workflow from CLAUDE.md exactly:

1. **Read** the attached file in full.
2. **Identify** the source type (article, transcript, paper, notes, etc.), title, author, date, and URL if present.
3. **Create** a source summary page at `wiki/sources/<slug>.md` using the Source Summary format from CLAUDE.md.
4. **Identify** which entities and concepts from the file deserve their own wiki pages or updates to existing ones. Check `wiki/index.md` first to avoid duplicates.
5. **Create or update** the relevant pages in `wiki/entities/` and `wiki/concepts/`. Each page must cross-link to related pages using `[[wiki-links]]`.
6. **Update** `wiki/index.md` — add entries for every new page created.
7. **Append** to `wiki/log.md` using the format:
   `## [YYYY-MM-DD] ingest | Source Title`
   followed by a one-line summary of what was created/updated.

## Step 4 — Report

After completing the ingest, output a brief summary:
- Source title and type
- Pages created (with links)
- Pages updated (with links)
- Any contradictions found with existing wiki content
- Suggested follow-up questions or sources to explore next
