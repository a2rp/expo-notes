# Chapter 097 - Prepare a Project for Release

A release is more than a successful build. Confirm the app's behavior, configuration, security, store requirements, and recovery plan before distributing it. Use a checklist so important steps are not left to memory.

## 1. Freeze and inspect the release candidate

Start from a known commit and clean working tree. Confirm the intended branch, changelog, app version, and target environments. Avoid mixing unrelated changes into the release candidate.

```bash
git status
git log -1 --oneline
```

## 2. Verify app configuration

Check app name, identifiers, icon, splash screen, permissions, URL schemes, and environment values. Ensure a production build uses production service endpoints and no development-only banners or test credentials.

## 3. Run automated checks

Run formatting/lint checks, TypeScript checks, unit/component tests, and critical end-to-end flows. Resolve failures or document a deliberate exception before release.

```bash
npm run lint
npm test
npx expo-doctor
```

Use scripts actually configured by the project. A passing check is evidence for that check, not proof that every device or flow works.

## 4. Test a release-like build

Install the candidate on real devices and test core flows, permissions, offline states, deep links, notifications, and platform-specific behavior. Verify that native modules are included and production credentials/configuration are correct.

## 5. Check security and privacy

- Confirm no private keys or test secrets are bundled.
- Verify authorization is enforced by the server.
- Review permissions, analytics, logs, and crash reports.
- Test logout, session expiry, and account deletion if supported.
- Make sure lock-screen notifications do not expose private content unexpectedly.

## 6. Prepare store assets and release notes

Provide accurate app description, screenshots, age/content details, privacy disclosures, and support contact information as required by the target stores. Release notes should explain user-visible changes without exposing private implementation details.

## 7. Plan rollout and recovery

Choose staged or full rollout, monitor crashes and service health, and know how to pause distribution. Over-the-air JavaScript updates cannot repair every native failure; keep a path to a new native build and store release.

## Exercises with answers

### Exercise 1

**Question:** Why build from a known commit?

**Answer:** It makes the release reproducible and identifies exactly which source change produced the artifact.

### Exercise 2

**Question:** Is a development build a substitute for testing the production release build?

**Answer:** No. Production settings, signing, optimizations, and included modules can differ.

### Exercise 3

**Question:** Can an over-the-air JS update fix a missing native module?

**Answer:** No. The app needs a new native binary containing the module.

### Exercise 4

**Question:** Why plan a staged rollout?

**Answer:** It can limit impact and provide time to monitor issues before reaching all users.

## Coding challenge: release checklist

**Task:** Create a concise release gate for a notes app with sign-in, camera attachments, and offline drafts.

**Solved checklist:**

```text
[ ] Production app identifiers and endpoints verified
[ ] No secrets in client bundle; server authorization tested
[ ] Camera permission grant/deny and photo upload tested on devices
[ ] Offline draft save/reopen and conflict behavior tested
[ ] Lint, type checks, component tests, and critical E2E flow pass
[ ] Release build installed and smoke-tested on Android and iOS
[ ] Store privacy disclosures, screenshots, and release notes reviewed
[ ] Monitoring, staged rollout, and rollback/stop plan documented
```

The release owner records who verified each item and which artifact/commit was tested.

## Key takeaways

- Release from a known source state with verified production configuration.
- Combine automated checks, real-device tests, privacy review, and store preparation.
- Test the release-like binary, not only a development session.
- Plan rollout monitoring and recognize when a native rebuild is required.

## References

- [Expo application services](https://docs.expo.dev/eas/)
