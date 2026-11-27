---
description: Create a GitHub issue from the current repo's issue form template, with approval before publishing.
---

Follow the `issue-writer` skill. Find the issue templates in the current repository's `.github/ISSUE_TEMPLATE/`; pick the bug report or feature request form, fill its fields, and prepare the issue for that template. If the repo has no templates, use the skill's fallback structure.

Problem description: $ARGUMENTS

1. Show the draft: repository, template, title, body, labels, and type.
2. Ask the user to approve the draft with the `question` tool. Do not create the issue before approval; revise first if asked.
3. On approval, launch the `gh-publisher` subagent with the finalized title, body, repository, and template-derived flags. It publishes exactly what you pass — do not ask it to rewrite.
4. Report the created issue URL.

Never include tokens, API keys, authorization headers, private URLs, or confidential data in the issue. If the description is empty or too vague to fill the required fields, ask one batched question before drafting.
