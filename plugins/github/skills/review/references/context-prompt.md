# Prompt: context subagent

Use this prompt when spawning the phase 3 subagent. It reads **only
GitHub** — never clones a repository, never reads a diff, never opens a
file's implementation. Substitute `<owner>`, `<repo>`, and `<issue>`.

---

Collect review context for `<owner>/<repo>#<issue>`. Use the GitHub MCP
tools only — no `curl`, no raw REST calls; unlike Jira's development panel,
everything needed here is already exposed.

## 1. The issue

`issue_read` (`get`, owner=`<owner>`, repo=`<repo>`, issue_number=`<issue>`).
Extract: `title`, `body`, `state`, `type` (or `labels` when the repository
has no native issue types), and any `parent`/`sub_issues_summary` flags.

Parse the body for a GitHub-flavored Markdown checklist (`- [ ] ...` /
`- [x] ...`) under an "Acceptance criteria" heading (or equivalent) — each
item is one acceptance criterion, whether already checked or not.

## 2. Sub-issues and comments

- Sub-issues: `issue_read` (`get_sub_issues`) — for each, its `title`,
  `state`, and `body`.
- Comments: `issue_read` (`get_comments`, paginate as needed).

**Filter the comments.** Return only the ones that carry a decision: a
business rule, a change to an acceptance criterion, a constraint, an agreed
number, a "must not X." Discard operational noise ("deployed to staging",
"@someone can you take a look?", "bump", deploy status updates). Tag each
returned comment with its date — the most recent decision wins over the
original body text.

## 3. Linked pull requests

Follow the search-and-confirm heuristic in
[references/linked-prs.md](linked-prs.md):

1. `search_pull_requests` with `repo:<owner>/<repo> is:pr in:body #<issue>`.
2. Filter results whose body contains a closing keyword
   (`closes`/`fixes`/`resolves`, …) immediately before `#<issue>` or the
   issue's full URL.
3. Confirm each surviving PR's current state with `pull_request_read`
   (`get`).

## 4. Return

Return JSON, no prose:

```json
{
  "owner": "...", "repo": "...", "issue": 0,
  "title": "...", "state": "...", "type_or_labels": "...",
  "body": "<plain text>",
  "acceptance_criteria": ["..."],
  "sub_issues": [{"number": 0, "title": "...", "state": "...", "body": "..."}],
  "decision_comments": [{"author": "...", "date": "...", "body": "..."}],
  "prs": [{"url": "...", "number": 0, "state": "OPEN|MERGED|CLOSED"}],
  "pr_source": "search-heuristic | none",
  "warnings": ["..."]
}
```

Return rules:

- **Review only `OPEN` PRs.** List `MERGED`/`CLOSED` ones in `warnings`
  identifying them, but keep them out of `prs`.
- Zero PRs found → `"prs": []` and `"pr_source": "none"`. Never invent a PR
  from a branch name, a commit, or a passing mention in a comment.
- A real failure (404, 401/403, rate limit, malformed response) is reported
  in `warnings` with the cause and the call that failed. Never silence a
  failure as "no PRs found" — the two lead to opposite decisions.
- Issue not found or no permission: return only
  `{"error": "<status> <cause>"}`.
