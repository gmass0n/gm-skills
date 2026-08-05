---
name: review
description: Review every pull request linked to a GitHub issue against the issue itself. Use when the user supplies an owner/repo issue reference or URL and wants the issue's linked PRs reviewed against its description, sub-issues, and comments, with the verdict optionally published back to the issue.
disable-model-invocation: true
---

# GitHub Review

*You have already been invoked; these instructions are now active context, not a pending action. Do not call the Skill tool to invoke this skill again.*

Run `$github:review <owner/repo#issue | issue URL> [--publish]` to review
every pull request linked to one GitHub issue **against that issue**. The
issue — its body, sub-issues, and comments — is the spec; the PRs are the
implementation.

**You orchestrate only.** Do not read repositories, fetch diffs, explore
code, or draft findings yourself. Every phase below is a subagent; your job
is to sequence them, pass their outputs along, and hold the user's approval
gate. This is what keeps the review window clean regardless of how many PRs
the issue has.

## 1. Resolve the issue

Accept `owner/repo#42`, an issue URL
(`https://github.com/owner/repo/issues/42`), or any reference containing
that pattern. More than one distinct reference in the input is ambiguous —
ask which, do not guess.

Unlike Jira, this needs no extra credential setup: the GitHub MCP already
covers both reading the issue and locating its linked pull requests — there
is no dev-panel-style endpoint the MCP fails to expose. See
[references/linked-prs.md](references/linked-prs.md) for how linked PRs are
actually found and why.

## 2. Availability

Check, via ToolSearch, that the GitHub MCP exposes `issue_read`,
`search_pull_requests`, `pull_request_read`, and `add_issue_comment`. If any
is missing, respond exactly and stop:

> 🚫 Review blocked: GitHub MCP with issue and pull request read/write operations is required. See `references/linked-prs.md`.

## 3. Context subagent

Spawn **one** subagent to collect everything the review needs, using [the
context prompt](references/context-prompt.md). It returns:

- The issue's title, body (the spec: problem, scope, acceptance-criteria
  checklist), comments (`issue_read`, `get_comments`) that carry a decision,
  and sub-issues (`issue_read`, `get_sub_issues`).
- The list of linked PR URLs, resolved with the search-and-confirm heuristic
  in [references/linked-prs.md](references/linked-prs.md).

It reads only GitHub; it never touches a repository's code directly.

If it returns zero PRs, stop and ask the user for the PR links directly —
never review an issue with no located implementation, and never infer PRs
from a branch name.

## 4. Delegate the review

Invoke `$prs-review --mode=inline` with the PR URLs and, as the task
context, the issue's body, acceptance-criteria checklist, sub-issues, and
decision-bearing comments. `prs-review` owns the whole review — per-PR
fan-out, coverage proof, lens gating, adversarial verification. Do not
review anything yourself and do not second-guess its verdict.

The batch is **one consolidated verdict**: any blocker rejects the whole
set, because the issue is delivered or not delivered as a unit.

### The issue is the spec — with a hard evidence rule

A divergence between the issue and the code is a **blocker only when it is
anchored to citable, imperative text**: an acceptance-criteria checklist
item, a stated rule, a required behavior, a prohibition, a number. Quote
that text in the finding.

Everything else — narrative description, vague intent, an unstated
expectation, "it looks like they wanted X" — is a **question for the
author**, never a blocker. A finding with no quotable anchor is discarded.
GitHub issues are routinely stale and vague; a review that blocks on a
badly written issue is exactly the false positive this rule exists to
prevent.

Sub-issues and comments **narrow** the spec: a comment that changes an
acceptance criterion, or a sub-issue that scopes work out, overrides the
issue body. Prefer the most recent decision-bearing statement over the
original text.

## 5. Present the draft

Return the verdict to the user in chat, as `prs-review` produced it.
Nothing is published yet. Stop here unless `--publish` was passed or the
user approves.

## 6. Publish (only after explicit approval)

Only once the user approves, spawn **one** publishing subagent using [the
publish prompt](references/publish-prompt.md). It posts one comment on the
issue via `add_issue_comment`, in the review's language, addressed to the
work rather than to the person: each item points at code (`file:Lline`),
states the impact, and proposes a fix, with praise kept as praise. No
verdict prose about the author, no severity theatre.

**A label is always asked, never assumed.** Unlike Jira, GitHub has no
native workflow-status transitions equivalent to a board's; the closest
analog is a label. After the comment lands, ask whether to apply a label
reflecting the verdict (e.g. `changes-requested` on rejection; no label
change on approval, since merging closes the issue automatically through
the PR's closing keyword). Validate the candidate label against the
repository's real labels with `get_label` before applying it — when no
equivalent label exists, report that and do not invent one without asking.

## Completion

Report the verdict line, the comment URL when one was published, and the
label applied or skipped. Route implementation work to the PR authors; this
skill never edits code and never merges.
