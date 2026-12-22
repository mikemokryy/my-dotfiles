---
name: Academic Style
description: Review or guide academic prose for specificity, attribution, formulaic language, voice consistency, sentence complexity, punctuation, redundancy, and flow while preserving scientific content and project conventions.
---

# Academic Style

Use this skill in one of two modes:

- **Writing mode:** the `academic-writer` agent loads it silently while drafting or revising prose. Apply the guidance to the requested text; do not emit a style report unless the user asks for one.
- **Review mode:** `/academic-review` invokes it to inspect manuscript text and report findings with suggested revisions. Review mode is strictly read-only: do not create, edit, delete, format, or compile files.

The goal is clear, natural academic prose in the author's established voice. There is no reliable authorship score: do not label text as AI-generated, assign an AI probability, or promise detector outcomes.

## Guidance principles

Evaluate and revise prose using the criteria in this skill. Focus on concrete improvements in specificity, clarity, natural cadence, and voice consistency. Address substantive problems—generic claims, weak attribution, superficial interpretation, or unclear expression—rather than merely changing surface features.

Apply guidance in this order:

1. Project instructions govern scientific content, terminology, citations, and manuscript conventions.
2. The author's established voice and manuscript conventions guide tone and structure.
3. The skill's specificity, language, voice, and readability criteria guide revision.
4. Revision safeguards preserve meaning and avoid introducing unsupported specificity.

Evaluate recurring patterns in context rather than matching individual words. Formal prose, perfect grammar, transitional words, isolated contrastive constructions, and em-dash use are not sufficient grounds for a finding. Do not infer authorship, assign AI probabilities, or optimize for detector outcomes.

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

Apply these checks to prose only, within the markup protections above. Distinguish substantive and stylistic issues from sentence-level readability polish.

### Content specificity and attribution

Use the following criteria to identify statements that sound substantive but add little support:

- **Undue emphasis on significance, legacy, and broader trends:** flag generic importance, novelty, impact, or field-level claims that are not grounded in the manuscript's specific contribution or evidence.
- **Superficial analyses:** flag trailing interpretations such as "highlighting," "underscoring," or "demonstrating" when they merely repeat the result or attach an unsupported assessment. Keep an interpretation that genuinely explains the result.
- **Vague expression of connection or association:** flag "associated with," "connected to," or "related to" when the evidence supports a direct statement of the relationship.
- **Vague attributions and overgeneralization of opinions:** flag collective claims such as "studies suggest" or "experts argue" when the cited evidence supports only a narrower attribution. Do not invent certainty or breadth.
- **Outline-like conclusions about challenges and future prospects:** flag rigid, generic challenges/future-work formulas, not substantive limitations tied to the study.

If the manuscript contains enough evidence to state a mechanism, result, relationship, or attribution precisely, suggest that wording. Otherwise report the missing support instead of inventing specificity.

### Formulaic language and cadence

- **Conspicuous vocabulary density:** examine clusters or repetition of words such as *crucial*, *pivotal*, *robust*, *underscore*, *highlight*, *enhance*, *foster*, *intricate*, and *valuable* where they add little information. Do not flag isolated words or technically necessary uses; *robust* may describe an actual statistical property.
- **Avoidance of basic copulatives:** flag inflated substitutes such as "serves as," "features," or "represents" when a clear *is*, *are*, or *has* construction says the same thing. Do not force simple constructions where the longer wording carries necessary meaning.
- **Negative parallelisms:** flag conspicuous repetition of `not X, but Y`, `not only X, but Y`, `X rather than Y`, or similar constructions across nearby paragraphs. One legitimate distinction is normal academic prose.
- **Rule of three:** flag conspicuous three-part phrases, adjective series, or lists used to make thin analysis appear comprehensive. A genuine three-item enumeration is not a finding.

### Voice and style consistency

Check for a pronounced shift in writing style across sections, including cadence, abstraction, hedging, technical specificity, and rhetorical patterning. Compare edited or targeted passages with the author's established voice in surrounding manuscript text. Preserve legitimate differences between section functions; do not impose uniformity, introduce artificial variation, or add errors to sound more human.

### Sentence and paragraph readability

The following checks support clear academic prose. They guide revision but should not be used to infer authorship or writing origin.

#### Contextual punctuation and symbols

Review unusual or repetitive prose punctuation, especially:

- Em dashes written as `---` or Unicode dashes, including paired parenthetical dashes.
- Semicolon chains joining separate claims.
- Repeated colon constructions, dense parenthetical asides, ellipses, and decorative symbols.

Flag only punctuation that makes a passage harder to read or contributes to a repetitive pattern. Do not globally replace symbols or normalize typography. Preserve and do not flag:

- `--` and `---` inside math, ranges, names, or omitted table values.
- Formal metadata punctuation required by a thesis template.
- Correctly used en dashes for ranges and compounds such as `Kolmogorov--Smirnov`.
- LaTeX syntax such as itemize labels and spacing commands.

When suggesting a change, prefer restructuring the sentence over mechanically swapping a dash for a comma. Judge punctuation by readability, meaning, and repetition rather than treating any mark as a writing-origin signal.

#### Sentence complexity

Flag sentences that are difficult to follow because they carry several independent claims, long qualification chains, or multiple nested contrastive clauses. Length is only a clue: a long mathematical definition can be clear, while a shorter sentence can still contain unrelated assertions.

Suggest a logical split at a clause boundary, preserving:

- The relationship between conditions and consequences.
- Comparisons and scope qualifiers (`only`, `tested`, `under this budget`, and similar terms).
- Hedging and uncertainty.
- Every mathematical expression, number, citation, and technical modifier.
- The original meaning and emphasis.

Do not impose a rigid sentence-length target, split a definition merely because it is long, or make adjacent sentences uniformly short. If no wording change is needed, a split-location suggestion is sufficient.

#### Redundancy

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

#### Natural transitions and paragraph flow

Review paragraph-level patterns that make prose feel templated or hard to follow:

- Long chains of `However`, `Therefore`, `Moreover`, `Additionally`, `Accordingly`, and similar transitions.
- Formulaic roadmaps, announcements, contribution lists, and mechanical `First, Second, ...` sequences.
- Repeated sentence openings, cadence, or nominalized summaries that create a monotonous rhythm.

Flag patterns only where repetition is conspicuous or obscures the argument. Do not treat transitional words, signposting, enumeration, or formal prose as AI indicators in isolation. Vary sentence structure only where it improves clarity; do not introduce filler, rhetorical flourishes, or forced synonym variation.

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

Make a statement more specific only when the manuscript already supports the added mechanism, evidence, relationship, or attribution; otherwise flag the missing support instead of inventing it. Preserve natural *is*, *are*, and *has* phrasing and supported qualifiers rather than replacing them with stilted constructions. Do not deliberately add grammatical errors, colloquialisms, or artificial variation to make prose appear less formulaic.

If a sentence can be clarified only by guessing the author's intended meaning, report the ambiguity and stop at a structural suggestion. Do not silently resolve it.

## Review output

For every finding, include:

- The source location (`path:line`).
- Category: `specificity`, `attribution`, `language pattern`, `voice consistency`, `punctuation`, `sentence complexity`, `redundancy`, or `natural flow`.
- A short excerpt identifying the issue.
- Why it is a problem in this context.
- A minimal suggested revision or split location.

Group findings by file. Report a recurring pattern once with representative locations rather than enumerating every occurrence. Put repetition spanning several files in a separate cross-file section with all relevant locations. Start with the files reviewed and files skipped (with reasons), and end with a short priority list of the highest-value revisions. Prefer a few substantive findings over exhaustive trivia. In writing mode, apply these rules without producing this report.

## Background reference

[Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) is optional background reading. It is not required to apply this skill and is not evidence of authorship.
