---
name: testing
description: Jest, React Native Testing Library, and Maestro testing patterns for this mobile project.
user-invocable: true
---

# Testing Patterns

## Jest (Unit + Integration)
- Config lives in `apps/mobile/jest.config.ts`
- Run: `npm run test` from `apps/mobile/`
- Run single file: `npx jest path/to/file.test.ts`

### Native Module Mocking (CRITICAL)
Native modules must be mocked in `jest.setup.ts` since they don't exist in the test environment:

```typescript
// jest.setup.ts
jest.mock('react-native-purchases', () => ({
  configure: jest.fn(),
  getOfferings: jest.fn(),
  purchasePackage: jest.fn(),
  restorePurchases: jest.fn(),
  getCustomerInfo: jest.fn(),
  logIn: jest.fn(),
  logOut: jest.fn(),
}));

jest.mock('expo-secure-store', () => ({
  getItemAsync: jest.fn(),
  setItemAsync: jest.fn(),
  deleteItemAsync: jest.fn(),
}));

jest.mock('expo-haptics', () => ({
  impactAsync: jest.fn(),
  notificationAsync: jest.fn(),
}));
```

### jest.mock Gotcha (IMPORTANT)
`jest.mock()` is hoisted to the top of the file. You CANNOT reference variables declared above it:

```typescript
// BAD — will be undefined
const mockFn = jest.fn()
jest.mock('./module', () => ({ doThing: mockFn }))

// GOOD — define inline
jest.mock('./module', () => ({ doThing: jest.fn() }))
import { doThing } from './module'
// Now doThing is the mock — use it for assertions
```

### Rules
- Test behavior, not implementation
- Prefer integration tests over unit tests
- Mock external services (Supabase, RevenueCat, Expo APIs), not internal functions
- Use `@testing-library/react-native` for component tests
- Use `fireEvent` for user interactions, `waitFor` for async assertions
- Use `renderWithProviders()` helper that wraps components with QueryClientProvider, etc.

## Maestro (E2E)
- Tests: `apps/mobile/e2e/` — YAML flow files
- Run: `maestro test e2e/` from `apps/mobile/`
- Interactive: `maestro studio` for building tests visually

### Example Maestro Flow
```yaml
# e2e/auth-flow.yaml
appId: com.yourapp.mobile
---
- launchApp
- assertVisible: "Sign In"
- tapOn: "Email"
- inputText: "test@example.com"
- tapOn: "Password"
- inputText: "password123"
- tapOn: "Sign In"
- assertVisible: "Home"
```

### E2E Test Priorities
1. Auth flow (login, register, logout)
2. Subscription purchase flow (paywall → purchase → entitlement check)
3. Core feature happy paths
4. Navigation between tabs/screens
5. Error states and offline handling
