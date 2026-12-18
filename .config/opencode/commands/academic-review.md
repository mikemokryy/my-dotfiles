---
description: "Review academic prose for punctuation, sentence complexity, redundancy, and natural flow without editing files. Argument: files or directories to review; with no argument, review all root manuscript sources."
agent: academic-reviewer
subagent: true
---

Load the `academic-style` skill and perform a review-only check of the requested manuscript text.

Arguments: $ARGUMENTS

Follow the skill's target-selection rules. If Arguments is empty, review all root-level manuscript sources as defined by the skill. If arguments are present, review only those supported paths and reject missing, ignored, or unsupported targets rather than widening the scan.

Do not modify, create, delete, format, or compile any file. There is no fix mode. Return only the review report with file:line findings and suggested revisions.
