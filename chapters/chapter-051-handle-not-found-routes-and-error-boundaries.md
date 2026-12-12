# Chapter 051 - Handle Not-Found Routes and Error Boundaries

Users can open a route that does not exist, follow an outdated link, or encounter a screen that throws while rendering. A helpful app explains what happened and gives the user a way forward. Expo Router supports a special not-found route and route-level error boundaries.

## 1. Not found and runtime error are different

- **Not found:** The route path is unknown, or a valid route parameter does not match any record.
- **Runtime error:** A route or component threw while rendering or running supported route logic.
- **Network error:** A request failed; this is often an expected state the screen should handle directly with retry UI.

Do not use an error boundary as a replacement for ordinary loading, validation, or missing-record states.

## 2. Create the special unmatched-route screen

Add `+not-found.tsx` to the route directory:

```text
app/
  +not-found.tsx
```

This screen handles paths that do not match a route. Provide a clear message and a link to a known destination:

```tsx
import { Link, Stack } from "expo-router";
import { Pressable, StyleSheet, Text, View } from "react-native";

export default function NotFoundScreen() {
  return (
    <>
      <Stack.Screen options={{ title: "Page not found" }} />
      <View style={styles.container}>
        <Text style={styles.title}>We could not find that page.</Text>
        <Text>Check the address or return to the home screen.</Text>
        <Link href="/" asChild>
          <Pressable style={styles.button} accessibilityRole="button">
            <Text style={styles.buttonText}>Go to Home</Text>
          </Pressable>
        </Link>
      </View>
    </>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 24, alignItems: "center", justifyContent: "center", gap: 12 },
  title: { fontSize: 22, fontWeight: "700", textAlign: "center" },
  button: { minHeight: 48, justifyContent: "center", paddingHorizontal: 18, backgroundColor: "#1d4ed8", borderRadius: 8 },
  buttonText: { color: "white", fontWeight: "700" },
});
```

The special filename begins with `+`. It is router behavior, not an ordinary URL segment.

## 3. Handle a missing record inside a valid route

A path such as `/books/42` can match a dynamic route even when book 42 does not exist. Look up the record and show a normal not-found state:

```tsx
const book = books.find((item) => item.id === bookId);

if (!book) {
  return <Text>Book not found.</Text>;
}
```

If a record comes from a server, distinguish an empty result from a failed request. An empty result can be “Book not found”; a request error should explain that the app could not load it and offer retry.

## 4. Export a route ErrorBoundary

A route can export a named `ErrorBoundary` alongside its default screen component:

```tsx
import { type ErrorBoundaryProps } from "expo-router";
import { Pressable, Text, View } from "react-native";

export function ErrorBoundary({ retry }: ErrorBoundaryProps) {
  return (
    <View style={{ flex: 1, padding: 24, justifyContent: "center", gap: 12 }}>
      <Text>Something went wrong while opening this screen.</Text>
      <Pressable onPress={() => void retry()} accessibilityRole="button">
        <Text>Try again</Text>
      </Pressable>
    </View>
  );
}

export default function DetailsScreen() {
  return <Text>Screen content</Text>;
}
```

The router passes an `error` and a `retry` callback. `retry` clears the boundary state and renders the route again. A retry only helps if the underlying cause can recover; it does not repair invalid code or a permanent missing record.

## 5. Keep error details out of user-facing text

The error object can help with debugging, but a raw stack trace or internal message can confuse users or expose implementation details. Show a short, safe message in the interface and send diagnostic information to an approved logging system when appropriate. Never include passwords, access tokens, or private form contents in error logs.

During local development, the development tools may show additional diagnostics. The shipped app should still give the user understandable recovery options.

## 6. Place boundaries at useful levels

Export a boundary from a route when that page needs a specific recovery message. A parent boundary can catch errors from child routes if a route has none. A boundary around one feature can preserve the rest of the app while that feature recovers.

Do not make one giant boundary the only error strategy. Network failures, invalid input, and expected empty data should usually be represented as normal UI states.

## 7. Handle asynchronous failures directly

Error boundaries do not automatically replace `try/catch` for every async function. Catch expected request failures and update state:

```tsx
try {
  const result = await loadBook(bookId);
  setBook(result);
  setLoadError(false);
} catch {
  setLoadError(true);
}
```

Render loading, empty, and failure states separately. Add a retry action that starts the request again. Use a boundary for an unexpected render failure, not a generic network notification.

## 8. Common mistakes

- Showing “Page not found” for a server outage.
- Showing a raw internal exception as a user-facing message.
- Assuming `retry` fixes an error that will happen again deterministically.
- Forgetting a path back to a known route from the unmatched screen.
- Treating a TypeScript route param as proof that a record exists.
- Logging sensitive data while diagnosing a failure.
- Expecting error boundaries to catch every event-handler or asynchronous exception.

## Exercises with answers

### Exercise 1

Which file handles paths that do not match any route?

**Answer:** `+not-found.tsx` in the route directory.

### Exercise 2

The route `/books/42` exists, but book 42 is absent from the database. Is this an unmatched route?

**Answer:** No. The route matched; the record is missing. Show a record-not-found state in the route.

### Exercise 3

What does the `retry` callback supplied to a route ErrorBoundary do?

**Answer:** It clears the boundary's error state and re-renders the route. The underlying problem must still be able to recover.

### Exercise 4

Should a network request failure always be thrown to an error boundary?

**Answer:** No. Expected request failures are usually handled with loading/error state and a retry action in the screen.

## Coding challenge: add a not-found route and a screen boundary

Create a not-found screen with a Home link, then export a route boundary for a profile screen that displays a friendly message and a Retry button. Include both solutions.

### Solution

`app/+not-found.tsx`:

```tsx
import { Link } from "expo-router";
import { Pressable, Text, View } from "react-native";

export default function NotFoundScreen() {
  return (
    <View style={{ flex: 1, alignItems: "center", justifyContent: "center", gap: 12 }}>
      <Text>That page is not available.</Text>
      <Link href="/" asChild>
        <Pressable accessibilityRole="button"><Text>Go to Home</Text></Pressable>
      </Link>
    </View>
  );
}
```

`app/profile.tsx`:

```tsx
import { type ErrorBoundaryProps } from "expo-router";
import { Pressable, Text, View } from "react-native";

export function ErrorBoundary({ retry }: ErrorBoundaryProps) {
  return (
    <View style={{ flex: 1, justifyContent: "center", alignItems: "center", gap: 12 }}>
      <Text>We could not open your profile.</Text>
      <Pressable onPress={() => void retry()} accessibilityRole="button">
        <Text>Retry</Text>
      </Pressable>
    </View>
  );
}

export default function ProfileScreen() {
  return <Text>Profile</Text>;
}
```

In a production app, log diagnostic details safely and handle expected profile loading failures in the screen itself. The boundary is for an unexpected route rendering failure.

## Key takeaways

- Use `+not-found.tsx` for unknown route paths.
- Handle missing records, loading, and request errors as distinct screen states.
- Export route-level `ErrorBoundary` components for unexpected rendering failures.
- Give users safe messages and a useful retry or navigation action.
- Keep raw errors and sensitive values out of the interface and logs.

## References

- [Expo Router error handling](https://docs.expo.dev/router/error-handling/)
