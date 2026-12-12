# Chapter 028 - Style Screens with StyleSheet and Inline Styles

React Native uses JavaScript style objects rather than browser CSS files. The property names are mostly camelCase, and many values are numbers instead of strings. This chapter shows how to style components clearly and how to choose between a `StyleSheet` and inline styles.

## 1. A basic style object

Pass an object to a component's `style` prop:

```tsx
import { Text } from "react-native";

export function Title() {
  return <Text style={{ fontSize: 24, fontWeight: "700", color: "#243b53" }}>My Library</Text>;
}
```

Notice that `fontSize` is camelCase, not `font-size`. Most dimensions are numbers, such as `fontSize: 24` and `padding: 12`; do not add `"px"`.

## 2. Define reusable styles with StyleSheet

For styles that are stable and reused, use `StyleSheet.create`:

```tsx
import { StyleSheet, Text, View } from "react-native";

export function WelcomeCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Welcome</Text>
      <Text>Choose a book to continue.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 16,
    borderRadius: 12,
    backgroundColor: "white",
  },
  title: {
    fontSize: 22,
    fontWeight: "700",
    marginBottom: 8,
  },
});
```

This keeps the component's structure separate from its visual rules and makes styles easy to reuse and rename.

## 3. Style properties are JavaScript values

Style values follow JavaScript syntax and React Native's supported style types:

```tsx
const styles = StyleSheet.create({
  page: {
    paddingHorizontal: 20,
    paddingVertical: 12,
    backgroundColor: "#f4f6f8",
  },
  label: {
    color: "navy",
    fontSize: 16,
    fontWeight: "600",
  },
});
```

Examples of CSS-to-JavaScript naming changes include `background-color` to `backgroundColor`, `margin-top` to `marginTop`, and `align-items` to `alignItems`. React Native supports many familiar properties, but it is not the browser CSS engine; check that a property is supported before relying on it.

## 4. Combine styles with an array

The `style` prop can accept an array. Later styles override earlier ones when they set the same property:

```tsx
const styles = StyleSheet.create({
  button: { padding: 12, backgroundColor: "#d9e2ec" },
  selected: { backgroundColor: "#2f6fed" },
});

<View style={[styles.button, isSelected && styles.selected]} />
```

When `isSelected` is true, the selected background appears. When false, the array includes a false value, which React Native ignores. You can also create a small inline object for a value that genuinely changes:

```tsx
<Text style={[styles.label, { color: isError ? "crimson" : "seagreen" }]}>
  {message}
</Text>
```

Use inline styles for simple dynamic values; use named styles for stable rules and repeated visual patterns.

## 5. Layout styles still use Flexbox

React Native layout is built primarily with Flexbox. A `View` defaults to a column direction, so children are placed vertically. For a row:

```tsx
const styles = StyleSheet.create({
  row: {
    flexDirection: "row",
    alignItems: "center",
    justifyContent: "space-between",
    padding: 12,
  },
});
```

This differs from many web examples, where the default flex direction is a row. When a mobile layout looks stacked unexpectedly, check `flexDirection` and the size constraints of the parent.

## 6. Make visual states explicit

A selected, disabled, or invalid component usually needs a different appearance. Derive style from the state instead of changing the style object manually:

```tsx
const styles = StyleSheet.create({
  chip: { paddingHorizontal: 12, paddingVertical: 8, borderRadius: 20, backgroundColor: "#e5e7eb" },
  activeChip: { backgroundColor: "#bfdbfe" },
});

<View style={[styles.chip, active && styles.activeChip]} />
```

Also expose the state to assistive technologies when it represents a meaningful control state, such as `accessibilityState={{ selected: active }}` on a pressable.

## 7. Colors, contrast, and readable text

Use text sizes and colors that remain readable on the chosen background. A pale gray label on a white card may look subtle but be difficult to read. Keep a small set of colors consistent across the app and revisit contrast when supporting dark mode.

```tsx
const styles = StyleSheet.create({
  page: { backgroundColor: "#f7fafc", padding: 20 },
  heading: { color: "#102a43", fontSize: 26, fontWeight: "700" },
  body: { color: "#334e68", fontSize: 16, lineHeight: 24 },
});
```

## 8. Common styling errors

- Writing `font-size` instead of `fontSize`.
- Writing `"16px"` instead of a numeric `16` for a dimension.
- Using CSS syntax such as `display: grid` and expecting the browser's full layout engine.
- Forgetting that React Native `View` uses a column direction by default.
- Passing a string to `style` instead of a style object.
- Mutating a shared style object at runtime. Prefer a new style object or a style array.
- Setting a fixed width that breaks on smaller screens. Prefer flexible layout when possible.

## Worked example: reusable information card

```tsx
import { StyleSheet, Text, View } from "react-native";

type InfoCardProps = { title: string; description: string; highlighted?: boolean };

export function InfoCard({ title, description, highlighted = false }: InfoCardProps) {
  return (
    <View style={[styles.card, highlighted && styles.highlighted]}>
      <Text style={styles.title}>{title}</Text>
      <Text style={styles.description}>{description}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: { padding: 16, borderRadius: 12, backgroundColor: "white", marginBottom: 12 },
  highlighted: { borderWidth: 2, borderColor: "#2563eb" },
  title: { fontSize: 18, fontWeight: "700", marginBottom: 6 },
  description: { fontSize: 15, lineHeight: 22, color: "#475569" },
});
```

## Exercises with answers

### Exercise 1

Rewrite the CSS property `border-radius` as a React Native style property.

**Answer:** `borderRadius`.

### Exercise 2

Should a normal React Native padding value look like `padding: "12px"` or `padding: 12`?

**Answer:** Use the number `padding: 12`.

### Exercise 3

Which style wins here when `active` is true?

```tsx
<View style={[{ backgroundColor: "gray" }, { backgroundColor: "blue" }]} />
```

**Answer:** The later style wins, so the background is blue.

### Exercise 4

Why might three child views appear vertically even when you expected a row?

**Answer:** A React Native `View` defaults to a column direction. Set `flexDirection: "row"` on the parent.

## Coding challenge: build an alert banner

Create an `AlertBanner` component with a required `message` and optional `kind` of `"success"` or `"error"`. Use a gray base background, green success background, red error background, and readable text. Include the solved component.

### Solution

```tsx
import { StyleSheet, Text, View } from "react-native";

type AlertBannerProps = {
  message: string;
  kind?: "success" | "error";
};

export function AlertBanner({ message, kind = "success" }: AlertBannerProps) {
  const kindStyle = kind === "error" ? styles.error : styles.success;

  return (
    <View style={[styles.banner, kindStyle]}>
      <Text style={styles.message}>{message}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  banner: { padding: 14, borderRadius: 10 },
  success: { backgroundColor: "#dcfce7" },
  error: { backgroundColor: "#fee2e2" },
  message: { color: "#172554", fontSize: 16, fontWeight: "600" },
});
```

Usage:

```tsx
<AlertBanner message="Your changes were saved." />
<AlertBanner message="Please check the form." kind="error" />
```

## Key takeaways

- React Native styles are JavaScript objects, not CSS text.
- Use `StyleSheet.create` for stable, named styles and inline objects for small dynamic values.
- Combine styles in an array; later entries override earlier ones.
- Flexbox is the main layout tool, and a `View` defaults to column direction.
- Test style states on different screen sizes and keep text readable.

## References

- [React Native StyleSheet](https://reactnative.dev/docs/stylesheet)
