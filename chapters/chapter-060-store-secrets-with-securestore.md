# Chapter 060 - Store Secrets with SecureStore

Some app values are private: a session token, a refresh token, or a small credential needed by the app. Ordinary preferences storage is designed for convenience, not secret protection. Expo SecureStore offers encrypted key-value storage backed by platform security facilities. It is for small secret values, not large documents or general application data.

## 1. Install and import

```bash
npx expo install expo-secure-store
```

```tsx
import * as SecureStore from 'expo-secure-store';
```

The API is asynchronous. Secure storage availability and behavior can differ by platform and app configuration, so check the supported environment for the project before relying on a feature.

## 2. Save and read a token

```tsx
const SESSION_TOKEN_KEY = 'session.access-token';

async function saveAccessToken(token: string): Promise<void> {
  await SecureStore.setItemAsync(SESSION_TOKEN_KEY, token);
}

async function readAccessToken(): Promise<string | null> {
  return SecureStore.getItemAsync(SESSION_TOKEN_KEY);
}
```

The read result is `null` if there is no saved value. Avoid logging tokens, rendering them in the UI, or placing them in navigation parameters.

## 3. Remove secrets during logout

```tsx
async function clearSession() {
  await SecureStore.deleteItemAsync(SESSION_TOKEN_KEY);
}
```

Delete only the session data that should be cleared. If the app stores separate access and refresh tokens, remove both. Also clear in-memory authenticated state and ask the server to revoke a session when the server's authentication design supports revocation. Local deletion alone may not invalidate a stolen token.

## 4. Handle failures

Secure storage can fail because of platform limitations or device state. Keep the user-facing flow deliberate and do not pretend a sensitive value was safely saved if the operation failed.

```tsx
async function persistLoginToken(token: string) {
  try {
    await SecureStore.setItemAsync('session.access-token', token);
    return { ok: true as const };
  } catch {
    return { ok: false as const, message: 'This device could not securely save the session.' };
  }
}
```

Do not include the token in the returned error, analytics event, or crash report. If persistence is essential, keep the session incomplete and explain what the user can do next. If it is optional, allow a clearly described non-persistent session.

## 5. Store small structured values

SecureStore values are strings, so small structured data can be JSON encoded. Keep the stored value short and validate it when reading.

```tsx
type AccountHint = { accountId: string; lastUsedAt: number };
const ACCOUNT_HINT_KEY = 'account.last-used';

async function saveAccountHint(hint: AccountHint) {
  await SecureStore.setItemAsync(ACCOUNT_HINT_KEY, JSON.stringify(hint));
}

async function loadAccountHint(): Promise<AccountHint | null> {
  const raw = await SecureStore.getItemAsync(ACCOUNT_HINT_KEY);
  if (!raw) return null;
  try {
    const value: unknown = JSON.parse(raw);
    if (typeof value === 'object' && value !== null &&
        'accountId' in value && typeof value.accountId === 'string' &&
        'lastUsedAt' in value && typeof value.lastUsedAt === 'number') {
      return { accountId: value.accountId, lastUsedAt: value.lastUsedAt };
    }
  } catch { /* Treat malformed content as absent. */ }
  return null;
}
```

This small hint contains no credential. Use SecureStore for secrets; ordinary preferences can hold non-sensitive settings such as a theme.

## 6. Optional authentication requirements

SecureStore options can request platform authentication in supported configurations. This adds a user interaction and can affect when data is available. Do not assume that an option works identically on every operating system, device, or development environment.

```tsx
await SecureStore.setItemAsync('private.note-key', 'small-secret', {
  requireAuthentication: true,
});
```

If authentication is required on read, design for cancellation, unavailable biometrics, and users who have not configured a supported device credential. Test on the actual target devices. A biometric prompt is not a substitute for server authorization or a robust login flow.

## 7. Security boundaries

- SecureStore helps protect values at rest, but it cannot protect a token while compromised app code is actively using it.
- Never put secret values in source code, checked-in config, screenshots, logs, or URLs.
- Keep tokens short-lived when the authentication system permits, and use revocation/rotation strategies appropriate to the service.
- Do not use it as a database for lists, images, or large JSON payloads.
- A device backup, reinstall, keychain behavior, and platform lifecycle can affect persistence. The app must handle a missing value and ask the user to sign in again.

## Exercises with answers

### Exercise 1

**Question:** Where should a color theme go: SecureStore or ordinary preferences storage?

**Answer:** Ordinary preferences storage. The theme is not secret. Reserve SecureStore for small sensitive values.

### Exercise 2

**Question:** What should `getItemAsync` return when no access token exists?

**Answer:** `null`. Treat the user as having no locally available session and show the sign-in flow.

### Exercise 3

**Question:** Why should an error log omit the token?

**Answer:** Logs may be copied, uploaded, or viewed by people and systems that should not have the credential. Log a safe error category, not the secret.

### Exercise 4

**Question:** Does deleting a local token always revoke it on the server?

**Answer:** No. Local deletion removes the copy on this device. Server-side revocation is a separate operation when supported.

## Coding challenge: implement a small session store

**Task:** Write save, read, and logout helpers for a token. Return `null` for a missing token and never expose the token in an error message.

**Solved answer:**

```tsx
const TOKEN_KEY = 'auth.refresh-token';

export async function saveRefreshToken(token: string): Promise<boolean> {
  if (token.trim().length === 0) return false;
  try {
    await SecureStore.setItemAsync(TOKEN_KEY, token);
    return true;
  } catch {
    return false;
  }
}

export async function getRefreshToken(): Promise<string | null> {
  try {
    return await SecureStore.getItemAsync(TOKEN_KEY);
  } catch {
    return null;
  }
}

export async function logoutLocalSession(): Promise<void> {
  try {
    await SecureStore.deleteItemAsync(TOKEN_KEY);
  } finally {
    // The caller should also clear authenticated in-memory app state.
  }
}
```

The boolean result lets the caller avoid claiming that persistence succeeded. A production login flow should also handle server-side expiration and revocation.

## Key takeaways

- Use SecureStore for small sensitive values and ordinary storage for non-secret preferences.
- Handle asynchronous failures and a missing token without crashing.
- Never print or expose secret values in errors, URLs, source code, or logs.
- Local secure storage is one part of authentication, not a replacement for server-side security.

## References

- [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
