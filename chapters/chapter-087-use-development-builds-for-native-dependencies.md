# Chapter 087 - Use Development Builds for Native Dependencies

Expo Go is a convenient way to learn and test JavaScript screens, but it contains a fixed set of native modules. A development build is your own app binary with the native packages and configuration your project needs, plus developer tools for iteration.

## 1. When a development build is needed

Use a development build when the project needs:

- a native package that is not included in the available preview app;
- a custom native module or config plugin;
- app identity, permission, or native configuration changes;
- realistic testing close to the eventual release binary.

Pure JavaScript changes can often use fast refresh, but changes to native dependencies or configuration require rebuilding.

## 2. Install compatible dependencies

Use the package manager and SDK-aware installer recommended by the project. Confirm the installed package versions are compatible with the Expo SDK before building. A package mismatch may compile incorrectly or fail at runtime.

```bash
npx expo install expo-camera
```

## 3. Create a development client build

Configure a development build profile and create the platform build using the project's selected build workflow. For a local workflow, commands may resemble:

```bash
npx expo run:android
npx expo run:ios
```

Platform tooling requirements apply. iOS native builds generally require macOS/Xcode, while Android requires the Android toolchain. A cloud build service can build supported platforms remotely.

## 4. Run Metro for the development client

Start the JavaScript bundler in development-client mode when using a custom development build:

```bash
npx expo start --dev-client
```

Install the resulting app on a simulator or device, then connect it to the running bundler. Ensure the device can reach the development machine over the chosen network or tunnel.

## 5. Rebuild after native changes

Rebuild after adding/removing native packages, changing app config that affects native projects, or modifying a native module. A JavaScript reload cannot update the installed native binary. If the app behaves unexpectedly, verify that the device is running the newly built client rather than an older one.

## 6. Keep development and production separate

Development builds should use development endpoints and test accounts. Production builds should use release settings and signing credentials. Keep secrets in the trusted build/server environment; values embedded in a mobile app are inspectable.

## 7. Common troubleshooting steps

1. Check the device and bundler are on a reachable network.
2. Confirm the development build includes the native package.
3. Rebuild after native configuration changes.
4. Clear stale bundler cache only when there is evidence it is relevant.
5. Read the first native build error; later errors may be consequences.
6. Test on the target OS version and hardware when the feature uses device APIs.

## Exercises with answers

### Exercise 1

**Question:** Does fast refresh add a native camera package to an already installed app?

**Answer:** No. Build and install a client that contains the native dependency.

### Exercise 2

**Question:** Which development server command starts in development-client mode?

**Answer:** `npx expo start --dev-client`.

### Exercise 3

**Question:** Why keep development and production endpoints separate?

**Answer:** It prevents test activity from reaching production data and helps verify release configuration safely.

### Exercise 4

**Question:** What should you try after changing only a text label in a JavaScript screen?

**Answer:** Fast refresh is usually enough; a full native rebuild is not needed unless other native configuration changed.

## Coding challenge: decide whether to rebuild

**Task:** For each change, decide whether a native rebuild is usually required.

**Solved answer:**

```text
Change a React component's text:             no
Add a package with native code:              yes
Change a style color in a JS stylesheet:      no
Change app icon or native permission config:  yes
Edit a native module implementation:         yes
```

The rule: rebuild when the installed binary's native code or resources must change; otherwise a JavaScript reload may be sufficient.

## Key takeaways

- Development builds include the native dependencies your app actually uses.
- Use the development client for native packages, plugins, and configuration changes.
- Rebuild after native changes; fast refresh updates JavaScript only.
- Keep development configuration separate from production and test device connectivity.

## References

- [Development builds](https://docs.expo.dev/develop/development-builds/introduction/)
