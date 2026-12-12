# Chapter 035 - Optimize Lists with FlatList and SectionList

When a screen has many repeated items, rendering every row inside a `ScrollView` can use too much memory and slow down the app. `FlatList` renders a window of rows around what is visible. `SectionList` adds headings for grouped data.

## 1. When to use a virtualized list

Use `FlatList` for a long or changing collection such as messages, products, contacts, or tasks. Use `SectionList` when items are grouped into sections such as contacts grouped by letter or lessons grouped by unit.

For a short screen with mixed text, cards, and a few items, `ScrollView` may remain simpler. Choose based on the amount and shape of the content.

## 2. A basic FlatList

```tsx
import { FlatList, Text, View } from "react-native";

type Fruit = { id: string; name: string };

const fruits: Fruit[] = [
  { id: "f-1", name: "Apple" },
  { id: "f-2", name: "Mango" },
  { id: "f-3", name: "Pear" },
];

export function FruitList() {
  return (
    <FlatList
      data={fruits}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <View style={{ padding: 14 }}>
          <Text>{item.name}</Text>
        </View>
      )}
    />
  );
}
```

`data` is the collection. `renderItem` describes how one item appears. `keyExtractor` returns a stable unique key so React can track rows when the data changes.

## 3. Use stable IDs, not array positions

Avoid using an item's array index as its key when items can be inserted, removed, sorted, or reordered. An index describes the current position, not the identity of the item. Prefer a unique ID from the data:

```tsx
keyExtractor={(product) => product.id}
```

If the data does not have an ID, create one when the item is created and preserve it. Do not generate a random key on every render; that causes rows to be treated as new each time.

## 4. Add a header, empty state, and footer

`FlatList` supports useful surrounding content without wrapping the list in another scroll view:

```tsx
<FlatList
  data={products}
  keyExtractor={(item) => item.id}
  renderItem={renderProduct}
  ListHeaderComponent={<Text style={{ fontSize: 24 }}>Products</Text>}
  ListEmptyComponent={<Text>No products yet.</Text>}
  ListFooterComponent={<Text>End of products</Text>}
/>
```

If data is still loading, show a loading state instead of displaying an empty message too early. A real empty collection and a not-yet-loaded collection are different states.

## 5. Refresh data

For pull-to-refresh behavior, use `refreshing` and `onRefresh`:

```tsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={renderItem}
  refreshing={refreshing}
  onRefresh={loadItems}
/>
```

The `refreshing` value should be controlled state. Set it to true while the request is running and back to false in a `finally` block so it also resets after an error.

## 6. Build a sectioned list

`SectionList` expects sections with a `title` and `data`:

```tsx
import { SectionList, Text, View } from "react-native";

const sections = [
  { title: "Fruit", data: ["Apple", "Pear"] },
  { title: "Vegetables", data: ["Carrot", "Spinach"] },
];

<SectionList
  sections={sections}
  keyExtractor={(item, index) => `${item}-${index}`}
  renderSectionHeader={({ section }) => <Text>{section.title}</Text>}
  renderItem={({ item }) => <View><Text>{item}</Text></View>}
/>
```

This key is acceptable for a fixed simple example, but real changing data should use stable item IDs. `SectionList` supports headers, empty states, refresh, and other list options similar to `FlatList`.

## 7. Keep row rendering efficient

Make row components focused and avoid expensive calculations inside `renderItem` when they can be prepared in advance. If the list is still slow, profile it before optimizing. Memoization can help when row props remain stable, but unnecessary memoization makes code harder to understand.

```tsx
const renderTask = ({ item }: { item: Task }) => (
  <TaskRow task={item} onToggle={() => toggleTask(item.id)} />
);
```

Keep `renderTask` stable with `useCallback` only when it helps avoid real repeated work, and ensure dependencies are correct. Start with correct data identity and simple row components.

## 8. Update list data immutably

When an item changes, create a new array rather than mutating the old one:

```tsx
setTasks((current) =>
  current.map((task) => task.id === taskId ? { ...task, done: !task.done } : task)
);
```

React can then observe that the data changed and update the corresponding row. Avoid `tasks[index].done = true` because it mutates existing state.

## 9. Common mistakes

- Rendering hundreds of rows in a `ScrollView`.
- Missing or unstable keys.
- Wrapping a `FlatList` in a same-direction `ScrollView`.
- Showing “No items” while the request is still loading.
- Mutating a data array and expecting the list to refresh.
- Adding complex memoization before measuring a real performance problem.
- Using a row's display name as an ID when duplicate names are possible.

## Exercises with answers

### Exercise 1

What does `renderItem` do in `FlatList`?

**Answer:** It receives list item information and returns the UI for one row.

### Exercise 2

Why is a stable item ID better than an array index for a changing list?

**Answer:** The ID stays attached to the same item when rows are inserted, removed, or reordered. An array position can point to a different item after a change.

### Exercise 3

Which component fits a large collection grouped under headings?

**Answer:** `SectionList`.

### Exercise 4

Why should an empty message wait until the loading request has finished?

**Answer:** Before loading finishes, an empty array may mean “not loaded yet,” not “there are no items.”

## Coding challenge: create a task FlatList

Create a typed task list with stable IDs, title, and completed state. Show a checkbox-like marker and update one task immutably when pressed. Include the full solution.

### Solution

```tsx
import { useState } from "react";
import { FlatList, Pressable, StyleSheet, Text, View } from "react-native";

type Task = { id: string; title: string; completed: boolean };

const initialTasks: Task[] = [
  { id: "t-1", title: "Read a chapter", completed: false },
  { id: "t-2", title: "Review notes", completed: true },
];

export function TaskList() {
  const [tasks, setTasks] = useState(initialTasks);

  function toggleTask(taskId: string) {
    setTasks((current) =>
      current.map((task) => task.id === taskId ? { ...task, completed: !task.completed } : task)
    );
  }

  return (
    <FlatList
      data={tasks}
      keyExtractor={(task) => task.id}
      contentContainerStyle={styles.list}
      ListEmptyComponent={<Text>No tasks yet.</Text>}
      renderItem={({ item }) => (
        <Pressable
          onPress={() => toggleTask(item.id)}
          accessibilityRole="checkbox"
          accessibilityState={{ checked: item.completed }}
          style={styles.row}
        >
          <View style={styles.marker}><Text>{item.completed ? "✓" : ""}</Text></View>
          <Text>{item.title}</Text>
        </Pressable>
      )}
    />
  );
}

const styles = StyleSheet.create({
  list: { padding: 16, gap: 8 },
  row: { minHeight: 48, flexDirection: "row", alignItems: "center", gap: 12 },
  marker: { width: 24, height: 24, borderWidth: 1, borderColor: "#475569", alignItems: "center", justifyContent: "center" },
});
```

The list state belongs to the parent. Updating with `map` creates a new array and changes only the matching task. In a full app, move `initialTasks` into a data-loading or persistence layer as needed.

## Key takeaways

- Use `FlatList` for large flat collections and `SectionList` for grouped data.
- Give each item a stable unique key.
- Use list headers and empty states instead of nesting another scroll view.
- Update list data immutably and distinguish loading from empty.
- Measure performance before adding complex optimizations.

## References

- [React Native FlatList](https://reactnative.dev/docs/flatlist)
