# Chapter 093 - Improve Startup Time, Rendering, and Memory Use

Performance affects how quickly a screen responds and how reliably an app runs on different devices. Measure first, identify the bottleneck, then make the smallest change that improves the user experience.

## 1. Measure before optimizing

Record the slow action, device, build type, and screen. Development mode adds overhead, so confirm important performance problems in a release-like build. Use profiling tools to inspect startup, JavaScript work, rendering, network time, and memory separately.

## 2. Improve startup

- Load only essential data before showing the first screen.
- Defer optional analytics, large lists, or non-critical images.
- Avoid expensive synchronous work during module initialization.
- Keep the splash screen visible only while essential setup runs.
- Cache small configuration values appropriately and handle missing data.

## 3. Reduce unnecessary renders

Keep state close to the components that use it. Avoid recreating large derived values on every render when profiling shows a cost. Use `memo`, `useMemo`, and `useCallback` only when they prevent a measured or clear avoidable workload; they also add complexity.

```tsx
const visibleItems = useMemo(
  () => items.filter((item) => item.title.includes(query)),
  [items, query],
);
```

If the list is small, the direct filter may be simpler and fast enough.

## 4. Use virtualized lists

`FlatList` renders visible rows and a limited window rather than mounting every item. Give each item a stable key and keep row components reasonably lightweight.

```tsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <CatalogRow item={item} />}
  initialNumToRender={12}
/>
```

Tune list settings based on actual devices and row complexity. Do not use an array index as a key when items can move or be inserted.

## 5. Manage images and memory

Use appropriately sized thumbnails, avoid retaining unnecessary full-resolution images, and release temporary references when screens close. Process large media one file at a time when memory is limited. Monitor memory on older supported devices.

## 6. Avoid excessive work on the JS thread

Long computations can block touches and animations. Break work into smaller tasks, move heavy computation to an appropriate native/background solution, or precompute data where suitable. Keep high-frequency sensor updates from triggering costly whole-screen renders.

## 7. Optimize network behavior

Fetch only the fields and pages needed, cache suitable responses, cancel obsolete requests, and avoid duplicate calls. Display cached data while refreshing when that matches the product's freshness needs.

## Exercises with answers

### Exercise 1

**Question:** Should you add memoization before measuring?

**Answer:** Usually no. Measure first; memoization adds complexity and may not improve the actual bottleneck.

### Exercise 2

**Question:** Why use stable keys in a list?

**Answer:** They help React associate rows with the correct items when data changes, reducing incorrect reuse and rendering work.

### Exercise 3

**Question:** What can block touch responsiveness?

**Answer:** Long synchronous JavaScript work on the JS thread can delay event handling and updates.

### Exercise 4

**Question:** Why test performance in a release-like build?

**Answer:** Development instrumentation and debugging overhead can make performance differ from a production app.

## Coding challenge: filter and cap visible results

**Task:** Filter items case-insensitively by a query and show no more than 50 results.

**Solved answer:**

```tsx
type SearchItem = { id: string; title: string };

function searchItems(items: SearchItem[], query: string): SearchItem[] {
  const normalized = query.trim().toLocaleLowerCase();
  if (!normalized) return items.slice(0, 50);
  return items
    .filter((item) => item.title.toLocaleLowerCase().includes(normalized))
    .slice(0, 50);
}
```

For a very large dataset, perform search in a database or server rather than filtering the entire collection on every keystroke. Debounce text input if needed.

## Key takeaways

- Measure startup, rendering, network, and memory before optimizing.
- Show essential UI quickly and defer optional work.
- Use virtualized lists, stable keys, and appropriately sized images.
- Keep memoization purposeful and avoid blocking the JS thread.
- Verify improvements in release-like builds and on target devices.

## References

- [React Native performance overview](https://reactnative.dev/docs/performance)
