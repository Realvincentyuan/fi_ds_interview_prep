---
name: markdown-list-spacing
description: >-
  Enforce a blank line before bulleted and numbered lists in Markdown files and
  chat responses so Zensical (Python-Markdown) renders lists properly. Use
  whenever creating, editing, or reviewing Markdown documentation in `docs/` or
  formatting multi-item lists after sentences or headings.
---

# Markdown List & Sentence Line-Break Formatting

Zensical uses Python-Markdown, which **fails to render a bullet or numbered list** when it immediately follows a sentence, colon, or heading without a blank line in between (collapsing the list into a single inline paragraph).

## Mandatory Formatting Rule

Always insert **one empty blank line** between any preceding text (sentence, paragraph, colon-terminated lead-in, heading, or display math block) and the first item of a bulleted (`-`, `*`, `+`) or numbered (`1.`, `2.`) list.

### Incorrect (Breaks Zensical Rendering)

```markdown
The key responsibilities include:
- **Product & Engineering**: Collaborating with payment teams.
- **Risk Strategy**: Designing ML guardrails.
```

### Correct (Renders Properly)

```markdown
The key responsibilities include:

- **Product & Engineering**: Collaborating with payment teams.
- **Risk Strategy**: Designing ML guardrails.
```

## Exceptions (Do Not Insert a Blank Line)

1. **Inside fenced code blocks** (```` ``` ````) or **Mermaid diagrams**.
2. **Between consecutive items of the same list** (e.g., `- item 1` followed by `- item 2`, or a parent bullet followed by its indented sub-bullet).
3. **Inside Markdown tables** (`| col |`) or **blockquotes** (`> ...`) unless starting a nested list inside the blockquote.

## Verification

Before finishing any Markdown file edit in `docs/`, verify no non-list prose line is immediately followed by a list marker (`- `, `* `, `+ `, `1. `) outside code fences:

```bash
perl -ne '
  $in_code = 1 - $in_code if /^```/;
  if (!$in_code && $prev_nonempty && !$prev_is_list && !$prev_is_quote && !$prev_is_fence && !$prev_is_hr && !$prev_is_table && /^(\s*)([-*+]|\d+\.)\s+/) {
    print "$ARGV:$.: $prev -> $_";
  }
  $prev = $_; chomp($prev);
  $prev_nonempty = ($_ !~ /^\s*$/);
  $prev_is_list = ($_ =~ /^\s*([-*+]|\d+\.)\s+/);
  $prev_is_quote = ($_ =~ /^\s*>/);
  $prev_is_fence = ($_ =~ /^```/);
  $prev_is_hr = ($_ =~ /^\s*---+\s*$/);
  $prev_is_table = ($_ =~ /^\s*\|/);
  if (eof) { close ARGV; $in_code = 0; $prev_nonempty = 0; }
' docs/**/*.md docs/*.md docs/*/*/*.md
```
