---
name: prs-review
description: Consolidated, multi-platform Pull Request review. Use only when explicitly invoked as `$prs-review`, or when delegated to by another skill (such as `jira:review`) that already holds the PR URLs and the task context. Requires both the PR links and the task context up front; never use it to answer a general question about a pull request, to summarize a diff, or without an explicit request to review a batch of PRs.
---

# PRs Review

*You have already been invoked; these instructions are now active context, not a pending action. Do not call the Skill tool to invoke this skill again.*

Review a related batch of PRs from Bitbucket, GitHub, or both and deliver one
ClickUp-ready verdict. The scope is each PR's new diff; do not invent contracts,
rules, or context across repositories.

## Before starting

Require the PR links and task context. If context is missing, ask
`What context/details does the task implemented by these PRs have?` and stop.

Normalize URLs with `www.`, trailing slashes, or fragments. Accept only:

- `bitbucket.org/<workspace>/<repo>/pull-requests/<id>`;
- `github.com/<owner>/<repo>/pull/<number>`.

Unknown host: ask for clarification; do not guess.

Check only the MCPs for the platforms present before collecting any PR. Load a
deferred tool through ToolSearch when necessary.

- Bitbucket: `mcp__bitbucket__getPullRequest`,
  `mcp__bitbucket__getPullRequestDiff`, `mcp__bitbucket__getPullRequestCommits`.
- GitHub: `mcp__github__pull_request_read` and, for branch files,
  `mcp__github__get_file_contents`.

Beyond these minimums, discover the platform operation that lists changed files
(and the file-content operation at the PR head, if separate). Do not start the
analysis until that list can be paginated to the end. If the connector does not
expose the required operation, that PR's review is incomplete and rejected —
never assume the received diff represents every file.

If a required MCP is missing, end without a partial review using exactly one of
the following responses:

> 🚫 Review blocked: Bitbucket MCP is not installed. Install the Bitbucket MCP and try again.

> 🚫 Review blocked: GitHub MCP is not installed. Install the GitHub MCP and try again. See `references/github-mcp-install.md`.

> 🚫 Review blocked: MCPs missing for the platforms used: <list>. Install them and try again.

## Flow

1. For each PR, obtain the author, actual commit count, repository, id, original
   URL, and platform. On GitHub, use `pull_request_read` with `method: "get"`;
   use `get_commits` only if the list is needed. On Bitbucket, use the PR and
   commit endpoints.
2. Review all PRs in parallel, one subagent per PR, when supported. If subagents
   are unavailable, review inline and sequentially; that is not a reason to
   cancel the batch.
3. First build the complete inventory: paginate the changed-file list until
   there is no next page and record every path/status. Do this for inline review
   too; delegation does not transfer proof of coverage. Then fetch the diff via
   the MCP: Bitbucket `getPullRequestDiff`; GitHub
   `pull_request_read(method: "get_diff")` and paginated `get_files`. Reconcile
   the diff, pages, and inventory: every changed file must be marked as read.
   For missing, truncated, or binary patches, fetch the file content at the PR
   head and review it within the change scope; if it cannot be obtained or read,
   mark coverage incomplete. Do not approve a PR/batch with any unread file:
   include an explicit incomplete-coverage blocker.
4. Apply the `sdd:review` doctrine: gated blind lenses, followed by adversarial
   verification. Search **both** the marketplace and the caches —
   `~/.claude/plugins/marketplaces/*/plugins/sdd/skills/review/`,
   `~/.claude/plugins/cache/gm-skills/sdd/*/skills/review/`, and
   `~/.codex/plugins/cache/gm-skills/sdd/*/skills/review/`; choose the highest
   compatible semver version containing **both**
   `references/review-lenses.md` and `references/verification-discipline.md`,
   and read them. If no compatible version exists, **stop and report**
   `🚫 Review blocked: sdd:review doctrine not found in <paths searched>.` A
   review run on a degraded, improvised doctrine is indistinguishable from a
   real one in its output, so it is never produced silently.
5. Commission only the lenses the diff justifies, using the same content gating
   as `sdd:review`: read the lines added by the diff, and skip a lens only on
   positive evidence that its surface is absent. Ambiguity, an unfamiliar
   language, or an unreadable patch commissions the lens — fail open. Name every
   skipped lens and its reason in the returned verdict; a skipped lens is a
   declared limit, never an invisible one.
6. Generate hypotheses only from lines added to the diff. A lens never explores:
   its hypotheses stay anchored to added lines. Only the verification step may
   spawn a focused explorer subagent, and only to confirm or refute a hypothesis
   already anchored to a `file:Lline` — never to go looking for new findings. A
   possible blocker requires a second fresh verification to confirm it.
   Divergence downgrades the item to a warning with `confirm:`. Refuted items and
   questions do not enter the verdict; partial becomes a warning.
7. When the added lines name a regulated domain (fiscal/SEFAZ, PIX/BCB, privacy,
   a published standard), and only then, commission one research subagent for it.
   A research-derived finding is a **blocker only when it cites an official-source
   URL**; without that citation it is a question for the author. Model recall is
   not a source.
8. Return only concrete blockers, warnings, and praise, with `file:Lline`.
   Discard nits.
9. Consolidate: any blocker — including incomplete coverage — rejects the batch
   and corresponding PR; with no blocker, approve both. Save the result to
   `code-review-<TASK-KEY-or-YYYY-MM-DD>.txt` in the current directory, unless
   `--mode=inline` was requested.

Read [the output contract](references/output-contract.md) before writing the
file. It is mandatory for formatting, grouping, and omissions. Read
[the platform prompts](references/subagent-prompt-bitbucket.md) or
[GitHub](references/subagent-prompt-github.md) when delegating review; they
contain the specifics of each MCP. For a complete file example, read
[example-verdict.md](references/example-verdict.md). Consult
[github-mcp-install.md](references/github-mcp-install.md) only when the GitHub
MCP needs to be installed.

## Completion

Respond in chat with only the path to the generated `.txt`. None of the verdict
may be included in chat.

With `--mode=inline`, write no file: return the verdict body itself, in the exact
format of [the output contract](references/output-contract.md), as the response.
Use it when a caller consumes the verdict directly — `$jira:review` reviewing a
task's PRs, or any flow that presents a draft for approval before publishing it.
