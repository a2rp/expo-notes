# Chapter 048 - Navigate Between Screens and Pass Parameters

Navigation moves users between routes. A link is useful for a visible destination; router methods help after an action. Parameters let a destination identify the record to show. Keep parameters small and validate them because routes can be opened from outside the expected screen.

## 1. Use Link for visible navigation

```tsx
import { Link } from "expo-router";
import { Text } from "react-native";

export function HomeScreen() {
  return (
    <Link href="/settings">
      <Text>Open settings</Text>
    </Link>
  );
}
```

For a custom pressable child, use `asChild`:

```tsx
<Link href="/settings" asChild>
  <Pressable accessibilityRole="button">
    <Text>Open settings</Text>
  </Pressable>
</Link>
```

This makes the destination visible in the code and behaves like a link on supported web targets.

## 2. Navigate after an action

Use `useRouter` in an event handler when navigation follows an action such as saving:

```tsx
import { useRouter } from "expo-router";

const router = useRouter();

async function saveProfile() {
  await persistProfile();
  router.replace("/profile");
}
```

Choose the method based on the desired history:

- `router.navigate(path)`: go to a route, reusing an existing route where the router can.
- `router.push(path)`: explicitly add a new route on top of the stack.
- `router.replace(path)`: replace the current route so it is no longer the previous screen.
- `router.back()`: return to the previous route when one exists.

Do not call router methods while rendering. Call them from an event, effect, or a router component such as a redirect.

## 3. Pass a dynamic route parameter

With a route file like `app/products/[productId].tsx`, pass the ID in the route object:

```tsx
<Link href={{ pathname: "/products/[productId]", params: { productId: product.id } }}>
  <Text>{product.name}</Text>
</Link>
```

The destination reads it using `useLocalSearchParams`:

```tsx
import { useLocalSearchParams } from "expo-router";

export default function ProductScreen() {
  const { productId } = useLocalSearchParams<{ productId: string }>();
  return <Text>Product: {productId}</Text>;
}
```

An ID is usually better than passing a whole product object. The screen can load the current product record by ID, which works when a user opens the route directly or returns later.

## 4. Pass query parameters

Query parameters are useful for optional view state such as a filter or page number:

```tsx
<Link href={{ pathname: "/search", params: { category: "fiction", page: "2" } }}>
  <Text>Fiction results</Text>
</Link>
```

The destination reads them similarly:

```tsx
const { category, page } = useLocalSearchParams<{ category?: string; page?: string }>();
const currentPage = Number(page ?? "1");
```

Validate converted values. `Number("not-a-number")` returns `NaN`, so do not assume query input is valid just because TypeScript says it is a string.

## 5. Route parameters are untrusted input

A route can be opened by a typed URL, restored navigation state, notification, or external link. Check that an ID is present and that the record exists:

```tsx
const product = products.find((item) => item.id === productId);

if (!product) {
  return <Text>Product not found.</Text>;
}
```

For asynchronously loaded data, show loading and error states too. Never assume the previous screen has already loaded the data.

## 6. Avoid putting sensitive or large data in URLs

Route values can appear in logs, browser history, screenshots, and shared links. Pass identifiers and small display options, not passwords, private tokens, or large objects. Fetch protected data through an authenticated service after opening the route.

If a route must include a private identifier, ensure it is safe for the URL context and enforce authorization on the server. A hidden screen is not a security boundary.

## 7. Back behavior

Use `router.back()` when a previous screen is expected. A detail route can also be opened directly, in which case there may be no prior app route. Provide a fallback if the screen must always return somewhere useful:

```tsx
if (router.canGoBack()) {
  router.back();
} else {
  router.replace("/");
}
```

Use `canGoBack` only when the back destination matters. The operating system and navigator also provide back behavior; avoid duplicating controls unnecessarily.

## 8. Send a user to a different route after a successful flow

Use `replace` for flows where returning to the previous page would be confusing, such as completing a sign-in or submission step:

```tsx
async function completeSignIn() {
  await signIn();
  router.replace("/dashboard");
}
```

Use `push` when the user should be able to go back to the current screen, such as opening a help article from settings.

## Common mistakes

- Passing a full object when a stable record ID is enough.
- Treating route params as trusted database data.
- Using `replace` when the user expects to go back.
- Calling `router.back()` without considering direct route entry.
- Putting secrets or personal data in query strings.
- Converting query strings to numbers without checking the result.
- Navigating during render rather than after an event or effect.

## Exercises with answers

### Exercise 1

What is the difference between `push` and `replace`?

**Answer:** `push` adds a new route to the stack. `replace` replaces the current route so it is not the immediate previous screen.

### Exercise 2

What should a detail route usually receive: a complete product object or its ID?

**Answer:** Usually its ID. The route can load current data itself and can be opened directly.

### Exercise 3

Why should a screen validate a route parameter?

**Answer:** The route may be opened with a missing, malformed, or nonexistent value, including from an external URL.

### Exercise 4

Why should a password not be placed in a query parameter?

**Answer:** URLs can be recorded in history, logs, screenshots, or shared messages. Secrets should not be exposed there.

## Coding challenge: open and validate a product detail route

Create a product list that links to `/products/[productId]`. In the detail route, read the ID, search a small in-memory data array, and show either the product name and price or “Product not found.” Include both solved routes.

### Solution

`app/index.tsx`:

```tsx
import { Link } from "expo-router";
import { FlatList, Pressable, Text } from "react-native";

const products = [
  { id: "p-1", name: "Notebook", price: 8 },
  { id: "p-2", name: "Pencil set", price: 4 },
];

export default function ProductListScreen() {
  return (
    <FlatList
      data={products}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Link href={{ pathname: "/products/[productId]", params: { productId: item.id } }} asChild>
          <Pressable style={{ padding: 16 }}>
            <Text>{item.name}</Text>
          </Pressable>
        </Link>
      )}
    />
  );
}
```

`app/products/[productId].tsx`:

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text, View } from "react-native";

const products = [
  { id: "p-1", name: "Notebook", price: 8 },
  { id: "p-2", name: "Pencil set", price: 4 },
];

export default function ProductDetailsScreen() {
  const { productId } = useLocalSearchParams<{ productId: string }>();
  const product = products.find((item) => item.id === productId);

  if (!product) return <Text>Product not found.</Text>;

  return (
    <View style={{ padding: 16 }}>
      <Text>{product.name}</Text>
      <Text>Price: ${product.price.toFixed(2)}</Text>
    </View>
  );
}
```

In a real application, keep the products in a shared data module or load them from a service rather than copying the array into both route files.

## Key takeaways

- Use links for visible destinations and router methods after actions.
- Choose `navigate`, `push`, `replace`, and `back` based on stack history.
- Pass small route identifiers and fetch the current record in the destination.
- Validate route and query parameters; direct entry is normal.
- Keep secrets and large data out of URLs.

## References

- [Expo Router navigation](https://docs.expo.dev/router/basics/navigation/)
