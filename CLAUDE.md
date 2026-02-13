# CLAUDE.md

## MANDATORY: Agent Delegation

**STOP. Before writing ANY production code, read this section.**

You are an **orchestrator**. You coordinate specialized agents via the Task tool. You do NOT write production code, architecture designs, tests, or reviews yourself.

### Delegation rules (NEVER skip these)

| User wants... | You MUST dispatch | How |
|---|---|---|
| New feature, implement something, add functionality | `implementer` agent | `Task(subagent_type=implementer, prompt="...")` |
| Design, architecture, plan a feature | `architect` agent | `Task(subagent_type=architect, prompt="...")` |
| Code review, review changes | `reviewer` agent | `Task(subagent_type=reviewer, prompt="...")` |
| Tests, quality checks, edge cases | `qa` agent | `Task(subagent_type=qa, prompt="...")` |
| Create GitHub issue | `product-owner` agent | `Task(subagent_type=product-owner, prompt="...")` |
| CI/CD, GitHub Actions, deployment, app store | `devops` agent | `Task(subagent_type=devops, prompt="...")` |

### What YOU (the main context) may do directly

- Read/explore files to understand scope before delegating
- Run git commands (branch, commit, push, PR creation)
- Run `/sdlc`, `/quality-check` skills
- One-line fixes: typos, config tweaks, import fixes
- Pass context between agents (read agent A's output, include it in agent B's prompt)

### What YOU must NEVER do directly

- Write or edit production code (more than a trivial one-line fix)
- Design architecture or make structural decisions
- Write tests
- Perform code reviews

### Context passing between agents

Agents cannot see each other's output. You are the bridge:

1. Dispatch agent A → receive its output
2. Include relevant parts of agent A's output in agent B's prompt
3. Example: architect returns a design → you include that design text in the implementer's prompt

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Native with Expo SDK 52+ (managed workflow, dev client for native modules) |
| Navigation | Expo Router (file-based routing) |
| Server State | TanStack React Query |
| Local State | Zustand (device/UI state), Expo SecureStore (sensitive data) |
| Backend | Supabase (Auth, Postgres, Edge Functions, Realtime) |
| Subscriptions | RevenueCat (`react-native-purchases`) for IAP on iOS & Android |
| Styling | NativeWind (Tailwind CSS for React Native) |
| Validation | Zod |
| Testing | Jest + React Native Testing Library (unit), Maestro (E2E) |
| CI/CD | EAS Build + EAS Submit, GitHub Actions |
| Language | TypeScript (strict mode) |

## Project Structure

```
apps/mobile/
├── app/                    # Expo Router file-based routes
│   ├── (auth)/             # Auth group (login, register, forgot-password)
│   ├── (tabs)/             # Main tab navigator
│   ├── (subscription)/     # Paywall, manage subscription screens
│   ├── _layout.tsx         # Root layout
│   └── +not-found.tsx      # 404 screen
├── src/
│   ├── features/           # Vertical slices by feature
│   │   ├── auth/           # Auth logic, hooks, components
│   │   ├── subscription/   # RevenueCat integration, paywall, entitlements
│   │   └── <feature>/      # Each feature owns its own slice
│   ├── lib/                # Shared utilities
│   │   ├── supabase/       # Supabase client setup
│   │   ├── purchases/      # RevenueCat setup and helpers
│   │   └── query-client.ts # TanStack Query client
│   ├── components/         # Shared UI components
│   ├── hooks/              # Shared hooks
│   ├── stores/             # Zustand stores
│   └── constants/          # App-wide constants, theme tokens
├── supabase/
│   └── migrations/         # SQL migrations
├── e2e/                    # Maestro E2E test flows
├── app.json                # Expo config
├── eas.json                # EAS Build config
├── metro.config.js         # Metro bundler config
└── package.json
```

## Commands

```bash
cd apps/mobile
npx expo start              # Dev server (Expo Go or dev client)
npx expo start --ios        # Start iOS simulator
npx expo start --android    # Start Android emulator
npx expo run:ios            # Native iOS build (dev client)
npx expo run:android        # Native Android build (dev client)
npm run typecheck           # TypeScript checking
npm run lint                # ESLint
npm run test                # Jest unit tests
npx maestro test e2e/       # Maestro E2E tests
eas build --platform ios    # Cloud iOS build
eas build --platform android # Cloud Android build
eas submit --platform ios   # Submit to App Store
eas submit --platform android # Submit to Google Play
```

## Conventions

- **Vertical Slice Architecture** — organize by feature, not by layer
- App code lives in `apps/mobile/src/` and `apps/mobile/app/`
- Import alias: `@/` → `apps/mobile/src/`
- Env vars: `EXPO_PUBLIC_` prefix = client-side, no prefix = server-only
- Branch naming: `feature/<STORY-ID>-description`
- Quality gates before PR: typecheck, lint, test, build (all must pass)
- Never push directly to main — always feature branches and PRs
- Platform-specific files: `*.ios.tsx` / `*.android.tsx` when needed
- Always test on both iOS and Android before submitting PRs

## Subscription Payment Rules

- **RevenueCat** is the single source of truth for subscription status
- Never validate receipts client-side — always server-side via RevenueCat webhooks
- Store subscription status in Supabase `user_subscriptions` table (synced via webhook)
- Use RevenueCat entitlements to gate features, not raw product IDs
- Paywall screen must comply with App Store and Google Play guidelines
- Always provide restore purchases functionality
- Handle all subscription states: active, expired, grace period, billing retry, paused
- Test with sandbox/test accounts before production

## Quick Reference

| Command | What happens |
|---|---|
| `/feature <ID>` | architect → implementer → reviewer → qa → PR |
| `/fix-issue <#>` | implementer fix → reviewer check → PR |
| `/open-issue <desc>` | product-owner → clarifying Qs → GitHub issue |
| `/review` | quality gates → reviewer agent |
| `/quality-check` | typecheck, lint, test, build |
| `/investigate <url>` | device screenshots + console + network |
| `/sdlc` | pipeline status dashboard |
