---
name: mobile-design
description: Mobile design system — colors, typography, spacing, components, and platform-specific patterns. Used by implementer and qa agents for consistent mobile UI.
user_invocable: false
---

# Mobile Design System

## NativeWind Theme (Tailwind for React Native)

```ts
// tailwind.config.ts
{
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter'],
        'sans-bold': ['Inter-Bold'],
      },
      colors: {
        brand: {
          primary: '#6366f1',       // Primary actions, CTAs
          'primary-dark': '#4f46e5', // Pressed state
          secondary: '#f59e0b',     // Accent, highlights
          background: '#ffffff',    // Main background
          surface: '#f8fafc',       // Card/section backgrounds
          text: '#0f172a',          // Primary text
          'text-secondary': '#64748b', // Secondary/muted text
          border: '#e2e8f0',        // Borders, dividers
          error: '#ef4444',         // Error states
          success: '#22c55e',       // Success states
          warning: '#f59e0b',       // Warning states
        },
      },
      borderRadius: {
        card: '16px',
        button: '12px',
      },
      spacing: {
        'screen-x': '16px',        // Horizontal screen padding
        'screen-y': '24px',        // Vertical screen padding
      },
    },
  },
}
```

## Typography Rules

- Headings: weight **700** (bold)
- Body: weight **400** (regular)
- Captions/labels: weight **500** (medium)
- Use system font scale — never disable Dynamic Type (iOS) / font scaling (Android)

## Component Patterns

| Component | NativeWind Classes |
|-----------|-------------------|
| Screen container | `flex-1 bg-brand-background px-screen-x` |
| Card | `bg-brand-surface rounded-card p-4 border border-brand-border` |
| Primary button | `bg-brand-primary rounded-button px-6 py-3 items-center` |
| Primary button text | `text-white font-sans-bold text-base` |
| Secondary button | `border border-brand-primary rounded-button px-6 py-3 items-center` |
| Text input | `border border-brand-border rounded-button px-4 py-3 text-brand-text` |
| Section title | `text-xl font-sans-bold text-brand-text mb-2` |
| Body text | `text-base text-brand-text` |
| Caption | `text-sm text-brand-text-secondary` |
| Divider | `h-px bg-brand-border my-4` |
| List item | `flex-row items-center py-3 border-b border-brand-border` |

## Mobile UI Rules

1. **Touch targets** — minimum 44x44pt (iOS) / 48x48dp (Android) for all tappable elements
2. **Bottom-heavy actions** — primary CTAs near the bottom of the screen (thumb zone)
3. **Loading states** — skeleton screens over spinners for content loading
4. **Empty states** — illustration + message + CTA for empty lists/views
5. **Error states** — inline error messages, not alert dialogs (except critical errors)
6. **Pull to refresh** — on all list screens
7. **Haptic feedback** — light impact on button presses, success/error on form submission
8. **Platform conventions** — back gesture (iOS swipe-back), material ripple (Android)
9. **Keyboard handling** — `KeyboardAvoidingView` on all form screens, dismiss on tap outside
10. **Dark mode** — support both light and dark color schemes via NativeWind `dark:` prefix

## Paywall Design

- Clear pricing display with monthly/annual toggle
- Feature comparison (free vs premium)
- Prominent CTA button with price in button text
- "Restore Purchases" link — always visible and accessible
- Subscription terms and links to Terms of Service / Privacy Policy (required by stores)
- Cancel anytime messaging
