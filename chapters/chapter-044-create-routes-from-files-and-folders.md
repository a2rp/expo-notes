# Chapter 044 - Create Routes from Files and Folders

Expo Router turns files in the route directory into pages. The file tree becomes part of your navigation design, so knowing the naming rules helps you create routes intentionally and avoid turning reusable components into screens.

## 1. Find the route directory

Depending on the template, routes may live in `app/` or `src/app/`. Use the route directory already present in your project and do not create both without a migration plan.

```text
src/
  app/
    _layout.tsx
    index.tsx
    about.tsx
```

In this example, `index.tsx` is the home route and `about.tsx` is another route. The root `_layout.tsx` configures the navigator around them.

## 2. File and folder mapping

Common mappings look like this:

| File | Route path |
| --- | --- |
| `app/index.tsx` | `/` |
| `app/about.tsx` | `/about` |
| `app/profile/index.tsx` | `/profile` |
| `app/profile/friends.tsx` | `/profile/friends` |
| `app/books/[bookId].tsx` | `/books/:bookId` (a book-specific route) |

An `index.tsx` file represents the default page for its folder. A folder can organize related pages and become a URL path segment.

## 3. A route file exports a screen

Each route component should be the default export of its file:

```tsx
// app/about.tsx
import { Text, View } from "react-native";

export default function AboutScreen() {
  return (
    <View>
      <Text>About this app</Text>
    </View>
  );
}
```

Named helper components can live in the same file when useful, but a reusable component should usually be outside the route folder.

## 4. Link to a route

Use Expo Router's `Link` for navigation from visible UI:

```tsx
import { Link } from "expo-router";
import { Text } from "react-native";

export default function HomeScreen() {
  return (
    <Link href="/about">
      <Text>About</Text>
    </Link>
  );
}
```

When linking a custom pressable, use `asChild` so the link passes navigation behavior to the child:

```tsx
<Link href="/about" asChild>
  <Pressable accessibilityRole="button">
    <Text>Read about the app</Text>
  </Pressable>
</Link>
```

## 5. Route groups organize without changing the URL

Directories wrapped in parentheses can group routes and layouts without adding the group name as a URL segment:

```text
app/
  (main)/
    _layout.tsx
    index.tsx
    search.tsx
```

The `index.tsx` route remains `/`, and `search.tsx` remains `/search`; `(main)` is an organizational group. Groups are useful for a tab layout or a group of routes with shared options.

## 6. Dynamic routes

Square brackets define a route parameter:

```text
app/
  books/
    [bookId].tsx
```

This file handles paths such as `/books/42`. Read the parameter in the destination with `useLocalSearchParams`:

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text, View } from "react-native";

export default function BookScreen() {
  const { bookId } = useLocalSearchParams<{ bookId: string }>();
  return <View><Text>Book ID: {bookId}</Text></View>;
}
```

Route parameters are input, not guaranteed records. Validate the ID and handle the case where no matching book exists.

## 7. Link to a dynamic route

Use a pathname plus params so the route and the value stay connected:

```tsx
<Link href={{ pathname: "/books/[bookId]", params: { bookId: book.id } }}>
  <Text>{book.title}</Text>
</Link>
```

The value is encoded into the route path. Do not build complex paths by concatenating untrusted strings; structured route params are clearer.

## 8. Keep utilities outside the route tree

Avoid putting random files such as `formatDate.ts` inside the route directory. A route directory should contain routes and router-specific special files. Put helpers, models, and reusable components in sibling folders:

```text
src/
  app/
  components/
  utils/
  data/
```

This keeps the set of screens intentional and easier to inspect.

## 9. Naming and route hygiene

Use clear lowercase names and meaningful folder boundaries. Avoid duplicate route names in the same level. Remember that route paths can become part of links, notifications, or shared URLs, so renaming a route may affect existing entry points.

Use `index.tsx` for the default page in a folder rather than creating multiple files that compete to represent the folder root.

## 10. Common mistakes

- Forgetting the route component's default export.
- Creating both `app/` and `src/app/` unintentionally.
- Assuming a parenthesis route group appears in the URL.
- Placing reusable components in the route folder and accidentally creating routes.
- Reading a dynamic parameter as a trusted database record.
- Building dynamic paths with string concatenation when structured params are clearer.

## Exercises with answers

### Exercise 1

What route does `app/profile/index.tsx` represent?

**Answer:** `/profile`.

### Exercise 2

Does `app/(tabs)/search.tsx` include `/tabs` in its route path?

**Answer:** No. Parentheses create a route group and do not add the group name to the URL.

### Exercise 3

What does `[slug].tsx` mean in a route folder?

**Answer:** It is a dynamic route segment whose value is available as a route parameter.

### Exercise 4

Where should a reusable `PrimaryButton.tsx` usually go?

**Answer:** In a shared components folder outside the route directory, unless it is intentionally a route screen.

## Coding challenge: build article routes and links

Create a home screen listing articles with IDs and titles, link each item to a dynamic route at `/articles/[articleId]`, and read the route parameter in the destination screen. Include a minimal solved example with stable item keys.

### Solution

Folder structure:

```text
app/
  index.tsx
  articles/
    [articleId].tsx
```

Home route:

```tsx
import { Link } from "expo-router";
import { FlatList, Pressable, Text } from "react-native";

const articles = [
  { id: "a-1", title: "Growing herbs indoors" },
  { id: "a-2", title: "Watering a small garden" },
];

export default function HomeScreen() {
  return (
    <FlatList
      data={articles}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Link href={{ pathname: "/articles/[articleId]", params: { articleId: item.id } }} asChild>
          <Pressable style={{ padding: 16 }}>
            <Text>{item.title}</Text>
          </Pressable>
        </Link>
      )}
    />
  );
}
```

Dynamic route:

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text, View } from "react-native";

export default function ArticleScreen() {
  const { articleId } = useLocalSearchParams<{ articleId: string }>();
  return (
    <View style={{ padding: 16 }}>
      <Text>Article ID: {articleId}</Text>
    </View>
  );
}
```

This example displays the route ID. A real page should look up the article and show a loading, not-found, or error state as appropriate.

## Key takeaways

- Files and folders in the route directory map to pages and paths.
- `index.tsx` is the default route for a folder; `_layout.tsx` configures route presentation.
- Parenthesis groups organize routes without adding URL segments.
- Square brackets define dynamic route parameters.
- Keep utilities and reusable components outside the route tree and validate route input.

## References

- [Expo Router notation](https://docs.expo.dev/router/basics/notation/)
