---
description: "Draft or revise academic prose (thesis chapters, journal sections) in LaTeX with citation checks, running the academic-writer agent as a child session. Argument: what to write or change."
agent: academic-writer
subagent: true
---

Draft or revise the requested academic content.

Request: $ARGUMENTS

Follow your system prompt: orient in the project first (main .tex, template,
bibliography), then write. If the request is empty, ask which chapter or
section to work on and what to change.
