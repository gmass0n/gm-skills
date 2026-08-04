---
name: build
description: Execute a doc-artifact plan into a published document.
disable-model-invocation: true
---

# Doc Artifact Build

*You have already been invoked; these instructions are now active context, not a pending action. Do not call the Skill tool to invoke this skill again.*

Read `docs/doc-artifact/<target>/plan.md` as the sole source of scope, content-source, audit, and design decisions. If it is missing, stop and ask the user to invoke `$doc-artifact:plan`; do not rediscover scope or invent design references on your own.

## Contract

- Load the `artifact-design` skill before writing any HTML — required before publishing through the `Artifact` tool regardless of what this plugin adds.
- Apply [gotchas.md](references/gotchas.md) while writing the HTML, not after.
- Apply [pdf-structure.md](references/pdf-structure.md) only when the plan's scope includes PDF output.
- Keep every intermediate file (HTML drafts, screenshots, base64 blobs) in a scratch/temp directory, never in the project repo.
- Don't trust the HTML's mental render — publish or serve locally, then navigate the actual result with Playwright before calling it done.

## Workflow

1. If the plan calls for live screenshots: confirm the recorded non-production environment, use the recorded data prefix, capture the needed screenshots, then clean up every record under that prefix and confirm zero remain. Tear down any local stack started for this.
2. If the plan calls for a factual audit: cross-check every behavioral claim in the drafted content against source (`file:line`), classifying findings as WRONG / OUTDATED / INCOMPLETE / GAP, and resolve them before treating content as final.
3. Build the HTML using the plan's recorded design references (palette, typography, structure) and content. Follow [gotchas.md](references/gotchas.md) throughout.
4. Publish via the `Artifact` tool (web output) and/or render the paginated version per [pdf-structure.md](references/pdf-structure.md) (PDF output), matching the plan's chosen format(s).
5. Navigate the published result with Playwright and fix anything the screenshot shows before calling the web output done.
6. If PDF is in scope, export per [pdf-structure.md](references/pdf-structure.md) and confirm the exported file opens with the expected page count.
7. Report the exact artifact URL and/or file path produced.

## Completion

Finish only when every plan-scoped output (web artifact and/or PDF) exists, has been visually verified against a real render — not just the source HTML — and every design decision traces back to the plan's recorded references, not to an on-the-spot choice.
