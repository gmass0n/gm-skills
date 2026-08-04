---
name: plan
description: Create a self-contained plan for a designed product document.
disable-model-invocation: true
---

# Doc Artifact Plan

*You have already been invoked; these instructions are now active context, not a pending action. Do not call the Skill tool to invoke this skill again.*

Create `docs/doc-artifact/<target>/plan.md`: the complete contract for a later, explicit `$doc-artifact:build` invocation. Write the interview and plan in the user's language; set `lang: pt|en` in its frontmatter. Only write below `docs/doc-artifact/<target>/`; do not build, publish, or write any HTML.

## Contract

- Never invent a color palette, typography system, or layout convention. Every design decision in the plan traces to either a user-supplied reference or researched market precedent — never to assumption.
- Resolve uncertainty with one recommended, enumerated question at a time. Never guess audience, output format, data source, or whether a real screenshot is required versus available.
- If the document covers a shipped feature, real screenshots require either live navigation (Playwright, non-production only) or content the user already has — never a fabricated mockup presented as a real capture.
- Offer the factual audit explicitly; skipping it is a valid, recorded answer, not a default.

## Workflow

1. Establish scope: audience (internal/customer-facing/both), output format (web artifact, paginated PDF, or both), and whether the content covers a real shipped feature or is conceptual. If PDF is in scope, read [pdf-structure.md](../build/references/pdf-structure.md) now so page-count and density questions are grounded, not guessed.
2. If the content covers a real feature: ask whether to navigate the live application for screenshots or use material the user already has. If live navigation, confirm the environment is non-production and agree on an isolated data prefix (e.g. `qa-<target>-`) plus the cleanup obligation.
3. Ask whether to run a factual audit before the content is treated as final: cross-check every behavioral claim against source (`file:line`), flagging WRONG / OUTDATED / INCOMPLETE / GAP. Record the answer either way.
4. Gather design references: ask for an existing site, brand guide, or reference document. If none is offered, search actively (WebSearch/WebFetch) for market-standard patterns for this document type and propose 2-3 concrete options with sources. If the user points at a reference document for structure, ask explicitly whether its palette should also be adopted, or only its structure — these are independent decisions.
5. If a real brand is involved and no static brand asset is available, record that identity must be extracted live (screenshot + computed styles) from an authoritative source rather than approximated from memory.
6. Ask density/page-count preference when PDF is in scope (generously spaced one-idea-per-page vs. denser fewer-page).
7. Render [plan.template.md](../build/templates/plan.template.md) with everything gathered above: scope, content source and cleanup obligation, audit decision, design references and their sourcing, and PDF structure decisions when applicable.

## Completion

Finish only when a fresh session can execute `$doc-artifact:build` from `plan.md` alone — every design decision sourced, every open question resolved with the user, and no field left as a placeholder. Tell the user to invoke `$doc-artifact:build` when ready.
