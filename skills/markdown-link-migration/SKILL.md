---
name: markdown-link-migration
title: Move Your Docs Without Breaking Links
description: "Use when Markdown files are moving or being renamed and related links must keep working. Do not use for a general web link audit or for changing external URLs without a specific request."
tier: free
---

# Move Markdown documentation without breaking internal links

## Inputs
Get the old and proposed paths, documentation root, renderer, and permission to change files. If the move is not approved, provide a map and preview only.

## Steps
1. Inventory Markdown links, image paths, reference definitions, fragments, and supported HTML or wiki links. Exclude code examples and fenced code. Check inbound references from files that are not moving.
2. Resolve each internal target from its original source before moving anything. Keep already-broken links distinct from new breakage. Preserve external URLs and query strings.
3. Map both the source and target to their new locations, then compute the relative path from the new source. Keep percent-encoding and filename case consistent. Verify heading fragments with the destination renderer, including repeated headings.
4. Preview the moves and rewrites. Identify collisions, case-only renames, ambiguous fragments, and targets outside the intended root. Do not rewrite uncertain targets by similarity.
5. Once authorized, test the destination paths and fragments. Spot-check nested files, images, and backlinks in the actual renderer where possible. Report what was only checked on disk.

## Output
- Old-to-new path map and changed references by source file.
- Existing broken links, unresolved targets, and exact validation performed.
- Rollback steps for any actual move.

Never invent a target, heading slug, or supposed redirect. A matching filename is not evidence that a link points to the right document.
