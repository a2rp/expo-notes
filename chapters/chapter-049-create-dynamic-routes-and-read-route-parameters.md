# Chapter 049 - Create Dynamic Routes and Read Route Parameters

A static route matches one known path, such as `/about`. A dynamic route matches a family of paths, such as `/books/101` and `/books/102`. Expo Router represents dynamic parts with square brackets in file or folder names.

## 1. Create a dynamic route file

For books, create:

```text
app/
  books/
    [bookId].tsx
```

The route matches paths such as `/books/42`. The name `bookId` becomes the parameter key. Choose names that describe the value, such as `[userId]`, `[slug]`, or `[orderId]`.

## 2. Read the dynamic segment

Use `useLocalSearchParams` in the route component:

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text, View } from "react-native";

export default function BookRoute() {
  const { bookId } = useLocalSearchParams<{ bookId: string }>();

  return (
    <View>
      <Text>Book: {bookId}</Text>
    </View>
  );
}
```

The generic adds TypeScript information, but it does not validate external input at runtime. Validate the value before using it to fetch or display sensitive data.

## 3. Use nested dynamic folders

Folders can represent multiple route segments:

```text
app/
  users/
    [userId]/
      index.tsx
      posts.tsx
```

This structure represents a user page and a user's posts, for example `/users/17` and `/users/17/posts`. The dynamic folder parameter is available to routes below it.

## 4. Use a catch-all route segment

A filename beginning with three dots inside square brackets captures the remaining path segments:

```text
app/
  docs/
    [...parts].tsx
```

The `parts` value is an array of strings, such as `["setup", "android"]` for a deeper path. Catch-all routes are useful for nested documentation, category paths, or a fallback within a route area. Use them intentionally because a broad route can match many paths.

```tsx
const { parts } = useLocalSearchParams<{ parts: string[] }>();
const heading = parts.join(" / ");
```

Handle empty or unexpected segments where the route permits them, and do not treat the segments as trusted filesystem paths.

## 5. Combine route and search parameters

The path segment identifies which page or record to load. A query parameter can describe an optional view choice:

```text
/books/42?tab=reviews
```

Read both:

```tsx
const { bookId, tab } = useLocalSearchParams<{ bookId: string; tab?: string }>();
const activeTab = tab === "reviews" ? "reviews" : "overview";
```

The route parameter is required to match the dynamic route; a search parameter may be absent. Provide a default for optional values.

## 6. Local versus global parameters

Most route screens should use `useLocalSearchParams`. It returns parameters for that screen and updates when the current route matches them. In a stack, previous screens may remain mounted behind the current one.

`useGlobalSearchParams` follows the global URL and can update background screens when a new route is pushed. Use it only when a background component truly needs the latest global URL. If every stacked screen uses it, unrelated screens may re-render as parameters change.

## 7. Validate and load the record

Route params arrive as strings or arrays of strings. Parse and validate before using them:

```tsx
const parsedId = Number(bookId);
const book = Number.isInteger(parsedId) ? findBook(parsedId) : undefined;

if (!book) {
  return <Text>Book not found.</Text>;
}
```

For remote data, the route should distinguish loading, missing, and failed states. A valid-looking ID may still refer to no record or a record the current user is not allowed to see.

## 8. Pass dynamic parameters with a Link

```tsx
<Link href={{ pathname: "/books/[bookId]", params: { bookId: book.id } }}>
  <Text>{book.title}</Text>
</Link>
```

For a typed route, keep the filename pattern in `pathname` and supply the parameter in `params`. This makes it easier to catch mismatched route values during development.

## 9. Use query parameters for shareable view state

Search parameters are useful for non-secret state that should survive reloads or be shareable, such as a filter or search term:

```tsx
<Link href={{ pathname: "/search", params: { query: "gardening", sort: "newest" } }}>
  <Text>Latest gardening results</Text>
</Link>
```

Do not put passwords, access tokens, or private personal data in a URL. URLs can be copied or recorded in histories and logs.

## 10. Common mistakes

- Naming the route file `[bookID].tsx` but reading `bookId`.
- Assuming TypeScript generics validate a URL value at runtime.
- Treating a route ID as a complete record.
- Using global params in every screen and causing unnecessary background updates.
- Forgetting that catch-all params are arrays of segments.
- Using catch-all routes that swallow paths meant for more specific routes.
- Putting secrets in route or query parameters.

## Exercises with answers

### Exercise 1

What parameter name comes from `app/orders/[orderId].tsx`?

**Answer:** `orderId`.

### Exercise 2

What type does a catch-all segment such as `[...parts]` represent?

**Answer:** An array of path segment strings.

### Exercise 3

Which hook should a normal route page generally use: local or global search params?

**Answer:** `useLocalSearchParams`, because it represents the parameters for the current route and avoids unrelated background screens following every global URL change.

### Exercise 4

Does declaring `bookId: string` in a TypeScript generic guarantee that a record with that ID exists?

**Answer:** No. The type describes the expected parameter shape; the app must still validate it and load the record.

## Coding challenge: build a dynamic user profile route

Create a route at `/users/[userId]`. Read `userId`, find the user in an in-memory array, display the user's name, or show “User not found.” Provide a link from a list of users using stable IDs.

### Solution

`app/index.tsx`:

```tsx
import { Link } from "expo-router";
import { FlatList, Pressable, Text } from "react-native";

const users = [
  { id: "u-1", name: "Mina" },
  { id: "u-2", name: "Ravi" },
];

export default function UserList() {
  return (
    <FlatList
      data={users}
      keyExtractor={(user) => user.id}
      renderItem={({ item }) => (
        <Link href={{ pathname: "/users/[userId]", params: { userId: item.id } }} asChild>
          <Pressable style={{ padding: 16 }}><Text>{item.name}</Text></Pressable>
        </Link>
      )}
    />
  );
}
```

`app/users/[userId].tsx`:

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text, View } from "react-native";

const users = [
  { id: "u-1", name: "Mina" },
  { id: "u-2", name: "Ravi" },
];

export default function UserProfile() {
  const { userId } = useLocalSearchParams<{ userId: string }>();
  const user = users.find((candidate) => candidate.id === userId);

  if (!user) return <Text>User not found.</Text>;

  return (
    <View style={{ padding: 16 }}>
      <Text>Profile for {user.name}</Text>
    </View>
  );
}
```

In a real app, fetch the user through a data layer and show loading and request-error states. Authorization must be checked by the data service, not inferred from the route.

## Key takeaways

- Square-bracket filenames and folders define dynamic route segments.
- Catch-all routes return multiple path segments as an array.
- Use local params for the current route and global params only when necessary.
- Treat every route parameter as input that needs validation and data lookup.
- Keep sensitive information out of URLs and provide missing-data states.

## References

- [Expo Router dynamic routes](https://docs.expo.dev/router/reference/url-parameters/)
