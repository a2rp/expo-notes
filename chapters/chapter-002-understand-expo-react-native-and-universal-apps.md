# Chapter 002 — Understand Expo, React Native, and Universal Apps

An Expo app is a React Native app with a set of tools and libraries that make mobile development easier. React describes the interface as components; React Native turns those components into native Android and iOS views. Expo supplies a development server, a standard library of device features, project configuration tools, and optional cloud services for building and shipping apps.

## Learning Goals

- Explain the jobs of React, React Native, and Expo.
- Understand what “universal app” means and what it does not mean.
- Decide which code can be shared and when platform-specific code is useful.
- Recognize the main parts of a typical Expo project.

## Three Layers, Three Jobs

| Part | Main job | Example |
| --- | --- | --- |
| React | Organize the interface into components and update it when data changes | `function Greeting() { ... }` |
| React Native | Display interface components using platform UI building blocks | `View`, `Text`, `Pressable` |
| Expo | Provide project tools, device libraries, configuration, and build/update workflows | `npx expo start`, image picker, app configuration |

These parts work together. A React component can return React Native elements, and Expo can provide a camera or file-system library that the component uses.

## Native UI and Web UI

React Native is not a page made from HTML tags. On a phone, `View` represents a native container and `Text` displays native text. React Native Web can translate many of the same components to browser UI, but the browser and a phone still have different capabilities.

```tsx
import { Text, View } from 'react-native';

export function Notice() {
  return (
    <View>
      <Text>Your order is ready.</Text>
    </View>
  );
}
```

Do not use `<div>` or `<p>` in a native screen. Use `View` and `Text`. A web-only component can still use HTML if it is deliberately written for the web, but shared app screens usually use React Native components.

## What “Universal” Means

One project can target Android, iOS, and web. Many screens, validation rules, and data functions can be shared. It does not mean every feature behaves identically everywhere. A camera may exist on a phone but not in a browser in the same way. Keyboard, file selection, navigation, safe areas, and permission prompts also differ.

Think in three groups:

1. **Shared by default:** formatting, calculations, validation, and most screen layout.
2. **Shared with small checks:** links, file picking, keyboard behavior, and notifications.
3. **Platform-specific:** a platform API, native configuration, or UI that has no equivalent on another target.

### Example: Share a Pure Function

```ts
export function formatPrice(amount: number): string {
  return `$${amount.toFixed(2)}`;
}

formatPrice(7);      // "$7.00"
formatPrice(12.5);   // "$12.50"
```

This function does not depend on a phone feature, so it can be reused on Android, iOS, and web.

### Example: Check the Current Platform

```tsx
import { Platform, Text } from 'react-native';

export function PlatformMessage() {
  const message = Platform.select({
    ios: 'You are on iOS.',
    android: 'You are on Android.',
    web: 'You are in a browser.',
    default: 'Platform not recognized.',
  });

  return <Text>{message}</Text>;
}
```

Use platform checks only when behavior truly needs to differ. If every component branches for every platform, the app becomes harder to understand.

### Example: Keep a Small Visual Difference

```tsx
import { Platform, StyleSheet, View } from 'react-native';

export function ShadowCard() {
  return <View style={styles.card} />;
}

const styles = StyleSheet.create({
  card: {
    padding: 16,
    backgroundColor: 'white',
    ...Platform.select({
      ios: { shadowColor: '#000', shadowOpacity: 0.12, shadowRadius: 8 },
      android: { elevation: 4 },
      web: { boxShadow: '0 4px 12px rgba(0, 0, 0, 0.12)' },
    }),
  },
});
```

Platform-specific style properties differ, so inspect the screen on each target you intend to support.

## Platform-Specific Files

When a whole component must differ, use files such as `MapScreen.ios.tsx`, `MapScreen.android.tsx`, and `MapScreen.web.tsx`. Import the component without the suffix; the bundler selects the matching file. Keep these implementations small and give them the same exported component interface.

```tsx
// Greeting.tsx — shared implementation for all platforms
import { Text } from 'react-native';

export default function Greeting() {
  return <Text>Hello from the shared screen.</Text>;
}
```

For a small difference, a `Platform.select` branch is usually easier than maintaining multiple files. For a platform API or substantially different interface, separate files can be clearer.

## A Typical App Shape

```text
my-app/
├── app/                 # routes and screens in a Router project
├── assets/              # images, fonts, and other bundled files
├── components/          # reusable interface pieces
├── hooks/               # reusable stateful behavior
├── lib/                  # data helpers and service code
├── app.json              # app configuration
└── package.json          # scripts and dependencies
```

Starter templates can use a different layout. Learn the project that is actually on disk before moving files. Do not create every folder on day one; add a folder when a second file or a clear responsibility makes it useful.

## Example: Shared Validation in a Form

```ts
export function isValidUsername(value: string): boolean {
  return /^[a-z0-9_]{3,16}$/i.test(value.trim());
}

isValidUsername('asha_7'); // true
isValidUsername('ab');     // false: fewer than 3 characters
```

The rule is independent of the interface. A screen can call it on Android, iOS, or web and display a platform-appropriate message.

## Common Mistakes

- **Confusing React Native with HTML:** use React Native elements in cross-platform screens.
- **Assuming identical behavior:** test platform features on each target.
- **Adding platform branches too early:** first try shared behavior, then add the smallest necessary difference.
- **Duplicating business rules in each platform file:** move calculations and validation into shared functions.
- **Expecting a browser feature to be available on a phone:** check the library's platform support and configure native permissions where required.

## Exercises — With Answers

### 1. What does React Native provide?

**Answer:** It provides components and rendering behavior for native interfaces, such as `View`, `Text`, and `Pressable`.

### 2. What does Expo add to a React Native project?

**Answer:** Expo adds development tools, configuration support, device libraries, and optional services for building and releasing apps.

### 3. Can one screen be shared across Android, iOS, and web?

**Answer:** Often yes. A shared screen can use cross-platform components. Features that differ by platform may need checks or separate implementations.

### 4. Should a tax calculation be written three times for three platforms?

**Answer:** No. Put the calculation in one shared function and call it from each platform's interface.

### 5. When is a platform-specific file a reasonable choice?

**Answer:** When a whole component needs a different native API or substantially different UI on one platform. A tiny style difference can usually stay in a shared file.

### 6. Rewrite this web element for a native screen: `<div><p>Saved</p></div>`.

**Answer:**

```tsx
<View>
  <Text>Saved</Text>
</View>
```

## Coding Challenge — A Universal Device Summary

Build a component that shows the current platform and a shared formatted score. Keep score formatting in its own pure function.

### Solution

```tsx
import { Platform, StyleSheet, Text, View } from 'react-native';

function formatScore(score: number): string {
  return `${score.toLocaleString()} points`;
}

export default function DeviceSummary() {
  const platformName = Platform.OS;
  const score = 1250;

  return (
    <View style={styles.card}>
      <Text style={styles.heading}>Practice summary</Text>
      <Text>Platform: {platformName}</Text>
      <Text>Score: {formatScore(score)}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    margin: 20,
    padding: 18,
    borderRadius: 12,
    backgroundColor: '#eef2ff',
    gap: 8,
  },
  heading: {
    fontSize: 20,
    fontWeight: '700',
  },
});
```

The platform value comes from React Native. `formatScore` is ordinary TypeScript and can be tested without rendering a screen. Try the same component on a phone and in a browser, then describe which parts stayed shared.

## Chapter Checkpoint

You are ready to continue when you can describe the role of Expo, React, and React Native; explain why a universal app still needs platform testing; and decide whether a behavior belongs in shared code, a platform check, or a platform-specific file.

## References

- [Expo introduction](https://docs.expo.dev/get-started/introduction/)
