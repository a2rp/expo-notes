# Chapter 018 — Run Android Apps in an Emulator

An Android emulator is a virtual Android device running on your computer. It lets you test screen sizes, app behavior, and Android-only features without connecting a physical phone. A real device is still valuable because emulator hardware and network behavior do not exactly match a phone.

## Learning Goals

- Set up Android Studio and an Android Virtual Device (AVD).
- Start an emulator before launching the Expo project.
- Distinguish opening Expo Go from compiling a local development build.
- Verify Android Debug Bridge (ADB) connectivity.
- Diagnose common emulator and build problems.

## Install Android Studio and Required Tools

Install Android Studio using its standard setup. Include Android SDK tools, Platform-Tools, and the Android Virtual Device component. SDK requirements can change with the Expo SDK and React Native version in a project, so install the Android platform and Java Development Kit (JDK) versions required by that project rather than copying a number from an old setup guide.

In Android Studio, open the SDK Manager and install the required SDK platform and tools. Use Device Manager to create a virtual device. A recent Pixel-style device profile is a reasonable first choice; later, test a smaller device and a tablet-sized layout too.

On Windows, Android SDK is commonly under the user's local application data folder, but the selected location can differ. Android Studio shows the actual path in SDK Manager. Configure the environment to point to that actual location if the command line cannot find it.

## Create an AVD

1. Open Android Studio's Device Manager.
2. Choose **Create Virtual Device**.
3. Select a hardware profile.
4. Select an Android system image compatible with your project.
5. Download the image if it is not installed.
6. Finish setup and press the Play button to start the AVD.
7. Wait for the Android home screen before opening your project.

The first emulator start can take a while. Keep it open for later runs. The AVD settings let you change memory, display size, or system image; change these only when a real testing need exists.

## Verify ADB

ADB is the command-line tool that talks to Android devices and emulators. Open a terminal and check it:

```sh
adb --version
adb devices
```

The running emulator should appear in the device list with a status such as `device`. If the command is not found, add the SDK Platform-Tools folder to your user `PATH` or use Android Studio's terminal. If the emulator shows as `offline`, wait for it to finish booting, then restart ADB or the emulator if needed.

On PowerShell, check whether the command is discoverable:

```powershell
Get-Command adb
```

## Open an Expo Project in the Emulator

For a project that can run in Expo Go:

```sh
npx expo start
```

With the emulator running, use the Android option shown by Expo CLI (commonly the `A` key) or start Expo with:

```sh
npx expo start --android
```

The first time, the tool may install Expo Go into the emulator. The development server remains responsible for serving the project bundle.

## Compile a Local Development Build

When your app needs a custom native module or configuration, a custom development build is needed. A local Android build generally requires Android Studio tooling, a suitable JDK, and a project configured for a development client.

```sh
npx expo install expo-dev-client
npx expo run:android
```

The first command adds the development client using a compatible package version. The second compiles and installs the Android project, then starts the development server. Build time is longer than opening an Expo Go project. When you change JavaScript, the installed client can refresh. When you change native dependencies or configuration, build and install again.

Do not run `expo run:android` simply to fix a JavaScript syntax error; fix the code and refresh first.

## Compare the Two Launch Paths

| Goal | Typical path |
| --- | --- |
| Learn screens and navigation with supported modules | Start server and open Expo Go in the emulator |
| Test a custom native module | Install a development client and compile a development build |
| Test a JavaScript-only change | Refresh the current client |
| Test native permissions after changing app configuration | Rebuild and reinstall the app |

## Common Emulator Problems

### Emulator does not start

Check available memory and disk space. Confirm hardware virtualization is enabled if required by your computer's emulator configuration. Close other heavy virtual machines and try a smaller AVD.

### Expo CLI cannot find the emulator

Start the AVD manually in Device Manager, wait for its home screen, then run `adb devices`. Check that only one intended Android SDK installation is on the path.

### `adb devices` shows no device

Start the emulator, wait for boot, then run `adb devices` again. If it remains missing, verify the Platform-Tools location and restart the emulator or ADB server.

### Gradle or JDK build error

Read the first meaningful error. Confirm the JDK, Android SDK, and Gradle requirements match the project. Do not randomly upgrade the JDK or SDK packages; native build tools are version-sensitive.

### App runs in Expo Go but not in a development build

Check the native build logs, installed development client, and dependency compatibility. A native module may need configuration or a clean rebuild.

## Exercises — With Answers

### 1. What is an AVD?

**Answer:** An Android Virtual Device is an emulator configuration containing a hardware profile and system image.

### 2. What does ADB do?

**Answer:** It communicates with Android devices and emulators for tasks such as listing connected devices and installing or debugging apps.

### 3. What is the quickest route for a simple screen in a compatible project?

**Answer:** Start the Expo server and open the project in Expo Go on the emulator.

### 4. When is `npx expo run:android` useful?

**Answer:** When a project needs a locally compiled Android development build, such as for custom native modules or configuration.

### 5. Why can an emulator build fail even though Expo Go works?

**Answer:** A local native build needs compatible Android SDK, JDK, Gradle, and native project configuration; Expo Go avoids compiling the app's custom native shell.

### 6. What should you check if `adb devices` is empty?

**Answer:** Confirm the emulator is running and booted, then check Platform-Tools and Android SDK paths.

## Coding Challenge — Summarize an Android Test Run

Create a typed helper that builds a human-readable status from emulator readiness, ADB connection, and build requirement.

### Solution

```ts
type AndroidCheck = {
  emulatorRunning: boolean;
  adbConnected: boolean;
  needsCustomNativeBuild: boolean;
};

function androidNextStep(check: AndroidCheck): string {
  if (!check.emulatorRunning) return 'Start the AVD and wait for Android to boot.';
  if (!check.adbConnected) return 'Check Platform-Tools and run adb devices again.';
  if (check.needsCustomNativeBuild) return 'Build and install the Android development client.';
  return 'Start Expo and open the project in Expo Go.';
}

console.log(androidNextStep({
  emulatorRunning: true,
  adbConnected: true,
  needsCustomNativeBuild: false,
}));
// Start Expo and open the project in Expo Go.

console.log(androidNextStep({
  emulatorRunning: true,
  adbConnected: true,
  needsCustomNativeBuild: true,
}));
// Build and install the Android development client.
```

The order checks prerequisites before choosing how to open the app. Try an object where the emulator is off and verify the first instruction is returned.

## Chapter Checkpoint

You are ready to continue when you can start an AVD, verify it with ADB, open a compatible app in Expo Go, and explain why a custom development build needs native toolchain setup.

## References

- [Android Studio emulator setup](https://docs.expo.dev/get-started/set-up-your-environment/?platform=android)
