# Chapter 050 - Build Modal Routes and Nested Layouts

A modal route is a screen presented above the current navigation flow. It is useful for a focused task such as creating an item or editing a small setting. A nested layout configures a group of routes that share a navigator or screen behavior. Use these patterns when they make the user's journey clearer.

## 1. Component modal versus route modal

These are two different tools:

- React Native's `Modal` component is a temporary overlay owned by the current screen, often for a confirmation or small self-contained interaction.
- Expo Router's modal route is a normal navigable route presented with a modal style. It can have a URL, its own layout, and multiple steps.

Use a route modal for a larger flow that belongs in navigation history. Use the component modal for a short interaction that does not need its own route.

## 2. Create a modal route

Create a screen file such as `app/create-note.tsx` and configure its presentation in the root stack:

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Notes" }} />
      <Stack.Screen
        name="create-note"
        options={{ presentation: "modal", title: "New note" }}
      />
    </Stack>
  );
}
```

The route is still a regular file-based screen. The `presentation` option controls how the stack shows it. Platform appearance and gestures can differ, so test on each target.

## 3. Navigate to and close the modal route

Use a `Link` to open it:

```tsx
<Link href="/create-note">Create note</Link>
```

Or navigate after an action:

```tsx
router.push("/create-note");
```

The stack may provide a close or back control. A custom Cancel action can call `router.back()` when the modal was opened from an existing screen. If the route can be opened directly, plan a safe fallback rather than assuming a previous screen exists.

## 4. Create the modal screen

```tsx
import { useRouter } from "expo-router";
import { Pressable, Text, View } from "react-native";

export default function CreateNoteScreen() {
  const router = useRouter();

  return (
    <View style={{ flex: 1, padding: 20, gap: 16 }}>
      <Text style={{ fontSize: 24, fontWeight: "700" }}>New note</Text>
      {/* Form fields go here. */}
      <Pressable onPress={() => router.back()} accessibilityRole="button">
        <Text>Cancel</Text>
      </Pressable>
    </View>
  );
}
```

For a real create form, save the note before closing and show validation or network errors in the modal. Cancel should not accidentally save incomplete data.

## 5. Nested layouts

A folder can define a layout shared by its routes:

```text
app/
  account/
    _layout.tsx
    index.tsx
    profile.tsx
    security.tsx
```

The folder layout can present those pages in their own stack:

```tsx
import { Stack } from "expo-router";

export default function AccountLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Account" }} />
      <Stack.Screen name="profile" options={{ title: "Profile" }} />
      <Stack.Screen name="security" options={{ title: "Security" }} />
    </Stack>
  );
}
```

Routes inside the account folder share this layout. A nested navigator has its own history and options, so add one when it represents a meaningful subflow, not simply because a folder exists.

## 6. A multi-step flow inside a modal

If a modal needs several steps, give those routes a nested layout:

```text
app/
  compose/
    _layout.tsx
    details.tsx
    review.tsx
```

The nested stack can navigate from `details` to `review` while the entire compose flow remains presented modally. Decide whether leaving the flow should discard, save, or confirm unsaved changes.

## 7. Deep links and modal anchors

A modal route may be opened from inside the app or directly from a link. A direct entry might not have the original screen beneath it. Test both entry paths and configure an appropriate anchor or fallback when the modal should appear above a particular base route. Do not rely on a modal having the same background context in every launch path.

On web, a modal presentation may behave like a normal stack route depending on the router version and setup. If a true overlay is important on web, build and test a web-specific overlay route intentionally.

## 8. Modal route versus bottom sheet

A full modal route is useful for focused work or a multi-step form. A form sheet or bottom sheet is useful for a shorter contextual action that should occupy part of the screen. Presentation options and support differ by platform. Avoid depending on a platform-specific detent or gesture without checking the installed router and navigator.

## 9. Common mistakes

- Using a full route for a one-line alert.
- Using a component modal for a long multi-page task with no route history.
- Forgetting to configure the route's modal presentation.
- Adding nested navigators with no clear flow boundary.
- Assuming the modal always has a parent screen beneath it.
- Losing form data on accidental dismissal without warning.
- Expecting identical modal appearance across Android, iOS, and web.

## Exercises with answers

### Exercise 1

Which is usually a better fit for a “Delete this item?” confirmation: a component modal or a multi-step route modal?

**Answer:** A component modal or short native alert is usually enough because the confirmation is a brief interaction on the current screen.

### Exercise 2

Which is a better fit for a three-step account setup flow: a route modal or a small component modal?

**Answer:** A route modal with a nested stack can be a better fit because each step is part of a navigable flow.

### Exercise 3

Why should a modal route test direct-link entry?

**Answer:** It may open without the screen that normally sits beneath it, so back and dismissal behavior can differ.

### Exercise 4

What is the purpose of a nested `_layout.tsx`?

**Answer:** It configures shared navigation behavior for routes inside that folder, such as a sub-stack or common screen options.

## Coding challenge: build a create-item modal route

Create a root stack with a home route and a `new-item` route presented as a modal. The home route should link to it. The modal should show a title and a Cancel button that returns to the previous route. Include the solved structure and key files.

### Solution

File structure:

```text
app/
  _layout.tsx
  index.tsx
  new-item.tsx
```

`app/_layout.tsx`:

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Items" }} />
      <Stack.Screen name="new-item" options={{ presentation: "modal", title: "New item" }} />
    </Stack>
  );
}
```

`app/index.tsx`:

```tsx
import { Link } from "expo-router";
import { Text, View } from "react-native";

export default function HomeScreen() {
  return (
    <View style={{ padding: 16 }}>
      <Text>My items</Text>
      <Link href="/new-item">Create an item</Link>
    </View>
  );
}
```

`app/new-item.tsx`:

```tsx
import { useRouter } from "expo-router";
import { Pressable, Text, View } from "react-native";

export default function NewItemScreen() {
  const router = useRouter();

  return (
    <View style={{ flex: 1, padding: 20, gap: 16 }}>
      <Text style={{ fontSize: 24, fontWeight: "700" }}>Create an item</Text>
      <Text>Enter the item details here.</Text>
      <Pressable onPress={() => router.back()} accessibilityRole="button">
        <Text>Cancel</Text>
      </Pressable>
    </View>
  );
}
```

Add fields and save behavior before using this as a real form. If users can open `/new-item` directly, decide what Cancel should do when there is no previous screen.

## Key takeaways

- A route modal is part of navigation; a component modal is a temporary overlay owned by a screen.
- Configure modal route presentation in the stack layout.
- Use nested layouts for a real subflow with shared navigation behavior.
- Test direct entry, dismissal, unsaved data, and platform differences.
- Keep short confirmations simple and modal content focused.

## References

- [Expo Router modal routes](https://docs.expo.dev/router/advanced/modals/)
