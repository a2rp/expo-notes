# Chapter 038 - Use Modals, Dialogs, Alerts, and Bottom Sheets

Dialogs interrupt the current screen to ask a question or show an important choice. A modal can present a custom form or panel, an alert can show a short system-style message, and a bottom sheet can reveal contextual content from the bottom of the screen. Choose the least disruptive pattern that solves the task.

## 1. Use an alert for a short native message

React Native's `Alert` displays a platform dialog:

```tsx
import { Alert, Button } from "react-native";

export function AlertExample() {
  return (
    <Button
      title="Show message"
      onPress={() => Alert.alert("Saved", "Your changes are ready.")}
    />
  );
}
```

Alerts are useful for a short confirmation or message. They have platform-specific appearance and limited customization. Do not use an alert for every validation problem; inline field errors are easier to understand in context.

## 2. Ask before a destructive action

An alert can provide a cancel choice and a destructive action:

```tsx
Alert.alert("Delete draft?", "This action cannot be undone.", [
  { text: "Cancel", style: "cancel" },
  { text: "Delete", style: "destructive", onPress: deleteDraft },
]);
```

Describe the consequence clearly. The destructive action should run only after the user chooses it. Some alert button features vary by platform, so test on each platform you support.

## 3. Create a custom modal

Use React Native's `Modal` when you need custom content or layout:

```tsx
import { Modal, Pressable, Text, View } from "react-native";

<Modal visible={visible} transparent animationType="fade" onRequestClose={closeModal}>
  <View style={styles.overlay}>
    <View style={styles.dialog}>
      <Text>Choose an option</Text>
      <Pressable onPress={closeModal} accessibilityRole="button">
        <Text>Close</Text>
      </Pressable>
    </View>
  </View>
</Modal>
```

`visible` controls whether the modal is shown. On Android, `onRequestClose` handles the system back action while the modal is open. Always provide a clear way to close or finish the dialog.

## 4. Manage modal state

The screen that opens the modal can own its visibility state:

```tsx
const [visible, setVisible] = useState(false);

<Pressable onPress={() => setVisible(true)}>
  <Text>Open details</Text>
</Pressable>
<DetailsModal visible={visible} onClose={() => setVisible(false)} />
```

Keep modal content in a separate component when it has its own form, behavior, or styling. Close the modal after a successful action if that matches the user's workflow.

## 5. Make modal content accessible

A modal should have a meaningful title, accessible controls, and a predictable focus experience. Screen readers should be able to understand that the dialog is active and reach its actions. Avoid putting important information only in the dimmed background. On web, confirm that keyboard focus cannot wander behind the modal and returns sensibly when it closes.

When a modal opens, focus behavior may differ across platforms. Test with screen readers and keyboard navigation if the app supports web or external keyboards.

## 6. Dismiss on backdrop taps carefully

Some custom modals close when the user taps outside the dialog. This can be convenient, but it may accidentally discard unsaved input. If backdrop dismissal is supported, keep the dialog itself interactive and do not let its taps bubble into the backdrop action.

For important or destructive forms, require an explicit Cancel or Save action instead of silently closing on an outside tap.

## 7. When a bottom sheet fits

A bottom sheet is useful for short contextual choices, filters, or actions that should remain visually connected to the current screen. It should not hide critical content or turn into an unstructured second page. A polished sheet may need gesture handling, safe-area support, keyboard management, and accessibility behavior, so teams often use a well-maintained library or platform-native navigation primitive.

For a tiny list of choices, a simple modal may be clearer than adding a complex sheet implementation.

## 8. Avoid common dialog mistakes

- Showing an alert for routine status updates that could appear inline.
- Using vague buttons such as “Yes” and “No” without saying what they do.
- Forgetting Android's `onRequestClose` behavior for a visible modal.
- Closing a form on backdrop taps and losing user input unexpectedly.
- Allowing two dialogs to open on top of one another.
- Hiding controls behind system insets or the keyboard.
- Failing to restore a useful screen state after the dialog closes.

## Worked example: reusable confirmation modal

```tsx
import { Modal, Pressable, StyleSheet, Text, View } from "react-native";

type ConfirmModalProps = {
  visible: boolean;
  title: string;
  message: string;
  onCancel: () => void;
  onConfirm: () => void;
};

export function ConfirmModal({ visible, title, message, onCancel, onConfirm }: ConfirmModalProps) {
  return (
    <Modal visible={visible} transparent animationType="fade" onRequestClose={onCancel}>
      <View style={styles.overlay}>
        <View style={styles.dialog} accessibilityViewIsModal>
          <Text style={styles.title}>{title}</Text>
          <Text>{message}</Text>
          <View style={styles.actions}>
            <Pressable onPress={onCancel} accessibilityRole="button" style={styles.action}>
              <Text>Cancel</Text>
            </Pressable>
            <Pressable onPress={onConfirm} accessibilityRole="button" style={[styles.action, styles.danger]}>
              <Text style={styles.dangerText}>Delete</Text>
            </Pressable>
          </View>
        </View>
      </View>
    </Modal>
  );
}

const styles = StyleSheet.create({
  overlay: { flex: 1, justifyContent: "center", padding: 24, backgroundColor: "rgba(0,0,0,0.45)" },
  dialog: { padding: 20, borderRadius: 14, backgroundColor: "white", gap: 14 },
  title: { fontSize: 20, fontWeight: "700" },
  actions: { flexDirection: "row", justifyContent: "flex-end", gap: 12, marginTop: 8 },
  action: { minHeight: 44, justifyContent: "center", paddingHorizontal: 14 },
  danger: { backgroundColor: "#fee2e2", borderRadius: 8 },
  dangerText: { color: "#991b1b", fontWeight: "700" },
});
```

The parent should call `onConfirm` to perform the action and then close the modal when appropriate. The example uses a static “Delete” label because it represents a delete confirmation; a reusable generic dialog could accept a `confirmLabel` prop.

## Exercises with answers

### Exercise 1

When is a native `Alert` a good choice?

**Answer:** For a short platform-style message or confirmation that does not need a custom layout.

### Exercise 2

What should a modal do when Android's system back action is used?

**Answer:** Handle it with `onRequestClose`, usually by dismissing the modal or asking the user to confirm leaving if input would be lost.

### Exercise 3

Why might a form modal not close when the backdrop is tapped?

**Answer:** The user may have unsaved input, and an accidental tap could discard it. An explicit Cancel or Save button is safer.

### Exercise 4

When might a bottom sheet be more appropriate than a full-screen route?

**Answer:** For short, contextual choices or filters that relate to the current screen and do not require a separate page.

## Coding challenge: confirm clearing a reading list

Build a component with a “Clear list” button. Tapping it opens a modal asking “Clear all saved books?” with Cancel and Clear buttons. Cancel closes the modal; Clear calls a callback and closes it. Include the solution.

### Solution

```tsx
import { useState } from "react";
import { Modal, Pressable, StyleSheet, Text, View } from "react-native";

type ClearListProps = { onClear: () => void };

export function ClearReadingList({ onClear }: ClearListProps) {
  const [visible, setVisible] = useState(false);

  function confirmClear() {
    onClear();
    setVisible(false);
  }

  return (
    <>
      <Pressable onPress={() => setVisible(true)} accessibilityRole="button" style={styles.openButton}>
        <Text style={styles.openText}>Clear list</Text>
      </Pressable>

      <Modal visible={visible} transparent animationType="fade" onRequestClose={() => setVisible(false)}>
        <View style={styles.overlay}>
          <View style={styles.dialog} accessibilityViewIsModal>
            <Text style={styles.title}>Clear all saved books?</Text>
            <Text>This removes every book from your reading list.</Text>
            <View style={styles.actions}>
              <Pressable onPress={() => setVisible(false)} accessibilityRole="button" style={styles.action}>
                <Text>Cancel</Text>
              </Pressable>
              <Pressable onPress={confirmClear} accessibilityRole="button" style={[styles.action, styles.clear]}>
                <Text style={styles.clearText}>Clear</Text>
              </Pressable>
            </View>
          </View>
        </View>
      </Modal>
    </>
  );
}

const styles = StyleSheet.create({
  openButton: { minHeight: 48, justifyContent: "center", paddingHorizontal: 16 },
  openText: { color: "#b42318", fontWeight: "700" },
  overlay: { flex: 1, justifyContent: "center", padding: 24, backgroundColor: "rgba(0,0,0,0.45)" },
  dialog: { padding: 20, borderRadius: 14, backgroundColor: "white", gap: 14 },
  title: { fontSize: 20, fontWeight: "700" },
  actions: { flexDirection: "row", justifyContent: "flex-end", gap: 12 },
  action: { minHeight: 44, justifyContent: "center", paddingHorizontal: 14 },
  clear: { backgroundColor: "#fee2e2", borderRadius: 8 },
  clearText: { color: "#991b1b", fontWeight: "700" },
});
```

Example parent:

```tsx
<ClearReadingList onClear={() => setBooks([])} />
```

## Key takeaways

- Use alerts for short native messages and modals for custom focused tasks.
- Make the consequence and button actions explicit.
- Handle Android back behavior and keep a safe way to dismiss.
- Protect unsaved input from accidental dismissal.
- Choose a bottom sheet only when contextual, partial-screen presentation helps.

## References

- [React Native Modal](https://reactnative.dev/docs/modal)
