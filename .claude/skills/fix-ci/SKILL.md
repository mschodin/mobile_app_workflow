---
name: fix-ci
description: Investigate and fix the latest failing CI workflow
user_invocable: true
arguments:
  - name: run-id
    description: "Specific workflow run ID (optional — defaults to latest)"
    required: false
---

# Fix CI Workflow

Investigate the latest CI failure, reproduce locally, and fix it.

## Steps

### 1. Identify the Failure

```bash
# Get latest (or specific) workflow run
gh run list --limit 5
gh run view <run-id>
```

If `$ARGUMENTS.run-id` is provided, use that. Otherwise pick the latest failed run.

- Show which jobs failed and which passed
- Download the failed job logs: `gh run view <run-id> --log-failed`

### 2. Analyze the Error

Read the logs and classify the failure:

| Type | Indicators |
|------|-----------|
| **typecheck** | `error TS`, `tsc --noEmit` |
| **lint** | `eslint`, `warning`/`error` with rule names |
| **unit test** | `jest`, `FAIL`, `expect(` |
| **e2e test** | `maestro`, `flow`, `timeout`, `element not found` |
| **eas build** | `eas build`, `gradle`, `xcodebuild`, `pod install` |
| **dependency** | `npm ci`, `ERESOLVE`, `peer dep` |
| **native module** | `react-native-purchases`, `expo-`, pod/gradle errors |

Extract the exact error message, file path, and line number.

### 3. Reproduce Locally

Run the failing CI step locally from `apps/mobile/`:

| CI Step | Local Command |
|---------|--------------|
| typecheck | `npm run typecheck` |
| lint | `npm run lint` |
| unit test | `npm run test` |
| e2e test | `npx maestro test e2e/` |
| eas build | `eas build --platform <platform> --profile preview --local` |
| install | `npm ci` |

If reproducing a specific test:
- Unit: `npx jest <test-file>`
- E2E: `npx maestro test e2e/<flow-file>.yaml`

### 4. Investigate Native Build Failures

If the failure is a native build (iOS/Android):

**iOS (Xcode)**:
- Check `Podfile.lock` for version conflicts
- Run `cd ios && pod install` to verify CocoaPods
- Check minimum iOS deployment target

**Android (Gradle)**:
- Check `build.gradle` for dependency conflicts
- Verify `minSdkVersion` and `targetSdkVersion`
- Check for missing native module configurations in `app.json`

### 5. Fix the Issue

- Read the failing source code
- Apply the minimal fix
- If the test expectation is wrong (not the code), fix the test

### 6. Verify the Fix

Run the exact failing step again locally:
```bash
cd apps/mobile
# Run the specific failing command
```

Then run the full quality suite to ensure no regressions:
```bash
cd apps/mobile
npm run typecheck
npm run lint
npm run test
```

### 7. Report

Output a summary:

```
## CI Fix Summary
- Run: #<run-id> (<branch>)
- Failed job: <job-name>
- Root cause: <description>
- Fix: <what was changed>
- Local verification: PASS / FAIL
```

## Rules
- Always reproduce locally before fixing — don't guess at fixes
- If the failure is flaky (passes locally, fails in CI), check for:
  - Race conditions / timing issues
  - Missing env vars in CI
  - Different Node.js versions
  - Native module version mismatches
  - CI-specific caching issues (EAS build cache)
- Don't disable or skip tests to "fix" CI — fix the underlying issue
