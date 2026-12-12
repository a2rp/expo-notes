# Chapter 039 - Add Gestures and Touch Interactions

Touch interactions include taps, long presses, swipes, drags, and pinches. A good app uses gestures to make common actions feel natural while keeping every action discoverable and accessible. A gesture should enhance the interface, not become the only way to use it.

## 1. Use Pressable for simple touch actions

For a button-like tap, use `Pressable` from React Native. It supports press and long-press callbacks, pressed state, disabled behavior, and accessibility props:

```tsx
<Pressable
  onPress={openDetails}
  onLongPress={showActions}
  accessibilityRole="button"
  accessibilityLabel="Open book details"
>
  <Text>Book title</Text>
</Pressable>
```

Do not replace ordinary buttons with custom gesture recognition. `Pressable` is usually simpler for a tap, while specialized gesture libraries help with multi-touch gestures or interactions that need coordination with scrolling and animation.

## 2. Recognize common gestures

- **Tap:** select, open, or activate a control.
- **Long press:** reveal optional actions for an item.
- **Pan/drag:** move an object or reveal a panel.
- **Swipe:** move between content or reveal a row action.
- **Pinch:** zoom an image or map.
- **Rotation:** rotate a supported object.

Always provide another way to perform a meaningful action. For example, a swipe-to-delete row should also have a visible menu or button so users who cannot perform the gesture can still delete the item.

## 3. When to use a gesture library

For complex gestures, Expo projects can use `react-native-gesture-handler`:

```sh
npx expo install react-native-gesture-handler
```

The package uses native gesture handling and provides recognizers for interactions such as tap, pan, pinch, and rotation. Its APIs evolve, so use the API supported by the version installed for your Expo SDK. For a basic tap or long press, the React Native `Pressable` API remains a good starting point.

## 4. Add the gesture root when required

Gesture Handler uses a root view to coordinate native recognizers. If your project setup does not already provide it, wrap the app once near the root:

```tsx
import { GestureHandlerRootView } from "react-native-gesture-handler";

export default function App() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <MainNavigation />
    </GestureHandlerRootView>
  );
}
```

Do not wrap every button separately. A single root is usually sufficient. Check the existing template and router setup before adding another wrapper.

## 5. A gesture detector pattern

In the current hook-style API, define a gesture and attach it to a view with `GestureDetector`:

```tsx
import { useState } from "react";
import { StyleSheet, Text, View } from "react-native";
import { GestureDetector, useTapGesture } from "react-native-gesture-handler";

export function TapCounter() {
  const [count, setCount] = useState(0);
  const tap = useTapGesture({
    onActivate: () => setCount((value) => value + 1),
  });

  return (
    <GestureDetector gesture={tap}>
      <View accessible accessibilityRole="button" style={styles.box}>
        <Text>Tap count: {count}</Text>
      </View>
    </GestureDetector>
  );
}

const styles = StyleSheet.create({
  box: { minHeight: 120, alignItems: "center", justifyContent: "center", backgroundColor: "#dbeafe" },
});
```

Use the API that matches your installed major version. Some versions expose hook-based gestures; others may use a builder-style API. Do not mix examples from different major versions.

## 6. Design gesture feedback

Users should be able to tell that the gesture was recognized. A drag can move with the finger; a swipe can reveal an action; a long press can show a menu. Provide a visible result and, when useful, haptic or visual feedback.

Avoid making the gesture start too easily. For example, horizontal swipe actions inside a vertical list need a threshold so normal scrolling does not unexpectedly delete a row.

## 7. Coordinate gestures with scrolling

Gestures can compete for the same touch. A horizontal swipe inside a vertical `FlatList` must coexist with vertical scroll. Test fast diagonal movements and cancellation. Gesture libraries provide relationships and configuration for complex coordination, but start with standard list and press components whenever possible.

Never assume a gesture that feels obvious to its designer is obvious to every user. Add hints for less common gestures and provide visible alternatives.

## 8. Accessibility and platform differences

Screen readers, switch access, keyboards, and alternate input devices may not perform a swipe or pinch. Provide accessible controls for the same important action. On web, test keyboard activation and pointer behavior. On mobile, test both major platforms because native gesture recognition and scroll interaction can differ.

For example, pair a swipe-to-archive feature with a menu button labeled “Archive”. The swipe is a shortcut; the button is a discoverable alternative.

## 9. Common gesture mistakes

- Using a swipe as the only route to an important action.
- Adding a gesture detector for a simple button tap.
- Forgetting the root view needed by the gesture library.
- Nesting recognizers without considering which one should win.
- Deleting an item immediately on a casual swipe without an undo or confirmation strategy.
- Failing to provide feedback that a gesture succeeded.
- Copying code from a different major version of the installed gesture package.

## Exercises with answers

### Exercise 1

Which should you try first for a simple button tap: `Pressable` or a pan gesture recognizer?

**Answer:** Use `Pressable`. A pan recognizer is intended for movement gestures and adds unnecessary complexity for a basic tap.

### Exercise 2

Why should a swipe-to-delete action also have a visible alternative?

**Answer:** Some users cannot discover or perform a swipe gesture. A visible button or menu makes the action accessible and easier to find.

### Exercise 3

What is the purpose of `GestureHandlerRootView`?

**Answer:** It provides the root context used by Gesture Handler to coordinate native gesture recognition, when the project setup does not already include it.

### Exercise 4

What should you check when a horizontal row swipe interferes with vertical scrolling?

**Answer:** Check gesture activation thresholds and recognizer coordination, then test diagonal and fast movements on real platforms.

## Coding challenge: add an accessible long-press action

Create a row that opens an item on tap and reveals an “More actions” message on long press. Include an accessible button role and label. The action must also be available from a visible control, so the user does not have to long-press.

### Solution

```tsx
import { useState } from "react";
import { Pressable, StyleSheet, Text, View } from "react-native";

type ItemRowProps = { title: string; onOpen: () => void; onMore: () => void };

export function ItemRow({ title, onOpen, onMore }: ItemRowProps) {
  const [hintVisible, setHintVisible] = useState(false);

  return (
    <View style={styles.row}>
      <Pressable
        onPress={onOpen}
        onLongPress={() => {
          setHintVisible(true);
          onMore();
        }}
        accessibilityRole="button"
        accessibilityLabel={`Open ${title}; long press for more actions`}
        style={styles.titleArea}
      >
        <Text>{title}</Text>
      </Pressable>
      <Pressable onPress={onMore} accessibilityRole="button" accessibilityLabel={`More actions for ${title}`} style={styles.moreButton}>
        <Text>More</Text>
      </Pressable>
      {hintVisible ? <Text accessibilityRole="alert">More actions opened.</Text> : null}
    </View>
  );
}

const styles = StyleSheet.create({
  row: { minHeight: 56, flexDirection: "row", alignItems: "center", gap: 12, padding: 8 },
  titleArea: { flex: 1, minHeight: 44, justifyContent: "center" },
  moreButton: { minHeight: 44, justifyContent: "center", paddingHorizontal: 12 },
});
```

The visible “More” button offers the same action as the long press. In a full app, `onMore` could open a menu or modal; dismiss the hint when appropriate so it does not remain stale.

## Key takeaways

- Use standard press components for ordinary taps and a gesture library for complex touch recognition.
- Provide visible alternatives to important gestures.
- Coordinate competing gestures with scrolling and test real device behavior.
- Add the gesture root once when the project requires it.
- Use the API version installed in the project and provide accessible feedback.

## References

- [React Native Gesture Handler](https://docs.swmansion.com/react-native-gesture-handler/docs/)
