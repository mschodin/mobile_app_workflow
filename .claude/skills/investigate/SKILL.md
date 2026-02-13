---
name: investigate
description: Investigate a running mobile app screen or URL using device tools
user_invocable: true
arguments:
  - name: url
    description: "Screen path to investigate (e.g., /(tabs)/home, /subscription/paywall) or a web URL"
    required: true
---

# Mobile App Investigation

You are investigating **$ARGUMENTS.url** on the running mobile app.

## Steps

### 1. Check Dev Server
- Verify Expo dev server is running: check terminal or `lsof -i :8081`
- If not running, suggest `cd apps/mobile && npx expo start`

### 2. For Web URLs (http/https)
- Use `playwright-cli` to open and screenshot the URL
- `playwright-cli open <url>`
- `playwright-cli screenshot`
- `playwright-cli snapshot`

### 3. For Mobile Screens (app paths)
Since we can't directly screenshot simulators via CLI, investigate by:
- Read the route file: `app/$ARGUMENTS.url.tsx` or the matching route
- Read all components and hooks used by that screen
- Check for console.log/console.error statements
- Check the data fetching logic (TanStack Query hooks)
- Check for platform-specific code (iOS vs Android)
- Review the navigation flow to/from this screen

### 4. Check for Common Issues
- Missing null checks on data
- Unhandled loading/error states
- Subscription entitlement checks bypassed
- Missing safe area handling
- Platform-specific bugs (check Platform.OS branches)
- AsyncStorage used for sensitive data (should be SecureStore)

### 5. Report
- Summarize the screen's structure and data flow
- List any issues found in the code
- Suggest fixes if issues are found
- Note any platform-specific concerns

## Notes
- For visual debugging, use Expo DevTools or React Native Debugger
- For network inspection, use Flipper or React Native Debugger
- Check Metro bundler terminal for build/runtime errors
