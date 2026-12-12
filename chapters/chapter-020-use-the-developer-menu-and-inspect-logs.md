# Chapter 020 — Use the Developer Menu and Inspect Logs

The developer menu and logs help you inspect a running app without guessing. The menu can offer actions such as reloading, opening debugging tools, or switching development options. Available actions differ across Expo Go, a development build, a platform, and SDK version.

## Learning Goals

- Open the developer menu for a running development app.
- Distinguish a JavaScript error, native error, and warning.
- Use logs to locate the first useful cause of a problem.
- Add useful development logs without exposing secrets.
- Inspect UI and performance with development tools.

## Open the Developer Menu

In a development app, open the developer menu using the platform's supported gesture or keyboard shortcut. A physical device may use a shake gesture; an emulator or simulator may provide a menu action or key shortcut. Current options are shown by the running client. Do not rely on a key remembered from a different release.

Common actions may include:

- Reload the app.
- Toggle development overlays or performance indicators.
- Open a JavaScript debugger or React developer tools.
- Inspect element or layout information.
- Report a problem or view runtime information.

The menu is available in development builds and is not part of a typical store-facing screen.

## Read Logs in Order

Logs may appear in the terminal, development overlay, or device tooling. Start with the earliest relevant error, not the last line of a long stack trace.

When you see an error:

1. Read the complete message.
2. Find the file path and line number.
3. Check the code at that line and the code that called it.
4. Fix one likely cause.
5. Save and reproduce the same action.
6. Confirm the error no longer occurs.

Example:

```text
TypeError: Cannot read property 'name' of undefined
at ProfileCard (components/ProfileCard.tsx:14)
```

This tells you `ProfileCard` tried to read `name` from a missing value. Check whether the parent passed the expected profile, whether data is still loading, and whether the value can be absent.

## Add Useful Logs

Use `console.log` for values and `console.warn` for unexpected but recoverable conditions. Remove noisy logs before release or keep only intentional diagnostics.

```tsx
function calculateTripDays(start: Date, end: Date): number {
  const difference = end.getTime() - start.getTime();
  const days = Math.ceil(difference / (1000 * 60 * 60 * 24));
  console.log('Calculated trip days:', days);
  return Math.max(days, 0);
}
```

Log the information needed to understand the issue, but do not log passwords, access tokens, private personal data, or full request headers that may contain credentials.

For a recoverable invalid input:

```ts
function parseQuantity(value: string): number | null {
  const parsed = Number(value);
  if (!Number.isInteger(parsed) || parsed < 0) {
    console.warn('Quantity must be a non-negative whole number.');
    return null;
  }
  return parsed;
}
```

## Use Error Boundaries and Error States

An error boundary can show a fallback for rendering errors in part of the component tree. It does not catch every error, such as every event-handler exception or rejected request. Network calls still need explicit `try/catch` and visible loading/error states.

```tsx
async function loadProfile() {
  try {
    const profile = await fetchProfile();
    setProfile(profile);
  } catch (error) {
    console.error('Profile request failed:', error);
    setError('We could not load your profile. Try again.');
  }
}
```

Give the user a useful message, while the development logs keep technical details for diagnosis. Avoid showing raw stack traces in a production screen.

## Inspect Layout and Performance

When a control is misplaced, use element inspection or temporary diagnostic styles to check its size and parent. When an interaction feels slow, use the development performance tools to identify repeated renders, expensive calculations, large images, or long synchronous work.

Development measurements can differ from release builds. Validate performance in a release-like build on representative hardware before making a final judgment.

## Common Mistakes

- Reading only the last error line and missing the first useful stack frame.
- Reloading repeatedly without fixing the underlying source error.
- Logging tokens, passwords, or private user information.
- Treating a warning as harmless without understanding why it appears.
- Assuming a debugger action exists in every development client.
- Using development performance numbers as the final production measurement.

## Exercises — With Answers

### 1. Where might development logs appear?

**Answer:** In the development server terminal, app error overlay, or platform/developer tooling, depending on the client and platform.

### 2. Which line of an error trace should you inspect first?

**Answer:** Start with the first relevant error message and the earliest app-code stack frame, including its file and line number.

### 3. Is `console.log(accessToken)` safe for debugging?

**Answer:** No. Access tokens are credentials and should not be written to logs.

### 4. Does a component error boundary catch a failed network request automatically?

**Answer:** No. Handle the request's rejection explicitly and show a loading, success, or error state.

### 5. Why can a warning still matter?

**Answer:** It may indicate a future breakage, performance issue, unsupported behavior, or bug that has not yet caused a visible failure.

### 6. Why verify a slow screen on release-like hardware?

**Answer:** Development tooling adds overhead and device performance varies, so development measurements may not match the released app.

## Coding Challenge — Safe Development Logger

Create a logger that is silent in production and masks a secret-like value before printing in development.

### Solution

```ts
type LogMode = 'development' | 'production';

function maskSecret(value: string): string {
  if (value.length <= 4) return '****';
  return `${value.slice(0, 2)}${'*'.repeat(value.length - 4)}${value.slice(-2)}`;
}

function logRequest(mode: LogMode, route: string, token: string): void {
  if (mode === 'production') return;
  console.log('Request route:', route);
  console.log('Token preview:', maskSecret(token));
}

logRequest('development', '/profile', 'token-123456');
// Request route: /profile
// Token preview: to********56

logRequest('production', '/profile', 'token-123456');
// Prints nothing
```

Even a masked preview may be unnecessary; the safest log is one that avoids credentials entirely. In a real app, prefer logging whether a credential exists rather than any part of its value.

## Chapter Checkpoint

You are ready to continue when you can open the development tools, trace an error to source, show a user-friendly error state, and keep private values out of logs.

## References

- [Debugging in Expo](https://docs.expo.dev/debugging/runtime-issues/)
