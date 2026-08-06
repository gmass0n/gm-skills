---
name: discovery
description: Interview, investigate, and publish an evidence-backed GitHub issue (task, bug, or feature). Use when the user asks to create a new GitHub issue or update a named existing issue and wants the repository, scope, and evidence understood before publication.
disable-model-invocation: true
---

# GitHub Discovery

*You have already been invoked; these instructions are now active context, not a pending action. Do not call the Skill tool to invoke this skill again.*

Run `$github:discovery <owner/repo> <#issue | problem brief>` to turn one
request into one evidence-backed GitHub issue. Follow the phases in order. Do
not skip the interview or publish from a prompt alone.

## 1. Availability

Check only whether the GitHub MCP is available and exposes native issue read
and write operations. Discover deferred tools through ToolSearch: this needs
`issue_read`, `issue_write`, `list_issue_types`, `list_issue_fields`, and
`search_issues`. Do not read GitHub, inspect repositories, write a local
artifact, or create/update an issue in this phase.

If the MCP is unavailable, respond exactly and stop:

> 🚫 Discovery blocked: GitHub MCP with native issue read and write operations is required to publish discovery. Continue with a local `.txt` instead? (yes/no)

Only after an explicit `yes`, use local fallback. In fallback mode, do not
call a GitHub write operation.

## 2. Interview

Interview first, one question at a time. Provide a recommended answer and
wait for the user's response. Do not investigate the repository or code until
the user confirms shared understanding.

Resolve these decisions, using facts already supplied by the user and asking
only for missing material decisions:

- **Operation:** a supplied `#issue` number means update that exact issue;
  otherwise create one new issue. Never edit an issue found only by title
  similarity.
- **Destination:** target `owner/repo` — required, never guessed from a
  vaguely named project.
- **Outcome and audience:** the problem, intended result, and whether this is
  planned work or a record of a completed correction.
- **Scope:** included systems, repositories, constraints, and acceptance.

The issue's type is **not** decided here — it depends on what the repository
actually supports (native issue types vs. labels), resolved in Repository
discovery below.

### Backlog standard

Choose the work-item type from the value being managed; do not preserve a
user's label when the repository reveals a materially better fit:

- **Feature:** one user or stakeholder can describe a goal and benefit. Write
  `As a <role>, I want <outcome>, so that <benefit>.` Maps to the native
  issue type `Feature` when available, otherwise the `enhancement` label.
- **Task:** operational, enabling, migration, or maintenance work with no
  direct user-facing goal. State the outcome and delivery boundary. Maps to
  the native issue type `Task`, otherwise a `task`/`chore` label.
- **Bug:** a verified deviation from expected behavior; state current
  behavior, expected behavior, impact, and reproduction when known. Maps to
  the native issue type `Bug`, otherwise the `bug` label.

For every type, lead with the problem, audience, desired outcome, and value.
Acceptance criteria are a GitHub-flavored Markdown checklist (`- [ ] ...`) of
observable, testable behavior — not endpoints, libraries, classes, or a
step-by-step implementation. Put confirmed technical constraints under
**Delivery constraints** and optional architecture under **Implementation
considerations**. Label suggestions and inferences clearly.

Sub-issues are a delivery decomposition, not a substitute for scope. Suggest
them only after the parent outcome is clear; create them only when the user
explicitly asks. Each sub-issue needs one owner boundary, one deliverable,
and one verification signal.

Treat an existing brief, branch, report, or local artifact as user-provided
context, not as permission to skip the interview. Complete only when the user
confirms the intended operation and outcome.

## 3. Repository discovery

After the interview, inspect the target repository before technical
investigation.

1. For an update, fetch the exact issue (`issue_read`, `get`) and record its
   title, body, type, state, labels, assignees, milestone, and any
   parent/sub-issues.
2. For a new issue, call `list_issue_types(owner, repo)`. A non-empty result
   means the organization has native issue types enabled — use the `type`
   parameter of `issue_write`. An empty result means the repository has no
   native types; fall back to labels.
3. For a new issue, before drafting, run one bounded `search_issues`
   (`repo:owner/repo is:issue <key terms>`) for a plausible duplicate already
   covering the same request. A close match found only by title/topic
   similarity is not authorization to reuse it — surface it and ask whether
   to update that issue instead of creating a new one. Never decide silently
   either way.
4. Call `list_issue_fields(owner, repo)` for any required custom fields.
   Never invent a value for a required field the user hasn't confirmed.
5. Check `.github/ISSUE_TEMPLATE/` via `get_file_contents`. When a template
   matches the chosen type, mirror its structure instead of defaulting to
   the generic template below; note the deviation in the draft summary. When
   the target repository has no `.github/ISSUE_TEMPLATE/`, check the
   organization's special `owner/.github` repository at the same path — this
   is the community-health-files default GitHub itself falls back to.
6. **Convention scan (basic, summarized).** Before drafting, take a quick,
   bounded look at what standards already exist, so the issue references
   them instead of inventing new convention:
   - `.github/pull_request_template.md` — the expected shape of the PR that
     will close this issue.
   - `CONTRIBUTING.md` / `.github/CONTRIBUTING.md` — documented commit
     convention (e.g. Conventional Commits) and branch naming, if any.
   - Any architecture-decision folder (`docs/adr/`, `docs/rfcs/`, `adr/`,
     `decisions/`, etc.) — list recent titles only, except: read in full any
     ADR whose title concerns issue taxonomy, work-item types, or project/
     board conventions (status flow, backlog automation, label policy). Those
     decide how *this* issue must be typed, labelled (or not), and where it
     is expected to end up — skimming them produces a draft the repository's
     own rules already contradict.
   - Repeat the same checks against `owner/.github` when the target
     repository has no equivalent file of its own.
   This is not a gated phase and never blocks the flow — it is context to
   enrich the issue, the same way board discovery in Jira inspects sibling
   issues to find a description convention. Carry forward only what is
   found and relevant (e.g. "commits follow Conventional Commits", "ADR-012
   covers X, related to this scope") into the draft summary in phase 5.
7. When there are no native issue types, learn the repository's real label
   vocabulary via `search_issues` (`repo:owner/repo is:issue`) and validate
   a candidate label with `get_label` before applying it. Never invent a
   label that doesn't exist in the repository.
8. Validate only the operation that will occur: `create` for a new issue or
   `update` for the supplied issue. Do not require update permission to
   create, nor create permission to edit.
9. If a required field has no user-confirmed value, ask one question. Never
   invent a milestone, assignee, priority, or custom field value.

If the required operation is unavailable, offer local fallback only for that
operation, naming it accurately. Do not select fallback because an unrelated
permission is absent.

## 4. Evidence discovery

Inspect the minimum GitHub context (related issues, files via
`get_file_contents`) and repository callers/contracts needed to substantiate
the agreed scope. If multiple repositories are relevant, state which owns
source data, filtering, and presentation. Treat unverified technical details
as risks/questions, not facts.

When a branch or diff is the evidence, fetch the remote and diff against the
remote base branch (`origin/<base>`); a stale local base silently narrows the
scope to a subset of the real change.

For a completed correction, verify the named change and its focused
regression check when available; do not turn the record into new
implementation work.

## 5. Draft and confirmation

Assemble the title and body with [the output
template](references/output-template.md). Write user-facing text — the title
included — in the language of the request; keep code, URLs, commands, issue
references, and `path:line` references literal. Apply the Backlog standard:
the draft must make the **why**, **who**, **what outcome**, **scope**, and
**success criteria** scannable before technical detail.

Before presenting the draft, check the title alone, in isolation from the
body: does every word earn its place? Cut qualifiers the body, the repository
name, or the surrounding context already carry — a parenthetical repeating
the target repo/component, a version or status tag nobody asked for, a
restatement of the issue type or of "backlog"/"feature" when the type field
already says so. A title is read on its own in every list, board, and
notification it appears in; it has to carry the outcome once, not the outcome
plus a footnote on itself.

Present a concise draft summary: operation, repository, issue type or
labels, required fields, title, any relevant convention found during the
convention scan in phase 3, and any unresolved risk. Ask for one final
confirmation. Do not write locally or to GitHub until it is received.

Confirmation is scoped to the exact shape presented, not a standing approval.
Any of the following invalidates a prior confirmation and requires a fresh
summary plus a new explicit confirmation before the next write call:
splitting one issue into multiple, merging issues, changing the issue type,
or materially rewriting the body structure. A request that only adds detail
to an already-confirmed shape (e.g. shortening the title) may reuse the
existing confirmation, but still show the updated text first if the change
is more than cosmetic. Never treat a mid-draft instruction ("split this into
two", "make it a Bug instead") as itself the confirmation to publish — it
changes the draft; publishing still needs its own "yes."

## 6. Publish and verify

- **Create:** `issue_write` (`method: create`) with the confirmed
  repository, type or labels, required fields, title, and body.
- **Update:** `issue_write` (`method: update`) on only the supplied issue
  number; preserve unrelated existing fields.
- **Local fallback:** write `github-<owner>-<repo>-<issue-or-slug>-discovery.txt`
  in the current directory and do not call a GitHub write operation.

Read back the destination with `issue_read` (`get`) and verify the title,
type/labels, and body were saved. If the service rejects content, report the
specific failure and ask before any corrective write.

### Project board placement

A GitHub Project (Projects v2) board is a separate object from the issue.
Adding an item to it is a distinct GraphQL mutation that `issue_write` and
`issue_read` never call — publishing an issue never places it on a board, no
matter what a convention doc says about "new issues start in Backlog." That
kind of automation sets the *status field* of an item already on the board;
it does not add issues to it. The same applies to a `projects:` key in an
issue form: it only takes effect when a human opens the issue through the
GitHub form UI, never on an API-created issue.

The MCP cannot do this, but the `gh` CLI can. After the issue is verified,
and only when the repository's convention expects issues to land on a board:

1. Confirm `gh` is authenticated and carries the `project` scope —
   `gh auth status`. Without that scope every project call fails; treat it as
   unavailable rather than retrying.
2. Find the board: `gh project list --owner <owner> --format json`. If more
   than one project exists, ask which — never guess.
3. Add the issue: `gh project item-add <number> --owner <owner> --url <issue-url>`.
4. Verify placement by reading the item back (`gh project item-list <number>
   --owner <owner> --format json`) and report the resulting `status`. Do not
   assume a board automation fired; confirm the field value it produced.

Never set `Priority`, `Effort`, or any other classification field on your own
initiative. Those are refinement decisions; state that they remain unset and
leave them to the user unless a value was explicitly confirmed. Note also
that organization-level Issue Fields are not project fields — `gh project
item-edit` targets project fields, so do not claim it sets an org Issue Field
without having verified that it did.

If `gh` is unavailable, unauthenticated, or lacks the scope, do not report
placement as done. Say so plainly and give the manual step instead: open the
issue → **Projects** panel in the sidebar → select the project.

## Boundaries

- Keep discovery separate from `$github:review`: discovery defines one
  problem; review checks delivered pull requests against an existing issue.
- Every claim must be evidenced or labelled as a suggestion/question.
- Never invent a label, issue type, assignee, milestone, or custom field —
  only use what was confirmed or already exists in the repository.
- Never claim or assume Project (Projects v2) board placement — creating or
  updating an issue does not add it to a board. Placement happens only
  through the explicit `gh` steps above, and only after the item is read
  back and confirmed.

## Completion

Respond only with the GitHub issue URL or the accepted local `.txt` path —
plus, when the repository's convention expects a board, one line stating
whether placement happened and which fields remain unset for refinement.
