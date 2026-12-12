# Chapter 115 - Configure Web Output, Routing, and Static Rendering

Expo web output determines how routes become browser pages. The right setting depends on whether the app is a client-rendered interface, a collection of pages that can be generated at build time, or an app that needs request-time server code.

## 1. The three output modes

| Mode | Result | Useful when |
| --- | --- | --- |
| `single` | One HTML entry page; client renders routes | Private app/dashboard where SEO pages are not needed |
| `static` | HTML generated for routes during export | Known routes, content pages, static metadata |
| `server` | Server renders requests and can support server features | Request-time rendering or server routes on a compatible host |

Set the output in app configuration:

```json
{
  "expo": {
    "web": { "output": "static" }
  }
}
```

Static rendering requires Expo Router. Server output requires a deployment target that can run the server code.

## 2. Understand route generation

With static output, known routes are rendered at build time. A route such as `app/about.tsx` can generate a page. A dynamic route such as `app/products/[id].tsx` needs a finite set of parameters at build time or another strategy to serve arbitrary IDs.

```tsx
export function generateStaticParams() {
  return [{ id: 'first' }, { id: 'second' }];
}
```

Use this pattern when the set of pages is known during export. For a large or changing catalog, generating every page may not be practical; use request-time/server behavior or client-side data loading as appropriate.

## 3. Export and inspect pages

```bash
npx expo export --platform web
```

Inspect `dist/` for generated route HTML, assets, and static files copied from `public/`. Confirm that expected pages exist and metadata is present. Build-time data loading means the data is captured during export and can become stale until the next deployment.

## 4. Test direct navigation and refresh

Open a nested route directly in the browser and refresh it. A route that works only after navigating from the home page may be misconfigured for deployment. Check links, query parameters, not-found states, and browser back/forward behavior.

## 5. Metadata and rendering differences

Static HTML can expose page content and metadata before JavaScript runs. Client-only rendering may show a blank shell until the bundle loads. Use the strategy appropriate for discoverability, speed, privacy, and data freshness. Do not statically embed private or user-specific content into publicly served HTML.

## 6. Common pitfalls

- Expecting arbitrary dynamic routes to work from a static export with no generated parameters.
- Forgetting to re-export before deployment.
- Using server-only APIs in code that runs in the browser.
- Embedding user secrets in build-time HTML.
- Deploying server output to static-only hosting.
- Testing only the root page instead of nested paths.

## Exercises with answers

### Exercise 1

**Question:** Which output mode creates static HTML files for known routes?

**Answer:** `static`.

### Exercise 2

**Question:** Why might `/products/42` fail after refreshing a static site?

**Answer:** That dynamic route may not have been generated at export time, and static hosting has no server logic to create it on demand.

### Exercise 3

**Question:** When does build-time loader data become stale?

**Answer:** When the underlying source changes after export; redeploy or use a runtime request strategy to refresh it.

### Exercise 4

**Question:** Should private account data be embedded in static HTML?

**Answer:** No. Static files may be publicly served and cached; load protected data through authenticated runtime requests.

## Coding challenge: choose output and dynamic route strategy

**Task:** An app has 12 public help pages and a private dashboard with data that changes per user. Choose an output approach.

**Solved answer:**

```text
Public help pages -> static output; generate the known routes at build time.
Private dashboard -> client-side authenticated data requests, or a protected server strategy.
```

Do not bake personal dashboard data into static HTML. Test direct help-page URLs and ensure the private route checks authentication on every protected request.

## Key takeaways

- `single`, `static`, and `server` output serve different rendering needs.
- Static generation requires known routes and refreshes build-time data only on redeploy.
- Test nested direct URLs and browser refresh on the deployed output.
- Keep private data out of public static HTML and use compatible hosting for server output.

## References

- [Expo Router static rendering](https://docs.expo.dev/router/reference/static-rendering/)
