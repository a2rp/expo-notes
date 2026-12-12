# Chapter 054 - Protect Routes with Authentication Checks

Many apps show some screens only after sign-in. Expo Router protected routes can hide routes from client-side navigation when a session is absent. They improve navigation behavior, but they are not a security boundary: the server must still check identity and permissions for every protected data request.

## 1. Separate navigation protection from data security

A client route guard helps decide which screens a user can open through the app. It can redirect a signed-out user to sign-in and remove a private screen from navigation when the user signs out.

However, app code and route names are delivered to a device. A user can inspect or modify a client. Never rely on a route guard to protect a database, API, or private file. The backend must authenticate requests and authorize access to each resource.

## 2. Keep session state in a provider

Authentication state is usually shared by navigation and multiple screens. A context/provider can expose whether the app is loading, whether there is an active session, and sign-in/sign-out actions:

```ts
type SessionContextValue = {
  session: string | null;
  isLoading: boolean;
  signIn: (email: string, password: string) => Promise<void>;
  signOut: () => Promise<void>;
};
```

The session value should be established by a real authentication flow and stored safely according to the app's security needs. Do not place a password in route params or ordinary app configuration.

## 3. Wait until session restoration finishes

At startup, the app may need to restore a saved session. Do not decide that the user is signed out while restoration is still in progress. Show a loading state until the session check completes:

```tsx
function RootNavigator() {
  const { session, isLoading } = useSession();

  if (isLoading) {
    return <LoadingScreen />;
  }

  return <AppStacks session={session} />;
}
```

This avoids a flash of the sign-in screen or a private route before the app knows the current session.

## 4. Use Protected groups in a Stack

Group authenticated routes in a route group, then guard that route in the root stack:

```text
app/
  _layout.tsx
  sign-in.tsx
  (app)/
    _layout.tsx
    index.tsx
    profile.tsx
    settings.tsx
```

Example root navigator:

```tsx
import { Stack } from "expo-router";

function RootNavigator() {
  const { session, isLoading } = useSession();

  if (isLoading) return <LoadingScreen />;

  return (
    <Stack>
      <Stack.Protected guard={Boolean(session)}>
        <Stack.Screen name="(app)" />
      </Stack.Protected>
      <Stack.Protected guard={!session}>
        <Stack.Screen name="sign-in" />
      </Stack.Protected>
    </Stack>
  );
}
```

Wrap `RootNavigator` in the session provider in the root layout. The sign-in route remains available when there is no session; the `(app)` group is available when a session exists. The router redirects to the navigator's available anchor or first route when a guard fails.

## 5. Sign in and sign out

The sign-in form should call the authentication service, then update the session provider only after authentication succeeds:

```tsx
async function handleSignIn() {
  setError("");
  try {
    await signIn(email, password);
    router.replace("/");
  } catch {
    setError("We could not sign you in. Check your details and try again.");
  }
}
```

After `session` becomes available, the protected group is enabled. On sign-out, clear the session through the provider; the guard becomes false and private routes are removed from the available navigation history.

## 6. Protect role-based or subscription routes

Some screens require more than a signed-in session. A paid feature might require an active subscription; an admin screen might require an admin role:

```tsx
<Stack.Protected guard={Boolean(session)}>
  <Stack.Protected guard={session?.role === "admin"}>
    <Stack.Screen name="admin" />
  </Stack.Protected>
  <Stack.Screen name="profile" />
</Stack.Protected>
```

The role data must come from a trusted authentication source and be checked by the server too. A user can change client memory, so server authorization remains mandatory.

## 7. Decide what happens to an interrupted route

If a user's session expires while they are viewing a private screen, the guard can remove that screen and return them to an available route. Decide whether to remember the intended destination and resume after sign-in. If you store a return path, validate it so the app cannot redirect to an unintended or unsafe location.

Also decide what happens to unsaved form data when the user signs out or their access expires. Warn or save a safe draft when appropriate.

## 8. Direct links to private routes

A user may tap a deep link to a private screen while signed out. The app should show the sign-in flow, then return to the requested route only after authentication and server authorization succeed. Do not trust a query parameter simply because it names a private destination.

The data request must still verify that the current user can see the record identified by the route.

## 9. Common mistakes

- Treating a client route guard as backend security.
- Rendering protected routes before session restoration finishes.
- Storing passwords in route params, logs, or plain configuration.
- Treating a client-supplied role as proof of admin access.
- Forgetting to clear private navigation history on logout.
- Losing the user's intended route without planning a safe post-login return.
- Showing raw authentication server errors to the user.

## Exercises with answers

### Exercise 1

What does `Stack.Protected` protect, and what does it not protect?

**Answer:** It controls whether a route is accessible through client-side navigation. It does not protect backend data or replace server authentication and authorization.

### Exercise 2

Why wait for `isLoading` to become false before rendering authenticated routes?

**Answer:** The app may still be restoring a valid session. Showing a route decision too early can flash the wrong screen or briefly expose private UI.

### Exercise 3

Where should an admin permission be enforced?

**Answer:** In the UI for navigation clarity and on the server for actual security. Client role state alone is not trustworthy.

### Exercise 4

What should happen to a protected route after sign-out?

**Answer:** The session should be cleared and the guard should make private routes inaccessible, removing them from the available navigation history.

### Exercise 5

Can a signed-out user open a private URL directly?

**Answer:** They may attempt it, but the app should route them through sign-in and the server must deny private data until authentication and authorization succeed.

## Coding challenge: protect a private route group

Assume a `SessionProvider` exposes `session`, `isLoading`, and `signOut`. Create a root Stack that shows `(private)` only when signed in and `sign-in` only when signed out. Show the session-loading screen before deciding. Include the solved navigator and note where the provider belongs.

### Solution

```tsx
import { Stack } from "expo-router";

function RootNavigator() {
  const { session, isLoading } = useSession();

  if (isLoading) {
    return <LoadingScreen />;
  }

  return (
    <Stack>
      <Stack.Protected guard={session !== null}>
        <Stack.Screen name="(private)" />
      </Stack.Protected>
      <Stack.Protected guard={session === null}>
        <Stack.Screen name="sign-in" />
      </Stack.Protected>
    </Stack>
  );
}
```

Place `RootNavigator` beneath the provider:

```tsx
export default function RootLayout() {
  return (
    <SessionProvider>
      <RootNavigator />
    </SessionProvider>
  );
}
```

The provider should restore and clear the session safely. Private API requests must independently verify the session and resource permissions on the server.

## Key takeaways

- Use a shared session provider and wait for restoration before deciding which routes are available.
- `Stack.Protected` improves client-side navigation but is not a security boundary.
- Enforce authentication and authorization on every protected server request.
- Handle login, logout, expired sessions, and direct links as complete flows.
- Keep credentials private and give authentication failures safe, actionable messages.

## References

- [Expo Router authentication](https://docs.expo.dev/router/advanced/authentication/)
