---
name: react-native-rules
description: React Native and mobile component patterns for this project
user_invocable: false
---

# React Native Rules

## Components
- Use named exports, not default exports: `export function ProfileCard() {}`
- Exception: route files (`app/`) must use default exports (Expo Router requirement)
- One component per file for screen-level components
- Co-locate small helper components in the same file
- Use NativeWind `className` for styling

## Navigation & Data Fetching
- Use Expo Router for all navigation (`<Link>`, `router.push()`)
- Use TanStack Query (`useQuery`, `useSuspenseQuery`) for server data
- Use Supabase Edge Functions for server-side logic (no server functions in RN)
- Never use `useEffect` for data fetching — use TanStack Query

## State
- Server state via TanStack Query (no Redux)
- Device/UI state via Zustand stores (`src/stores/`)
- URL state via Expo Router search params
- Local UI state only with `useState` — keep it minimal
- Sensitive data in `expo-secure-store`, never AsyncStorage for secrets
- Form state with controlled components or React Hook Form

## Lists & Performance
- ALWAYS use `FlatList` or `@shopify/flash-list` for lists — never `ScrollView` + `.map()`
- Provide `keyExtractor` for all lists
- Use `React.memo()` for expensive list items
- Use `useCallback` for event handlers passed to list items
- Avoid inline styles in list items — use StyleSheet or NativeWind

## Images & Media
- Use `expo-image` instead of React Native `Image` (better caching, performance)
- Always provide `contentFit` prop (cover, contain, fill)
- Use placeholder/blurHash for loading states

## Platform Handling
- Use `Platform.OS === 'ios'` / `Platform.OS === 'android'` for small differences
- Use `*.ios.tsx` / `*.android.tsx` file extensions for large platform differences
- Use `Platform.select({ ios: ..., android: ... })` for style differences

## Safe Areas & Layout
- Wrap all screens with `SafeAreaView` from `react-native-safe-area-context`
- Use `useSafeAreaInsets()` for custom safe area handling
- Use `KeyboardAvoidingView` for screens with text inputs
- Never hardcode dimensions — use Dimensions API or responsive utils

## File Naming
- Route files: as dictated by Expo Router (file-based)
- UI components: `PascalCase.tsx`
- Hooks: `use-kebab-case.ts`
- Stores: `use-kebab-case-store.ts`
- Constants: `kebab-case.ts`
