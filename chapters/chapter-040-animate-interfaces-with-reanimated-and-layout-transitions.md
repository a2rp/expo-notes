# Chapter 040 - Animate Interfaces with Reanimated and Layout Transitions

Animations can explain cause and effect: a card expands, a button responds, or a row moves into place. They should support understanding and feedback rather than distract from the task. This chapter introduces Reanimated's shared values, animated styles, and layout transitions.

## 1. Install the animation packages

For current Expo projects, install Reanimated and its worklets dependency with Expo's version-aware installer:

```sh
npx expo install react-native-reanimated react-native-worklets
```

Expo's Babel preset configures the required transform automatically in a standard Expo project. Follow the setup instructions for the versions installed in your project, especially if you use a custom Babel setup. A native dependency change may require rebuilding a development app.

## 2. Animate a value with a shared value

A shared value is mutable animation data that can update animated styles without triggering a regular React render on every frame. `withTiming` animates to a value over time; `withSpring` moves with a spring-like motion.

```tsx
import { useSharedValue, withSpring } from "react-native-reanimated";

const scale = useSharedValue(1);

function grow() {
  scale.value = withSpring(1.15);
}
```

In a component, create shared values with the hook. Read them in an animated style, not directly during render.

## 3. Connect the value to an Animated component

```tsx
import Animated, { useAnimatedStyle, useSharedValue, withSpring } from "react-native-reanimated";
import { Pressable, Text } from "react-native";

export function PopButton() {
  const scale = useSharedValue(1);
  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <Pressable onPress={() => { scale.value = withSpring(1.12); }}>
      <Animated.View style={[{ padding: 16, backgroundColor: "#bfdbfe" }, animatedStyle]}>
        <Text>Tap to pop</Text>
      </Animated.View>
    </Pressable>
  );
}
```

The press animates the component larger. To return to the starting size, update the value back to `1` after a short interaction or use a pressed animation pattern. Keep animation values scoped to the component that uses them.

## 4. Use timing and easing for deliberate movement

`withTiming` is useful for a predictable transition such as fading or moving a panel:

```tsx
import { Easing, withTiming } from "react-native-reanimated";

progress.value = withTiming(1, {
  duration: 250,
  easing: Easing.out(Easing.cubic),
});
```

Use short durations for feedback and longer durations only when the movement itself communicates information. Avoid animating every element at once.

## 5. Animate elements entering and leaving

Reanimated provides entering and exiting presets. Attach them to an `Animated.View`:

```tsx
import Animated, { FadeIn, FadeOut } from "react-native-reanimated";

{showMessage ? (
  <Animated.View entering={FadeIn.duration(180)} exiting={FadeOut.duration(140)}>
    <Text>Saved successfully.</Text>
  </Animated.View>
) : null}
```

React controls whether the element exists; the entering/exiting presets animate its appearance and removal. Keep the transition short and do not make essential content disappear before the user can read it.

## 6. Animate layout changes

When a view changes position or size because its siblings changed, a layout transition can smooth the rearrangement:

```tsx
import Animated, { LinearTransition } from "react-native-reanimated";

<Animated.View layout={LinearTransition.duration(220)}>
  <Text>Content whose layout may change</Text>
</Animated.View>
```

Layout transitions are useful for a row being removed from a list or a panel expanding. They do not replace proper list keys or state updates. Use stable keys so React knows which item moved.

## 7. Prefer transform and opacity for frequent motion

Animating `opacity` and transforms such as translate or scale is often smoother than repeatedly changing layout dimensions. Sometimes width or height animation is exactly what the design needs, but measure performance if many items animate at once.

Use animation to indicate state, not to decorate every interaction. A brief opacity change on press may be enough feedback for a simple control.

## 8. Respect reduced-motion preferences

Some users experience discomfort from large, parallax, or repeated motion. Keep movement subtle, avoid flashing, and provide a reduced-motion behavior for animations that are not essential. Where possible, respect the operating system's reduced-motion preference and preserve the same information without movement.

For example, a panel can appear immediately while still updating its state when motion should be minimized. Do not make the only cue for a state change an animation; also use text, color, or another persistent visual change.

## 9. Common animation mistakes

- Reading or changing a shared value during React render.
- Applying an animated style to a regular `View` instead of an `Animated` component.
- Animating every property even when it causes expensive layout work.
- Using long transitions for buttons and simple feedback.
- Forgetting a reduced-motion path.
- Removing list rows without stable keys and expecting layout transitions to infer identity.
- Combining examples from different Reanimated major versions.

## Worked example: animate a details panel

```tsx
import { useState } from "react";
import { Pressable, Text } from "react-native";
import Animated, { FadeIn, FadeOut, LinearTransition } from "react-native-reanimated";

export function ExpandableCard() {
  const [expanded, setExpanded] = useState(false);

  return (
    <Animated.View layout={LinearTransition.duration(200)} style={{ padding: 16, backgroundColor: "#f1f5f9", gap: 10 }}>
      <Pressable onPress={() => setExpanded((value) => !value)} accessibilityRole="button" accessibilityState={{ expanded }}>
        <Text>{expanded ? "Hide details" : "Show details"}</Text>
      </Pressable>
      {expanded ? (
        <Animated.View entering={FadeIn.duration(160)} exiting={FadeOut.duration(120)}>
          <Text>Here are the extra details for this card.</Text>
        </Animated.View>
      ) : null}
    </Animated.View>
  );
}
```

The button changes React state; Reanimated animates the layout and the child entering or leaving. On projects that enable the React Compiler, check the installed Reanimated guidance for the recommended shared-value access syntax.

## Exercises with answers

### Exercise 1

What is a shared value used for?

**Answer:** It stores animation data that can update an animated style without causing a normal React render for every animation frame.

### Exercise 2

Which kind of values should an animated style read?

**Answer:** Shared values and other animation inputs, returning a style object for an `Animated` component.

### Exercise 3

Which preset families can animate an element when it is added or removed?

**Answer:** Entering and exiting animations, such as `FadeIn` and `FadeOut`.

### Exercise 4

Why should a screen provide a reduced-motion behavior?

**Answer:** Some users are sensitive to motion. The same information and action should remain available with less or no movement.

## Coding challenge: build an animated favorite card

Create a card with a favorite button. Tapping it toggles a star between outline and filled, and scales the star briefly using Reanimated. Include the complete component.

### Solution

```tsx
import { useState } from "react";
import { Pressable, StyleSheet, Text, View } from "react-native";
import Animated, { useAnimatedStyle, useSharedValue, withSpring } from "react-native-reanimated";

export function AnimatedFavoriteCard() {
  const [favorite, setFavorite] = useState(false);
  const scale = useSharedValue(1);
  const starStyle = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }));

  function toggleFavorite() {
    setFavorite((value) => !value);
    scale.value = withSpring(1.25, {}, (finished) => {
      if (finished) scale.value = withSpring(1);
    });
  }

  return (
    <View style={styles.card}>
      <Text style={styles.title}>A quiet place to read</Text>
      <Pressable onPress={toggleFavorite} accessibilityRole="button" accessibilityState={{ selected: favorite }} accessibilityLabel={favorite ? "Remove favorite" : "Add favorite"}>
        <Animated.Text style={[styles.star, starStyle]}>{favorite ? "★" : "☆"}</Animated.Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  card: { padding: 16, borderRadius: 12, backgroundColor: "#f1f5f9", flexDirection: "row", alignItems: "center", justifyContent: "space-between" },
  title: { flex: 1, fontSize: 17 },
  star: { fontSize: 28, color: "#b45309" },
});
```

The completion callback returns the scale to `1` after the spring finishes. If your installed Reanimated version or compiler configuration uses a different callback syntax, follow the types bundled with that version. You can also use a timing animation or a non-animated state change for a reduced-motion mode.

## Key takeaways

- Use shared values and animated styles for frame-by-frame changes.
- Use entering, exiting, and layout transitions for components that appear or move.
- Prefer subtle, purposeful motion and test performance on target devices.
- Respect reduced-motion preferences and keep state changes understandable without animation.
- Follow the Reanimated version installed for the Expo SDK and rebuild native apps when setup changes require it.

## References

- [Reanimated getting started](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/getting-started/)
