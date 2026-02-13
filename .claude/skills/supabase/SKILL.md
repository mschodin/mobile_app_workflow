---
name: supabase
description: Supabase Auth, Postgres, Edge Functions, and RLS patterns for this mobile project.
user-invocable: true
---

# Supabase Patterns (Mobile)

## Client Setup
- Mobile client: `@/lib/supabase/client.ts` using `createClient` from `@supabase/supabase-js`
- Auth token storage: Expo SecureStore adapter (not AsyncStorage)
- Edge Functions for server-side logic (replaces server functions from web)

```typescript
// src/lib/supabase/client.ts
import { createClient } from '@supabase/supabase-js';
import * as SecureStore from 'expo-secure-store';

const ExpoSecureStoreAdapter = {
  getItem: (key: string) => SecureStore.getItemAsync(key),
  setItem: (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
};

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!,
  { auth: { storage: ExpoSecureStoreAdapter } }
);
```

## Environment Variables
- `EXPO_PUBLIC_SUPABASE_URL` — client-safe, public
- `EXPO_PUBLIC_SUPABASE_ANON_KEY` — client-safe, public
- `SUPABASE_SERVICE_ROLE_KEY` — Edge Functions only, never in mobile app

## Edge Functions
- Server-side logic lives in `supabase/functions/`
- Used for: webhook handlers (RevenueCat), server-side validation, admin operations
- Invoke from mobile: `supabase.functions.invoke('function-name', { body: { ... } })`
- Deploy: `supabase functions deploy function-name`

## Database Rules
- Write explicit SQL migrations in `apps/mobile/supabase/migrations/`
- Enable RLS on ALL new tables
- Use `gen_random_uuid()` for default UUIDs
- Use `now()` for default timestamps
- No ORMs — use typed queries with Supabase client

## Auth
- Use Supabase Auth for user management
- Auth state managed via `supabase.auth.onAuthStateChange()` listener
- Deep link callback for OAuth: configure in `app.json` scheme
- Link Supabase user ID to RevenueCat on login: `Purchases.logIn(userId)`
- Check auth state in root layout, redirect to auth screens if not logged in

## Realtime (Optional)
- Use `supabase.channel()` for real-time subscriptions
- Useful for live updates (e.g., subscription status changes)
- Clean up subscriptions in `useEffect` return
