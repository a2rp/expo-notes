# Chapter 058 - Share State with Context and Reducers

Local state is a good default when one component owns a value. When many distant components need the same value, passing props through every layer can become noisy. React Context shares a value through a subtree. `useReducer` organizes state updates when several related actions change the same data.

## 1. What prop drilling means

Suppose a theme value is needed by a screen, a toolbar, and a button nested several components deep. Passing `theme` through every intermediate component can clutter components that do not use it. This is called prop drilling.

Context can provide the value to descendants without each middle component forwarding it. Context is useful for shared values such as a theme, locale, or current session. It is not a reason to put every state value in one global object.

## 2. Create a simple context

```tsx
import { createContext, useContext } from "react";

type Theme = "light" | "dark";
const ThemeContext = createContext<Theme | null>(null);

export function useTheme() {
  const theme = useContext(ThemeContext);
  if (theme === null) throw new Error("useTheme must be used inside ThemeProvider");
  return theme;
}
```

The custom hook centralizes access and makes a missing provider produce a clear error during development.

## 3. Provide the shared value

```tsx
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const theme: Theme = "light";
  return <ThemeContext.Provider value={theme}>{children}</ThemeContext.Provider>;
}
```

Wrap only the part of the app that needs the context, often near the root for an app-wide theme:

```tsx
<ThemeProvider>
  <RootLayout />
</ThemeProvider>
```

Then a deeply nested component can call `useTheme()` without receiving the value through every parent.

## 4. Context with changing state

Context can expose state and actions together:

```tsx
type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};
```

The provider stores the changing value with `useState` and passes a new context value when it changes. For larger state transitions, `useReducer` often makes the update logic easier to organize.

Be aware that when a provider's value changes, consumers of that context re-render. Split unrelated contexts (for example, theme and session) when updates should not affect the same consumers.

## 5. What useReducer does

`useReducer` takes current state and an action, then returns the next state. It is useful when state changes through several named actions:

```tsx
type CounterAction = { type: "increment" } | { type: "decrement" } | { type: "reset" };

function counterReducer(count: number, action: CounterAction) {
  switch (action.type) {
    case "increment": return count + 1;
    case "decrement": return count - 1;
    case "reset": return 0;
  }
}
```

Use it in a component:

```tsx
const [count, dispatch] = useReducer(counterReducer, 0);
dispatch({ type: "increment" });
```

`dispatch` sends an action. The reducer remains a pure function: it calculates a new state without mutating the old state or performing network requests.

## 6. Reducer actions describe intent

Actions should describe what happened, not expose low-level implementation details:

```ts
type TaskAction =
  | { type: "taskAdded"; task: Task }
  | { type: "taskToggled"; id: string }
  | { type: "taskRemoved"; id: string };
```

This makes transitions readable and gives TypeScript a finite set of valid actions. A `switch` with a case for every action makes it easier to reason about state changes.

## 7. Combine Context and useReducer

For state shared by many screens and updated by several action types, a provider can own a reducer and expose `state` plus `dispatch`:

```tsx
type TasksContextValue = { tasks: Task[]; dispatch: React.Dispatch<TaskAction> };
```

Wrap the relevant route group or app section. Keep the context near the consumers; a feature-level provider can be simpler and more efficient than one app-wide provider.

Do not put state in Context merely to avoid passing one prop to one child. Props are often the clearest choice for a small component tree.

## 8. When to use useState, useReducer, or Context

| Need | Starting point |
| --- | --- |
| One local toggle or input | `useState` |
| Several related state transitions | `useReducer` |
| A value many descendants need | Context |
| Shared reducer state for a feature | Context + `useReducer` |
| Data shared with server and cache lifecycle | A data-fetching layer or store designed for it |

These tools can be combined, but each has a cost. Use the least complex tool that keeps the data flow understandable.

## 9. Common mistakes

- Making every value global with Context.
- Putting network calls or navigation inside a reducer.
- Mutating reducer state rather than returning a new object or array.
- Creating a provider but forgetting to wrap the consuming route.
- Passing a new large context object every render without considering consumer updates.
- Using vague actions such as `{ type: "change" }` for unrelated transitions.
- Using a reducer for a single boolean when `useState` is easier.

## Exercises with answers

### Exercise 1

When does Context help more than passing props directly?

**Answer:** When a shared value is needed by many descendants across several component layers and forwarding it through every intermediate component becomes noisy.

### Exercise 2

What should a reducer return?

**Answer:** The next state, calculated from the current state and action, without mutating the existing state or performing side effects.

### Exercise 3

Where should an API request usually happen: inside a reducer or in an event handler/effect/data layer?

**Answer:** In an event handler, effect, or data layer. Reducers should remain pure state-transition functions.

### Exercise 4

Should a single local checkbox require a global Context and reducer?

**Answer:** Usually not. `useState` in the owning component is simpler.

## Coding challenge: build a task reducer

Create typed actions to add, toggle, and remove tasks. Write a pure reducer that returns new arrays and demonstrate how a component dispatches a toggle action. Include the complete solution.

### Solution

```tsx
import { useReducer } from "react";
import { Pressable, Text, View } from "react-native";

type Task = { id: string; title: string; done: boolean };
type Action =
  | { type: "add"; task: Task }
  | { type: "toggle"; id: string }
  | { type: "remove"; id: string };

function taskReducer(state: Task[], action: Action): Task[] {
  switch (action.type) {
    case "add":
      return [...state, action.task];
    case "toggle":
      return state.map((task) => task.id === action.id ? { ...task, done: !task.done } : task);
    case "remove":
      return state.filter((task) => task.id !== action.id);
  }
}

const initialTasks: Task[] = [
  { id: "t-1", title: "Review notes", done: false },
];

export function TaskReducerExample() {
  const [tasks, dispatch] = useReducer(taskReducer, initialTasks);

  return (
    <View>
      {tasks.map((task) => (
        <Pressable key={task.id} onPress={() => dispatch({ type: "toggle", id: task.id })}>
          <Text>{task.done ? "✓" : "○"} {task.title}</Text>
        </Pressable>
      ))}
      <Pressable
        onPress={() => dispatch({ type: "add", task: { id: String(Date.now()), title: "New task", done: false } })}
      >
        <Text>Add task</Text>
      </Pressable>
    </View>
  );
}
```

The reducer handles state transitions only. In a real app, create a reliable unique ID outside the reducer and add an accessible remove control for each item.

## Key takeaways

- Use Context to share a value with many descendants, not to globalize all state.
- Use `useReducer` when related actions make state transitions easier to read.
- Keep reducers pure and return new immutable state.
- Context plus a reducer can share feature state and actions across a route group.
- Keep simple local state local and server data in an appropriate data layer.

## References

- [React useContext](https://react.dev/reference/react/useContext)
