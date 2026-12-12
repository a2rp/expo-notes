# Chapter 057 - Manage Local State with React Hooks

State is data that can change while a component is being used and should affect what the component displays. React's `useState` hook stores local state. When the state changes, React renders the component again so the interface can reflect the new value.

## 1. A first useState example

```tsx
import { useState } from "react";
import { Pressable, Text, View } from "react-native";

export function ClickCounter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Count: {count}</Text>
      <Pressable onPress={() => setCount(count + 1)} accessibilityRole="button">
        <Text>Add one</Text>
      </Pressable>
    </View>
  );
}
```

`count` is the current value. `setCount` requests an update. Do not assign to `count` directly; React manages state values.

## 2. Use the updater form for values based on previous state

If an update depends on the current value, pass a function:

```tsx
setCount((current) => current + 1);
```

This is safe when multiple updates happen quickly because React supplies the latest state. It is especially important when a handler might be called more than once before a render completes.

For a toggle:

```tsx
setEnabled((current) => !current);
```

## 3. State is a snapshot for a render

During one render, a state variable has one value. Calling its setter schedules a future render; it does not change the variable immediately:

```tsx
setCount(count + 1);
console.log(count); // Still the value from this render.
```

Do not expect the next line to read the new value. If you need to perform a task after the update, use an effect or derive the task from the event flow rather than relying on stale state.

## 4. Update objects immutably

When state is an object, create a new object for updates and preserve fields that did not change:

```tsx
const [profile, setProfile] = useState({ name: "Mina", city: "Pune" });

function updateName(name: string) {
  setProfile((current) => ({ ...current, name }));
}
```

The spread `...current` copies the previous fields, then the new `name` overrides the old one. Avoid `profile.name = name`; mutating an existing object can prevent React from recognizing the change.

## 5. Update arrays immutably

Add with a new array:

```tsx
setItems((current) => [...current, newItem]);
```

Remove with `filter`:

```tsx
setItems((current) => current.filter((item) => item.id !== removedId));
```

Update one item with `map`:

```tsx
setItems((current) =>
  current.map((item) => item.id === changedId ? { ...item, done: true } : item)
);
```

Use stable IDs to identify records. Avoid mutating an array with `push`, `splice`, or direct index assignment and then passing the same array back.

## 6. Keep state as small as practical

Store the values that can change independently. Do not store information that can be calculated from existing state:

```tsx
const completedCount = tasks.filter((task) => task.done).length;
```

This is usually better than maintaining a separate `completedCount` state and risking that it gets out of sync. Derived values are computed from the source state during rendering.

## 7. Keep state close to where it is used

If only one component needs a value, keep the state there. If siblings need to share it, move the state to their nearest common parent and pass the value and update function through props. This is called lifting state up.

Avoid putting every input in a global store. Global state adds coupling and is harder to reason about than local state for a single screen.

## 8. State versus ordinary variables

An ordinary local variable is recreated when a component renders and does not trigger a render when changed. Use state when a value must persist between renders and affect the UI:

```tsx
const [visible, setVisible] = useState(false); // UI state
const message = "Saved";                      // constant for this render
```

Use a ref for a mutable value that should persist but does not itself need to redraw the interface, such as a timer ID. Refs are covered in more detail with effects and imperative APIs later.

## 9. Avoid state update mistakes

- Calling a setter during render, causing a render loop.
- Mutating existing objects or arrays.
- Updating state based on a captured value when the updater function is safer.
- Storing derived data twice.
- Keeping state in a distant parent when only one small component uses it.
- Expecting state to persist after the app is closed. Local React state is in memory; persistence is a separate topic.

## Exercises with answers

### Exercise 1

How do you update a counter using the current value safely?

**Answer:** `setCount((current) => current + 1)`.

### Exercise 2

Why is `items.push(newItem); setItems(items);` a problem?

**Answer:** It mutates the existing array and passes the same reference back. Create a new array with `setItems((current) => [...current, newItem])`.

### Exercise 3

Should the number of completed tasks usually be stored separately from the tasks array?

**Answer:** No. Derive it from the tasks so it cannot get out of sync.

### Exercise 4

Does `useState` save values after the app process is closed?

**Answer:** No. State exists in memory while the app is running. Use a persistence mechanism when data must survive restarts.

## Coding challenge: build a shopping basket counter

Create a basket component with an array of items, each with an ID, name, quantity, and price. Add a function to increment an item's quantity, calculate total units and total price as derived values, and render the results. Include a complete solution.

### Solution

```tsx
import { useState } from "react";
import { Pressable, Text, View } from "react-native";

type BasketItem = { id: string; name: string; quantity: number; price: number };

const initialItems: BasketItem[] = [
  { id: "b-1", name: "Notebook", quantity: 1, price: 4.5 },
  { id: "b-2", name: "Pencil", quantity: 2, price: 1.25 },
];

export function BasketSummary() {
  const [items, setItems] = useState(initialItems);

  function addOne(itemId: string) {
    setItems((current) =>
      current.map((item) => item.id === itemId ? { ...item, quantity: item.quantity + 1 } : item)
    );
  }

  const totalUnits = items.reduce((sum, item) => sum + item.quantity, 0);
  const totalPrice = items.reduce((sum, item) => sum + item.quantity * item.price, 0);

  return (
    <View style={{ padding: 16, gap: 8 }}>
      {items.map((item) => (
        <View key={item.id} style={{ flexDirection: "row", justifyContent: "space-between" }}>
          <Text>{item.name}: {item.quantity}</Text>
          <Pressable onPress={() => addOne(item.id)} accessibilityRole="button">
            <Text>Add one</Text>
          </Pressable>
        </View>
      ))}
      <Text>Units: {totalUnits}</Text>
      <Text>Total: ${totalPrice.toFixed(2)}</Text>
    </View>
  );
}
```

The item array is the source state. `totalUnits` and `totalPrice` are derived each render, so they stay synchronized with quantities. A production basket may persist its data between app launches.

## Key takeaways

- `useState` stores local values that affect the rendered interface.
- State setters schedule a new render; state is a snapshot within the current render.
- Use updater functions when new state depends on old state.
- Create new arrays and objects instead of mutating existing state.
- Derive values from source state and move state upward only when components need to share it.

## References

- [React state: useState](https://react.dev/reference/react/useState)
