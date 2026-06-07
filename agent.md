# Agent Operating Guide

## Scope

This file defines how the coding agent should work in this workspace for book chapter formatting and conversion tasks.

## Primary Objectives

- Convert and format chapter markdown files for high readability.
- Preserve source meaning and sequence.
- Keep diagrams/images positioned according to requested layout mode.
- Keep formatting standards documented in the root guideline file.

## Hard Rules

- Do not alter wording when the user asks for format-only changes.
- Center embedded images unless the user asks otherwise.
- Keep Candidate and Interviewer lines split for Q&A sections.
- Keep citation numbering unchanged.
- Link inline citations to anchored references when references exist.
- Remove front matter only when explicitly requested.

## Guideline Maintenance Rule

- Always update [FORMATTING_GUIDELINES.md](FORMATTING_GUIDELINES.md) after every formatting-related change, including small visual or structural adjustments.
- If a new formatting pattern is introduced, add:
  - a short rule,
  - an example snippet,
  - any safety-check updates.

## Preferred Formatting Patterns

- Use reusable HTML/CSS blocks:
  - chapter note cards,
  - step goal cards,
  - Q&A boxes,
  - flow boxes,
  - API blocks,
  - highlight spans.
- Keep styles soft, readable, and consistent.
- Prefer semantic class names and avoid one-off inline styles.

## Citation and Reference Pattern

- Inline: `[N](#ref-N)`
- Reference entry: `<a id="ref-N"></a>[N] [Title](URL)`
- Ensure each inline citation resolves to a matching anchor.

## Change Safety Checklist

Before finishing formatting edits:

1. Confirm no accidental wording changes in format-only tasks.
2. Confirm image paths still resolve.
3. Confirm centered image blocks are preserved.
4. Confirm similar sections use consistent formatting.
5. Confirm citation links and reference anchors are valid.

## Workflow

1. Read target file section.
2. Apply minimal, focused formatting edits.
3. Verify changed sections render correctly.
4. Update [FORMATTING_GUIDELINES.md](FORMATTING_GUIDELINES.md) if any formatting behavior changed.
5. Report what changed and where.
