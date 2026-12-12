# Chapter 045 - Configure the Root Layout and Navigation Stack

The root layout is the place where an Expo Router app sets up its top-level navigation and providers. A stack navigator presents one screen on top of another and usually provides a back action. This chapter shows how route files connect to a stack and how to configure screen headers.

## 1. What the root layout does

`app/_layout.tsx` (or `src/app/_layout.tsx`) is a special file. It wraps route screens and chooses how they are presented. It does not normally represent a page by itself.

```text
app/
  _layout.tsx
  index.tsx
  settings.tsx
  books/
    [bookId].tsx
```

The root layout can configure a stack, shared screen options, or providers such as a theme provider. Keep it focused; large feature screens belong in route files or components.

## 2. Render a Stack

Import `Stack` from Expo Router and return it from the layout:

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return <Stack />;
}
```

The router discovers route files. When a user navigates to another route, the stack can place that screen above the current one. The platform's back action usually returns to the previous screen.

## 3. Set shared screen options

Use `screenOptions` for defaults shared by screens in the stack:

```tsx
<Stack
  screenOptions={{
    headerTitleAlign: "center",
    headerBackTitle: "Back",
  }}
/>
```

Some options vary by platform and navigator. Check the option's support for the exact stack type used by the project.

## 4. Configure a particular route

Add `Stack.Screen` children to customize route names and titles:

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Home" }} />
      <Stack.Screen name="settings" options={{ title: "Settings" }} />
      <Stack.Screen name="books/[bookId]" options={{ title: "Book details" }} />
    </Stack>
  );
}
```

The `name` matches a route's path relative to the layout. Do not include the file extension. A nested route name uses its folder path.

## 5. Control headers for a screen

You can hide a header or give it other options:

```tsx
<Stack.Screen name="welcome" options={{ headerShown: false }} />
```

Hiding a header removes the navigator's visible header, but it does not remove the need for an in-screen title, accessible navigation, or a clear way to go back when appropriate.

## 6. Navigate with Link or router

For a visible link, use `Link`:

```tsx
<Link href="/settings">Open settings</Link>
```

For a programmatic action after a press, use `useRouter`:

```tsx
import { useRouter } from "expo-router";
import { Button } from "react-native";

export function OpenSettingsButton() {
  const router = useRouter();
  return <Button title="Settings" onPress={() => router.navigate("/settings")} />;
}
```

`navigate` goes to a route and can reuse a route already present where appropriate. `push` explicitly adds a route to the top of the stack; `replace` replaces the current route. Choose based on the user's expected back behavior.

## 7. Understand back behavior

If Home opens Book Details, the stack is conceptually:

```text
Bottom: Home
Top:    Book Details
```

Going back removes Book Details and returns to Home. Replacing Home with Details removes Home from that history, so the back action may go somewhere else or have no previous screen. Do not use `replace` when you expect the user to return to the current page.

When a route is opened directly from a notification or URL, there may be no in-app screen beneath it. Provide an appropriate fallback rather than assuming a back destination always exists.

## 8. Nested layouts

A folder can have its own `_layout.tsx` when its routes share a nested stack or options:

```text
app/
  _layout.tsx
  account/
    _layout.tsx
    index.tsx
    edit.tsx
```

The root layout configures app-wide navigation. The account layout can configure the account section's screens. Add nesting only when it gives a clear structure or behavior.

## 9. Combine providers with the root layout

Providers used by many screens can wrap the stack:

```tsx
export default function RootLayout() {
  return (
    <ThemeProvider>
      <Stack />
    </ThemeProvider>
  );
}
```

Do not put route-specific state in the root merely because the file is easy to reach. Keep state close to the feature that owns it.

## 10. Common mistakes

- Returning a screen instead of a navigator or route slot from a layout.
- Naming a `Stack.Screen` with the file extension.
- Using `replace` when the user should be able to go back.
- Hiding the header without providing an understandable screen title or back path.
- Assuming a deep-linked route always has a previous screen.
- Adding a second root navigator accidentally in a nested layout.

## Exercises with answers

### Exercise 1

What is the purpose of `app/_layout.tsx`?

**Answer:** It configures how the routes under it are presented, such as a stack navigator and shared screen options.

### Exercise 2

What should the `name` be for `app/books/[bookId].tsx` in the root stack?

**Answer:** `books/[bookId]`, without the file extension.

### Exercise 3

When should you use `replace` instead of `push`?

**Answer:** Use `replace` when the current screen should not remain as the previous stack entry, such as completing a flow where returning to the form would be confusing.

### Exercise 4

Why should a deep-linked detail screen not assume that pressing back returns to a specific parent route?

**Answer:** The app may have opened directly to that route without the parent screen in its navigation history.

## Coding challenge: configure a small app stack

Create a root stack with Home, Settings, and a dynamic product details route. Hide the header on Home, give Settings the title “Preferences”, and give product details the title “Product”. Include the solution.

### Solution

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ headerShown: false }} />
      <Stack.Screen name="settings" options={{ title: "Preferences" }} />
      <Stack.Screen name="products/[productId]" options={{ title: "Product" }} />
    </Stack>
  );
}
```

The route files should exist as `app/index.tsx`, `app/settings.tsx`, and `app/products/[productId].tsx`. If Home has no navigator header, put a visible and accessible title in the screen itself.

## Key takeaways

- The root layout defines shared navigation behavior around route screens.
- A stack adds detail screens above earlier screens and supports back navigation.
- Match `Stack.Screen` names to route paths without extensions.
- Use `navigate`, `push`, and `replace` according to the intended history.
- Directly opened routes need sensible behavior even without a parent screen.

## References

- [Expo Router layouts](https://docs.expo.dev/router/basics/layout/)
