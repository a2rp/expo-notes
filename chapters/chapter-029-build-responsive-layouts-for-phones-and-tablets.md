# Chapter 029 - Build Responsive Layouts for Phones and Tablets

Mobile apps run on phones and tablets with different widths, orientations, and font settings. A responsive interface adjusts to the space available instead of assuming every device is the same size. React Native Flexbox and `useWindowDimensions` are useful tools for this.

## 1. Prefer flexible layout over fixed screen assumptions

A fixed width can overflow on a small phone and leave awkward empty space on a tablet. Use flex values, margins, and maximum widths to let content adapt:

```tsx
const styles = StyleSheet.create({
  page: { flex: 1, padding: 16 },
  card: { width: "100%", padding: 16, borderRadius: 12 },
});
```

`flex: 1` asks a view to take available space from its parent. A percentage width is relative to the parent. A `maxWidth` can keep a form or reading column from becoming too wide:

```tsx
content: { width: "100%", maxWidth: 720, alignSelf: "center" }
```

Always check the parent layout too. A child cannot use flexible space if its parent has no meaningful size.

## 2. Build around content, not a device name

Avoid rules such as “all phones are 375 points wide.” Devices differ, and split-screen or window resizing can change the available area. Instead, let text wrap, keep controls reachable, and add columns only when there is enough room.

For example, a list can remain one column on a narrow phone and become two columns on a wider device. Do not make a two-column layout merely because a device is called a tablet; test whether each item still has enough width.

## 3. Read current window dimensions

`useWindowDimensions` updates when the window changes size, including many orientation and resizing changes:

```tsx
import { useWindowDimensions, View, Text } from "react-native";

export function ResponsiveWelcome() {
  const { width } = useWindowDimensions();
  const wide = width >= 700;

  return (
    <View style={{ flexDirection: wide ? "row" : "column", gap: 16 }}>
      <Text style={{ fontSize: wide ? 30 : 24 }}>Welcome</Text>
      <Text>Pick up where you left off.</Text>
    </View>
  );
}
```

The threshold is a design decision, not a universal definition of a tablet. Choose it by checking the content and testing on actual widths.

## 4. Keep layout decisions readable

When a component has more than one responsive rule, give the breakpoint decision a clear name:

```tsx
const { width } = useWindowDimensions();
const useTwoColumns = width >= 760;

return (
  <View style={[styles.grid, useTwoColumns && styles.twoColumns]}>
    {/* content */}
  </View>
);
```

Avoid repeating expressions such as `width > 760` in many places. A named condition is easier to adjust later.

## 5. Use scroll views for content taller than the screen

Responsive design also means allowing content to fit shorter screens. Use a `ScrollView` when the page has a small amount of content that should scroll as one unit. For large repeated lists, use `FlatList` instead so rows can be rendered efficiently.

```tsx
<ScrollView contentContainerStyle={{ padding: 16 }}>
  {/* Form and explanatory content */}
</ScrollView>
```

Do not wrap a large virtualized list inside a same-direction `ScrollView` without understanding the consequences; it can defeat virtualization and cause warnings.

## 6. Test more than one shape

Check your screen at these kinds of sizes:

- Narrow phone in portrait.
- Wider phone in portrait.
- Phone in landscape, if your app supports it.
- Tablet in portrait and landscape.
- A resized or split-screen window where available.
- Large text settings and long translated strings.

Look for clipped text, inaccessible buttons, columns that become too narrow, unexpected whitespace, and content hidden behind system areas. Responsive behavior includes more than resizing a box.

## 7. Use orientation and dimensions for different jobs

App configuration can request a preferred orientation. A component can inspect the current window width and height to adapt to the size it actually receives. An orientation lock does not replace responsive layout, and a responsive layout does not require supporting every orientation. Choose based on the needs of the app.

```tsx
const { width, height } = useWindowDimensions();
const landscape = width > height;
```

Use `landscape` only when the layout should meaningfully change by orientation; many screens work better with fluid sizing rather than a separate mode.

## 8. Common responsive layout mistakes

- Giving every child a fixed width that is larger than the smallest supported screen.
- Using a hard-coded device name instead of testing available width.
- Making a tablet screen stretch text and forms across the entire display.
- Forgetting that long text and large accessibility fonts need extra room.
- Using nested scroll containers that compete for gestures.
- Testing only the default simulator size.

## Worked example: centered responsive form

```tsx
import { StyleSheet, Text, TextInput, View } from "react-native";

export function SearchForm() {
  return (
    <View style={styles.page}>
      <View style={styles.content}>
        <Text style={styles.title}>Find a book</Text>
        <TextInput placeholder="Title or author" style={styles.input} />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  page: { flex: 1, padding: 16, alignItems: "center" },
  content: { width: "100%", maxWidth: 560, gap: 12 },
  title: { fontSize: 26, fontWeight: "700" },
  input: { borderWidth: 1, borderColor: "#94a3b8", borderRadius: 8, padding: 12 },
});
```

On a phone, the form uses the available width with side padding. On a wide tablet, it stays centered and capped at 560 points.

## Exercises with answers

### Exercise 1

Why is `useWindowDimensions` often more useful than storing screen width once at app startup?

**Answer:** It updates when the app window changes size, so the component can respond to orientation, resizing, and supported multi-window changes.

### Exercise 2

What problem can `maxWidth` solve on a wide tablet?

**Answer:** It prevents text and forms from stretching too far, improving readability while allowing them to use full width on a phone.

### Exercise 3

Should a grid breakpoint be chosen because the device is named “tablet” or because the content has enough room?

**Answer:** Choose based on available width and whether the content remains usable. Device labels are not a reliable substitute for layout testing.

### Exercise 4

What container is suitable for a long list of many repeated rows?

**Answer:** A virtualized list such as `FlatList` is usually more suitable than a `ScrollView` containing every row.

## Coding challenge: responsive recipe tiles

Create a component that receives an array of recipe names. Show the names in one column below 720 points and two columns at or above 720 points. Use `useWindowDimensions`, a stable key, and styles. Include the solution.

### Solution

```tsx
import { StyleSheet, Text, View, useWindowDimensions } from "react-native";

type Recipe = { id: string; name: string };
type RecipeTilesProps = { recipes: Recipe[] };

export function RecipeTiles({ recipes }: RecipeTilesProps) {
  const { width } = useWindowDimensions();
  const columns = width >= 720 ? 2 : 1;

  return (
    <View style={styles.grid}>
      {recipes.map((recipe) => (
        <View key={recipe.id} style={[styles.tile, columns === 2 && styles.halfWidth]}>
          <Text>{recipe.name}</Text>
        </View>
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  grid: { flexDirection: "row", flexWrap: "wrap", gap: 12, padding: 16 },
  tile: { width: "100%", padding: 16, borderRadius: 10, backgroundColor: "#f1f5f9" },
  halfWidth: { width: "47%" },
});
```

Example:

```tsx
<RecipeTiles
  recipes={[
    { id: "tomato-soup", name: "Tomato soup" },
    { id: "lemon-rice", name: "Lemon rice" },
    { id: "bean-tacos", name: "Bean tacos" },
  ]}
/>
```

For a production grid with many recipes, a `FlatList` with `numColumns` is more suitable than mapping every item inside a plain `View`.

## Key takeaways

- Let content and available width guide layout choices.
- Prefer flexible sizing and sensible maximum widths over assumptions about named devices.
- Use `useWindowDimensions` for layouts that respond to changing window size.
- Test narrow, wide, landscape, tablet, and accessibility text scenarios.
- Choose the right scroll container for the amount of content.

## References

- [React Native Flexbox](https://reactnative.dev/docs/flexbox)
