# Chapter 033 - Create Buttons, Pressable Areas, and Touch Feedback

Touch controls should be easy to find, comfortable to tap, and clear about what they do. React Native provides `Pressable` for custom touch behavior and a basic `Button` for simple cases. This chapter focuses on building controls that communicate their state to both sighted users and assistive technologies.

## 1. Start with the built-in Button for simple actions

React Native's `Button` is useful when you need a quick platform-style action:

```tsx
import { Button, View } from "react-native";

export function SaveAction() {
  return (
    <View>
      <Button title="Save changes" onPress={() => console.log("Saved")} />
    </View>
  );
}
```

Its appearance is intentionally limited and can differ by platform. Use a custom `Pressable` when your design needs more control over size, layout, or press feedback.

## 2. Use Pressable for custom controls

`Pressable` calls `onPress` after a successful tap:

```tsx
import { Pressable, Text } from "react-native";

export function ContinueButton() {
  return (
    <Pressable onPress={() => console.log("Continue") } accessibilityRole="button">
      <Text>Continue</Text>
    </Pressable>
  );
}
```

For a real app, `onPress` usually changes state, submits a form, opens a route, or starts another action. Avoid rendering an interactive-looking element that does nothing.

## 3. Show pressed feedback

`Pressable` can provide the current pressed state to its style callback:

```tsx
<Pressable
  onPress={save}
  accessibilityRole="button"
  style={({ pressed }) => [styles.button, pressed && styles.pressed]}
>
  <Text style={styles.label}>Save</Text>
</Pressable>
```

The `pressed` style can change opacity or background color. Feedback helps the user see that their touch was received. Keep the label readable while pressed.

## 4. Make the touch target large enough

The visual icon can be small while the actual pressable area remains comfortable. Give the control enough height and width, and use `hitSlop` when appropriate to extend the tappable area into nearby empty space:

```tsx
<Pressable
  onPress={close}
  hitSlop={8}
  accessibilityRole="button"
  accessibilityLabel="Close dialog"
  style={styles.closeButton}
>
  <Text>×</Text>
</Pressable>
```

`hitSlop` should not cause controls to overlap in a confusing way. Prefer a sufficiently large layout target first.

## 5. Add accessible labels and states

Text visible on the button is often a good accessibility name. For an icon-only button, provide an `accessibilityLabel` that describes the action, such as “Open settings” or “Remove item”. Set `accessibilityRole="button"` for custom pressable buttons.

Use `disabled` when an action cannot currently be performed, and expose the state:

```tsx
<Pressable
  onPress={submit}
  disabled={!canSubmit}
  accessibilityRole="button"
  accessibilityState={{ disabled: !canSubmit }}
  style={[styles.button, !canSubmit && styles.disabled]}
>
  <Text>Submit</Text>
</Pressable>
```

Explain why an action is disabled when it may be unclear. Do not rely on a faded color alone to communicate its status.

## 6. Keep action separate from appearance

Reusable buttons can accept a callback and label as props:

```tsx
type ActionButtonProps = {
  label: string;
  onPress: () => void;
  disabled?: boolean;
};
```

This lets a parent define what happens while the button handles consistent appearance. Avoid putting app-specific navigation or network logic into a generic button component.

## 7. Avoid press mistakes

- Do not put a `Pressable` inside another `Pressable` unless nested behavior is intentional and tested.
- Do not trigger a destructive action without a clear label or confirmation when appropriate.
- Prevent repeated submissions while a request is in progress.
- Use a text label that explains the action (“Delete draft”) rather than a vague label (“OK”).
- Support keyboard and assistive interactions on web where the app targets web.
- Prefer buttons for actions and links/navigation controls for navigation semantics.

## Worked example: disabled save button

```tsx
import { Pressable, StyleSheet, Text } from "react-native";

type SaveButtonProps = { onSave: () => void; saving: boolean };

export function SaveButton({ onSave, saving }: SaveButtonProps) {
  return (
    <Pressable
      onPress={onSave}
      disabled={saving}
      accessibilityRole="button"
      accessibilityState={{ disabled: saving }}
      style={({ pressed }) => [styles.button, pressed && !saving && styles.pressed, saving && styles.disabled]}
    >
      <Text style={styles.label}>{saving ? "Saving…" : "Save"}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: { minHeight: 48, paddingHorizontal: 20, alignItems: "center", justifyContent: "center", borderRadius: 10, backgroundColor: "#1d4ed8" },
  pressed: { opacity: 0.75 },
  disabled: { backgroundColor: "#94a3b8" },
  label: { color: "white", fontSize: 16, fontWeight: "700" },
});
```

The button communicates loading in its label and does not accept another press while saving.

## Exercises with answers

### Exercise 1

When is `Pressable` a better choice than the built-in `Button`?

**Answer:** When the app needs custom layout, styling, pressed feedback, or state presentation beyond the limited platform appearance of `Button`.

### Exercise 2

What should an icon-only close control include for screen readers?

**Answer:** A clear `accessibilityLabel`, such as `Close dialog`, and the button role.

### Exercise 3

Why should a form's submit button become disabled while the request is in progress?

**Answer:** It prevents duplicate submissions and gives the user a clear busy state.

### Exercise 4

What does `hitSlop` do?

**Answer:** It expands the touch area around a pressable without necessarily changing its visual size. It should not create confusing overlap with nearby controls.

## Coding challenge: create a favorite toggle

Create a `FavoriteButton` that toggles between “Add to favorites” and “Remove from favorites”. Use `Pressable`, a callback prop, a selected state, and a visible star. Include a complete example component.

### Solution

```tsx
import { Pressable, StyleSheet, Text } from "react-native";

type FavoriteButtonProps = {
  selected: boolean;
  onToggle: () => void;
};

export function FavoriteButton({ selected, onToggle }: FavoriteButtonProps) {
  const label = selected ? "Remove from favorites" : "Add to favorites";

  return (
    <Pressable
      onPress={onToggle}
      accessibilityRole="button"
      accessibilityLabel={label}
      accessibilityState={{ selected }}
      style={({ pressed }) => [styles.button, selected && styles.selected, pressed && styles.pressed]}
    >
      <Text style={styles.star}>{selected ? "★" : "☆"}</Text>
      <Text>{label}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: { minHeight: 48, paddingHorizontal: 12, flexDirection: "row", alignItems: "center", gap: 8, borderRadius: 10, backgroundColor: "#e2e8f0" },
  selected: { backgroundColor: "#fef3c7" },
  pressed: { opacity: 0.7 },
  star: { fontSize: 22 },
});
```

The parent owns the selected state:

```tsx
const [favorite, setFavorite] = useState(false);
<FavoriteButton selected={favorite} onToggle={() => setFavorite((value) => !value)} />
```

Import `useState` from React where the parent is declared. The child reports the user's intent; the parent updates the state and sends the new value back as a prop.

## Key takeaways

- Use `Pressable` when custom visual feedback or layout is needed.
- Make touch targets comfortable and provide an accessible label for icon-only actions.
- Expose disabled, selected, and busy states semantically as well as visually.
- Keep app actions in a parent or feature layer and reusable button appearance in the component.
- Prevent duplicate actions and test with assistive technologies.

## References

- [React Native Pressable](https://reactnative.dev/docs/pressable)
