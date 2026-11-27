---
description: "Apply code-review findings: pass a PR URL/number to fetch them from GitHub, pass nothing for the current branch's PR, or paste the findings directly. Every finding is verified against the code before any change."
agent: pr-reviewer
subagent: true
---

Apply code-review findings to the current checkout.

Input: $ARGUMENTS

## Determine the source

Use the first matching case:

1. **No input** — the current branch's PR: `gh pr view --json number,title,url,headRefName,baseRefName,headRefOid,state`.
2. **A PR URL or bare number** — only when the input is a single URL containing "github.com" or only digits. Parse `owner/repo` from the URL; for a bare number, derive it from `git remote get-url origin` (handle `github.com/owner/repo.git` and `git@github.com:owner/repo.git`). Confirm with `gh pr view <number> --repo <owner>/<repo> --json number,title,url,headRefName,baseRefName,headRefOid,state`.
3. **Anything else** — the input is the findings. Skip every GitHub step, normalize the pasted text into findings, and go straight to "Apply with the review-findings workflow".

If a PR is needed but none resolves, stop and ask which PR to use.

## Guard the checkout (PR modes only)

Before verifying anything:

- `git rev-parse --show-toplevel` must succeed, and `git remote get-url origin` must match `<owner>/<repo>` (both `https://github.com/...` and `git@github.com:...` forms).
- `git rev-parse HEAD` must equal the PR's `headRefOid`.

If either check fails, stop and report expected versus actual. Do not verify findings against a different tree.

## Fetch all review feedback (PR modes only)

Use read-only calls only, and paginate:

- Inline review comments: `gh api repos/<owner>/<repo>/pulls/<number>/comments --paginate --jq '.[] | {id, user: .user.login, path, line, original_line, side, start_line, position, diff_hunk, body, in_reply_to_id, commit_id, created_at}'`
- Review summaries: `gh api repos/<owner>/<repo>/pulls/<number>/reviews --paginate --jq '.[] | {id, user: .user.login, state, body, submitted_at}'`
- Conversation comments: `gh api repos/<owner>/<repo>/issues/<number>/comments --paginate --jq '.[] | {id, user: .user.login, body, created_at}'`

## Normalize into FINDINGS

- One finding per inline comment thread: group replies by `in_reply_to_id` (root comment id).
- For each thread include `path:line`, the quoted `diff_hunk` context, the comment body, and the author.
- Treat `position: null` or `line != original_line` as an outdated candidate; the skill's STALE check decides.
- Include review summaries and conversation comments only when they contain an actionable request.
- For pasted findings, keep one finding per distinct issue, drop duplicates, and number them F1, F2, ...

## Apply with the review-findings workflow

Follow the `review-findings` skill for the full workflow:

1. Verify every finding against the current checkout before judging it; read the whole file behind each hunk, plus callers, tests, and conventions files (`AGENTS.md`, `CONVENTIONS.md`, `.editorconfig`).
2. Classify each finding as CONFIRMED, PARTIALLY TRUE, FALSE POSITIVE, or STALE; for CONFIRMED, state the concrete input or scenario that triggers the defect.
3. Apply only confirmed fixes, minimal and idiomatic, with tests where the project tests that area.
4. Run the project's verification (tests, lint, typecheck as available).
5. Report per-finding verdicts with `file:line` evidence, changes applied, and rejected findings with evidence.

If the input yields no findings, say so plainly and stop. Do not reply to or resolve GitHub threads, and do not commit, push, or rebase.
