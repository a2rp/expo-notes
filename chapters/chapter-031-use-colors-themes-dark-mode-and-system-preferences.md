# Chapter 031 - Use Colors, Themes, Dark Mode, and System Preferences

Color affects readability, meaning, and consistency. Instead of scattering unrelated color values through every screen, define a small theme and use semantic names such as `background`, `text`, and `primary`. Your app can then support both light and dark appearances more predictably.

## 1. Use meaningful color tokens

A color token is a named value with a clear purpose:

```ts
export const lightColors = {
  background: "#ffffff",
  surface: "#f1f5f9",
  text: "#172033",
  mutedText: "#526174",
  primary: "#2457d6",
  danger: "#b42318",
};
```

Compare this:

```tsx
<Text style={{ color: "#172033" }}>Account</Text>
```

with a semantic style:

```tsx
<Text style={{ color: colors.text }}>Account</Text>
```

If you later change the theme, semantic names help update the whole app consistently.

## 2. Read the system color scheme

React Native's `useColorScheme` hook reports the active system scheme and updates when it changes:

```tsx
import { useColorScheme } from "react-native";

export function ThemeExample() {
  const scheme = useColorScheme();
  const dark = scheme === "dark";
  const backgroundColor = dark ? "#111827" : "#ffffff";
  const textColor = dark ? "#f9fafb" : "#172033";

  return (
    <View style={{ flex: 1, backgroundColor }}>
      <Text style={{ color: textColor }}>Color adapts to the device.</Text>
    </View>
  );
}
```

When the scheme is `null` or unknown, choose a sensible fallback, commonly light mode or the app's saved choice.

## 3. Define light and dark palettes

Use the same semantic keys for each palette:

```ts
const themes = {
  light: {
    background: "#ffffff",
    surface: "#f1f5f9",
    text: "#172033",
    mutedText: "#526174",
    primary: "#2457d6",
  },
  dark: {
    background: "#111827",
    surface: "#1f2937",
    text: "#f9fafb",
    mutedText: "#cbd5e1",
    primary: "#93c5fd",
  },
} as const;
```

Select one palette in a component:

```tsx
const scheme = useColorScheme();
const colors = scheme === "dark" ? themes.dark : themes.light;
```

For a small screen this is enough. As an app grows, pass the theme through a provider or a custom hook so many components can use the same values.

## 4. Use a custom hook for shared theme choice

```tsx
import { useColorScheme } from "react-native";

export function useAppColors() {
  const scheme = useColorScheme();
  return scheme === "dark" ? themes.dark : themes.light;
}
```

Then screens can use one consistent hook:

```tsx
const colors = useAppColors();
return <View style={{ backgroundColor: colors.background }} />;
```

If users can choose light, dark, or system mode, store that preference separately. `useColorScheme` reports the system choice; it does not by itself remember an app-specific preference.

## 5. Add an app-level appearance setting

An app may support three choices:

```ts
type AppearanceChoice = "system" | "light" | "dark";
```

Choose the effective scheme like this:

```ts
function getEffectiveScheme(choice: AppearanceChoice, system: "light" | "dark" | null) {
  if (choice === "system") return system ?? "light";
  return choice;
}
```

The app preference can be stored with the app's settings. When the choice is `system`, follow the device. When it is explicitly `light` or `dark`, use that palette even when the device scheme differs.

## 6. Check text and control contrast

Do not communicate important meaning with color alone. Pair a red error color with an error icon or message. Make sure muted text remains readable and buttons have a visible label. Check both themes, including focus, selected, disabled, error, and success states.

Example of color plus text:

```tsx
<View accessibilityRole="alert">
  <Text style={{ color: colors.danger }}>Error: The email address is incomplete.</Text>
</View>
```

Also respect large text settings. A theme is not accessible merely because it has a dark palette.

## 7. Configure the app's native appearance behavior

Expo app configuration has a user-interface style setting that can describe whether the app follows the system or uses a fixed appearance. The app's JavaScript styles still need to implement the chosen colors. After changing native app configuration, restart the project and rebuild if the setting affects the native app binary in your workflow.

Avoid setting a fixed native appearance while expecting the JavaScript `useColorScheme` value to change independently without checking platform behavior.

## 8. Common mistakes

- Using the same dark text and white cards in dark mode, causing low contrast.
- Repeating raw hex codes throughout many files.
- Assuming `useColorScheme` stores a user's in-app choice.
- Using color alone to communicate errors or selection.
- Updating text colors but forgetting borders, icons, disabled controls, and status bar appearance.
- Testing only one theme or only one platform.

## Exercises with answers

### Exercise 1

Why use `colors.text` instead of repeating `"#172033"` everywhere?

**Answer:** A semantic token centralizes the value and makes theme changes consistent across screens.

### Exercise 2

What does `useColorScheme()` tell your component?

**Answer:** It provides the current system color scheme, usually light or dark, and updates when the system preference changes.

### Exercise 3

Does `useColorScheme()` save the user's choice of “always dark” inside your app?

**Answer:** No. It reports the system preference. An app-specific setting must be stored separately and combined with the system value.

### Exercise 4

Why should an error use text or an icon in addition to red color?

**Answer:** Some users may not distinguish the color, and color alone may be unavailable or unclear. Text and a meaningful icon communicate the error directly.

## Coding challenge: create a theme-aware status card

Create a card with title and body text that follows the device color scheme. Use named light and dark colors and a single component. Include the solution.

### Solution

```tsx
import { StyleSheet, Text, View, useColorScheme } from "react-native";

const palette = {
  light: { background: "#ffffff", text: "#172033", secondary: "#526174" },
  dark: { background: "#1f2937", text: "#f9fafb", secondary: "#cbd5e1" },
};

type StatusCardProps = { title: string; body: string };

export function StatusCard({ title, body }: StatusCardProps) {
  const scheme = useColorScheme();
  const colors = scheme === "dark" ? palette.dark : palette.light;

  return (
    <View style={[styles.card, { backgroundColor: colors.background }]}>
      <Text style={[styles.title, { color: colors.text }]}>{title}</Text>
      <Text style={[styles.body, { color: colors.secondary }]}>{body}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: { padding: 16, borderRadius: 12, gap: 8 },
  title: { fontSize: 20, fontWeight: "700" },
  body: { fontSize: 16, lineHeight: 23 },
});
```

If you later add a user-controlled theme choice, pass the effective palette into the card or expose it through a shared theme hook instead of duplicating the selection logic in every component.

## Key takeaways

- Name colors by their purpose and use the same semantic keys in each theme.
- Use `useColorScheme` to follow system appearance.
- Store an app-specific appearance choice separately if users can override the system.
- Check readability and all interface states in both light and dark themes.
- Never rely on color alone to communicate important information.

## References

- [React Native Appearance](https://reactnative.dev/docs/appearance)
