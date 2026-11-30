---
description: "Apply review findings: uses the most recent /review findings in this conversation by default, accepts pasted findings, or fetches a PR's review comments. Every finding is verified against the code before any change."
---

Apply code-review findings to the current checkout.

Input: $ARGUMENTS

## Determine the source

Use the first matching case:

1. **No input** — use the findings from the most recent `/review` run in this conversation, including the PR number and `headRefOid` if that review targeted a PR. If this conversation has no `/review` findings, ask the user for findings or a PR instead of guessing.
2. **Pasted text** — anything that is not a single PR URL or a bare number is the findings themselves. If the text also carries a PR reference and `headRefOid` (for example, copied from a `/review` of a PR), pass them along as PR context.
3. **A PR URL or bare number** — only when the input is a single URL containing "github.com" or only digits. Parse `owner/repo` from the URL; for a bare number, derive it from `git remote -v`. Treat this as "fetch this PR's review comments", not "review this PR". If the PR cannot be resolved, stop and ask which PR to use.

## Delegate

Delegate to the `fix-findings` subagent, putting everything it needs in the task prompt: the findings themselves (or the PR reference plus instructions to fetch its review comments), and the PR number with `headRefOid` when known.

The subagent verifies each finding against the checkout, applies only confirmed fixes, runs the project's verification, and returns a self-contained report. Do not apply fixes yourself, and do not repeat or continue the subagent's work after its report.
