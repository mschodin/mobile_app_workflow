---
name: quality-check
description: Run typecheck, lint, test, and build quality gates for the mobile app
user_invocable: true
---

# Quality Check

Run the full quality suite for the mobile project.

## Steps

Run each check sequentially from `apps/mobile/`. Report pass/fail for each:

### 1. TypeScript
```bash
cd apps/mobile && npm run typecheck
```

### 2. ESLint
```bash
cd apps/mobile && npm run lint
```

### 3. Jest Tests
```bash
cd apps/mobile && npm run test
```

### 4. Expo Build Check
```bash
cd apps/mobile && npx expo export --platform ios 2>&1 | tail -5
```

## Report

After all checks complete, output a summary table:

| Check | Status |
|-------|--------|
| typecheck | PASS/FAIL |
| lint | PASS/FAIL |
| test | PASS/FAIL |
| build check | PASS/FAIL |

If any check fails, show the first 20 lines of errors and suggest fixes.

## Notes
- Run Jest with `--forceExit` if it hangs on native module cleanup
- Expo export check validates that the JS bundle compiles — not a full native build
- For full native build verification, use `eas build --platform all --profile preview`
