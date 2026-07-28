---
name: review
description: Review every pull request linked to a Jira issue against the issue itself. Use when the user supplies a Jira key, URL, or reference and wants the task's PRs reviewed against its description, subtasks, and comments, with the verdict optionally published back to the issue.
disable-model-invocation: true
---

# Jira Review

*You have already been invoked; these instructions are now active context, not a pending action. Do not call the Skill tool to invoke this skill again.*

Run `$jira:review <JIRA-KEY | Jira URL> [--publish]` to review every pull
request linked to one Jira issue **against that issue**. The issue — its
description, subtasks, and comments — is the spec; the PRs are the
implementation.

**You orchestrate only.** Do not read repositories, fetch diffs, explore code,
or draft findings yourself. Every phase below is a subagent; your job is to
sequence them, pass their outputs along, and hold the user's approval gate. This
is what keeps the review window clean regardless of how many PRs the issue has.

## 1. Resolve the issue

Accept a bare key (`SERU-10659`), a browse URL
(`https://<site>.atlassian.net/browse/SERU-10659`), or any reference containing
`[A-Z][A-Z0-9_]+-\d+`. Extract the first key; more than one distinct key in the
input is ambiguous — ask which, do not guess.

Requires `JIRA_BASE_URL`, `JIRA_EMAIL`, and `JIRA_API_TOKEN` in the environment
(the development panel is not exposed by the Jira MCP — see
[references/setup.md](references/setup.md)). If any is missing, respond exactly
and stop:

> 🚫 Review blocked: JIRA_BASE_URL, JIRA_EMAIL and JIRA_API_TOKEN are required. See `references/setup.md`.

## 2. Context subagent

Spawn **one** subagent to collect everything the review needs, using
[the context prompt](references/context-prompt.md). It returns the issue's
summary, description, acceptance criteria, subtasks, comments, and the list of
linked PR URLs. It reads only Jira; it never touches a repository.

If it returns zero PRs, stop and ask the user for the PR links directly — never
review an issue with no located implementation, and never infer PRs from a
branch name.

## 3. Delegate the review

Invoke `$prs-review --mode=inline` with the PR URLs and, as the task context,
the issue's description, acceptance criteria, subtasks, and decision-bearing
comments. `prs-review` owns the whole review — per-PR fan-out, coverage proof,
lens gating, adversarial verification. Do not review anything yourself and do
not second-guess its verdict.

The batch is **one consolidated verdict**: any blocker rejects the whole set,
because the issue is delivered or not delivered as a unit.

### The issue is the spec — with a hard evidence rule

A divergence between the issue and the code is a **blocker only when it is
anchored to citable, imperative text** in the description, an acceptance
criterion, a subtask, or a comment: a stated rule, a required behavior, a
prohibition, a number. Quote that text in the finding.

Everything else — narrative description, vague intent, an unstated expectation,
"it looks like they wanted X" — is a **question for the author**, never a
blocker. A finding with no quotable anchor is discarded. Jira descriptions are
routinely stale and vague; a review that blocks on a badly written ticket is
exactly the false positive this rule exists to prevent.

Subtasks and comments **narrow** the spec: a comment that changes an acceptance
criterion, or a subtask that scopes work out, overrides the description. Prefer
the most recent decision-bearing statement over the original text.

## 4. Present the draft

Return the verdict to the user in chat, as `prs-review` produced it. Nothing is
published yet. Stop here unless `--publish` was passed or the user approves.

## 5. Publish (only after explicit approval)

Only once the user approves, spawn **one** publishing subagent using
[the publish prompt](references/publish-prompt.md). It writes one comment on the
issue, in the review's language, addressed to the work rather than to the person:
each item points at code (`file:Lline`), states the impact, and proposes a fix,
with praise kept as praise. No verdict prose about the author, no severity theatre.

**Transitions are always asked, never assumed.** After the comment lands, ask
whether to move the issue — rejected → `Code review rejeitado`, approved →
`Aguardando testes` — and only then transition. Validate the target against the
issue's real available transitions first; when the workflow has no such
transition, report the available ones and change nothing. Never invent a
destination.

## Completion

Report the verdict line, the comment URL when one was published, and the
transition performed or skipped. Route implementation work to the PR authors;
this skill never edits code and never merges.
