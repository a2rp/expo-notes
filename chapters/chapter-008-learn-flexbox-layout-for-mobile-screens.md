# Chapter 008 — Learn Flexbox Layout for Mobile Screens

Flexbox is the main layout system used by React Native. It arranges child components in rows or columns, distributes available space, and aligns items. React Native's defaults differ from browser CSS: a view uses a column direction by default, and `flex` is a simple number rather than the full web shorthand.

## Learning Goals

- Understand the main axis and cross axis.
- Align children with `justifyContent` and `alignItems`.
- Use `flex`, `flexDirection`, spacing, wrapping, and dimensions.
- Build layouts that adapt to different screen widths.
- Debug layouts by temporarily adding background colors and borders.

## The Two Axes

The **main axis** follows `flexDirection`. The **cross axis** is perpendicular to it.

| `flexDirection` | Main axis | Cross axis |
| --- | --- | --- |
| `column` (React Native default) | top to bottom | left to right |
| `row` | left to right | top to bottom |

`justifyContent` distributes children along the main axis. `alignItems` positions them on the cross axis.

## Center a Message

```tsx
import { StyleSheet, Text, View } from 'react-native';

export function WelcomeScreen() {
  return (
    <View style={styles.screen}>
      <Text>Welcome back</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});
```

With the default `column` direction, `justifyContent: 'center'` centers vertically and `alignItems: 'center'` centers horizontally. `flex: 1` lets the screen fill its parent; without available height from the parent, it cannot fill the entire screen.

## Arrange Items in a Row

```tsx
import { StyleSheet, Text, View } from 'react-native';

export function PriceRow() {
  return (
    <View style={styles.row}>
      <Text>Notebook</Text>
      <Text>$4.50</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    padding: 16,
  },
});
```

Now the main axis is horizontal. `space-between` places the first child at the start and the second at the end. `alignItems: 'center'` aligns both vertically.

## Share Available Space with `flex`

```tsx
<View style={{ flex: 1, flexDirection: 'row' }}>
  <View style={{ flex: 1, backgroundColor: '#dbeafe' }} />
  <View style={{ flex: 2, backgroundColor: '#bfdbfe' }} />
</View>
```

The children receive available width in a 1-to-2 ratio. The second takes about twice as much space. `flex: 1` on a column child can instead distribute available height.

### Example: Screen Header, Content, and Footer

```tsx
import { Text, View } from 'react-native';

export function PageLayout() {
  return (
    <View style={{ flex: 1, padding: 20 }}>
      <Text style={{ fontSize: 24 }}>My library</Text>
      <View style={{ flex: 1, justifyContent: 'center' }}>
        <Text>Your books will appear here.</Text>
      </View>
      <Text>3 saved books</Text>
    </View>
  );
}
```

The middle view expands to use leftover space and pushes the footer toward the bottom. For a long page, use a scroll container rather than forcing every element into a fixed-height view.

## Spacing and Wrapping

Use `gap` where supported by the React Native version in your project, or use margins when working with an older version. Verify styling against the project's SDK.

```tsx
<View style={{ gap: 12 }}>
  <Text>First setting</Text>
  <Text>Second setting</Text>
  <Text>Third setting</Text>
</View>
```

For a row of chips that may need a second line:

```tsx
<View style={{ flexDirection: 'row', flexWrap: 'wrap', gap: 8 }}>
  <Text>Design</Text>
  <Text>Travel</Text>
  <Text>Mobile apps</Text>
  <Text>Photography</Text>
</View>
```

`flexWrap: 'wrap'` lets children move to another row when they do not fit. Ensure the outer view has enough width and the chips have reasonable padding.

## Responsive Layouts

Avoid assuming every device has the same width. Use `useWindowDimensions` to react to window changes such as rotation or split-screen resizing:

```tsx
import { Text, View, useWindowDimensions } from 'react-native';

export function ResponsivePanel() {
  const { width } = useWindowDimensions();
  const wide = width >= 700;

  return (
    <View style={{ flex: 1, flexDirection: wide ? 'row' : 'column', gap: 16, padding: 20 }}>
      <View style={{ flex: 1 }}><Text>Summary</Text></View>
      <View style={{ flex: 1 }}><Text>Details</Text></View>
    </View>
  );
}
```

On a narrow phone, the panels stack. On a wider screen, they sit side by side. A threshold such as `700` is a design choice; test the actual transition on target devices.

## Debug a Layout

When a child is missing or misplaced:

1. Check that every JSX tag is inside the intended parent.
2. Add a temporary background color to the parent and child.
3. Check whether the parent has size, such as `flex: 1` or explicit dimensions.
4. Confirm which axis is the main axis.
5. Check for `position`, margins, or absolute styles that move the child.
6. Remove temporary diagnostic colors after fixing the layout.

Example diagnostic styles:

```tsx
<View style={{ flex: 1, backgroundColor: 'pink' }}>
  <View style={{ width: 120, height: 80, backgroundColor: 'skyblue' }} />
</View>
```

## Common Mistakes

- Expecting web CSS's default row direction; React Native's default is `column`.
- Using `justifyContent` for cross-axis alignment; use `alignItems` for that.
- Setting `flex: 1` on a child while its parent has no available size.
- Giving every item a fixed width that causes overflow on a narrow phone.
- Using large negative margins to force a layout instead of fixing its container.
- Forgetting that text can wrap and make a card taller.

## Exercises — With Answers

### 1. In a column, which property centers children vertically?

**Answer:** `justifyContent: 'center'`, because the column's main axis is vertical.

### 2. In a row, which property aligns children vertically?

**Answer:** `alignItems`, because the row's cross axis is vertical.

### 3. What is the default `flexDirection` in React Native?

**Answer:** `column`.

### 4. Two row children have `flex: 1` and `flex: 3`. What is their approximate width ratio?

**Answer:** 1-to-3, assuming they share the same parent and there are no other constraints.

### 5. How can a layout respond to split-screen resizing?

**Answer:** Read `useWindowDimensions()` inside a component and choose a layout based on its current width or height.

### 6. A centered card is not vertically centered. What should you inspect first?

**Answer:** Check the parent height and whether it has `flex: 1`; alignment cannot center a child inside space the parent does not have.

## Coding Challenge — A Responsive Course Tile

Create a reusable tile with a course name, lesson count, and progress message. On a narrow window, tiles should stack. On a wide window, two tiles should appear side by side.

### Solution

```tsx
import { StyleSheet, Text, View, useWindowDimensions } from 'react-native';

type Course = { id: string; name: string; lessons: number; complete: number };

function CourseTile({ course }: { course: Course }) {
  return (
    <View style={styles.tile}>
      <Text style={styles.name}>{course.name}</Text>
      <Text>{course.lessons} lessons</Text>
      <Text>{course.complete} of {course.lessons} complete</Text>
    </View>
  );
}

export default function CourseGrid() {
  const { width } = useWindowDimensions();
  const columns = width >= 700 ? 2 : 1;
  const courses: Course[] = [
    { id: 'expo', name: 'Expo basics', lessons: 12, complete: 4 },
    { id: 'react', name: 'React Native UI', lessons: 18, complete: 7 },
  ];

  return (
    <View style={[styles.grid, { flexDirection: columns === 2 ? 'row' : 'column' }]}>
      {courses.map((course) => (
        <View key={course.id} style={{ flex: 1 }}>
          <CourseTile course={course} />
        </View>
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  grid: { flex: 1, gap: 12, padding: 16 },
  tile: { gap: 8, padding: 18, borderRadius: 14, backgroundColor: '#eff6ff' },
  name: { fontSize: 20, fontWeight: '700' },
});
```

The `columns` value changes when the window becomes wide enough. Each tile wrapper gets equal available space in the row. Test at widths just below and above the chosen breakpoint.

## Chapter Checkpoint

You are ready to continue when you can identify the two Flexbox axes, center elements, share space with `flex`, and adapt a layout using current window dimensions.

## References

- [React Native Flexbox](https://reactnative.dev/docs/flexbox)
