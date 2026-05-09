# Company Brain Agent Contract

This repository is an Obsidian-compatible LLM wiki for company knowledge. It follows the LLM Wiki pattern: raw sources are immutable, generated wiki pages are maintained by the LLM, and this file defines the operating rules for every session.

## Directory Map

- `raw/` contains immutable source material: clipped articles, email exports, call transcripts, notes exports, PDFs, screenshots, and other originals.
- `raw/assets/` contains downloaded images and attachments referenced by raw sources.
- `wiki/` contains LLM-maintained markdown pages.
- `wiki/index.md` is the content catalog. Read it first when answering questions or planning edits.
- `wiki/log.md` is the append-only chronological record of ingests, queries, lint passes, and major maintenance.
- `wiki/sources/` contains one generated source note per ingested source.
- `wiki/companies/`, `wiki/people/`, `wiki/projects/`, `wiki/products/`, `wiki/decisions/`, and `wiki/concepts/` contain synthesized topic pages.

## Hard Rules

- Do not edit files under `raw/`. Treat them as source of truth.
- Do not connect to Gmail, notes, calendar, Slack, Drive, or other external systems unless the user explicitly asks for that specific import.
- Prefer curated drops: the user places one or more sources in `raw/`, then asks for ingestion.
- Preserve provenance. Factual claims added to `wiki/` should point back to the relevant source note or raw source path.
- Keep generated pages concise, linked, and updateable. Avoid duplicating long source text.
- When updating existing wiki pages, read the current page first and integrate new information instead of appending disconnected summaries.
- If a new source conflicts with an existing wiki claim, preserve both claims, identify the conflict, and note which source supports each side.
- Use plain markdown that works well in Obsidian and git.

## Naming Conventions

- Use lowercase kebab-case filenames, for example `acme-corp.md` or `pricing-strategy.md`.
- Each generated page starts with YAML frontmatter:

```yaml
---
type: company | person | project | product | decision | concept | source | synthesis
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - raw/path-or-wiki-source-note.md
---
```

- Use standard markdown links for important cross-references, for example `[Pricing Strategy](concepts/pricing-strategy.md)`.
- Keep source notes in `wiki/sources/` and name them after the raw file or source title.

## Ingest Workflow

1. Confirm which source or sources under `raw/` should be ingested.
2. Read the raw source without modifying it.
3. Create or update a source note in `wiki/sources/` with:
   - source path
   - date ingested
   - short summary
   - key claims
   - entities, projects, products, decisions, and concepts mentioned
   - open questions or contradictions
4. Update relevant pages across `wiki/`.
5. Update `wiki/index.md` with new or changed pages.
6. Append a dated entry to `wiki/log.md`.
7. Report what changed and any unresolved questions.

## Query Workflow

1. Read `wiki/index.md`.
2. Search `wiki/` for relevant pages.
3. Read the pages needed to answer the question.
4. Answer with citations to wiki pages or raw sources.
5. If the answer is durable and useful, offer to save it as a synthesis page or update an existing page.

## Lint Workflow

Periodically check the wiki for:

- stale claims superseded by newer sources
- contradictions across pages
- orphan pages with no useful inbound or outbound links
- important entities or concepts mentioned without pages
- missing source provenance
- duplicate pages or naming drift
- gaps that should be filled by new curated sources

Append lint results to `wiki/log.md` and update `wiki/index.md` if pages are added, renamed, or materially changed.

## Access Policy

- Phase 1: curated local sources only.
- Phase 2: reviewed imports from connected apps only after the user asks for a specific search or source class.
- Phase 3: recurring or broader sync only after the user approves a mature workflow.

