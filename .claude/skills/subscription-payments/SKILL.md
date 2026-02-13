---
name: subscription-payments
description: RevenueCat subscription payment integration, IAP patterns, and store compliance for iOS and Android.
user-invocable: true
---

# Subscription Payments (RevenueCat)

## Architecture Overview

```
Mobile App (RevenueCat SDK)
    ↕ purchase / restore / check entitlements
RevenueCat Dashboard
    ↕ webhook events
Supabase Edge Function (webhook receiver)
    ↕ update subscription status
Supabase Database (user_subscriptions table)
```

## RevenueCat Setup

```typescript
// src/lib/purchases/setup.ts
import Purchases from 'react-native-purchases';
import { Platform } from 'react-native';

export function configurePurchases() {
  Purchases.configure({
    apiKey: Platform.select({
      ios: process.env.EXPO_PUBLIC_REVENUECAT_IOS_KEY!,
      android: process.env.EXPO_PUBLIC_REVENUECAT_ANDROID_KEY!,
    })!,
  });
}
```

## Core Operations

### Get Offerings (Products)
```typescript
const offerings = await Purchases.getOfferings();
const currentOffering = offerings.current;
// currentOffering.monthly, currentOffering.annual, etc.
```

### Purchase
```typescript
const { customerInfo } = await Purchases.purchasePackage(package);
const isPremium = customerInfo.entitlements.active['premium'] !== undefined;
```

### Restore Purchases
```typescript
const customerInfo = await Purchases.restorePurchases();
```

### Check Entitlements
```typescript
const customerInfo = await Purchases.getCustomerInfo();
const hasAccess = customerInfo.entitlements.active['premium'] !== undefined;
```

### Identify User (link to Supabase auth)
```typescript
// After Supabase login, identify user in RevenueCat
await Purchases.logIn(supabaseUserId);
// On logout
await Purchases.logOut();
```

## Entitlement Gating Pattern

```typescript
// src/features/subscription/hooks/use-entitlement.ts
export function useEntitlement(entitlementId: string) {
  return useQuery({
    queryKey: ['entitlement', entitlementId],
    queryFn: async () => {
      const info = await Purchases.getCustomerInfo();
      return info.entitlements.active[entitlementId] !== undefined;
    },
    staleTime: 1000 * 60 * 5, // 5 minutes
  });
}
```

## Supabase Webhook Handler

RevenueCat sends webhook events to a Supabase Edge Function. The Edge Function updates the `user_subscriptions` table.

Key webhook events to handle:
- `INITIAL_PURCHASE` — new subscription
- `RENEWAL` — subscription renewed
- `CANCELLATION` — subscription cancelled (still active until period end)
- `EXPIRATION` — subscription expired
- `BILLING_ISSUE` — payment failed, grace period started
- `PRODUCT_CHANGE` — upgraded/downgraded plan

## Database Schema

```sql
CREATE TABLE user_subscriptions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  revenuecat_id TEXT,
  entitlement TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'free', -- free, active, expired, grace_period, billing_retry
  product_id TEXT,
  expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(user_id, entitlement)
);

ALTER TABLE user_subscriptions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "users_read_own_subscription" ON user_subscriptions
  FOR SELECT USING (auth.uid() = user_id);
```

## Store Compliance Rules

### App Store (iOS)
- Display subscription price, duration, and renewal terms before purchase
- Link to Terms of Service and Privacy Policy on paywall
- Provide "Restore Purchases" button
- Clearly state that payment is charged to iTunes Account
- State cancellation policy: "Cancel anytime in Settings"
- Auto-renewable subscription terms must be visible before purchase

### Google Play (Android)
- Display subscription price and billing period
- Link to Terms of Service and Privacy Policy
- Provide subscription management link
- Display cancellation and refund policy
- Comply with Google Play billing library requirements

## Testing

- Use RevenueCat sandbox mode for development
- iOS: Use sandbox Apple ID accounts
- Android: Use test tracks and license testing accounts
- Test all subscription states: purchase, renewal, cancellation, expiration, grace period
- Test restore purchases flow
- Test network error handling during purchase
- Verify webhook delivery in RevenueCat dashboard
