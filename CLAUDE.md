# Wiki Schema

This is the schema for this LLM Wiki. It governs how Claude Code reads, writes, and maintains the wiki. Update this file as you develop conventions that work for your domain.

## Directory Structure

```
raw/          ← immutable source documents (never modify)
  assets/     ← downloaded images referenced by sources
wiki/         ← LLM-maintained markdown pages (you write all of this)
  entities/   ← pages about specific people, orgs, products, events
  concepts/   ← pages about ideas, topics, themes, methods
  sources/    ← one summary page per ingested source
  syntheses/  ← analyses, comparisons, and query results worth keeping
  index.md    ← catalog of all wiki pages, updated on every ingest
  log.md      ← append-only chronological record of all operations
```

## Conventions

- All wiki pages use standard markdown. No special syntax required.
- Every page should have a `# Title` header as the first line.
- Use `[[wiki links]]` (Obsidian-style) to cross-reference other wiki pages.
- Entity and concept pages should list related pages at the bottom under `## See also`.
- Source summary pages should start with a metadata block: original title, author, date, URL if applicable.

## Operations

### Ingest
When given a new source to process:
1. Read the source in full.
2. Discuss key takeaways with the user.
3. Create a summary page in `wiki/sources/`.
4. Update or create relevant pages in `wiki/entities/` and `wiki/concepts/`.
5. Update `wiki/index.md` with any new pages.
6. Append an entry to `wiki/log.md` in the format: `## [YYYY-MM-DD] ingest | Source Title`.

### Query
When answering a question:
1. Read `wiki/index.md` to identify relevant pages.
2. Read the relevant pages.
3. Synthesize an answer with citations (link to wiki pages, not raw sources).
4. If the answer is valuable, offer to file it as a new page in `wiki/syntheses/`.

### Lint
When asked to health-check the wiki:
- Look for contradictions between pages.
- Find orphan pages (no inbound links from other wiki pages).
- Find concepts mentioned inline but lacking their own page.
- Flag stale claims that newer sources may have superseded.
- Suggest new sources or questions to investigate.

## Page Formats

**Entity page** (`wiki/entities/name.md`):
```
# Name
One-paragraph description.

## Key facts
- ...

## Role in [domain]
...

## See also
- [[related-page]]
```

**Concept page** (`wiki/concepts/topic.md`):
```
# Topic
Definition and explanation.

## Key aspects
...

## In context of this wiki
...

## See also
- [[related-page]]
```

**Source summary** (`wiki/sources/title.md`):
```
# Source: Title
- **Author**: ...
- **Date**: ...
- **URL**: ...

## Summary
...

## Key takeaways
- ...

## Pages updated
- [[entity-or-concept]]
```

**Synthesis page** (`wiki/syntheses/topic.md`):
```
# Analysis: Topic
- **Created**: YYYY-MM-DD
- **Query**: the question that prompted this

## Findings
...

## Sources drawn from
- [[source-page]]
```
