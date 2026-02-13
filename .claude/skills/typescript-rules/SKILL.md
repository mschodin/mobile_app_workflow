---
name: typescript-rules
description: TypeScript coding conventions for this mobile project
user_invocable: false
---

# TypeScript Rules

## Types
- Never use `any` — use `unknown` with type guards or explicit types
- Prefer `interface` for object shapes, `type` for unions/intersections
- Export types alongside their functions, not from barrel files
- Use `satisfies` for type-safe object literals: `const x = { ... } satisfies Config`

## Imports
- Use `@/` path alias for imports from `apps/mobile/src/`
- Group imports: external libs → `@/lib/` → relative slice imports
- Use `type` imports for type-only: `import type { Foo } from './types'`

## Error Handling
- Throw typed errors, not strings: `throw new Error('message')`
- Use discriminated unions for result types: `{ ok: true; data: T } | { ok: false; error: string }`
- Catch `unknown`, narrow with `instanceof`

## Functions
- Prefer named function declarations over arrow functions for top-level exports
- Use explicit return types on exported functions
- Keep functions small — max ~50 lines

## Zod
- Validate all external input (API responses, form data, deep link params) with Zod
- Co-locate schemas with their feature slice, not in separate schema files
- Use `z.infer<typeof schema>` for derived types

## React Native Specific
- Use `React.FC` sparingly — prefer explicit props interfaces
- Type navigation params explicitly using Expo Router's typed routes
- Type Supabase responses using generated types
