# Chapter 006 — Learn React Hooks and Component Events

Hooks are functions that let React components use state, effects, references, and reusable behavior. Event handlers connect a user's action—such as tapping a button or typing in a field—to that behavior.

## Learning Goals

- Follow the Rules of Hooks.
- Update state in response to presses and text input.
- Use an effect for work that synchronizes with something outside rendering.
- Clean up timers and subscriptions.
- Use a ref for a value or native element that should not trigger a render.

## The Rules of Hooks

Call hooks at the top level of a function component or another custom hook. Do not call them inside conditions, loops, or nested functions. React relies on the same hooks being called in the same order on every render.

```tsx
function ProfileScreen({ signedIn }: { signedIn: boolean }) {
  const [message, setMessage] = useState('Welcome'); // top level: valid

  if (!signedIn) {
    return <Text>Please sign in.</Text>;
  }

  return <Text>{message}</Text>;
}
```

The hook is called before the conditional return, so it runs on every render. This would be invalid:

```tsx
// Invalid pattern: the hook may be skipped on some renders.
if (signedIn) {
  const [message, setMessage] = useState('Welcome');
}
```

## Handle a Press

```tsx
import { Pressable, Text } from 'react-native';
import { useState } from 'react';

export function LikeButton() {
  const [liked, setLiked] = useState(false);

  return (
    <Pressable
      accessibilityRole="button"
      accessibilityLabel={liked ? 'Remove like' : 'Like this item'}
      onPress={() => setLiked((current) => !current)}
    >
      <Text>{liked ? '♥ Liked' : '♡ Like'}</Text>
    </Pressable>
  );
}
```

The callback passed to `onPress` runs after the tap. The functional setter receives the latest value and flips it. `Pressable` supports richer visual feedback than the simpler `Button` component.

## Handle Typed Input

`TextInput` provides the new text through `onChangeText`:

```tsx
import { Text, TextInput, View } from 'react-native';
import { useState } from 'react';

export function NameForm() {
  const [name, setName] = useState('');

  return (
    <View>
      <TextInput
        value={name}
        onChangeText={setName}
        placeholder="Enter your name"
        autoCapitalize="words"
      />
      <Text>Hello, {name || 'friend'}!</Text>
    </View>
  );
}
```

This is a controlled input: `value` comes from state, and each change updates that state. Avoid reading a text input only once and then expecting its displayed value to stay synchronized.

## Use `useEffect` for Synchronization

Rendering should describe UI from current data. An effect is for synchronizing with an external system, such as a timer, event listener, or network connection. The dependency list tells React when the effect must be set up again.

```tsx
import { Text } from 'react-native';
import { useEffect, useState } from 'react';

export function ClockLabel() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const timerId = setInterval(() => {
      setSeconds((current) => current + 1);
    }, 1000);

    return () => clearInterval(timerId);
  }, []);

  return <Text>Open for {seconds} seconds</Text>;
}
```

An empty dependency list means set up the timer when the component mounts and clean it up when it unmounts. Returning a cleanup function prevents a timer from running after the screen is gone. The functional setter means the effect does not need to capture `seconds`.

### Effect with a Changing Dependency

```tsx
useEffect(() => {
  console.log(`Selected place changed to ${placeId}`);
}, [placeId]);
```

The effect runs after the first render and again whenever `placeId` changes. Include every reactive value used inside an effect in its dependency list, or reorganize the code so it does not need that value.

### Example: Subscribe and Unsubscribe

```tsx
useEffect(() => {
  const subscription = AppState.addEventListener('change', (nextState) => {
    console.log('App state:', nextState);
  });

  return () => subscription.remove();
}, []);
```

Set up external subscriptions in an effect and remove them during cleanup. Do not start subscriptions directly in the component body, because the body runs on every render.

## Use `useRef` for a Mutable Reference

`useRef` stores a value that survives renders but changing it does not trigger another render. It is useful for a timer ID or focusing an input.

```tsx
import { Button, TextInput, View } from 'react-native';
import { useRef } from 'react';

export function FocusNameInput() {
  const inputRef = useRef<TextInput>(null);

  return (
    <View>
      <TextInput ref={inputRef} placeholder="Your name" />
      <Button title="Start typing" onPress={() => inputRef.current?.focus()} />
    </View>
  );
}
```

Use state when the user must see a changed value. Use a ref when you need to remember something for later without showing it as UI.

## Custom Hooks

A custom hook packages reusable stateful behavior. Its name starts with `use`:

```tsx
import { useState } from 'react';

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = () => setValue((current) => !current);
  return { value, toggle, setValue };
}
```

Use it from a component:

```tsx
function ReminderSwitch() {
  const reminder = useToggle(true);
  return (
    <Button
      title={reminder.value ? 'Reminders on' : 'Reminders off'}
      onPress={reminder.toggle}
    />
  );
}
```

The hook reuses logic, not a shared global value. Each component calling `useToggle` gets its own state unless that state is deliberately stored in a shared provider or external store.

## Common Mistakes

- Calling a hook only when a condition is true.
- Putting side effects such as timers in the render body.
- Forgetting cleanup for timers and subscriptions.
- Passing a function call instead of a function to an event prop.
- Leaving out dependencies an effect reads.
- Using a ref for a value that needs to update visible UI.
- Using state for a timer identifier that does not need to be displayed.

## Exercises — With Answers

### 1. Where can a hook be called?

**Answer:** At the top level of a function component or another custom hook, before conditional returns.

### 2. What should a timer effect return when the timer must stop after leaving the screen?

**Answer:** A cleanup function that calls `clearInterval(timerId)` or `clearTimeout(timerId)`.

### 3. Why should this handler use an arrow function: `onPress={() => save(id)}`?

**Answer:** It delays calling `save(id)` until the press. Writing `onPress={save(id)}` calls it during render and passes its return value instead of the handler.

### 4. When should a changing value use state rather than a ref?

**Answer:** Use state when the changed value should update the rendered UI. A ref is for a mutable value that should persist without causing a render.

### 5. What does `[roomId]` mean in an effect dependency list?

**Answer:** The effect runs on the first render and whenever `roomId` changes; the prior effect is cleaned up before the next setup if it returned cleanup.

### 6. Is a custom hook automatically shared between all components?

**Answer:** No. Each call creates separate hook state. To share a value, use a common owner such as context or an external store.

## Coding Challenge — A Break Timer

Create a screen with Start and Stop buttons and a seconds counter. The counter should increase once each second while running. It must stop its timer when paused and when the component leaves the screen.

### Solution

```tsx
import { Button, Text, View } from 'react-native';
import { useEffect, useState } from 'react';

export default function BreakTimer() {
  const [seconds, setSeconds] = useState(0);
  const [running, setRunning] = useState(false);

  useEffect(() => {
    if (!running) return;

    const timerId = setInterval(() => {
      setSeconds((current) => current + 1);
    }, 1000);

    return () => clearInterval(timerId);
  }, [running]);

  return (
    <View style={{ padding: 24, gap: 12 }}>
      <Text style={{ fontSize: 24 }}>Break time: {seconds}s</Text>
      <Button title={running ? 'Pause' : 'Start'} onPress={() => setRunning((value) => !value)} />
      <Button title="Reset" onPress={() => setSeconds(0)} />
    </View>
  );
}
```

When `running` becomes false, React runs cleanup and clears the interval. When it becomes true, a new interval starts. Try resetting while it runs; the timer continues from zero because the interval updates the current state value.

## Chapter Checkpoint

You are ready to continue when you can connect input events to state, follow the Rules of Hooks, add an effect with dependencies, and clean up work that should not continue after a screen is removed.

## References

- [React Hooks reference](https://react.dev/reference/react)
