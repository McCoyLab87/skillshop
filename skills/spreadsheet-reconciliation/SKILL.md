---
name: spreadsheet-reconciliation
title: Find What Doesn't Match
description: "Use when two spreadsheet exports need matching rows, exception counts, or amount checks. Do not use to edit the source files, produce a financial attestation, or merge records on an unapproved rule."
tier: free
---

# Reconcile two spreadsheet exports and explain unmatched rows

## Inputs
Record both file and tab names, export times, populations, filters, and the expected unit of one row. Use read-only copies and prefer row references to unnecessary personal data.

## Steps
1. Capture each input's row count and relevant totals. Check for blank keys, repeated headers, hidden or excluded rows, and nonnumeric amounts.
2. Pick the shared key at the correct level, such as invoice plus line number. Preserve leading zeros and raw values. Report duplicate keys before joining; never silently keep the first row.
3. Normalize only approved fields. Confirm date interpretation, currency, rounding, and whether blank differs from zero. Avoid fuzzy matches unless the owner approves a rule; label suggested matches separately.
4. Match unique pairs and separate matched differences, left-only, right-only, and ambiguous rows. For each difference, show the source row and the original values. Do not sum different currencies together.
5. Reconcile classified counts to the original counts on both sides and compare totals by currency. Explain any remaining gap or untested case.

## Output
- Source scope, keys and normalization applied.
- Counts and totals before and after comparison.
- Exceptions table: category, key, row on each side, difference, and next check.

Never invent matching keys, exchange rates, missing amounts, or reasons for differences. Do not overwrite the source exports or call the books reconciled when unresolved exceptions remain.
