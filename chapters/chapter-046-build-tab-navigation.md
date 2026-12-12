# Chapter 046 - Build Tab Navigation

Tabs are useful for a small set of important destinations users switch between often, such as Home, Search, and Profile. Expo Router can create tab navigation from a route group and a `_layout.tsx` file. The route files still define the screens; the layout defines their tab presentation.

## 1. Plan the tabs

Choose tabs for peer destinations. A details page or edit form is usually not a tab because it belongs to a flow that starts from another screen.

Example route structure:

```text
app/
  _layout.tsx
  (tabs)/
    _layout.tsx
    index.tsx
    search.tsx
    profile.tsx
  books/
    [bookId].tsx
```

The parentheses make `(tabs)` a route group, so it does not appear as a path segment. The group contains the routes presented by the tab navigator.

## 2. Configure the Tabs layout

Create `app/(tabs)/_layout.tsx`:

```tsx
import { Tabs } from "expo-router";

export default function TabsLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: "Home", tabBarLabel: "Home" }} />
      <Tabs.Screen name="search" options={{ title: "Search", tabBarLabel: "Search" }} />
      <Tabs.Screen name="profile" options={{ title: "Profile", tabBarLabel: "Profile" }} />
    </Tabs>
  );
}
```

Each `Tabs.Screen` name matches a route file in the same group, without an extension. `title` can be used for the screen header, while `tabBarLabel` sets the visible tab label.

## 3. Render the tab group from the root stack

The root layout can present the tab group and separate detail routes in a stack:

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen name="books/[bookId]" options={{ title: "Book details" }} />
    </Stack>
  );
}
```

Hiding the stack header for the tab group avoids showing a duplicate header above the tab navigator. Each tab can still configure its own title and header behavior.

## 4. Create a route for each tab

Every tab route exports a screen:

```tsx
// app/(tabs)/search.tsx
import { Text, View } from "react-native";

export default function SearchScreen() {
  return (
    <View style={{ flex: 1, padding: 16 }}>
      <Text>Search for a book</Text>
    </View>
  );
}
```

The tab bar is generated from the layout and its route files. A missing `Tabs.Screen` may still be automatically included depending on the layout configuration; explicitly list the primary screens so their order and labels are clear.

## 5. Navigate from a tab to a detail page

Use a link or router action to open a detail route above the tab experience:

```tsx
<Link href={{ pathname: "/books/[bookId]", params: { bookId: book.id } }}>
  <Text>{book.title}</Text>
</Link>
```

When the user goes back, they should return to the originating tab and its context when that matches the navigation flow.

## 6. Keep tab labels clear

Use short labels that describe destinations: “Home”, “Search”, “Saved”, or “Profile”. A tab label such as “More things” does not tell users what they will find. Avoid too many tabs because crowded tab bars become difficult to scan and tap.

Icons can supplement labels, but should not replace accessible names. Use a consistent icon set if your app needs icons and provide a label for each tab.

## 7. Configure tab options intentionally

Tab options can control labels, icons, colors, visibility, and behavior. Keep the primary user destinations visible and predictable. Platform-specific tab styles may differ, so verify on Android, iOS, and web if all are targets.

Avoid hiding a tab dynamically based on temporary data if doing so changes navigation in a confusing way. If a destination is restricted, explain access requirements or route the user through an appropriate sign-in flow.

## 8. Tab state and screen lifetime

Navigating between tabs may preserve screens and their local state, but do not assume every navigator option or platform behaves identically. Store important data in an appropriate shared or persistent state layer rather than relying on a screen remaining mounted forever.

When a tab becomes active, refresh or update data only when needed. Avoid duplicating network requests on every render.

## 9. Common tab mistakes

- Making every screen a tab, including details, edit, and confirmation pages.
- Forgetting the tab group's `_layout.tsx`.
- Naming a tab screen with an extension or a path that does not match its route file.
- Showing duplicate headers from both the root stack and tab navigator.
- Using unlabeled icons that are hard to identify with a screen reader.
- Assuming local component state will always persist when switching tabs.
- Testing only one platform's tab appearance and safe-area behavior.

## Exercises with answers

### Exercise 1

Which destinations are better tab choices: Home, Search, Profile, and Edit Profile?

**Answer:** Home, Search, and Profile are likely peer destinations. Edit Profile is usually a temporary screen inside a profile flow.

### Exercise 2

What file configures the tabs for `app/(tabs)/`?

**Answer:** `app/(tabs)/_layout.tsx`.

### Exercise 3

Does the `(tabs)` group name appear as a path segment?

**Answer:** No. Parenthesized route groups organize routes without adding that name to the URL.

### Exercise 4

Why should a tab icon still have an accessible label?

**Answer:** The icon alone may not communicate its meaning to a screen reader or to someone unfamiliar with the symbol.

## Coding challenge: create Home, Library, and Account tabs

Write the folder structure and a `Tabs` layout with three labeled routes: Home, Library, and Account. The home route should be the `index` route. Include the solved layout.

### Solution

File structure:

```text
app/
  _layout.tsx
  (tabs)/
    _layout.tsx
    index.tsx
    library.tsx
    account.tsx
```

`app/(tabs)/_layout.tsx`:

```tsx
import { Tabs } from "expo-router";

export default function AppTabs() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: "Home", tabBarLabel: "Home" }} />
      <Tabs.Screen name="library" options={{ title: "Library", tabBarLabel: "Library" }} />
      <Tabs.Screen name="account" options={{ title: "Account", tabBarLabel: "Account" }} />
    </Tabs>
  );
}
```

Each route file must export its own screen component. The root layout should render the `(tabs)` group in its stack and can hide the group's outer header if the tabs configure their own screen headers.

## Key takeaways

- Tabs are for a small set of peer destinations users visit frequently.
- Put tab route files and their `_layout.tsx` in a route group.
- Match `Tabs.Screen` names to route filenames without extensions.
- Use clear labels and accessible names for every tab.
- Put detail and editing flows in a stack above the tab destinations when appropriate.

## References

- [Expo Router tabs](https://docs.expo.dev/router/advanced/tabs/)
