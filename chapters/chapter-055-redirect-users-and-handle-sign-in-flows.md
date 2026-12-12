# Chapter 055 - Redirect Users and Handle Sign-In Flows

Redirects move a user to the right screen when they cannot continue where they are. A sign-in flow may redirect a signed-out user to a login screen, then return them to the page they originally requested. A safe flow avoids loops, preserves useful context, and never treats a redirect as permission to access private data.

## 1. Redirect after a successful action

Use `router.replace` when the current screen should not remain in the back stack after a flow completes:

```tsx
async function finishSignIn() {
  await signIn(email, password);
  router.replace("/");
}
```

Use `replace` for completed sign-in, onboarding, or account setup when pressing Back should not reopen the completed form. Use `push` for a page the user should be able to return from.

Always wait for sign-in to succeed before redirecting. If the request fails, keep the user on the form and show a helpful error.

## 2. Redirect declaratively from a route

Expo Router provides a `Redirect` component for a route that should immediately send the user elsewhere:

```tsx
import { Redirect } from "expo-router";

export default function LegacyScreen() {
  return <Redirect href="/settings" />;
}
```

This is useful for a simple route alias or a decision made while rendering. For auth flows in newer Expo Router projects, protected route guards usually provide clearer access control and navigation history behavior.

## 3. Use a protected route for authentication

The root navigator can make sign-in available when the user is signed out and private routes available when signed in:

```tsx
<Stack>
  <Stack.Protected guard={session !== null}>
    <Stack.Screen name="(app)" />
  </Stack.Protected>
  <Stack.Protected guard={session === null}>
    <Stack.Screen name="sign-in" />
  </Stack.Protected>
</Stack>
```

The guard reacts when session state changes. Keep a loading state while restoring the session, otherwise a returning signed-in user can briefly see the sign-in route.

## 4. Remember a safe destination

If someone opens a private link while signed out, the app may remember the intended route and continue there after sign-in. Keep this value to a path, validate it, and allow only internal routes:

```ts
function safeReturnPath(value: string | undefined) {
  if (!value) return "/";
  if (!value.startsWith("/")) return "/";
  if (value.startsWith("//")) return "/";
  return value;
}
```

This is a basic guard against external redirect paths. For a production app, an allowlist of route prefixes may be safer. Never redirect to an arbitrary URL supplied by a query parameter without validation.

After a successful login:

```tsx
const destination = safeReturnPath(returnTo);
router.replace(destination);
```

The destination still has to load its data and check authorization. Remembering a path does not grant access.

## 5. Separate sign-in, onboarding, and the main app

An app may have three states:

1. Session is being restored.
2. User is signed out and must sign in.
3. User is signed in but still needs onboarding.
4. User is fully ready to use the app.

Model these states explicitly rather than using a single boolean if the flow has several steps:

```ts
type StartupState = "loading" | "signedOut" | "needsOnboarding" | "ready";
```

Choose one route for each state and make sure a transition cannot send the user back and forth between two routes.

## 6. Prevent redirect loops

A loop happens when the sign-in screen redirects to a protected route, which redirects back to sign-in, repeatedly. Prevent it by checking session restoration before navigation and ensuring:

- Signed-out users can access the sign-in route.
- Signed-in users can access at least one authenticated route.
- Onboarding routes are available only in the appropriate state.
- A redirect target is not the current route when no state changes.
- A failed sign-in stays on the sign-in screen instead of retrying navigation.

Protected route groups are preferable to multiple components issuing redirects independently.

## 7. Handle the back button

After a successful sign-in, `replace` usually prevents Back from returning to the sign-in form. After Cancel, `back` may return to the intended page if the flow has a valid history. When the app opened directly from a private link, choose a fallback such as Home.

Avoid showing an in-app back button to a page that will lead back into a redirect loop.

## 8. Make sign-in errors clear

Authentication can fail because of incorrect credentials, connectivity, an expired account, or a service problem. Show a safe message and allow retry. Do not expose raw provider responses, secrets, or stack traces. Keep the user's entered email if useful, but clear or protect password input according to the security design.

## 9. Common mistakes

- Redirecting before the sign-in request succeeds.
- Using a `push` that lets Back reopen a completed login form.
- Restoring a session after the router already chose the signed-out route.
- Accepting an external destination from an untrusted query parameter.
- Redirecting to a route that is itself protected by a failing guard.
- Forgetting a Home fallback when the app was opened directly.
- Treating a valid redirect path as proof of authorization.

## Exercises with answers

### Exercise 1

Why is `replace` often used after successful sign-in?

**Answer:** It replaces the sign-in screen so Back does not return the user to a completed authentication form.

### Exercise 2

Should the app redirect before the authentication request completes?

**Answer:** No. Redirect after success; on failure, stay on the form and show a safe error.

### Exercise 3

What is an open redirect risk?

**Answer:** An attacker can supply an external destination and trick the app into redirecting users to an unintended site. Validate destinations and prefer an allowlist of internal routes.

### Exercise 4

How can a redirect loop happen?

**Answer:** The sign-in screen redirects to a protected page while the guard still sees the user as signed out, sending them back to sign-in repeatedly.

## Coding challenge: safe post-login return

Write a helper that accepts a possible return path and only allows `/orders` or a nested route beginning with `/orders/`. Return `/` for every other value. Then show how to replace the route after sign-in succeeds.

### Solution

```ts
function getSafeOrderPath(value: string | undefined): string {
  if (value && /^\/orders(?:\/[A-Za-z0-9_-]+)*\/?$/.test(value)) return value;
  return "/";
}
```

Use it only after successful authentication:

```tsx
async function handleSignIn() {
  try {
    await signIn(email, password);
    router.replace(getSafeOrderPath(returnTo));
  } catch {
    setError("We could not sign you in. Check your details and try again.");
  }
}
```

The allowlist permits only simple `/orders` paths and ID-like segments; it rejects external paths, `/settings`, and traversal syntax such as `/orders/../settings`. The `/orders/...` screen still must check server-side access to the requested order.

## Key takeaways

- Redirect only after the state transition that justifies it has succeeded.
- Use protected routes for authentication-based availability and `Redirect` for simple route decisions.
- Validate return paths and prefer an internal route allowlist.
- Use `replace` after completed login when the login screen should leave history.
- Prevent loops and keep authorization checks on the server.

## References

- [Expo Router authentication](https://docs.expo.dev/router/advanced/authentication/)
