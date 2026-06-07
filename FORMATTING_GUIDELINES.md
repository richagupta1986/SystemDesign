# Formatting Guidelines for Chapter Markdown

This document defines a consistent formatting system for extracted book chapters.
Use this for future chapter cleanup and visual enhancement work.

## 1. Core Principles

- Preserve source meaning and sequence.
- If asked for format-only changes, do not alter wording.
- Keep diagrams/images in source order and centered.
- Prefer readability for interview revision and quick scanning.
- Keep this guideline updated whenever a new formatting pattern is adopted.

## 2. File-Level Structure

Recommended order:

1. YAML front matter
2. Main H1 chapter title
3. Inline style block (only if HTML/CSS-enhanced formatting is required)
4. Chapter wrapper container
5. Section content

Minimal front matter keys:

- title
- chapter
- subtitle
- source
- generated_on
- layout_mode

## 3. Heading Hierarchy

- Use `#` for chapter title.
- Use `##` for major steps/sections.
- Use `###` for subsections.
- Keep heading text exactly as source unless user requests rewrite.

## 4. Image Formatting

Center images consistently:

```html
<p align="center"><img src="inline_images/chapter-XX/your-image.jpg" alt="Description" /></p>
```

Rules:

- Do not convert images to full-page embeds unless explicitly requested.
- Keep image order aligned with source reading flow.
- Keep alt text concise and consistent.
- Apply a subtle frame style to centered images (border, radius, soft shadow) for visual consistency.

## 5. Reusable Visual Blocks

### 5.1 Chapter-Level Note
Use for interview framing and quick context.

```html
<div class="chapter-note"><strong>Interview lens:</strong> ...</div>
```

### 5.2 Step Goal Card
Use immediately under major step headings.

```html
<div class="step-card"><strong>Goal:</strong> ...</div>
```

### 5.3 Q&A Box (Candidate/Interviewer)
Use for clarification dialogues.

```html
<div class="qa-box">
  <div class="qa-intro">...</div>
  <div class="qa-row"><span class="qa-candidate">Candidate:</span> ...<br />
  <span class="qa-interviewer">Interviewer:</span> ...</div>
</div>
```

Rules:

- Candidate and Interviewer must be on separate lines.
- Keep labels visibly distinct with color and weight.

### 5.4 Flow Box (Component Flows)
Use for role/component bullets like User, Load balancer, Web servers.

```html
<div class="flow-box">
  <ul class="flow-list">
    <li><strong>User:</strong> ...</li>
    <li><strong>Load balancer:</strong> ...</li>
  </ul>
</div>
```

Rules:

- Keep original sentence text unchanged.
- Emphasize only the label before colon.

### 5.5 Numbered Flow Box (Process Sequences)
Use for long numbered sequences that represent ordered workflows.

```html
<div class="flow-box">
  <ol class="flow-list flow-list-number">
    <li>...</li>
    <li>...</li>
  </ol>
</div>
```

Rules:

- Preserve original order and sentence wording.
- Use this for dense 4+ step sequences to improve scanability.

## 6. Highlighting for Revision

Use two levels:

- Primary highlight (`.hl`) for must-remember key sentences, core definitions, or critical concepts (e.g., specific definitions, formulas, or system rules).
- Secondary highlight (`.hl-soft`) for highly specific architectural terms, metrics, or trade-offs.

Guideline:

- **Highlight selectively and conceptually:** Avoid highlighting the same word or two-word terminals (like `<span class="hl">vertical scaling</span>` or `<span class="hl">load balancer</span>`) over and over again on every single occurrence. This creates visual noise.
- **Support rapid revision:** Highlight only the first definition, the core statement, or the critical takeaway sentence. For example:
  - Definition: `**Vertical scaling**, referred to as “scale up”, means <span class="hl">the process of adding more power (CPU, RAM, etc.) to your servers</span>.`
  - Trade-off/Bottleneck: `Vertical scaling has <span class="hl-soft">a hard limit: it is impossible to add unlimited CPU and memory to a single server</span>.`
  - Core Function: `A **load balancer** <span class="hl">evenly distributes incoming traffic among web servers</span>.`
- Keep the rest of the occurrences as regular unhighlighted text or bold tags without repeating the `.hl` span.
- Ensure highlighted sections are distinct, readable, and highly valuable for scanning.

## 7. API Block Formatting

Use a dark API command block and bold params labels.

```html
<div class="api-box">POST /v1/me/feed</div>
```

Then:

- `**Params:**`
- bullet list with bold parameter names

## 8. List Cleanup Rules

When normalizing extracted lists:

- Ensure one bullet item per line.
- Merge wrapped lines into the same bullet only when they belong to the same item.
- Preserve punctuation and original content text.

## 9. Citations and References

Inline citation format:

- Convert numeric citations to links targeting end-of-chapter anchors.
- Example: `[1](#ref-1)` and `[2](#ref-2)`

Reference section format:

- Add stable anchors before each reference item.
- Make reference titles clickable links.

Example:

```markdown
<a id="ref-1"></a>[1] [How News Feed Works](https://www.facebook.com/help/327131014036297/)

<a id="ref-2"></a>[2] [Friend of Friend recommendations Neo4j and SQL Sever](http://example.com)
```

Rules:

- Keep citation numbering unchanged from source.
- Do not invent or rewrite citation titles unless fixing obvious typos requested by user.
- Ensure every inline citation has a matching reference anchor.

## 10. CSS Style Conventions

- Keep class names semantic and reusable.
- Use soft backgrounds and moderate contrast for readability.
- Avoid neon or low-contrast color pairs.
- Keep padding/radius consistent across cards.

Current reusable classes:

- `.chapter-shell`
- `.chapter-note`
- `.step-card`
- `.api-box`
- `.pill-pros`
- `.pill-cons`
- `.qa-box`
- `.qa-intro`
- `.qa-row`
- `.qa-candidate`
- `.qa-interviewer`
- `.flow-box`
- `.flow-list`
- `.flow-list-number`
- `.hl`
- `.hl-soft`

## 11. Format-Only Safety Checklist

Before finalizing format-only edits:

1. Confirm no wording changes in source sentences.
2. Confirm image links still resolve.
3. Confirm centered image blocks are preserved.
4. Confirm Candidate/Interviewer lines are split in Q&A sections.
5. Confirm similar flow lists use the same style treatment.
6. Confirm inline citations link to valid `#ref-N` anchors.
7. Confirm reference URLs are clickable and unbroken.
8. Confirm numbered workflows use `flow-list flow-list-number` where appropriate.

## 12. Portability Note

Some markdown renderers may limit `<style>` support.
If portability is required:

- Keep structure in HTML blocks.
- Fall back to standard markdown emphasis and blockquotes.
- Avoid relying on advanced CSS behavior.

## 13. Maintenance Workflow

When formatting standards evolve, update this file in the same change set.

Standing policy:

- Always update this guideline after every formatting-related change, even for small adjustments (colors, spacing, list style, callouts, citation linking, or image layout).

Minimum update checklist:

1. Add the new pattern under the appropriate section.
2. Add or update an example snippet.
3. Update the safety checklist if validation rules changed.
4. Keep section numbering and class lists in sync.
