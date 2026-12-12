# Chapter 047 - Build Drawer Navigation

A navigation drawer is a side panel containing destinations or actions. It can be useful when an app has several secondary sections, especially on tablets. On a phone, a drawer is often hidden until opened, so do not place the only route to a critical action there.

## 1. Decide whether a drawer is right

Use a drawer when:

- The app has several sections that do not all fit comfortably in a tab bar.
- The destinations are related and benefit from a shared menu.
- A tablet layout can keep the drawer visible or easy to reach.

Use tabs for a small number of frequent peer destinations. Use a stack for drill-down flows. A drawer is not automatically better just because the app has many screens; group related destinations and keep the most important ones easy to discover.

## 2. Install the required packages

For current Expo Router drawer setups, install the native animation and gesture packages with Expo's compatible installer:

```sh
npx expo install react-native-reanimated react-native-worklets react-native-gesture-handler
```

Drawer packaging and peer dependencies can vary by Expo Router and SDK version. Check the installed project's requirements before adding another navigator package. Native changes may require a new development build.

## 3. Create a drawer layout

Place a `_layout.tsx` in the folder whose routes should appear in the drawer. For example, `app/(drawer)/_layout.tsx`:

```tsx
import { Drawer } from "expo-router/drawer";

export default function DrawerLayout() {
  return (
    <Drawer>
      <Drawer.Screen name="index" options={{ drawerLabel: "Home", title: "Home" }} />
      <Drawer.Screen name="projects" options={{ drawerLabel: "Projects", title: "Projects" }} />
      <Drawer.Screen name="help" options={{ drawerLabel: "Help", title: "Help" }} />
    </Drawer>
  );
}
```

Each screen name must match a route file in the same group. For this example, create `index.tsx`, `projects.tsx`, and `help.tsx` alongside the layout.

## 4. Use a route group for the drawer section

An example structure:

```text
app/
  _layout.tsx
  (drawer)/
    _layout.tsx
    index.tsx
    projects.tsx
    help.tsx
  projects/
    [projectId].tsx
```

The parentheses group routes without adding `drawer` to the path. A root stack can present the drawer group and project detail routes. Decide whether details belong inside the drawer navigator or above it based on how users should return.

## 5. Labels and titles

`drawerLabel` controls the menu's displayed name; `title` can control the screen header. Use labels that describe destinations rather than implementation details. For example, “Saved items” is clearer than “StorageView”.

If a destination has a custom icon, keep a useful text label and accessible name. Do not make an icon the only clue about where it goes.

## 6. Opening and closing the drawer

The navigator typically provides a header button and supports a swipe gesture. Keep the header button available because gestures are not obvious to every user and may conflict with system back gestures. Use the navigator's supported options or drawer actions for custom open/close buttons rather than manually moving the panel with styles.

If a layout hides the navigator header, provide another visible menu button and connect it to the appropriate router navigation API for the installed version.

## 7. Drawer behavior on different screen sizes

On a narrow phone, a drawer is usually temporary and covers part of the screen. On a wider display, a persistent navigation rail or side panel may be more useful. Test the drawer's width, labels, safe area, and back gesture on each target platform.

Do not assume a swipe from the screen edge is always available; operating systems also use edge gestures. Provide an explicit control for opening the menu.

## 8. Keep the menu focused

Group related destinations and avoid placing every feature action in the main menu. A drawer should answer “where can I go?” more than “what can I do to this particular item?” Item actions belong near the item or in its contextual menu.

The drawer should close or update predictably after a destination is selected. Preserve a useful back path and avoid surprising route resets.

## 9. Common drawer mistakes

- Using a drawer for only two or three primary destinations that fit well in tabs.
- Hiding important actions behind an unlabeled gesture.
- Forgetting to create route files matching the `Drawer.Screen` names.
- Installing dependencies with versions incompatible with the current SDK.
- Showing duplicate headers from nested navigators.
- Putting unrelated destructive actions beside navigation destinations.
- Ignoring tablets, safe areas, and screen reader navigation.

## Exercises with answers

### Exercise 1

When might a drawer fit better than tabs?

**Answer:** When there are several related sections, more than a small set of frequent peer destinations, or a wide-screen layout that can show a side navigation panel.

### Exercise 2

What must match a `Drawer.Screen` name?

**Answer:** The route file name or route path relative to the drawer layout, without the extension.

### Exercise 3

Why should a visible drawer button remain available even when swipe gestures work?

**Answer:** A swipe is less discoverable, may conflict with system gestures, and may not be usable by everyone.

### Exercise 4

Should “Delete this project” usually be a main drawer destination?

**Answer:** No. It is an action on a specific project and belongs in that project's detail or action menu, with appropriate confirmation.

## Coding challenge: build a help and settings drawer

Create a drawer layout with Home, Help, and Settings routes. Give each a clear label and screen title. Show the file tree and the solved layout.

### Solution

File structure:

```text
app/
  _layout.tsx
  (drawer)/
    _layout.tsx
    index.tsx
    help.tsx
    settings.tsx
```

`app/(drawer)/_layout.tsx`:

```tsx
import { Drawer } from "expo-router/drawer";

export default function HelpDrawer() {
  return (
    <Drawer>
      <Drawer.Screen name="index" options={{ drawerLabel: "Home", title: "Home" }} />
      <Drawer.Screen name="help" options={{ drawerLabel: "Help", title: "Help and support" }} />
      <Drawer.Screen name="settings" options={{ drawerLabel: "Settings", title: "Settings" }} />
    </Drawer>
  );
}
```

Create a default-exported screen component in each route file. The root layout should render the `(drawer)` group in the app's top-level navigation. Confirm the dependency and API requirements for the installed Expo Router version before building.

## Key takeaways

- Use drawers for grouped destinations that do not fit a small tab set.
- Define a drawer layout with `Drawer` and route names matching route files.
- Keep an explicit menu button, even when swipe-to-open is supported.
- Keep navigation destinations separate from contextual or destructive actions.
- Check the installed Expo Router version, required packages, and platform behavior.

## References

- [Expo Router drawer](https://docs.expo.dev/router/advanced/drawer/)
