# Chapter 041 - Use Platform-Specific UI and Conditional Code

Expo lets one codebase run on Android, iOS, and sometimes web. Many components can be shared, but platform conventions and device capabilities differ. Keep the shared experience consistent where possible, and add a platform-specific branch only when it improves usability or is required by an API.

## 1. Detect the current platform

React Native's `Platform` module tells you which platform is running:

```tsx
import { Platform, Text } from "react-native";

const platformName = Platform.OS;

export function PlatformMessage() {
  return <Text>Running on: {platformName}</Text>;
}
```

Typical values include `"android"`, `"ios"`, and `"web"`. Use these checks for behavior or layout that truly needs to differ.

## 2. Select a platform value

`Platform.select` can choose a property or style for each platform:

```tsx
import { Platform, StyleSheet, View } from "react-native";

const styles = StyleSheet.create({
  card: {
    padding: 16,
    borderRadius: Platform.select({ ios: 14, android: 10, default: 12 }),
    ...Platform.select({
      android: { elevation: 2 },
      ios: { shadowColor: "#000", shadowOpacity: 0.12, shadowRadius: 6 },
      default: {},
    }),
  },
});

export function Card() {
  return <View style={styles.card} />;
}
```

Include a `default` value when the code may run on web or another platform. Platform-specific shadow systems differ, so a design should not depend on identical rendering everywhere.

## 3. Conditional UI

Use a readable conditional when a feature exists only on certain platforms:

```tsx
{Platform.OS === "web" ? (
  <Text>Choose a file from your computer.</Text>
) : (
  <Text>Take a photo with your device camera.</Text>
)}
```

Keep conditions close to the behavior they control. Avoid scattering repeated `Platform.OS` checks through many components; wrap platform behavior in a helper or dedicated component when it becomes hard to follow.

## 4. Platform-specific files

When a component's implementation differs substantially, create files with platform suffixes:

```text
components/
  ShareButton.tsx        # fallback or shared version
  ShareButton.ios.tsx    # iOS implementation
  ShareButton.android.tsx
  ShareButton.web.tsx
```

The bundler can resolve the platform-specific file for the current target. Keep the exported component interface consistent across versions so screens can import one module path:

```tsx
import { ShareButton } from "../components/ShareButton";
```

Do not create separate files for a tiny one-property difference; `Platform.select` is often clearer for small variations.

## 5. Keep platform APIs behind a boundary

If an API is unavailable on web, isolate it behind a component or service with a fallback:

```tsx
export function CaptureAction() {
  if (Platform.OS === "web") {
    return <UploadImageButton />;
  }

  return <OpenCameraButton />;
}
```

This prevents unsupported UI from appearing and keeps platform-specific behavior from leaking throughout the app. If an imported native package cannot load on a platform, a file-level platform split can be safer than importing it from a shared module and hoping a conditional prevents bundling.

## 6. Share meaning, adapt conventions

Shared code should preserve the same task, data, and navigation intent across platforms. The exact interaction can adapt to system conventions. A mobile app may use a bottom tab bar; a web layout may use a wider navigation rail. A back action should still return to the same meaningful place.

Don't copy a native platform's visual behavior blindly. Test content hierarchy, touch/keyboard operation, and accessibility separately for each target.

## 7. Test each target

Run the app on the platforms you actually support. A screen that compiles for Android may fail in web if it imports a native-only module. A layout may fit on iPhone and overflow at a web viewport width. Keep a short platform checklist for:

- Build or bundling success.
- Main navigation and key user flows.
- Unsupported hardware feature fallbacks.
- Keyboard, pointer, and touch interactions.
- Safe areas and system bars on mobile.
- Screen reader labels and focus behavior.

## 8. Common mistakes

- Assuming `Platform.OS !== "ios"` means Android; it may also be web.
- Providing no fallback for a platform value.
- Duplicating an entire screen for one small style difference.
- Importing a native-only module in a shared file that web also bundles.
- Making platform-specific behavior change the meaning of an action.
- Testing only the platform used during development.

## Worked example: platform-aware camera alternative

```tsx
import { Platform, Pressable, Text, View } from "react-native";

export function AddPhotoActions({ onCamera, onChooseFile }: { onCamera: () => void; onChooseFile: () => void }) {
  if (Platform.OS === "web") {
    return (
      <Pressable onPress={onChooseFile} accessibilityRole="button">
        <Text>Choose an image file</Text>
      </Pressable>
    );
  }

  return (
    <View>
      <Pressable onPress={onCamera} accessibilityRole="button">
        <Text>Take a photo</Text>
      </Pressable>
      <Pressable onPress={onChooseFile} accessibilityRole="button">
        <Text>Choose from library</Text>
      </Pressable>
    </View>
  );
}
```

The product goal is consistent: add an image. The available actions vary by platform.

## Exercises with answers

### Exercise 1

Why is `Platform.OS !== "ios"` not a safe test for Android-only behavior?

**Answer:** Web and other targets also are not iOS. Use `Platform.OS === "android"` when Android is specifically required.

### Exercise 2

When are platform-specific files more useful than `Platform.select`?

**Answer:** When a component's behavior or implementation differs substantially, such as separate native and web share controls.

### Exercise 3

What should a platform-specific component export across its variants?

**Answer:** A consistent component interface so shared screens can import one path and pass the same props.

### Exercise 4

Why might a shared file importing a native-only library still break a web build even when the native branch is not rendered?

**Answer:** The bundler resolves imports before runtime conditions execute. Put the import in a platform-specific module when necessary.

## Coding challenge: create a platform-aware share label

Create a `ShareAction` component that receives an `onShare` callback. On web, label it “Share or copy”; on mobile platforms, label it “Share”. Use an explicit web comparison and provide an accessible button. Include the solution.

### Solution

```tsx
import { Platform, Pressable, Text } from "react-native";

type ShareActionProps = { onShare: () => void };

export function ShareAction({ onShare }: ShareActionProps) {
  const label = Platform.OS === "web" ? "Share or copy" : "Share";

  return (
    <Pressable onPress={onShare} accessibilityRole="button" accessibilityLabel={label} style={{ minHeight: 48, justifyContent: "center", paddingHorizontal: 16 }}>
      <Text>{label}</Text>
    </Pressable>
  );
}
```

The callback should implement a platform-appropriate share flow, with a fallback when the native share sheet or browser share capability is unavailable.

## Key takeaways

- Share most code, and introduce platform differences only where needed.
- Use exact platform checks and provide a `default` or fallback.
- Keep large implementation differences in platform-specific files with matching props.
- Isolate native-only imports so unsupported targets can still bundle.
- Test the flows, layouts, and accessibility on each target platform.

## References

- [Platform-specific code](https://reactnative.dev/docs/platform-specific-code)
