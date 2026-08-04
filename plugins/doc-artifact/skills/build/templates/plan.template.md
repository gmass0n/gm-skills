---
target: <target-name>
lang: pt|en
created: <YYYY-MM-DD>
audience: internal | customer-facing | both
formats:
  - web | pdf
---

# Doc Artifact Plan — <target>

> This plan is the ONLY source of context for `doc-artifact:build`. Every
> design and content decision it needs is here — nothing is invented at build time.

## Scope

- **Document:** <what this document explains>
- **Audience:** <internal / customer-facing / both — and what that implies for tone/assumed knowledge>
- **Output format(s):** <web artifact | paginated PDF | both>

## Content source

- **Covers a real shipped feature:** yes | no
- If yes:
  - **Screenshot source:** live navigation (Playwright) | user-supplied material
  - If live navigation: **environment** `<dev/staging host>` (non-production, confirmed) · **data prefix** `<qa-<target>->` · **cleanup obligation:** delete every record under the prefix, tear down any local stack started, confirm zero remain.

## Factual audit

- **Run before publish:** yes | no
- If yes: cross-check every behavioral claim against source (`file:line`); classify findings as WRONG / OUTDATED / INCOMPLETE / GAP and resolve before treating content as final.

## Design references

- **User-supplied reference(s):** <site / brand guide / reference document, or "none offered">
- **Researched precedent (if no reference offered):** <2-3 options found via WebSearch/WebFetch, with sources>
- **Adopting from reference:** structure only | structure + palette — <state which, and why>
- **Brand identity extraction:** <static asset provided> | <must be extracted live from `<authoritative source>` via screenshot + computed styles>
- **Logo asset:** <file/URL, or "none — clean cover, no brand mark">

## PDF structure (only if `pdf` in formats)

- **Page size:** `<WxH>px` (default `1170×827`, ≈ A4 landscape)
- **Density:** one idea per page, generously spaced | denser, fewer pages
- **Cover stat cards:** <3-4 key numbers to highlight>
- **Consolidated pages:** <content that reads better grouped, e.g. FAQ grid, or "none">

## Build rules (inherited)

- Never invent a palette, typography, or layout convention not recorded above.
- Load `artifact-design` before writing HTML; apply `build/references/gotchas.md` throughout; apply `build/references/pdf-structure.md` when PDF is in scope.
- Verify the published/rendered result with Playwright before calling it done — never trust the source HTML's mental render.
- `doc-artifact:build` only builds and reports — it does not redefine scope or design decisions made here.
