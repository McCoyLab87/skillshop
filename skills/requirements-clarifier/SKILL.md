---
name: requirements-clarifier
title: Turn "Build Me an App" Into a Plan
description: "Use when a rough feature or app request needs clear scope and observable acceptance criteria before implementation. Do not use to implement it or to review completed code."
tier: free
---

# Turn a vague project request into testable acceptance criteria

## Inputs
Capture the user, the job they need to do, their current workflow, and any firm deadlines or limits. Note which facts come directly from the requester.

## Steps
1. State the desired outcome in one sentence. Separate requested behavior from implementation ideas someone happened to mention. If an idea is a firm constraint, record who set it.
2. Describe one ordinary use case end to end. Identify the input, the visible result, and what happens if the input is missing, invalid, or repeated where that matters.
3. Keep core scope separate from optional work. Name out-of-scope changes explicitly, especially existing behavior or data that must stay untouched.
4. Turn each core requirement into a test with a concrete setup, action, expected result, and evidence. Avoid words like "fast" or "easy" without a meaningful threshold or observation.
5. Mark assumptions and unresolved decisions. Use reversible defaults for harmless details; ask a focused question before relying on a choice that changes cost, access, or scope.

## Output
- User and outcome, core scope, exclusions, and constraints.
- Acceptance tests with an observable pass condition for each requirement.
- Dependencies, assumptions with their effects, and the smallest set of decisions needed to start.

Never invent stakeholder approval, performance targets, data access, or customer needs. Label examples as examples. A plan is not permission to implement.
