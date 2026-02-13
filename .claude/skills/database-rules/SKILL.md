---
name: database-rules
description: Database migration, RLS, and query patterns for this mobile project
user_invocable: false
---

# Database Rules

## Migrations
- All schema changes via SQL migrations in `apps/mobile/supabase/migrations/`
- File naming: `YYYYMMDDHHMMSS_description.sql`
- Each migration is a single transaction — use `BEGIN; ... COMMIT;` for multi-statement
- Never modify existing migrations — create new ones for changes
- Test migrations locally with `supabase db reset`

## Row Level Security (RLS)
- RLS must be enabled on ALL tables: `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;`
- Every table needs at least one policy, even if it's permissive for authenticated users
- Common patterns:
  ```sql
  -- Authenticated users can read own data
  CREATE POLICY "read_own" ON user_data FOR SELECT
    USING (auth.uid() = user_id);

  -- Service role bypasses RLS (for Edge Functions)
  CREATE POLICY "service_all" ON user_data FOR ALL
    USING (auth.role() = 'service_role');
  ```

## Queries
- No ORMs — use Supabase client directly
- Use typed query helpers from `@/lib/supabase/`
- Always handle query errors: `const { data, error } = await supabase.from(...)`
- Use `.select()` with explicit columns, not `*`

## Schema Design
- Use `uuid` primary keys: `id UUID DEFAULT gen_random_uuid() PRIMARY KEY`
- Include audit columns: `created_at TIMESTAMPTZ DEFAULT now()`, `updated_at TIMESTAMPTZ DEFAULT now()`
- Foreign keys with `ON DELETE CASCADE` where appropriate
- Use enums for fixed value sets: `CREATE TYPE subscription_status AS ENUM (...)`

## Subscription-Related Tables
- `user_subscriptions` — tracks RevenueCat subscription state per user
- Always include `user_id` FK to `auth.users(id)`
- Subscription status updated via webhook (Edge Function), not from mobile client
- RLS: users can SELECT own subscription, only service_role can INSERT/UPDATE

## Supabase Client (Mobile)
- Use `@supabase/supabase-js` directly (not `@supabase/ssr` — no SSR in RN)
- Client: `createClient(url, anonKey, { auth: { storage: ExpoSecureStoreAdapter } })`
- Never use service role key on the mobile client
- Use Expo SecureStore adapter for auth token persistence
