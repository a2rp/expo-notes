# Chapter 013 — Understand the App Entry Point and Root Layout

In a file-based routing project, route files describe screens, and a root layout describes how those screens are presented. The root layout is the first shared navigation layer around the routes. It is also a useful place for app-wide providers and default screen options.

## Learning Goals

- Distinguish the app entry point, root layout, and home route.
- Understand the role of `_layout.tsx` and `index.tsx`.
- Choose `Stack`, `Tabs`, or `Slot` for a route group.
- Add shared providers and screen options without turning the layout into a screen.
- Diagnose common route-layout errors.

## Entry Point, Layout, and Route

An Expo project starts through its configured entry point. A Router-enabled project usually configures the router integration so files in the app directory become routes. You normally do not need to manually call a navigation function for each route file.

| File or idea | Purpose |
| --- | --- |
| App entry configuration | Starts the application and router integration |
| `app/_layout.tsx` | Shared navigation or wrapper for routes under `app/` |
| `app/index.tsx` | The index route, usually the starting screen |
| Nested `_layout.tsx` | Navigation rules for one route group or folder |

The starter template may place the app directory under `src/app`. Follow the existing structure. Do not create a second app directory alongside the one the template uses.

## Root Layout with a Stack

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack
      screenOptions={{
        headerStyle: { backgroundColor: '#eff6ff' },
        headerTintColor: '#172554',
        contentStyle: { backgroundColor: '#ffffff' },
      }}
    />
  );
}
```

The stack navigator can push a new screen above the current one and return to the previous screen. A route file such as `app/index.tsx` becomes a screen in that stack.

Give a route a title using a nested layout or a route-specific options pattern supported by your installed Router version. A common nested route layout looks like this:

```tsx
// app/settings/_layout.tsx
import { Stack } from 'expo-router';

export default function SettingsLayout() {
  return <Stack screenOptions={{ title: 'Settings' }} />;
}
```

Keep layout components small. They describe navigation structure and shared wrappers; screen-specific content belongs in route components.

## Use Tabs for Main Destinations

```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';

export default function MainTabs() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="saved" options={{ title: 'Saved' }} />
      <Tabs.Screen name="profile" options={{ title: 'Profile' }} />
    </Tabs>
  );
}
```

The folder name in parentheses is a route group: it organizes navigation without adding that group name to the URL. Each screen file still belongs under the group, for example `app/(tabs)/saved.tsx`.

## Use `Slot` for a Layout Without a Navigator

Sometimes a layout needs to wrap its child route without creating another navigation bar:

```tsx
import { Slot } from 'expo-router';
import { View } from 'react-native';

export default function ContentLayout() {
  return (
    <View style={{ flex: 1, backgroundColor: '#f8fafc' }}>
      <Slot />
    </View>
  );
}
```

`Slot` renders the matched child route. Use it when the wrapper is enough. Use `Stack`, `Tabs`, or another navigator when the user needs those navigation behaviors.

## Add an App-Wide Provider

Providers make shared services available to descendants. For example, a theme provider can wrap the router:

```tsx
import { Stack } from 'expo-router';
import { ThemeProvider } from '../providers/ThemeProvider';

export default function RootLayout() {
  return (
    <ThemeProvider>
      <Stack />
    </ThemeProvider>
  );
}
```

The provider must be imported from a real file in the project. Avoid adding many providers before they are needed; every global wrapper adds concepts that new learners must understand.

## Configure a Modal Route

A stack can present one route as a modal:

```tsx
<Stack>
  <Stack.Screen name="index" options={{ title: 'Home' }} />
  <Stack.Screen name="compose" options={{ presentation: 'modal', title: 'New note' }} />
</Stack>
```

The route file `app/compose.tsx` supplies the modal screen. The exact presentation options can vary by platform and Router version, so test the result on the targets you support.

## Understand Route Groups and File Names

```text
app/
├── _layout.tsx
├── index.tsx
├── settings/
│   ├── _layout.tsx
│   ├── index.tsx
│   └── privacy.tsx
└── (tabs)/
    ├── _layout.tsx
    ├── index.tsx
    └── saved.tsx
```

`_layout.tsx` is a layout, not an ordinary screen. `index.tsx` is the index route for its folder. Route groups in parentheses help organize files and navigation. A nested route's URL is based on its route path, not necessarily its full folder organization.

## Common Mistakes

- **Returning ordinary page content from a root layout while forgetting the child route:** render a navigator or `Slot` so the route can appear.
- **Creating two competing route roots:** keep one app directory at the path configured by the project.
- **Naming a layout `layout.tsx` instead of `_layout.tsx`:** the special underscore name identifies a Router layout.
- **Putting screen content in a layout:** keep reusable wrappers and navigation configuration in layouts.
- **Assuming a route group changes the URL:** parentheses organize routes but are omitted from the path.
- **Forgetting a route file:** a `Stack.Screen` declaration does not create the actual screen component; the corresponding file must exist.

## Exercises — With Answers

### 1. What is the common purpose of `app/_layout.tsx`?

**Answer:** It describes shared navigation or wrappers for the route files beneath the app directory.

### 2. What does `app/index.tsx` commonly represent?

**Answer:** The index route, often the initial or home screen.

### 3. Which navigator is a natural choice for a few primary destinations visible as tabs?

**Answer:** `Tabs`.

### 4. What is `Slot` used for?

**Answer:** It renders the matched child route inside a layout that does not need to add its own navigator.

### 5. Does `(tabs)` necessarily appear as `tabs` in the URL?

**Answer:** No. Parenthesized route groups organize files and navigation without adding that group name to the route path.

### 6. Why should a route layout stay small?

**Answer:** Its job is navigation structure and shared wrappers. Keeping screen-specific content in screens makes routing easier to understand and maintain.

## Coding Challenge — A Two-Tab Root Layout

Create a route tree with Home and Saved tabs. The root layout should host the tabs, and the tab layout should label each destination.

### Solution

```text
app/
├── _layout.tsx
└── (tabs)/
    ├── _layout.tsx
    ├── index.tsx
    └── saved.tsx
```

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return <Stack screenOptions={{ headerShown: false }} />;
}
```

```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';

export default function TabsLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="saved" options={{ title: 'Saved' }} />
    </Tabs>
  );
}
```

```tsx
// app/(tabs)/index.tsx
import { Text, View } from 'react-native';

export default function HomeRoute() {
  return <View><Text>Welcome home.</Text></View>;
}
```

```tsx
// app/(tabs)/saved.tsx
import { Text, View } from 'react-native';

export default function SavedRoute() {
  return <View><Text>Your saved items appear here.</Text></View>;
}
```

The root stack contains the tabs as a group, while the child tab layout selects the visible destinations. Run the project and verify both routes appear before adding icons or more screen options.

## Chapter Checkpoint

You are ready to continue when you can explain the difference between a layout and a route, choose a stack or tabs, and place a provider around the route tree.

## References

- [Expo Router root layout](https://docs.expo.dev/router/basics/core-concepts/)
