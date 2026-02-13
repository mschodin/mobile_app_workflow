---
name: review
description: Run quality gates (typecheck, lint, test, build) then code review all changes against project standards
user_invocable: true
---

# Review Pipeline

Two phases: quality gates first, then code review via the reviewer agent.

## Phase 1 — Quality Gates (you run this directly)

Run each gate from `apps/mobile/`:

```bash
cd apps/mobile && npm run typecheck
cd apps/mobile && npm run lint
cd apps/mobile && npm run test
```

**ALL gates must pass before Phase 2.** If any fail, report the errors and stop.

## Phase 2 — Code Review (dispatch `reviewer` agent)

Only after all quality gates pass, dispatch the reviewer agent:

```
Task(
  subagent_type: "reviewer",
  description: "Code review current changes",
  prompt: "Review all uncommitted and staged changes in this repository.

Run these commands to gather changes:
- git diff
- git diff --cached
- git status --short

Review against these criteria:

**Architecture**: Vertical Slice Architecture compliance, no cross-slice imports except via src/lib/
**TypeScript**: No `any` types, proper error handling, Zod schemas for external data
**React Native**: FlatList for lists, safe area handling, platform-specific code, expo-image
**Subscriptions**: RevenueCat entitlement checks (not product IDs), restore purchases, webhook sync
**Security**: No secrets in code, RLS on new tables, validated responses, SecureStore for sensitive data
**Performance**: No ScrollView+map for lists, proper memoization, no unnecessary re-renders

Return a structured review:
## Review Summary
- Files reviewed: N
- Issues found: N (critical: N, warning: N, info: N)

## Issues
### [CRITICAL/WARNING/INFO] filename:line — description
Suggested fix: ...

Be concise — focus on real issues, not style nitpicks."
)
```

Present the reviewer's findings to the user. If CRITICAL issues exist, they must be fixed before proceeding.

## RULES

- **NEVER perform code review yourself** — always dispatch the reviewer agent
- You MAY run quality gate commands directly
- Report both quality gate results and reviewer findings to the user
