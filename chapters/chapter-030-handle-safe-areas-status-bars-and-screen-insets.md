# Chapter 030 - Handle Safe Areas, Status Bars, and Screen Insets

Modern phones have notches, rounded corners, home indicators, camera cutouts, and system bars. If an app ignores these areas, a title can sit under the clock or a button can sit behind the home gesture. Safe areas and insets help place content where it remains visible and usable.

## 1. What is a safe area?

A safe area is the part of the screen where app content can be shown without colliding with system UI or hardware. The exact insets vary by device, orientation, operating system, and window mode. Do not guess them with a fixed `paddingTop: 40` for every phone.

Common areas to consider include:

- The status bar at the top, with time and system indicators.
- A camera cutout or notch.
- The bottom home indicator or navigation area.
- Side insets on rounded screens or landscape devices.

## 2. Use the safe-area context library

Expo projects commonly use `react-native-safe-area-context`. It provides a `SafeAreaView` and hooks for reading insets. A default project template or router setup may already include the dependency; otherwise install it with:

```sh
npx expo install react-native-safe-area-context
```

For a simple screen, wrap content in the library's `SafeAreaView`:

```tsx
import { SafeAreaView } from "react-native-safe-area-context";
import { Text } from "react-native";

export default function HomeScreen() {
  return (
    <SafeAreaView edges={["top", "right", "bottom", "left"]} style={{ flex: 1 }}>
      <Text>My screen content</Text>
    </SafeAreaView>
  );
}
```

Choose the edges that the screen needs. For example, a screen with an opaque navigation header may not need to add a second top inset. Check the behavior of the navigator and current screen before applying insets twice.

## 3. Add a provider when the app setup needs it

When using safe-area components or hooks in a project without an existing provider, place `SafeAreaProvider` near the app root:

```tsx
import { SafeAreaProvider } from "react-native-safe-area-context";

export default function App() {
  return (
    <SafeAreaProvider>
      <MainNavigation />
    </SafeAreaProvider>
  );
}
```

Many Expo Router templates already set this up or manage the integration. Do not add a duplicate provider without checking the current project guidance, particularly when server rendering or streaming web content is involved.

## 4. Read insets for custom layouts

For a custom bottom action bar or a background that extends edge-to-edge, read insets and apply only the spacing needed:

```tsx
import { StyleSheet, Text, View } from "react-native";
import { useSafeAreaInsets } from "react-native-safe-area-context";

export function BottomActions() {
  const insets = useSafeAreaInsets();

  return (
    <View style={[styles.bar, { paddingBottom: Math.max(insets.bottom, 12) }]}>
      <Text>Save</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  bar: { paddingTop: 12, paddingHorizontal: 16, backgroundColor: "white" },
});
```

`Math.max(insets.bottom, 12)` ensures there is at least 12 points of breathing room while allowing extra room for a device's bottom inset. If a component already receives bottom padding from a safe-area wrapper or navigator, avoid adding it again.

## 5. Understand system bars

The status bar shows time, connectivity, and battery information. A navigation bar or home indicator provides system navigation. These areas belong to the operating system; app content should preserve their visibility and contrast.

Expo provides a status bar component that can set the icon/text style:

```tsx
import { StatusBar } from "expo-status-bar";

export function Screen() {
  return (
    <>
      <StatusBar style="dark" />
      {/* Screen content */}
    </>
  );
}
```

Use a style that contrasts with the status bar background. If the background changes with dark mode, choose the status style accordingly. System bar behavior differs by platform and OS version, so validate on actual target devices or simulators.

## 6. Edge-to-edge layout

Some systems draw app content behind system bars. This can create attractive full-screen backgrounds, but foreground controls still need safe spacing. A background image may extend to the screen edge while text and buttons are inset:

```tsx
<View style={{ flex: 1, backgroundColor: "#dbeafe" }}>
  <SafeAreaView style={{ flex: 1 }}>
    <Text>Readable content stays in the safe area.</Text>
  </SafeAreaView>
</View>
```

Whether the outer background reaches behind system UI depends on the platform and app configuration. Design for both the background and the content layer rather than assuming that adding padding to the whole screen will produce the desired effect.

## 7. Safe areas with navigation

Navigation libraries may already reserve space for headers, tab bars, or system areas. If a screen looks too far down or has a large empty bottom area, inspect both navigator behavior and safe-area wrappers. The same inset should not be applied by the navigator and the screen again.

For a scrollable screen, safe-area padding can be applied to the scroll content container so the top and bottom content remain reachable:

```tsx
<ScrollView contentContainerStyle={{ padding: 16, paddingBottom: 32 }}>
  {/* long screen content */}
</ScrollView>
```

If you use a safe-area-aware navigator, confirm which edges it already handles before adding more padding.

## 8. Common mistakes

- Hard-coding a top padding that only works on one device.
- Using the legacy React Native `SafeAreaView` and assuming it handles every platform and edge-to-edge case.
- Adding two providers or applying the same inset twice.
- Setting white status icons on a white background, or dark icons on a dark background.
- Hiding system bars just to make a screen look aligned.
- Forgetting landscape side insets and bottom home-indicator spacing.
- Assuming permission to draw edge-to-edge removes the need to protect controls from system areas.

## Exercises with answers

### Exercise 1

Why is `paddingTop: 40` a poor universal solution for a notch?

**Answer:** Notch and status-bar heights differ by device, orientation, OS, and window mode. Use measured safe-area insets instead of one guessed number.

### Exercise 2

What does `useSafeAreaInsets()` provide?

**Answer:** It provides the current top, right, bottom, and left inset values so custom layouts can apply only the spacing they need.

### Exercise 3

Your screen has too much bottom padding after you add `SafeAreaView`. What should you inspect?

**Answer:** Check whether the navigator or tab bar already adds the bottom inset and remove duplicate inset handling from one layer.

### Exercise 4

Can a decorative background extend behind the status bar while a heading remains below it?

**Answer:** Yes. Put the background on an edge-to-edge outer view and keep foreground content in a safe-area-aware inner view.

## Coding challenge: safe-area-aware action footer

Build a footer that has a “Continue” button, uses a minimum 16-point bottom padding, and adds additional space when the device bottom inset is larger. Include a root/provider note and the component solution.

### Solution

```tsx
import { Pressable, StyleSheet, Text, View } from "react-native";
import { useSafeAreaInsets } from "react-native-safe-area-context";

type ContinueFooterProps = { onContinue: () => void };

export function ContinueFooter({ onContinue }: ContinueFooterProps) {
  const insets = useSafeAreaInsets();
  const bottomPadding = Math.max(16, insets.bottom);

  return (
    <View style={[styles.footer, { paddingBottom: bottomPadding }]}>
      <Pressable onPress={onContinue} accessibilityRole="button" style={styles.button}>
        <Text style={styles.label}>Continue</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  footer: { paddingTop: 12, paddingHorizontal: 16, backgroundColor: "white" },
  button: { minHeight: 48, alignItems: "center", justifyContent: "center", borderRadius: 10, backgroundColor: "#1d4ed8" },
  label: { color: "white", fontSize: 16, fontWeight: "700" },
});
```

If the app does not already provide safe-area context, add `SafeAreaProvider` once near the root. If the navigator already handles the footer's bottom inset, adjust the component so it does not add the same spacing again.

## Key takeaways

- Insets vary by device; do not guess them with fixed padding.
- Use `react-native-safe-area-context` for safe-area views and measurements.
- Add a provider only when the app setup needs one, and avoid duplicate providers.
- Keep foreground controls safe while allowing decorative backgrounds to extend edge-to-edge.
- Coordinate safe-area handling with navigation and system-bar styling.

## References

- [Expo StatusBar](https://docs.expo.dev/versions/latest/sdk/status-bar/)
