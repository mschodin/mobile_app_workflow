---
name: expo-router
description: Expo Router, navigation, and file-based routing patterns for this mobile project.
user-invocable: true
---

# Expo Router Patterns

## File-Based Routing
- Routes live in `app/` directory
- File names become URL segments: `app/profile.tsx` → `/profile`
- Use `_layout.tsx` for layout routes (wraps children)
- Use `(group)` for route groups (no URL segment): `app/(tabs)/_layout.tsx`
- Use `[param]` for dynamic routes: `app/user/[id].tsx`
- Use `+not-found.tsx` for 404 handling

## Navigation Patterns
- Use `<Link href="/path">` for declarative navigation
- Use `router.push('/path')` for programmatic navigation
- Use `router.replace('/path')` to replace current screen
- Use `router.back()` to go back
- Access params with `useLocalSearchParams()` or `useGlobalSearchParams()`

## Layout Types
- **Stack**: Default layout, push/pop navigation
- **Tabs**: Bottom tab navigation with `(tabs)` group
- **Drawer**: Side drawer navigation
- **Modal**: Present as modal with `presentation: 'modal'` in route options

## Layout Configuration
```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';

export default function TabLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="settings" options={{ title: 'Settings' }} />
    </Tabs>
  );
}
```

## Auth Guard Pattern
```tsx
// app/_layout.tsx
import { Redirect, Stack } from 'expo-router';
import { useAuth } from '@/features/auth/hooks/use-auth';

export default function RootLayout() {
  const { session, isLoading } = useAuth();
  if (isLoading) return <SplashScreen />;
  if (!session) return <Redirect href="/(auth)/login" />;
  return <Stack />;
}
```

## Key Conventions
- Path alias: `@/` → `apps/mobile/src/`
- Route files: `app/<path>.tsx`
- Layouts: `app/<group>/_layout.tsx`
- API routes: Not available in Expo Router (use Supabase Edge Functions instead)
- Deep linking: Configured automatically from file structure in `app.json`
