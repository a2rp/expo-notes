# Chapter 056 - Support Web Navigation and Browser URLs

When an Expo app runs in a browser, navigation should work with browser URLs, the Back and Forward buttons, page reloads, and links shared from other pages. Expo Router uses the same route structure across native and web targets, but web hosting and browser behavior introduce extra requirements.

## 1. A route has a browser URL

An Expo Router route maps to a URL path on web:

```text
app/index.tsx                  -> /
app/about.tsx                  -> /about
app/products/[productId].tsx   -> /products/42
```

Use the same route structure for in-app navigation and direct browser entry. A user should be able to refresh `/about` or open a shared product path directly and still reach the intended screen.

## 2. Use Link for in-app destinations

`Link` supports navigation while preserving normal web link behavior:

```tsx
import { Link } from "expo-router";

<Link href="/about">About this app</Link>
```

For a custom control, use `asChild` with a pressable:

```tsx
<Link href="/products/42" asChild>
  <Pressable accessibilityRole="link">
    <Text>Open product</Text>
  </Pressable>
</Link>
```

Use the correct semantics. A link moves to a destination; a button performs an action. The exact accessibility role can vary across platforms, so verify behavior in web and native builds.

## 3. Use router methods for actions

After a form submission or state transition, navigate with the router:

```tsx
const router = useRouter();

function finishCheckout() {
  router.replace("/order-confirmation");
}
```

The browser history should reflect the intended user journey. Use `push` when Back should return to the current page; use `replace` when the current page should be replaced, such as a completed checkout step.

## 4. Respect browser Back and Forward

Avoid replacing browser history manually when Expo Router already manages navigation. The browser's Back and Forward buttons should move between app routes as expected. Test:

1. Navigate through several routes.
2. Press browser Back and then Forward.
3. Refresh the current route.
4. Paste the current URL into a new tab.
5. Confirm query parameters and route IDs are restored.

If route state exists only in a component's local state, a reload resets it. Put shareable or reload-worthy state into route/search parameters or persistent storage where appropriate.

## 5. Use query parameters for shareable view state

Search terms, sort choices, and filters can be represented in the URL when users should be able to reload or share them:

```tsx
<Link href={{ pathname: "/search", params: { query: "herbs", sort: "newest" } }}>
  <Text>Latest herb results</Text>
</Link>
```

Read and validate them with `useLocalSearchParams`. Do not put passwords, authentication tokens, or sensitive personal values in query strings.

## 6. Open external websites intentionally

Use an ordinary web URL for a destination outside your app. For a control that opens another website in the browser, create a link with an absolute HTTPS URL or use the platform linking API when you need to control app behavior. Do not accidentally route an external URL as if it were an internal path.

For external links, consider that users may leave the app and return later. Preserve useful state before launching the browser.

## 7. Direct entry, reload, and hosting

Browser navigation can request a path directly from the host. The production output mode affects how the host serves that path:

- A static build produces HTML files for routes that can be generated at build time.
- Dynamic route paths may need known parameters generated during export or a server-rendered setup.
- A server-rendered build needs a server runtime that can respond to route requests.

Do not assume every static host behaves like a single-page app that rewrites all paths to one HTML file. Test the deployed output by refreshing a nested path, not only by navigating from Home.

## 8. Native-only features need web behavior

Some mobile APIs do not exist in a browser, such as a device camera interface. A web route should show a browser-compatible fallback, such as choosing a file. Likewise, a browser may offer keyboard and pointer interactions that differ from touch.

Keep the destination path consistent where possible, while adapting the actual control to the platform.

## 9. Accessibility and browser conventions

Make links keyboard-focusable and describe destinations clearly. Avoid clickable text without a role, a focus indicator, or a meaningful accessible name. Ensure headings and page titles update with the route where appropriate. Test using keyboard only and a screen reader.

Opening a route in a new tab should be possible for web links when users expect it. Avoid preventing default browser behavior unnecessarily.

## 10. Common mistakes

- Testing only in-app navigation and never refreshing a nested path.
- Using local state for a filter that users expect to share or restore.
- Breaking browser Back by manipulating history outside the router.
- Assuming a static host has a single-page fallback for arbitrary routes.
- Sending native-only controls to web without a fallback.
- Putting secrets in query strings.
- Using a button for navigation or a link for an action without clear semantics.

## Exercises with answers

### Exercise 1

Why should a user be able to refresh a nested browser path directly?

**Answer:** They may bookmark, share, reopen, or reload the path. The host and router must be able to serve the requested route without first visiting Home.

### Exercise 2

Which kind of state is a good candidate for a query parameter?

**Answer:** Shareable or reload-worthy view state, such as a search term or sort order, provided it is not sensitive.

### Exercise 3

What should you test after deploying a static web build?

**Answer:** Open and refresh nested routes directly, including generated dynamic routes, rather than testing only navigation from the home page.

### Exercise 4

What is a good web alternative when a native camera feature is unavailable?

**Answer:** Offer a file picker or another browser-supported way to add an image.

## Coding challenge: shareable search screen

Create a search screen that reads an optional `query` parameter, shows it in a `TextInput`, and creates a link to a result route with the query preserved. Include a solved minimal example and mention the validation needed.

### Solution

```tsx
import { useState } from "react";
import { Link, useLocalSearchParams } from "expo-router";
import { Text, TextInput, View } from "react-native";

export default function SearchScreen() {
  const { query } = useLocalSearchParams<{ query?: string }>();
  const [searchText, setSearchText] = useState(typeof query === "string" ? query : "");

  return (
    <View style={{ padding: 16, gap: 12 }}>
      <TextInput
        value={searchText}
        onChangeText={setSearchText}
        accessibilityLabel="Current search query"
        style={{ borderWidth: 1, padding: 12 }}
      />
      <Link href={{ pathname: "/results", params: { query: searchText } }}>
        <Text>View results for “{searchText || "all items"}”</Text>
      </Link>
    </View>
  );
}
```

This minimal example displays a query received in the URL. A real search form should use controlled state and update or submit the route when the user changes the text. Validate length and allowed input, and do not include secrets in the query.

## Key takeaways

- Expo Router routes map to browser URLs as well as native screens.
- Use links for destinations and router actions for navigation after events.
- Test direct URL entry, browser history, reload, and deployed hosting behavior.
- Use query params for safe shareable state and keep secrets out of URLs.
- Provide browser alternatives for native-only features and preserve web accessibility.

## References

- [Expo web](https://docs.expo.dev/workflow/web/)
