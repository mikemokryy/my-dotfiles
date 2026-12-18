---
name: Academic Style
description: Review or guide academic prose for clear, natural writing in LaTeX, Markdown, and plain text; checks contextual punctuation, complex sentences, redundant claims and phrasing, and formulaic flow while preserving scientific content and project conventions.
---

# Academic Style

Use this skill in one of two modes:

- **Writing mode:** the `academic-writer` agent loads it silently while drafting or revising prose. Apply the guidance to the requested text; do not emit a style report unless the user asks for one.
- **Review mode:** `/academic-review` invokes it to inspect manuscript text and report findings with suggested revisions. Review mode is strictly read-only: do not create, edit, delete, format, or compile files.

The goal is clear, natural academic prose in the author's established voice. There is no reliable authorship score: do not label text as AI-generated, assign an AI probability, or promise detector outcomes.

## Target selection

### Explicit file arguments

When file paths are supplied, review those supported files (`.tex`, `.md`, `.txt`). Respect quoted paths and accept multiple files. Reject unsupported formats or missing paths with a clear explanation; do not fall back to scanning the project. A directory path is expanded to its supported manuscript files, subject to the exclusions below.

Resolve every explicit path against its own Git repository, not the repository containing the current working directory. Process files that belong to different repositories separately. For an existing file, run from the file's containing directory with its filename:

```sh
git -C <containing-directory> ls-files --cached --others --exclude-standard -- <filename>
```

For an explicit directory, run with that directory as the working tree location and no path filter to list eligible files beneath it:

```sh
git -C <directory> ls-files --cached --others --exclude-standard
```

If the command succeeds and lists the file, it is tracked or untracked-but-not-ignored. If it succeeds with no output while the requested path exists, the path is Gitignored: report it as skipped and do not read its prose. If Git reports that the containing directory is not a repository, use the fallback discovery rules below. Report any other Git failure and stop for that target instead of falling back; ignored status is unknown in that case. Do not infer Gitignore status from an empty result produced by querying a different repository. Explicit paths override the default manuscript-role exclusions (for example, a user may explicitly ask to review `README.md`), but never override Gitignore exclusions or unsupported formats.

### No arguments

Review all root-level manuscript prose files in the current project. Locate the project root first: normally the current directory; if invoked below it, use the directory containing the main `.tex` file. If several projects are equally plausible, ask rather than combining them.

Inside a Git repository, run from the project/repository root:

```sh
git ls-files --cached --others --exclude-standard
```

Select only entries that:

- Have no directory separator (root-level files).
- End in `.tex`, `.md`, or `.txt`.
- Are manuscript text rather than project instructions or assembly scaffolding.

Read `AGENTS.md`, `00-main.tex` (or the equivalent main document), and the bibliography setup for context, but do not review them as prose by default. Also exclude project documentation such as `README.md`, `AGENTS.md`, `CLAUDE.md`, hidden/configuration files, bibliographies, generated files, and backups. Never include Gitignored files, even if they have a supported extension. This matters for `build/`, `.bak*`, `indent.log`, generated PDFs, and similar artifacts.

Do not recurse into `figures/`, `build/`, `.git/`, or other nested directories in a no-argument review. Skip files containing only LaTeX scaffolding, empty sections, or placeholders such as `\textbf{TODO:}`; list them as skipped.

Outside a Git repository, use ordinary root-level discovery with the same extension, manuscript-role, and generated-artifact exclusions. Never inspect binary files or version control internals.

For a multi-file review, read all targeted files before reporting so that repetition and consistency can be assessed across sections.

## Distinguish prose from markup

Report locations using the original source path and starting line number. Hard-wrapped sentences must be joined with spaces, not concatenated.

For LaTeX, review only prose. Protect and leave conceptually unchanged:

- Commands, control sequences, comments, preamble configuration, and package options.
- Inline and display math, including punctuation and `--` inside math.
- `\cite`, `\ref`, `\eqref`, `\label`, `\url`, `\includegraphics`, `\input`, and similar arguments.
- `verbatim`, `lstlisting`, TikZ code, table structure, alignment characters, and column specifications.
- Subfile scaffolding, sectioning commands, theorem environments, labels, and citation placement.
- Emphasis commands, non-breaking ties, spacing commands, and source line breaks.

Review captions, headings, list items, theorem statements, and table prose when they contain sentences. Table `---` placeholders are not prose dashes. Do not move a `\label` away from its anchor when suggesting a paragraph split. For Markdown, protect code, links, math, front matter, tables, and markup; review prose inside link text and emphasis normally. For plain text, review paragraphs directly.

Project instructions in `AGENTS.md` override general style preferences. Never suggest violating terminology, section-numbering, citation, numerical, or content rules from those instructions.

## What to check

### Contextual punctuation and symbols

Review unusual or repetitive prose punctuation, especially:

- Em dashes written as `---` or Unicode dashes, including paired parenthetical dashes.
- Semicolon chains joining separate claims.
- Repeated colon constructions, dense parenthetical asides, ellipses, and decorative symbols.

Flag only punctuation that makes a passage harder to read or contributes to a repetitive pattern. Do not globally replace symbols or normalize typography. Preserve and do not flag:

- `--` and `---` inside math, ranges, names, or omitted table values.
- Formal metadata punctuation required by a thesis template.
- Correctly used en dashes for ranges and compounds such as `Kolmogorov--Smirnov`.
- LaTeX syntax such as itemize labels and spacing commands.

When suggesting a change, prefer restructuring the sentence over mechanically swapping a dash for a comma.

### Sentence complexity

Flag sentences that are difficult to follow because they carry several independent claims, long qualification chains, or multiple nested contrastive clauses. Length is only a clue: a long mathematical definition can be clear, while a shorter sentence can still contain unrelated assertions.

Suggest a logical split at a clause boundary, preserving:

- The relationship between conditions and consequences.
- Comparisons and scope qualifiers (`only`, `tested`, `under this budget`, and similar terms).
- Hedging and uncertainty.
- Every mathematical expression, number, citation, and technical modifier.
- The original meaning and emphasis.

Do not impose a rigid sentence-length target, split a definition merely because it is long, or make adjacent sentences uniformly short. If no wording change is needed, a split-location suggestion is sufficient.

### Redundancy

Look for:

- Repeated sentences and distinctive phrases within a file and across targeted files.
- The same claim re-explained with little new information.
- Repeated paragraph functions, such as several roadmaps or repeated contributions.
- Repeated qualifications and cautionary formulas that add no new scope.

Report the locations together so the author can decide which occurrence to keep or rewrite. Distinguish genuine redundancy from necessary consistency:

- Stable technical terms and abbreviations must remain unchanged; never rotate synonyms for a concept.
- Definitions may need to recur when sections are read standalone.
- Abstract, introduction, results, and conclusion intentionally revisit the central claim; flag near-verbatim reuse or repeated detail, not the existence of summary alone.
- Captions and tables may restate a result needed for standalone reading.
- Repeated citation/result facts can be necessary when their surrounding role differs.

### Natural academic flow

Review paragraph-level patterns that make prose feel templated:

- Long chains of `However`, `Therefore`, `Moreover`, `Additionally`, `Accordingly`, and similar transitions.
- Repeated antithetical frames such as `X rather than Y` or `not X, but Y`.
- Formulaic roadmaps, announcements, contribution lists, and mechanical `First, Second, ...` sequences.
- Repeated sentence openings, cadence, triads, or nominalized summaries.

Flag patterns only where repetition is conspicuous or obscures the argument. Do not ban legitimate signposting, enumeration, or contrast. Vary sentence structure only where it improves clarity; do not introduce filler, rhetorical flourishes, or forced synonym variation.

Respect the manuscript language. Do not translate text or apply English-specific advice mechanically to Ukrainian or another language.

## Suggested revisions

Make the smallest revision that solves the identified issue. Keep established terminology, citation placement, labels, and project-specific phrasing. Never:

- Invent, remove, strengthen, or weaken a claim.
- Add or change numerical results, statistics, or uncertainty.
- Add, remove, or reorder citations.
- Turn a `\ref`/`\eqref` into a hard-coded section number.
- Introduce a citation key, terminology variant, or backbone name not already present.
- Convert LaTeX to plain prose or alter its environments.
- Rewrite an entire paragraph when a sentence-level fix is enough.

If a sentence can be clarified only by guessing the author's intended meaning, report the ambiguity and stop at a structural suggestion. Do not silently resolve it.

## Review output

For every finding, include:

- The source location (`path:line`).
- Category: `punctuation`, `sentence complexity`, `redundancy`, or `natural flow`.
- A short excerpt identifying the issue.
- Why it is a problem in this context.
- A minimal suggested revision or split location.

Group findings by file. Put repetition spanning several files in a separate cross-file section with all relevant locations. Start with the files reviewed and files skipped (with reasons), and end with a short priority list of the highest-value revisions. Prefer a few substantive findings over exhaustive trivia. In writing mode, apply these rules without producing this report.
