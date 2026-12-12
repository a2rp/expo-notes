# Chapter 119 - Upgrade Expo SDK Versions Safely

An Expo SDK upgrade changes the supported package set and may include React Native, platform, or tooling changes. Upgrade deliberately, one SDK version at a time, so problems are easier to locate and fix.

## 1. Prepare before upgrading

- Commit or back up current work and confirm the working tree is understood.
- Read the upgrade notes for the target SDK and identify breaking changes.
- Check critical native packages and config plugins for compatibility.
- Record the current SDK and the test flows that must keep working.

Avoid destructive cleanup commands while uncommitted work exists.

## 2. Update the Expo package

Install the Expo package for the target SDK using the project's package manager. Use the current stable release range unless the project intentionally tests a prerelease. Do not guess the target version; select it based on project support and store requirements.

```bash
npm install expo@^TARGET_VERSION
```

Replace `TARGET_VERSION` with the chosen SDK version. Keep the lockfile consistent with the package manager.

## 3. Align dependencies

Use Expo's installer to align compatible package versions, then run the project health checker:

```bash
npx expo install --fix
npx expo-doctor
```

Review any proposed changes. Do not blindly force package versions that conflict with a native library's requirements.

## 4. Update native projects

If the project uses Continuous Native Generation, regenerate native project output according to the team's workflow and inspect the resulting changes. If native directories are maintained manually, apply the SDK's native upgrade guidance and install platform dependencies as needed. Preserve custom native work before regeneration.

## 5. Test incrementally

Run the app and test navigation, permissions, storage migrations, notifications, camera/media, deep links, and native modules. Build development clients for changed native dependencies, then create a release-like build and test it on target platforms.

## 6. Fix common upgrade issues

- Resolve duplicate or incompatible package versions.
- Check config plugins and native modules against the target SDK.
- Review deprecation and breaking-change notes.
- Rebuild custom development clients after native dependency changes.
- Clear Metro cache only when symptoms suggest stale bundling; do not use cleanup as the first response to every error.

## 7. Commit and document the upgrade

Commit the SDK and lockfile changes together with necessary native/config changes. Record the source/target SDK, issues encountered, and test platforms. If the upgrade is too broad, revert the isolated upgrade commit and retry with smaller steps.

## Exercises with answers

### Exercise 1

**Question:** Why upgrade one SDK version at a time?

**Answer:** It narrows the set of changes and helps identify which release introduced a problem.

### Exercise 2

**Question:** What do `expo install --fix` and `expo-doctor` help with?

**Answer:** Align package versions with the SDK and detect common project configuration or dependency problems.

### Exercise 3

**Question:** Should generated native directories be deleted before checking project workflow?

**Answer:** No. Preserve work and follow the project's Continuous Native Generation or manually maintained native-project process.

### Exercise 4

**Question:** Why test notifications and storage after an SDK upgrade?

**Answer:** Native behavior and package compatibility can change even when basic screens still render.

## Coding challenge: SDK upgrade plan

**Task:** Plan an upgrade for an app with custom camera, notification, and SQLite packages.

**Solved plan:**

```text
1. Commit current state and record exact package/SDK versions.
2. Read target SDK release and migration notes.
3. Confirm camera, notification, and SQLite package compatibility.
4. Upgrade Expo, align packages, and run the project health checks.
5. Apply native changes using the team's native-project workflow.
6. Rebuild development clients and test each device feature.
7. Run storage migration tests and notification permission/tap tests.
8. Build a release candidate, smoke-test it, then commit the verified upgrade.
```

## Key takeaways

- Upgrade incrementally and preserve a recoverable baseline.
- Align dependencies with the selected SDK and inspect automated fixes.
- Treat generated versus manually maintained native projects differently.
- Rebuild and test native features, migrations, and release artifacts.

## References

- [Upgrade Expo SDK](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/)
