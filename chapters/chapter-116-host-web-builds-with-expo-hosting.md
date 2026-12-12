# Chapter 116 - Host Web Builds with Expo Hosting

Expo Hosting can deploy web output from Expo projects. A deployment publishes exported files (and, for supported server output, server behavior) to a hosted project. Keep preview deployments separate from production and verify the exported build before making it public.

## 1. Prepare a web-capable project

Set the web output mode to one supported by the hosting path. Export the app and confirm the generated `dist/` output is correct.

```bash
npx expo export --platform web
```

Re-export after code or asset changes. Do not deploy an old `dist/` folder by mistake.

## 2. Link the project and deploy a preview

Authenticate with the CLI and link the intended Expo project if it is not already connected. Then deploy:

```bash
eas deploy
```

The first deployment may request project linkage and a preview subdomain. Review the prompts. Treat the resulting preview address as a shared artifact and avoid deploying private test data to a public preview.

## 3. Promote to production

After testing the preview, deploy/promote to production using the command and options supported by the current CLI. Confirm the production project, domain, environment, and deployment target before promotion. A successful preview does not automatically mean the production configuration is correct.

## 4. Configure domains and environment values

Use the hosting dashboard/CLI to connect custom domains and configure required public environment variables. Client-visible values are not secret. Server-side secrets belong only in protected server environments and should not be exposed in browser bundles.

## 5. Test the deployed site

- Open the root and nested routes directly.
- Refresh a nested route and use browser back/forward.
- Check images, fonts, and static assets.
- Verify API requests, CORS, authentication callbacks, and error states.
- Test mobile and desktop viewport sizes.
- Confirm no development banner, mock data, or test credentials are present.

## 6. Preview deployments and pull requests

Preview deployments are useful for review before merging. Ensure previews use staging services, avoid sensitive production data, and define how long previews remain available. Limit who can trigger or access private project deployments.

## 7. Rollback and troubleshooting

Keep the previous deployment or a known-good source commit available. If a deploy fails, inspect export logs, route output mode, environment configuration, and hosting runtime. Roll back to a known good release while fixing the cause.

## Exercises with answers

### Exercise 1

**Question:** What should happen before deploying web output?

**Answer:** Export a fresh web build and inspect/test the generated `dist/` files.

### Exercise 2

**Question:** Why use a preview deployment first?

**Answer:** It allows route, environment, and device testing before public production promotion.

### Exercise 3

**Question:** Can a browser bundle safely contain a server API secret?

**Answer:** No. Browser code is public; keep privileged secrets server-side.

### Exercise 4

**Question:** What should be tested besides the root page?

**Answer:** Nested direct URLs, refresh, assets, API calls, authentication callbacks, and responsive behavior.

## Coding challenge: deployment preflight

**Task:** Write a preflight for deploying a static app to a preview host and then promoting it.

**Solved checklist:**

```text
[ ] Confirm CLI account and linked project
[ ] Confirm static output and correct staging/public configuration
[ ] Run npx expo export --platform web
[ ] Inspect dist/ and test root plus nested routes locally
[ ] Run eas deploy to preview and check URLs/assets/API behavior
[ ] Confirm production variables/domain separately
[ ] Promote only after approval; record commit and deployment ID
```

## Key takeaways

- Export fresh web output before deployment.
- Use preview deployments for validation and promote deliberately.
- Verify project, environment, routes, domain, and API configuration.
- Keep browser-visible variables public and server secrets protected.

## References

- [Expo web deployment options](https://docs.expo.dev/deploy/web/)
