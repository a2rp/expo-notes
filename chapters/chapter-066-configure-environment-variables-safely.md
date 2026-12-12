# Chapter 066 - Configure Environment Variables Safely

An app often needs different settings for development, testing, and production, such as an API base address or a feature flag. Environment variables let a project configure these values without scattering them across source files. A mobile app bundle is delivered to users, so values embedded in it are not secret.

## 1. Separate configuration from code

Avoid repeating a server address in many screens:

```tsx
export const API_BASE_URL = process.env.EXPO_PUBLIC_API_BASE_URL;
```

Expo exposes variables prefixed with `EXPO_PUBLIC_` to application code. They are public configuration. An API endpoint or non-sensitive feature flag may be suitable; a password, private signing key, or database credential is not.

## 2. Define local configuration

Create a local environment file such as `.env` for development and add it to `.gitignore` when it contains values that should remain local. Keep a safe example file with placeholder values if teammates need to know which names exist.

```text
EXPO_PUBLIC_API_BASE_URL=https://api.example.test
EXPO_PUBLIC_SHOW_BETA_BANNER=false
```

Do not commit real secrets. Also remember that a public variable is included in the shipped client bundle even if it was loaded from an ignored file during the build.

## 3. Read and validate configuration

Environment values are strings and can be missing. Validate them early so misconfiguration fails clearly instead of causing obscure request bugs later.

```tsx
const rawApiBase = process.env.EXPO_PUBLIC_API_BASE_URL;
if (!rawApiBase) throw new Error('EXPO_PUBLIC_API_BASE_URL is required.');

export const config = {
  apiBaseUrl: rawApiBase.replace(/\/$/, ''),
  showBetaBanner: process.env.EXPO_PUBLIC_SHOW_BETA_BANNER === 'true',
};
```

Boolean values need explicit parsing: the string `'false'` is truthy in JavaScript. Avoid using `Boolean(value)` for string flags.

## 4. Use a single config module

```tsx
import { config } from './config';

export async function listProjects() {
  const response = await fetch(`${config.apiBaseUrl}/projects`);
  if (!response.ok) throw new Error(`Projects request failed (${response.status})`);
  return response.json();
}
```

Central configuration makes it easier to validate, test, and replace settings. Do not make each screen read environment variables independently.

## 5. Development, preview, and production

Build profiles can provide different public values for development, preview, and production. Choose the configuration before building and verify the final app points at the intended service. A development build should not accidentally use production accounts, and a release should not call a local-only machine address.

Keep server-only secrets in a trusted server or build environment and use them only in server-side code. A mobile app cannot safely hide a credential merely by obfuscating its JavaScript bundle.

## 6. Avoid common configuration bugs

- Restart the development server when changing environment variables if the tooling requires it.
- Avoid committing local `.env` files with credentials.
- Do not confuse public client identifiers with confidential secrets.
- Validate URLs and required values during startup or build.
- Do not add trailing slashes inconsistently; normalize once in the config module.
- Use safe placeholder values in examples and documentation.

## Exercises with answers

### Exercise 1

**Question:** Is `EXPO_PUBLIC_MAPS_KEY` secret just because the variable name includes a key?

**Answer:** No. Any `EXPO_PUBLIC_` value is bundled into client code. Use it only if the provider expects a public client key and restricts it appropriately.

### Exercise 2

**Question:** Why does `Boolean('false')` produce `true`?

**Answer:** Every non-empty string is truthy. Compare the actual string with `'true'` or parse an explicit set of allowed values.

### Exercise 3

**Question:** Where does a private server credential belong?

**Answer:** On a trusted server or in a protected server-side environment, never in the distributed mobile app bundle.

### Exercise 4

**Question:** Why keep configuration in one module?

**Answer:** It centralizes defaults and validation, reduces duplicated values, and makes environment mistakes easier to find.

## Coding challenge: validate required public settings

**Task:** Create a helper that requires a non-empty API address and parses a string flag correctly.

**Solved answer:**

```tsx
function readConfig(env: Record<string, string | undefined>) {
  const apiBaseUrl = env.EXPO_PUBLIC_API_BASE_URL?.trim();
  if (!apiBaseUrl) throw new Error('API base address is missing.');
  if (!/^https?:\/\//i.test(apiBaseUrl)) {
    throw new Error('API base address must begin with http:// or https://.');
  }
  return {
    apiBaseUrl: apiBaseUrl.replace(/\/$/, ''),
    betaEnabled: env.EXPO_PUBLIC_BETA_ENABLED === 'true',
  };
}

const settings = readConfig({
  EXPO_PUBLIC_API_BASE_URL: 'https://api.example.test/',
  EXPO_PUBLIC_BETA_ENABLED: 'false',
});
// settings.apiBaseUrl ends in .test and betaEnabled is false.
```

The sample URL is a placeholder. This helper checks basic shape; real deployments should also use the intended HTTPS service and ensure the value is configured for the chosen build profile.

## Key takeaways

- Environment configuration keeps changeable settings out of repeated source code.
- `EXPO_PUBLIC_` variables are public and must never contain server secrets.
- Parse strings deliberately and validate required values.
- Keep one config module and verify the selected environment before release builds.

## References

- [Expo environment variables](https://docs.expo.dev/guides/environment-variables/)
