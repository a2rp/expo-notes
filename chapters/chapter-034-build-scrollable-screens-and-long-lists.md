# Chapter 034 - Build Scrollable Screens and Long Lists

A phone screen has limited space, but some pages contain more content than fits at once. React Native's `ScrollView` lets a user move through a screen. It is useful for a moderate amount of content; a long, repeated collection usually needs a virtualized list such as `FlatList`.

## 1. When to use ScrollView

Use `ScrollView` when the whole page should scroll and the amount of content is modest, such as:

- A settings page with a few sections.
- A help article with paragraphs and images.
- A short form that may be taller than the device.
- A profile page with a small number of panels.

`ScrollView` renders all its children. That is simple and works well for smaller pages, but it can use more memory and time when rendering hundreds of rows.

## 2. A basic scrollable screen

```tsx
import { ScrollView, StyleSheet, Text, View } from "react-native";

export function HelpScreen() {
  return (
    <ScrollView contentContainerStyle={styles.content}>
      <Text style={styles.title}>Using the app</Text>
      <View style={styles.card}>
        <Text>Save your changes before leaving this page.</Text>
      </View>
      <Text>More help content appears below the fold.</Text>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  content: { padding: 16, gap: 16 },
  title: { fontSize: 26, fontWeight: "700" },
  card: { padding: 16, borderRadius: 12, backgroundColor: "#e2e8f0" },
});
```

The `contentContainerStyle` styles the full inner content container. Use it for page padding, alignment, or spacing between children. The `style` prop styles the outer scroll view itself.

## 3. Make the parent fill available space

A scroll view needs a layout size. In a screen layout, give its parent and often the scroll view `flex: 1`:

```tsx
<View style={{ flex: 1 }}>
  <ScrollView contentContainerStyle={{ padding: 16 }}>
    {/* content */}
  </ScrollView>
</View>
```

If the scroll view has no constrained height, it may simply expand to fit its children and have nothing to scroll. If it does not move, inspect the parent layout and flex values.

## 4. Horizontal scrolling

For a small horizontal strip, set `horizontal`:

```tsx
<ScrollView horizontal showsHorizontalScrollIndicator={false} contentContainerStyle={{ gap: 10 }}>
  <CategoryChip label="All" />
  <CategoryChip label="Books" />
  <CategoryChip label="Music" />
</ScrollView>
```

Do not hide a scroll indicator if users need it to discover more content. Also make horizontal controls reachable and consider how they interact with vertical scrolling.

## 5. ScrollView versus FlatList

| Need | Better starting point |
| --- | --- |
| Short page with mixed content | `ScrollView` |
| Hundreds of repeated items | `FlatList` |
| Grouped, sectioned rows | `SectionList` |
| A few cards mixed with explanatory text | `ScrollView` |

Virtualized lists render the visible rows and nearby items rather than mounting every row at once. Chapter 035 focuses on those lists.

## 6. Avoid nested scroll confusion

Putting a vertical `FlatList` inside a vertical `ScrollView` can interfere with scrolling and virtualization. If the screen is primarily a list, make the list the main scroll container and put headings, empty states, or footers in its supported header/footer props. For a small mixed page, a single `ScrollView` can be simpler.

Nested scrolling may be needed for specific designs, but it should be deliberate and tested with touch gestures on real devices.

## 7. Long page and bottom spacing

Give the final content enough space so it is not hidden by a floating button or system area. Combine safe-area handling and scroll content padding thoughtfully:

```tsx
<ScrollView contentContainerStyle={{ padding: 16, paddingBottom: 32 }}>
  {/* content */}
</ScrollView>
```

If a fixed footer sits over the scroll view, add enough bottom content padding for the final row to scroll above it. A safe-area-aware footer should separately protect its own controls from the bottom system inset.

## 8. Pull-to-refresh and refresh behavior

For a feed, a scroll view can show a refresh control, but a large repeated feed should generally be virtualized. Refreshing should update visible data and communicate loading state. Do not add a refresh gesture to a screen that has nothing meaningful to refresh.

## 9. Common mistakes

- Using `ScrollView` for thousands of repeated rows.
- Styling the outer scroll view when you meant to style its content container.
- Forgetting a height constraint or `flex: 1`, leaving nothing to scroll.
- Nesting same-direction scroll containers and making gestures unreliable.
- Hiding the scroll indicator when users need a cue that more content exists.
- Forgetting extra bottom padding beneath a fixed footer.

## Worked example: scrollable settings page

```tsx
import { ScrollView, StyleSheet, Switch, Text, View } from "react-native";

export function SettingsScreen() {
  return (
    <ScrollView style={styles.screen} contentContainerStyle={styles.content}>
      <Text style={styles.title}>Settings</Text>
      <View style={styles.row}>
        <Text>Weekly reminders</Text>
        <Switch value={true} onValueChange={() => {}} />
      </View>
      <Text>Scroll to read more settings and help text.</Text>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1 },
  content: { padding: 16, gap: 20 },
  title: { fontSize: 26, fontWeight: "700" },
  row: { minHeight: 52, flexDirection: "row", alignItems: "center", justifyContent: "space-between" },
});
```

The empty switch handler is only a placeholder. A real settings screen should connect it to state or persisted preferences.

## Exercises with answers

### Exercise 1

When is `ScrollView` a good choice?

**Answer:** For a moderate amount of content, especially a page with mixed sections rather than hundreds of repeated rows.

### Exercise 2

Which prop styles the inner content that may be taller than the screen?

**Answer:** `contentContainerStyle`.

### Exercise 3

Why can a scroll view fail to scroll even when it has many children?

**Answer:** It may not have a constrained height because its parent does not fill or limit the available space. Check parent dimensions and `flex` styles.

### Exercise 4

Why should a large vertical list usually not be placed inside a vertical `ScrollView`?

**Answer:** The nested scroll gestures can conflict and the outer scroll view may cause all rows to render, defeating virtualization.

## Coding challenge: create a scrollable FAQ page

Create a `FaqScreen` that receives an array of questions and answers, displays a title, and scrolls through each pair. Use a stable ID as the key and provide the full solution.

### Solution

```tsx
import { ScrollView, StyleSheet, Text, View } from "react-native";

type FaqItem = { id: string; question: string; answer: string };
type FaqScreenProps = { items: FaqItem[] };

export function FaqScreen({ items }: FaqScreenProps) {
  return (
    <ScrollView style={styles.screen} contentContainerStyle={styles.content}>
      <Text style={styles.title}>Frequently asked questions</Text>
      {items.map((item) => (
        <View key={item.id} style={styles.card}>
          <Text style={styles.question}>{item.question}</Text>
          <Text>{item.answer}</Text>
        </View>
      ))}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1 },
  content: { padding: 16, gap: 14 },
  title: { fontSize: 25, fontWeight: "700", marginBottom: 4 },
  card: { padding: 14, borderRadius: 10, backgroundColor: "#f1f5f9", gap: 8 },
  question: { fontSize: 17, fontWeight: "700" },
});
```

Example input:

```tsx
const faqItems = [
  { id: "offline", question: "Can I use the app offline?", answer: "Saved items are available offline." },
  { id: "account", question: "How do I change my name?", answer: "Open Settings, then choose Profile." },
];
```

This is suitable for a short FAQ. If the collection grows large, use a virtualized list and move the title into its list header.

## Key takeaways

- Use a scroll view for modest mixed content and virtualized lists for large collections.
- Give the scroll view a constrained area so it can scroll.
- Use `contentContainerStyle` for padding and alignment of the complete content.
- Avoid nested same-direction scrollers unless the interaction is intentional.
- Leave enough bottom room for safe areas and fixed footers.

## References

- [React Native ScrollView](https://reactnative.dev/docs/scrollview)
