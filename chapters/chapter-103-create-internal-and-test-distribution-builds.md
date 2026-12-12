# Chapter 103 - Create Internal and Test Distribution Builds

Internal builds let teammates or testers install an app before public store release. The distribution method depends on platform, device registration, app signing, and the build profile. Plan the tester experience and avoid distributing production data accidentally.

## 1. Choose an internal distribution profile

Configure an internal profile in `eas.json`, then explicitly select it for the build. The profile may produce an installable artifact or a platform-specific distribution package. Confirm the output type and who can access it.

```bash
npx eas-cli build --platform android --profile preview
```

For iOS, internal installation can require registered devices or a supported testing channel. Follow the build service's current platform requirements.

## 2. Prepare the app for testers

Use staging services, test accounts, and safe sample data. Include a short test plan with supported OS versions and known limitations. Do not expose production credentials or user records in a tester build.

## 3. Distribute securely

Share installation links or artifacts only with intended testers. Restrict access, remove former testers when necessary, and avoid posting private builds publicly. Keep signing credentials protected.

## 4. Collect actionable feedback

Ask testers for device/OS, build number, steps to reproduce, expected behavior, and actual behavior. Provide a way to report screenshots or logs while reminding testers to remove personal data and secrets.

## 5. Test platform-specific flows

Check install, update-over-previous-build, permissions, deep links, notifications, network access, and login/logout on each platform. An internal build still needs realistic testing; successful distribution does not guarantee correct runtime behavior.

## 6. Manage build expiration and replacement

Some internal distribution credentials or builds may expire or need replacement. Record the profile and build number, and communicate when testers should install an updated version. Validate that the new build can update the existing test installation if that matters.

## Exercises with answers

### Exercise 1

**Question:** Should an internal test build use live customer data?

**Answer:** No. Use staging services and safe test data.

### Exercise 2

**Question:** What details make a bug report actionable?

**Answer:** Device and OS, app/build version, reproducible steps, expected result, actual result, and relevant redacted logs/screenshots.

### Exercise 3

**Question:** Is a successful internal install proof of store readiness?

**Answer:** No. Store submission, production configuration, policy disclosures, and release testing are separate steps.

### Exercise 4

**Question:** Why restrict an internal build link?

**Answer:** It may expose pre-release behavior or connect to test systems, so access should stay with intended testers.

## Coding challenge: design a preview test plan

**Task:** Prepare a test plan for a preview build containing sign-in, location, and offline saved items.

**Solved plan:**

```text
1. Confirm build uses staging endpoint and test account.
2. Install fresh, then update over an earlier preview build.
3. Test sign-in, sign-out, and expired-session messaging.
4. Test location allowed, denied, and manual search fallback.
5. Save an item, switch to airplane mode, restart, and verify cached access.
6. Record device, OS, build number, steps, and expected/actual outcomes.
7. Remove test data and distribute the build only to approved testers.
```

## Key takeaways

- Internal builds are for controlled testing before public release.
- Use staging endpoints and test data; protect install links and signing credentials.
- Test upgrades and platform-specific behavior, not just fresh installation.
- Collect reproducible, privacy-safe feedback from testers.

## References

- [Internal distribution](https://docs.expo.dev/build/internal-distribution/)
