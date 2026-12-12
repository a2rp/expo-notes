# Chapter 108 - Know When a New Native Build Is Required

Expo development has two kinds of changes: JavaScript changes delivered by the bundle and native changes compiled into the app binary. Knowing the difference prevents wasted debugging when a fresh build is the actual requirement.

## 1. Changes that usually need no native rebuild

If the installed binary already contains the needed native capabilities, typical JavaScript-only changes include:

- updating text, layouts, styles, and screen logic;
- fixing JavaScript business rules;
- changing compatible assets referenced by the bundle;
- adjusting data fetching or navigation behavior that uses existing packages.

Fast refresh or a compatible published update may deliver these changes, depending on the workflow.

## 2. Changes that require a native build

Create a new development/release binary when changing:

- native dependencies or custom native modules;
- app identifiers, permissions, icons, splash screens, or native configuration;
- platform build settings or config-plugin results;
- native code or a runtime requirement;
- capabilities not present in the installed binary.

An OTA update cannot compile new Kotlin, Swift, or native package code into an already installed application.

## 3. Development build versus store build

After adding a native library, create a development build to test it during development. Before shipping, also create and test a release build containing the same native configuration. A development build is not automatically the final store binary.

## 4. Verify the installed binary

When a native feature appears missing:

1. Check that the package is installed at a compatible version.
2. Verify app config and plugin setup.
3. Rebuild the correct platform/profile.
4. Confirm the device installed the new artifact.
5. Test the feature and permission path again.

Do not assume a successful JavaScript reload means the native module is present.

## 5. Keep runtime and update routing consistent

When a native build changes capabilities, its runtime compatibility may change. Publish compatible updates to the appropriate branch/channel and avoid sending them to binaries with a different native runtime.

## Exercises with answers

### Exercise 1

**Question:** Does changing a button label require a new native build?

**Answer:** Usually no; it is a JavaScript change.

### Exercise 2

**Question:** Does adding a native camera module require a new build?

**Answer:** Yes. The module must be compiled into the installed binary.

### Exercise 3

**Question:** Can an OTA update change the app's iOS bundle identifier?

**Answer:** No. The identifier is native app configuration and requires a new build/distribution path.

### Exercise 4

**Question:** What if the team built a new binary but the device still reports a missing module?

**Answer:** Confirm the new artifact was actually installed, and that it was built for the correct project, platform, and profile.

## Coding challenge: classify app changes

**Task:** Mark each change “JS update” or “native build”.

**Solved answer:**

```text
Change button spacing:                    JS update
Add a native barcode-scanner package:     native build
Change production API response rendering: JS update if runtime-compatible
Add an Android permission:                native build
Change a custom native module:             native build
```

After classification, confirm that the selected update channel and runtime match the installed binary.

## Key takeaways

- JavaScript updates work only within the native capabilities already installed.
- New native modules, permissions, resources, and configuration require a build.
- Verify that the correct artifact is installed before debugging module availability.
- Align native runtime changes with update channels and compatible binaries.

## References

- [EAS Update runtime versions](https://docs.expo.dev/eas-update/runtime-versions/)
