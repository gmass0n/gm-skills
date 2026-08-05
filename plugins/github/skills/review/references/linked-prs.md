# How linked PRs are found

The GitHub MCP has no dedicated "linked pull requests" endpoint for an
issue — unlike Jira's REST API, which at least exposes issue reads even
though its development panel (the actual PR links) needs a workaround.
There is no such gap here: GitHub's own linking mechanism is textual —
a PR closes an issue when its body contains a closing keyword
(`closes`, `fixes`, `resolves`, …) followed by a reference to that issue —
so the same signal GitHub itself uses to compute the issue's "Development"
panel can be found through the GitHub MCP's existing search tools.

## The heuristic

1. `search_pull_requests` with `repo:<owner>/<repo> is:pr in:body #<issue>`
   to get every PR whose body mentions the issue number at all.
2. For each candidate, check the PR body against a closing-keyword pattern:
   `\b(clos(e|es|ed)|fix(es|ed)?|resolve(s|d)?)\s+(#<issue>\b|https://github\.com/<owner>/<repo>/issues/<issue>\b)`,
   case-insensitive. A body that mentions `#<issue>` without one of these
   keywords nearby is not treated as a link — it's likely an unrelated
   cross-reference or discussion, not the PR that delivers the issue.
3. Confirm the surviving candidates with `pull_request_read` (`get`) to
   record their current state (open/closed/merged) alongside the URL.

## Limitations

- A PR that closes the issue through the repository's default branch
  settings (e.g. a squash-merge commit message added after the PR body was
  written) without ever having the keyword in its own body will be missed.
- A PR body that mentions the issue number for an unrelated reason (e.g.
  "see also #<issue>") without a closing keyword is correctly excluded, but
  a PR that uses non-standard phrasing for the same intent may also be
  missed — GitHub's own closing-keyword list is fixed, and this heuristic
  mirrors it rather than guessing.
- This only searches PR **bodies**. A PR linked only through a commit
  message trailer, or through the "Development" sidebar via a manual link
  rather than a keyword, will not surface.

## Fallback

When the search-and-confirm heuristic returns zero PRs, stop and ask the
user for the PR links directly instead of guessing from a branch name or a
partial title match — the same rule `jira:review` follows when its
development-panel lookup comes back empty.
