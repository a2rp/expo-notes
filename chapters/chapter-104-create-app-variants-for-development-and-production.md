# Chapter 104 - Create App Variants for Development and Production

App variants let developers install development, preview, and production versions side by side or target different services. A variant can change the app name, bundle identifier, package name, icons, and environment settings. Keep the differences explicit and avoid accidentally publishing a test variant.

## 1. Decide what differs

Typical differences include:

- display name such as “Tasks Dev” versus “Tasks”;
- application identifier so both can be installed together;
- development, staging, or production API address;
- debug-only menu or test banner;
- app icon and notification channel labels.

Do not duplicate the entire codebase just to change a few values.

## 2. Use build profiles and environment values

Define named build profiles in `eas.json` and provide environment-specific public configuration where needed. Remember that anything bundled into the client is visible to users; never place private credentials there.

```json
{
  "build": {
    "development": { "developmentClient": true, "distribution": "internal" },
    "preview": { "distribution": "internal" },
    "production": {}
  }
}
```

## 3. Dynamically set app identity

A dynamic app config can select values based on a build variable:

```js
const variant = process.env.APP_VARIANT ?? 'production';
const isDev = variant === 'development';

export default {
  expo: {
    name: isDev ? 'Tasks Dev' : 'Tasks',
    slug: 'tasks',
    ios: { bundleIdentifier: isDev ? 'com.example.tasks.dev' : 'com.example.tasks' },
    android: { package: isDev ? 'com.example.tasks.dev' : 'com.example.tasks' },
  },
};
```

Configure the variable explicitly in each build profile and inspect the resolved config before building. The sample identifiers must be replaced with values controlled by the app owner.

## 4. Prevent environment mix-ups

Display a visible “Development” or “Staging” banner in non-production builds. Verify API base URLs and account data before testing. Do not rely only on a build profile's name; inspect the actual resolved values.

## 5. Keep update identities aligned

Build and update configuration must target the intended project, runtime, and channel. A development variant should not receive production updates. Keep app identifier, project linkage, runtime version, and update channel choices consistent.

## 6. Test variants independently

Install development and production builds side by side when identifiers differ. Check deep links, push tokens, permissions, icons, and update behavior for each. Changing app identifiers can affect installed-app continuity and store records.

## Exercises with answers

### Exercise 1

**Question:** Why use a different identifier for a side-by-side dev app?

**Answer:** The operating system treats it as a separate installed app instead of replacing production.

### Exercise 2

**Question:** Is `APP_VARIANT=production` proof that the endpoint is production?

**Answer:** No. Inspect the resolved configuration and environment values.

### Exercise 3

**Question:** Why display a staging banner?

**Answer:** It helps testers recognize a non-production app and reduces accidental confusion with real user data.

### Exercise 4

**Question:** Can a development build safely use a production signing key just because it is internal?

**Answer:** Avoid unnecessary access to production credentials; use the appropriate controlled signing configuration for that variant.

## Coding challenge: resolve app variant settings

**Task:** Given a variant string, return a display name, stable identifier suffix, and API environment label.

**Solved answer:**

```tsx
function settingsForVariant(variant: string) {
  switch (variant) {
    case 'development': return { name: 'Tasks Dev', suffix: '.dev', environment: 'development' };
    case 'preview': return { name: 'Tasks Preview', suffix: '.preview', environment: 'staging' };
    default: return { name: 'Tasks', suffix: '', environment: 'production' };
  }
}

settingsForVariant('preview');
// { name: 'Tasks Preview', suffix: '.preview', environment: 'staging' }
```

Use the result consistently when resolving app config and service settings. Add a validation error for unexpected variant names if silently defaulting to production would be unsafe.

## Key takeaways

- Define intentional differences for names, identifiers, endpoints, and branding.
- Keep production identity stable and use distinct identifiers for side-by-side installs.
- Resolve and inspect actual configuration before building or publishing.
- Align update project, channel, and runtime so variants do not receive each other's updates.

## References

- [EAS build profiles](https://docs.expo.dev/build/eas-json/)
