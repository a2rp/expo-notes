# Chapter 114 - Deploy Expo Web Apps

An Expo project can run on mobile and in a browser. A web deployment exports web-ready files, then serves them from a hosting platform. Choose the web output mode based on routing and server needs; deployment is not just a mobile build uploaded to a website.

## 1. Choose the web output mode

Expo web output commonly supports three strategies:

- `single`: one HTML page for a client-rendered app;
- `static`: prerender route pages to HTML during export (Expo Router);
- `server`: render pages at request time and support server features with a compatible host.

Configure the mode in app config:

```json
{
  "expo": {
    "web": { "output": "static" }
  }
}
```

Static output is useful for known routes and can improve initial rendering/indexing. Dynamic request-time behavior needs server output and a compatible hosting runtime. Choose and test the mode intentionally.

## 2. Export the web project

```bash
npx expo export --platform web
```

The command creates a `dist/` directory containing the web build. Static files from the app's `public/` directory are copied into the output. Re-run export after changing code or assets before deploying.

## 3. Test the production export locally

Use the project's supported production preview command or a local static server to test the generated `dist/` output. Verify nested routes, images, fonts, refresh behavior, and browser console errors. Features such as camera and location may require a secure origin and browser permission.

## 4. Deploy to hosting

Expo Hosting can deploy Expo web projects using the Expo CLI workflow:

```bash
eas deploy
```

The first deployment may ask to link a project and choose a preview subdomain. Follow the CLI prompt carefully and verify whether the deployment is a preview or production release. Other static hosting services can host static output; server output needs a provider/runtime that supports its server requirements.

## 5. Configure domains and environment

Use the correct public configuration for the web environment. Client-visible variables are not secrets. Configure a custom domain and HTTPS through the hosting platform if needed. Verify API CORS, callback URLs, deep links, and authentication redirects for the deployed domain.

## 6. Routing and static generation

Static output generates pages for routes known at build time. Arbitrary dynamic routes may need static parameters or a server-side route strategy. Test direct navigation and refresh on a nested route, not only clicking from the home page.

## 7. Deployment checklist

- Choose `single`, `static`, or `server` intentionally.
- Run a fresh web export and inspect `dist/`.
- Test production-like routing, assets, API requests, and permissions.
- Confirm preview/production target and public environment values.
- Verify custom domain, HTTPS, redirects, and error pages.
- Record deployed commit and provide a rollback plan.

## Exercises with answers

### Exercise 1

**Question:** Which output mode prerenders route pages into static files?

**Answer:** `static` (for a compatible Expo Router app).

### Exercise 2

**Question:** Which command exports a web build?

**Answer:** `npx expo export --platform web`.

### Exercise 3

**Question:** Can a static export handle arbitrary request-time server logic by itself?

**Answer:** No. Use a compatible server output/hosting setup or implement the required logic through a serverless backend.

### Exercise 4

**Question:** Why test a nested route by refreshing the browser?

**Answer:** The host must serve the correct generated route or fallback behavior for a direct request, not only client-side navigation.

## Coding challenge: choose a deployment mode

**Task:** Choose a mode for a simple client-rendered dashboard, a documentation-like app with known routes, and an app needing request-time API routes.

**Solved answer:**

```text
Client-rendered dashboard        -> single
Known pages that should prerender -> static
Request-time server/API behavior  -> server (with a compatible host)
```

Then configure the selected mode, export, test direct route access, and verify server/runtime requirements before production deployment.

## Key takeaways

- Choose web output mode based on rendering and server needs.
- Export to `dist/`, test it, and deploy the fresh output.
- Preview and production targets, domains, redirects, and API settings all need verification.
- Static hosting does not provide request-time server logic by itself.

## References

- [Expo web deployment](https://docs.expo.dev/deploy/web/)
