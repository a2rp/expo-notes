# Chapter 095 - Secure Tokens, User Data, and API Requests

Mobile apps run on devices controlled by users, so client code and bundled values can be inspected. Security depends on a trusted backend, careful token handling, protected transport, input validation, and minimal data collection.

## 1. Never embed server secrets

Do not put database passwords, private signing keys, or provider secrets in source code, app configuration exposed to the client, or the compiled bundle. Public client identifiers are not secrets. Keep privileged credentials on a trusted server.

## 2. Use HTTPS and authorization

Send protected requests over HTTPS and attach access tokens in the authorization header:

```tsx
const response = await fetch(`${config.apiBaseUrl}/profile`, {
  headers: { Authorization: `Bearer ${accessToken}`, Accept: 'application/json' },
});
```

Do not send tokens in query strings or log them. The server must verify the token, user, and requested action on every protected operation.

## 3. Store tokens carefully

Keep short-lived access tokens in memory where practical. If a token must survive restart, use a secure storage facility and handle expiry, revocation, and missing values. Never place credentials in ordinary preferences, analytics, screenshots, or navigation parameters.

## 4. Handle authentication expiry

If the server returns an unauthorized response, clear invalid local session state or use the designed refresh flow. Prevent simultaneous requests from refreshing the same token repeatedly. If refresh fails, return to a clear sign-in state.

```tsx
if (response.status === 401) {
  await clearSession();
  throw new Error('Your session has expired. Sign in again.');
}
```

Do not treat a client-side “logged in” flag as authorization; the server remains authoritative.

## 5. Validate inputs and responses

Validate user inputs before sending for clear feedback, but validate again on the server. Treat response data as untrusted too: check required fields and handle malformed or unexpected values safely.

## 6. Protect personal information

- Collect only fields required for the feature.
- Avoid storing sensitive values longer than necessary.
- Redact request and response bodies from logs where they may include private data.
- Use proper authorization checks to prevent users from accessing other users' records.
- Explain retention and sharing practices clearly in the product.

## 7. Avoid common client security myths

- Obfuscation does not turn a bundled key into a secret.
- A hidden button is not authorization.
- Client validation cannot prevent a malicious client from sending other values.
- HTTPS protects transport but does not fix insecure server authorization.
- Secure local storage does not prevent a compromised device or active malicious code from using an available token.

## Exercises with answers

### Exercise 1

**Question:** Where should an API's database password be stored?

**Answer:** In a trusted server-side secret store/environment, not in the mobile app.

### Exercise 2

**Question:** Where should a bearer token be sent?

**Answer:** In the `Authorization` header over HTTPS, not in a query parameter or log.

### Exercise 3

**Question:** Does hiding an admin button protect an admin endpoint?

**Answer:** No. The backend must check the user's authorization for each request.

### Exercise 4

**Question:** What should a client do when refresh fails?

**Answer:** Clear or invalidate the local session and guide the user to sign in again.

## Coding challenge: safe request helper

**Task:** Build a helper that sends a GET with an optional token, checks HTTP status, and never logs the token.

**Solved answer:**

```tsx
async function secureGet<T>(path: string, token?: string): Promise<T> {
  const headers: Record<string, string> = { Accept: 'application/json' };
  if (token) headers.Authorization = `Bearer ${token}`;

  const response = await fetch(`${config.apiBaseUrl}${path}`, { headers });
  if (response.status === 401) throw new Error('Sign in is required.');
  if (!response.ok) throw new Error(`Request failed (${response.status}).`);
  return response.json() as Promise<T>;
}
```

The generic type is compile-time only; validate the response at runtime when data affects sensitive operations. Ensure the base URL uses HTTPS in deployed environments.

## Key takeaways

- Keep privileged secrets on a trusted server and protect tokens in transit and at rest.
- The backend enforces identity and authorization on every request.
- Validate both input and response data and minimize stored personal data.
- HTTPS, secure storage, and obfuscation help in specific ways but do not replace secure server design.

## References

- [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
