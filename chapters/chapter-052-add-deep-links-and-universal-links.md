# Chapter 052 - Add Deep Links and Universal Links

A deep link opens a particular screen in an app instead of always opening Home. A Universal Link on iOS or App Link on Android uses a normal web address that can open the app when it is installed. These links are useful for shared products, invitations, articles, and notification destinations.

## 1. What happens when a link opens an app?

Imagine someone taps a link to a book detail screen. The operating system checks whether an installed app is allowed to handle that address. If it opens the app, the router maps the path to a route. The route then reads parameters and loads the requested book.

An Expo Router route such as `app/books/[bookId].tsx` can match a path like `/books/42`. Expo Router connects route paths to linking automatically; native domain association still needs configuration.

## 2. Custom scheme versus web-domain link

A **custom scheme** looks like an app-specific address, such as `readingapp://books/42`. It is useful for development, app-to-app links, and some flows. Another app could claim the same scheme, and a custom scheme alone does not provide a website fallback when your app is not installed.

A **Universal Link** on iOS or **App Link** on Android uses an HTTPS address on a domain you control. The operating system verifies that the domain and app are associated. If the app is not installed, the address can open a web page instead.

For a public-facing product, web-domain links are often a better user experience. Many apps support both custom schemes and verified web links.

## 3. Expo Router handles route mapping

With Expo Router, an incoming path maps to the matching route file. For example:

```text
app/
  articles/
    [articleId].tsx
```

This route can handle `/articles/intro`. Read `articleId` with `useLocalSearchParams`, validate it, and load the article. If the route is opened from a notification or a browser, there may be no previous screen in the app's stack.

## 4. Configure a custom scheme

An app can define a custom scheme in app configuration:

```json
{
  "expo": {
    "scheme": "readingapp"
  }
}
```

After changing native app identity or linking configuration, a new development or release build is generally required. Restarting Metro alone does not update an already-installed native binary.

Use a distinctive scheme name. Generic schemes can conflict with another installed app.

## 5. Associate a web domain with the app

Universal links require a domain that you control and a verification file hosted at the operating system's expected location. The file identifies the allowed app. App configuration also declares the domain association for each platform.

The high-level setup is:

1. Decide the HTTPS domain and URL paths the app will support.
2. Configure the app's iOS associated domains and Android verified intent filters.
3. Host the platform association files on the domain with the exact required content and response behavior.
4. Build a new native app with the configuration.
5. Install it on a device and test app installed, app closed, app open, and app not installed cases.

The exact config fields, platform identifiers, and association file formats must match the app IDs and current platform rules. A typo in a bundle identifier, package name, host, or verification file can prevent the OS from opening the app.

## 6. Keep route data safe

Links are public input. A route should:

- Validate path and query parameters.
- Fetch the requested item from a trusted data service.
- Check the current user's authorization for private content.
- Show a not-found or sign-in state when appropriate.
- Avoid placing access tokens, passwords, or private personal data in the URL.

Opening a link to an order ID must not grant access to that order. The backend still decides whether the signed-in user is allowed to see it.

## 7. Handle cold and warm starts

A **cold start** happens when the app is not running and a link launches it. A **warm start** opens a link while the app is already running or in the background. Test both. Route initialization, loading, and state restoration can differ between these cases.

The target screen should not depend on an in-memory object that only the previous screen created. Use an identifier in the route and load the current data when the route opens.

## 8. Decide the fallback when the app is absent

With verified web links, a website can show the content when the app is not installed. The page can offer a store listing or a web version. Decide which content is safe to show publicly and do not expose private records just because an address is guessable.

A custom scheme alone may fail to open anything if the app is absent. For important links sent by email or messages, provide a web fallback or a verified domain link.

## 9. Test linking in realistic conditions

Test:

- The correct app and route open when the app is installed.
- A cold-start link opens the requested content.
- A warm-start link navigates correctly from the current screen.
- Unknown routes reach the not-found screen.
- Invalid or missing IDs show safe error states.
- The web fallback works when the app is absent.
- Android and iOS app IDs and domain association files match.
- Release builds behave as expected, not only the development server.

Expo Go has limitations for testing your own native linking identity. Use a development build that contains your app's actual configuration.

## 10. Common mistakes

- Assuming a custom scheme is verified by the operating system.
- Forgetting that native linking settings require a new app build.
- Testing only when the app is already open.
- Using a domain association file with the wrong app identifier.
- Assuming that route parameters grant authorization.
- Depending on data held only in the previous screen's memory.
- Providing no fallback for users without the app installed.

## Exercises with answers

### Exercise 1

What is the main difference between a custom scheme link and a Universal Link/App Link?

**Answer:** A custom scheme uses an app-specific protocol. A Universal Link or App Link uses a verified web-domain address and can fall back to a website when the app is not installed.

### Exercise 2

What does Expo Router do when a URL path matches a route file?

**Answer:** It maps the path to the corresponding screen and makes the URL parameters available to the route.

### Exercise 3

Why should a detail screen load its data by ID instead of relying on an object passed from the previous screen?

**Answer:** A link can launch the route directly or after the app was closed, when the previous screen and its in-memory object do not exist.

### Exercise 4

Does opening a private record's URL mean the current user can view it?

**Answer:** No. The server must authenticate and authorize the request.

## Coding challenge: plan a shareable article link

An app has `app/articles/[articleId].tsx`. Describe the URL structure, add the route code to read the parameter, and list the checks needed before displaying an article. Include a simple route screen solution.

### Solution

The link path contains the article identifier, conceptually:

```text
https://your-domain/articles/article-42
```

Route screen:

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text, View } from "react-native";

export default function ArticleRoute() {
  const { articleId } = useLocalSearchParams<{ articleId: string }>();

  if (!articleId || articleId.trim().length === 0) {
    return <Text>Article not found.</Text>;
  }

  // A real app loads the article by articleId and handles loading/error states.
  return (
    <View style={{ padding: 16 }}>
      <Text>Loading article {articleId}</Text>
    </View>
  );
}
```

Before showing content, validate the identifier, load the article, handle missing or failed requests, and check authorization if the article is private. Configure and verify the app-domain association, then test both app-installed and web-fallback cases on real platform builds.

## Key takeaways

- Deep links open a particular route from outside the current screen flow.
- Custom schemes and verified web-domain links have different trust and fallback behavior.
- Expo Router maps supported URL paths to route files, but the OS domain association still needs setup.
- Treat every link as untrusted input and enforce access on the server.
- Test cold starts, warm starts, installed-app behavior, and web fallback using development or release builds.

## References

- [Expo linking into your app](https://docs.expo.dev/linking/into-your-app/)
