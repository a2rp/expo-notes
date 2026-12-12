# Chapter 025 - Install Compatible Native Libraries

Many mobile features are backed by native Android and iOS code. A JavaScript package can provide the interface your app calls, while native code talks to the camera, contacts, biometrics, or other device capabilities. Installing the package is important, but you must also make sure the app binary contains the native part.

## 1. JavaScript packages and native modules

A **JavaScript-only package** runs in the JavaScript environment and does not need custom code compiled into the Android or iOS app. A **native library** includes platform code. Some packages contain both JavaScript and native parts.

For example, an app might call a camera API from JavaScript. The camera package's native code then communicates with the actual device camera. If the installed app binary does not contain that module, the JavaScript import alone cannot add it to the binary.

## 2. Check the package requirements first

Before installing a device library, find out:

- Which Expo SDK versions the library supports.
- Whether it works in Expo Go or needs a development build.
- Whether it provides an Expo config plugin.
- Which platforms it supports: Android, iOS, or both.
- Whether additional setup, permissions, or platform configuration is required.

The package name alone does not prove that the library supports your Expo setup. Follow the package's current installation instructions and test the exact platforms you plan to ship.

## 3. Install using Expo's version-aware command

For an Expo library, install it from the app root with:

```sh
npx expo install expo-camera
```

Expo CLI chooses a compatible version when version metadata is available. After adding or updating libraries, check the project's dependency compatibility:

```sh
npx expo install --check
```

If the project reports mismatches and you want Expo to align supported packages, run:

```sh
npx expo install --fix
```

Review the changes to `package.json` and the lockfile, then run the app and verify affected features.

## 4. Understand Expo Go and development builds

Expo Go is a ready-made app for trying projects with a set of native modules already included. It is convenient for learning and for libraries supported by that installed Expo Go version.

A development build is your own development app binary, containing the native modules your project needs. Use one when a required native library is not built into Expo Go, when you need native configuration, or when you want to test closer to the app you will distribute.

Adding a native dependency changes what needs to be inside the app binary. Restarting Metro reloads JavaScript, but it does not compile a new native binary. If the missing module is native, create and install an updated development build.

## 5. What config plugins do

A config plugin applies supported native project changes during prebuild. For instance, a library may need a permission declaration or a platform setting. Its plugin can make that change repeatably based on app configuration.

Some packages are configured automatically; others require you to list a plugin or provide options. Example shape:

```json
{
  "expo": {
    "plugins": [
      [
        "some-library",
        {
          "exampleOption": true
        }
      ]
    ]
  }
}
```

This is only a structural example: use the actual plugin name and option keys required by the package. Unknown options may do nothing or cause configuration errors.

## 6. Add permissions with care

Native features may need permission declarations. A permission should be requested only when the user reaches a feature that needs it, with a clear explanation of why the app needs access. Adding a permission to the native app does not automatically mean permission has been granted by the device user.

Use the library's supported app config or plugin options to declare permissions. At runtime, request permission through the library's API, handle denial, and provide a useful alternative where possible. Never assume a permission is granted just because the app built successfully.

## 7. When native changes take effect

Use this general sequence after adding a native library:

1. Install the package with the recommended command.
2. Add any required app configuration or plugin options.
3. Run the project's supported prebuild/build workflow if needed.
4. Build and install an updated development app.
5. Start Metro and launch the updated app.
6. Test on each intended platform and handle permissions or unavailable hardware.

Not every library needs every step; follow its supported workflow. The important distinction is that JavaScript bundle refreshes and native binary rebuilds are separate operations.

## 8. A simple feature module boundary

Keep device access behind a small function or component instead of scattering platform calls across screens:

```ts
import * as Camera from "expo-camera";

export async function askForCameraAccess() {
  const result = await Camera.requestCameraPermissionsAsync();
  return result.granted;
}
```

The app can then decide what to show:

```ts
const allowed = await askForCameraAccess();

if (allowed) {
  // Open the camera screen.
} else {
  // Explain how the user can continue without camera access.
}
```

Library APIs can change between versions, so use the API that matches the installed package and check its TypeScript types. The example demonstrates the permission flow; a full camera screen also needs a camera view, lifecycle handling, and capture behavior.

## 9. Platform-specific support

Do not assume a native library behaves identically on every platform. A feature may be available only on Android and iOS, may have a different permission flow, or may require a browser fallback on web. Check platform availability before rendering or calling it.

```ts
import { Platform } from "react-native";

if (Platform.OS === "web") {
  // Show a web-compatible upload option.
} else {
  // Show a device camera option.
}
```

Also handle the possibility that the device does not have the expected hardware or that the system denies permission.

## 10. Troubleshooting native library setup

### Error: native module is missing

Likely cause: the app binary was built before the package was added. Rebuild and reinstall the development app.

### Error: configuration option is unknown

Check the plugin name and supported options. Match spelling and nesting exactly, then inspect the configuration output.

### Package installs but a screen crashes

Confirm the package API matches the installed version. Review Metro logs and native build logs, and reproduce on the platform that crashes.

### Works on one platform only

Check the package's platform support and implement an alternate behavior for unsupported platforms.

## Exercises with answers

### Exercise 1

Why can't a JavaScript refresh add a missing camera module to an already-installed native app?

**Answer:** The camera's native code must be compiled into the app binary. Metro refreshes JavaScript; it does not rebuild and install native code.

### Exercise 2

What should you check before choosing a device library?

**Answer:** Supported SDK versions, platform support, Expo Go or development-build requirements, config plugin needs, permissions, and any additional setup.

### Exercise 3

Does a permission declaration mean the user has granted permission at runtime?

**Answer:** No. The declaration configures the native app. The app must still request permission at the appropriate time and handle denial.

### Exercise 4

Your package works on Android but not on web. What is a good next step?

**Answer:** Confirm that the package supports web. If not, hide or replace the native feature on web with a supported alternative, such as choosing an existing file instead of opening a device camera.

### Exercise 5

What is the purpose of a config plugin?

**Answer:** It applies supported native project configuration during the Expo prebuild process so required platform settings can be generated consistently.

## Coding challenge: design a camera feature that handles denial

Write a small TypeScript helper that requests camera permission and returns one of three outcomes: `"granted"`, `"denied"`, or `"unsupported"` for web. Do not launch the camera automatically.

### Solution

```ts
import { Platform } from "react-native";
import * as Camera from "expo-camera";

type CameraPermissionResult = "granted" | "denied" | "unsupported";

export async function requestCameraAccess(): Promise<CameraPermissionResult> {
  if (Platform.OS === "web") {
    return "unsupported";
  }

  const permission = await Camera.requestCameraPermissionsAsync();
  return permission.granted ? "granted" : "denied";
}
```

Example use:

```ts
const result = await requestCameraAccess();

if (result === "granted") {
  // Navigate to the camera screen.
} else if (result === "denied") {
  // Explain why camera access is useful and offer another way to add a photo.
} else {
  // Offer a web-compatible file picker.
}
```

Before using this code, install a version of the camera library compatible with the project, ensure the app has the needed native setup, and rebuild the development app if required.

## Key takeaways

- A native package needs its native code inside the installed app binary.
- Expo Go and development builds contain different sets of native modules.
- Config plugins apply supported native configuration during prebuild.
- Declare permissions thoughtfully, request them at runtime, and handle denial.
- Verify support and behavior on every platform your app targets.

## References

- [Using third-party libraries](https://docs.expo.dev/workflow/using-libraries/)
