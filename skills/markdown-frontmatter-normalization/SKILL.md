---
name: markdown-frontmatter-normalization
title: Clean Up Your Markdown File Details
description: "Use when a set of Markdown files needs consistent frontmatter fields and types without changing body text. Do not use for prose rewrites or to move files and repair links."
tier: free
---

# Normalize Markdown metadata while preserving document bodies

## Inputs
Identify the files in scope, the format and parser in use, and the agreed field names, types, aliases, and required values. If no schema is approved, propose one and produce a dry run only.

## Steps
1. Inventory frontmatter and note files with missing delimiters, invalid syntax, duplicate keys, or conflicting aliases. Preserve originals; avoid trying to repair ambiguous data silently.
2. Map aliases to canonical fields. Specify how you will handle empty values, scalar versus list inputs, and case. Preserve unknown fields, comments, and meaningful ordering where the format and parser permit.
3. Compute a preview diff first. Stop any change that would discard information or rewrite body bytes, line endings, or encoding unintentionally. Keep malformed or disputed files in an exception list.
4. If authorized to edit, apply the preview to just the approved files. Parse the result with the destination tool and check unchanged body bytes or hashes.
5. Run the same normalization again as a dry run. If the second run proposes more edits, fix the rules and repeat the check before calling the cleanup complete.

## Output
- Schema and alias map; list of changed, skipped, and ambiguous files.
- Preview or applied diff, parser result, body-preservation check, and second-run result.

Never invent IDs, tags, dates, authors, or categories to fill blank fields. Do not drop unknown metadata just to make the schema look clean.
