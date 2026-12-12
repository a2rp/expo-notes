# Chapter 092 - Check Accessibility and Inclusive Interaction

Accessibility helps people use an app with different abilities, devices, and preferences. It also improves clarity for everyone. Add accessible semantics while building components, then test the actual app with screen readers and other assistive settings.

## 1. Label interactive controls

```tsx
<Pressable
  accessibilityRole="button"
  accessibilityLabel="Add item"
  accessibilityHint="Adds a new item to your list"
  onPress={addItem}
>
  <PlusIcon />
</Pressable>
```

An icon-only control needs a text label for assistive technology. A hint is optional and should explain the result, not repeat the label.

## 2. Use the right roles and states

Describe whether a control is a button, link, checkbox, switch, or header. Expose selected, disabled, expanded, checked, and busy states where the platform supports them. Keep the accessible state synchronized with what is visible.

```tsx
<Pressable
  accessibilityRole="checkbox"
  accessibilityState={{ checked: selected }}
  onPress={() => setSelected((value) => !value)}
>
  <Text>{selected ? 'Selected' : 'Not selected'}</Text>
</Pressable>
```

Use native controls when possible; they already provide expected behavior.

## 3. Support screen readers

- Give images useful labels when they convey information; hide decorative images.
- Group related content so it is announced in a logical order.
- Announce important state changes such as “Saved” or “Upload failed”.
- Avoid changing focus unexpectedly when new content appears.
- Ensure modal dialogs manage focus and can be dismissed accessibly.

## 4. Visual readability

Use sufficient text/background contrast, readable font sizes, and spacing. Do not communicate status only with color; add an icon or text. Support larger text without clipping important controls. Consider dark mode and reduced motion.

## 5. Touch targets and gestures

Make controls large enough and separated to avoid accidental taps. Provide an alternative to complex gestures; a drag-only action should also have a button or menu option. Do not require precise motion when a simple control can work.

## 6. Keyboard and focus behavior

For forms, label fields, use appropriate keyboard types, and provide a logical next/submit action. Ensure content scrolls above the keyboard. In web or hardware-keyboard contexts, confirm controls are reachable and focus remains visible.

## 7. Test with accessibility tools

Test on iOS VoiceOver and Android TalkBack when supported. Enable large text, high contrast, reduced motion, and keyboard navigation. Automated checks can catch missing labels, but only manual use reveals confusing announcements and interaction order.

## Exercises with answers

### Exercise 1

**Question:** What should an unlabeled icon-only button include?

**Answer:** A clear `accessibilityLabel` and the correct role/state, for example “Close dialog” with button role.

### Exercise 2

**Question:** Why should error state not be represented only by red color?

**Answer:** People with color-vision differences or screen readers may not perceive the color. Add text or another accessible signal.

### Exercise 3

**Question:** What is an accessible alternative to a drag-only reorder gesture?

**Answer:** Provide buttons or a menu action to move an item up or down.

### Exercise 4

**Question:** Are automated accessibility checks enough?

**Answer:** No. Test with screen readers and user settings to assess order, labels, and interaction quality.

## Coding challenge: accessible toggle

**Task:** Create a switch with a label and expose its checked state.

**Solved answer:**

```tsx
function AlertsToggle() {
  const [enabled, setEnabled] = useState(false);
  return (
    <Pressable
      accessibilityRole="switch"
      accessibilityLabel="Task alerts"
      accessibilityState={{ checked: enabled }}
      onPress={() => setEnabled((value) => !value)}
    >
      <Text>Task alerts: {enabled ? 'On' : 'Off'}</Text>
    </Pressable>
  );
}
```

Verify that the screen reader announces the switch name and state, and that the control has an adequate touch target and visible state.

## Key takeaways

- Add roles, names, and states to interactive controls.
- Make text, color, focus, gestures, and touch targets usable by more people.
- Announce important feedback and preserve logical reading order.
- Test with assistive technologies; automated checks alone are insufficient.

## References

- [React Native accessibility](https://reactnative.dev/docs/accessibility)
