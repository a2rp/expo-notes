# Chapter 042 - Understand Accessibility Labels and Screen Reader Support

Accessibility helps people use an app with different abilities, devices, and input methods. A screen may look clear but still be difficult to use with a screen reader, keyboard, switch device, large text, or reduced motion. Build accessible behavior into components as you create them.

## 1. Accessibility is more than a label

An accessible control needs a useful name, a correct role, its current state, and a meaningful response to input. It should also be large enough to reach, readable in different themes, and understandable without relying on color or sound alone.

For a custom button, start with:

```tsx
<Pressable accessibilityRole="button" accessibilityLabel="Save changes" onPress={save}>
  <Text>Save</Text>
</Pressable>
```

The visible text already gives a useful name, so the explicit label is optional here. It becomes important when the visible control contains only an icon.

## 2. Use roles to describe what a control is

Roles help assistive technology explain how an element works:

```tsx
<Pressable accessibilityRole="button" onPress={openMenu}>
  <Text>Open menu</Text>
</Pressable>
```

For a heading, a text element can use a header role. For an input, the label should explain what value is expected. Choose the role that matches the interaction rather than the visual shape alone.

## 3. Describe icon-only controls

An icon without text does not explain its action by itself:

```tsx
<Pressable
  onPress={close}
  accessibilityRole="button"
  accessibilityLabel="Close dialog"
  style={styles.closeButton}
>
  <Text accessible={false}>×</Text>
</Pressable>
```

Say what the action does, not just what the icon looks like. For example, “Remove item” is more useful than “Trash can”.

## 4. Expose control state

If a button represents a selected or disabled state, expose that state:

```tsx
<Pressable
  accessibilityRole="checkbox"
  accessibilityState={{ checked: completed, disabled }}
  disabled={disabled}
  onPress={toggle}
>
  <Text>{completed ? "Done" : "Not done"}</Text>
</Pressable>
```

State should match the visible interface. Do not display a checkmark while telling a screen reader the option is unchecked.

## 5. Label form fields clearly

Keep a visible label next to every input and ensure the accessible name describes the value:

```tsx
<View>
  <Text>Email address</Text>
  <TextInput
    accessibilityLabel="Email address"
    keyboardType="email-address"
    value={email}
    onChangeText={setEmail}
  />
</View>
```

Use `accessibilityHint` only when a short extra explanation is helpful. Avoid repeating the same information in the label, hint, and visible text, because screen reader users may hear it multiple times.

## 6. Make touch targets and visual states clear

Small controls can be difficult to tap. Give important controls enough height and spacing, and use `hitSlop` only as a supplement. Keep text contrast readable and make focus, selected, error, and disabled states visible. Do not use color as the only signal; pair it with a label, icon, shape, or state announcement.

## 7. Avoid redundant announcements

Screen readers already announce many native components. Avoid making decorative children separately accessible when their parent already gives the complete meaning. If a row is one action, make the row a button and avoid exposing five decorative pieces as separate stops.

```tsx
<Pressable accessibilityRole="button" accessibilityLabel="Open order 482, total 24 dollars">
  <Text accessible={false}>Order 482</Text>
  <Text accessible={false}>$24.00</Text>
</Pressable>
```

Do not hide meaningful content. Group only the elements that form one logical control.

## 8. Announce dynamic changes carefully

When content changes, users who are not looking at the screen may need a notification. A success message can be exposed as an alert, but rapidly announcing every keystroke or list update becomes disruptive. Use announcements sparingly and test how they behave with the target platform's screen reader.

```tsx
{saved ? <Text accessibilityRole="alert">Changes saved.</Text> : null}
```

Some live-region behaviors are platform-specific. Prefer a stable status area and use platform-supported announcements when necessary.

## 9. Respect text scaling and motion preferences

Do not force tiny fixed text sizes or clip labels when a user increases font size. Let content grow and scroll. Keep animations subtle and avoid flashing. When motion is not essential, provide a simpler reduced-motion behavior.

Test the layout with long names, translated strings, and larger text settings. Responsive layout and accessibility overlap: both require content to adapt instead of being cut off.

## 10. Test with assistive technology

At minimum, practice the main user flow using the built-in screen reader on the target devices. Check that:

1. Focus moves in a logical order.
2. Each control has a meaningful name and role.
3. State changes are announced correctly.
4. Buttons and fields are easy to activate.
5. Modals trap or manage focus appropriately and offer a way out.
6. The app remains usable with larger text and without color cues.

Automated checks can find some issues, but they do not replace testing with assistive technologies and people who use them.

## Common mistakes

- Giving every view the same generic label such as “button”.
- Describing an icon instead of its action.
- Making an interactive view look selected but not exposing its selected state.
- Hiding labels in placeholders that disappear while typing.
- Announcing every small change and overwhelming the screen reader.
- Disabling font scaling or clipping expanded text.
- Making a swipe, drag, or color change the only way to perform an action.

## Exercises with answers

### Exercise 1

What is a useful accessibility label for a magnifying-glass icon that opens search?

**Answer:** “Open search” or “Search”, depending on the surrounding context.

### Exercise 2

Why should selected state be exposed through `accessibilityState`?

**Answer:** It lets assistive technology communicate the current state, not only the control's name.

### Exercise 3

Should an app announce every character as a user types into a field?

**Answer:** No. The text input already exposes typed content. Repeated extra announcements are disruptive; announce meaningful validation or completion changes at appropriate times.

### Exercise 4

Name two ways to communicate an error other than red color.

**Answer:** Show a clear text message and optionally an error icon or an accessible alert announcement.

## Coding challenge: accessible task checkbox

Create a task row with a title and a toggle control. The control should expose the checked state, have a clear label, and update from the parent. Include the full solution.

### Solution

```tsx
import { Pressable, StyleSheet, Text, View } from "react-native";

type AccessibleTaskProps = {
  title: string;
  checked: boolean;
  onToggle: () => void;
};

export function AccessibleTask({ title, checked, onToggle }: AccessibleTaskProps) {
  return (
    <View style={styles.row}>
      <Text style={styles.title}>{title}</Text>
      <Pressable
        onPress={onToggle}
        accessibilityRole="checkbox"
        accessibilityLabel={title}
        accessibilityState={{ checked }}
        style={styles.control}
      >
        <Text accessible={false}>{checked ? "✓" : ""}</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  row: { minHeight: 56, flexDirection: "row", alignItems: "center", gap: 12 },
  title: { flex: 1, fontSize: 16 },
  control: { width: 48, height: 48, borderWidth: 1, borderColor: "#475569", borderRadius: 8, alignItems: "center", justifyContent: "center" },
});
```

Example parent:

```tsx
<AccessibleTask title="Review chapter" checked={done} onToggle={() => setDone((value) => !value)} />
```

The control's visible task title and checked state give it a meaningful accessible name and state. In a complete list, each task needs its own state and stable ID.

## Key takeaways

- Give controls useful names, roles, and states.
- Make icon actions understandable without seeing the icon.
- Keep touch targets, text scaling, contrast, and focus order usable.
- Announce meaningful updates without overwhelming assistive technology.
- Test key flows with screen readers and other input methods on target platforms.

## References

- [React Native accessibility](https://reactnative.dev/docs/accessibility)
