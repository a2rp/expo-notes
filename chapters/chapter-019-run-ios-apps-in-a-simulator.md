# Chapter 019 — Run iOS Apps in a Simulator

The iOS Simulator runs a virtual iPhone or iPad on a Mac. It is useful for quickly checking layout, navigation, and iOS behavior. It is not a substitute for testing on a physical iPhone, because real hardware, sensors, performance, permissions, and network conditions can differ.

## Learning Goals

- Understand the difference between an iOS Simulator and an iPhone.
- Set up Xcode and an iOS Simulator on macOS.
- Open an Expo project in Expo Go or a development build.
- Know which iOS testing options are available on Windows and Linux.
- Check app behavior on more than one device size.

## Platform Requirements

The local iOS Simulator is part of Apple's Xcode development tools and runs on macOS. Windows and Linux computers cannot run Apple's iOS Simulator locally. They can still be used to develop shared JavaScript and TypeScript; test on a physical iPhone or use an approved remote simulator or managed build workflow when available.

The simulator's iOS runtime and Xcode version need to match the project tooling. Install a compatible Xcode version and simulator runtime for the project rather than assuming every recent Xcode release works with every older SDK.

## Set Up a Simulator on macOS

1. Install or update Xcode using the normal Apple developer installation path.
2. Open Xcode once and complete its setup prompts.
3. In Xcode settings, install the required command-line tools and an iOS simulator runtime.
4. Open the Simulator app or create a device from Xcode's device management screen.
5. Start an iPhone or iPad simulator and wait for its home screen.
6. From the Expo project root, run `npx expo start`.
7. Open the project in Expo Go or the installed development client.

To open the current Expo project in the iOS Simulator, use the CLI option shown by the running server (commonly the `I` key) or run:

```sh
npx expo start --ios
```

The first launch may install Expo Go into the simulator. A compatible project can then load from the local development server.

## Expo Go vs. a Development Build

Use Expo Go for a simple project whose libraries are supported by that client. Use a development build when your app needs custom native modules or native configuration.

For a simulator development build, the build profile must target the simulator. The project must also include a development client. Configuration syntax can differ across project versions, so inspect the existing build configuration before changing it.

```json
{
  "build": {
    "development-simulator": {
      "developmentClient": true,
      "ios": { "simulator": true }
    }
  }
}
```

This is an example shape for a simulator profile, not a complete build configuration. A simulator build is different from a physical-device or store build and cannot be installed on an iPhone as if it were a phone binary.

## Test More Than One Device Shape

Use the simulator device menu to switch between iPhone sizes and an iPad when supported. Inspect:

- Text wrapping and large system font sizes.
- Safe area at the top and bottom of the screen.
- Touch-target size and spacing.
- Keyboard behavior around forms.
- Portrait and landscape layouts.
- Modal presentation and navigation transitions.

Example responsive screen:

```tsx
import { Text, View, useWindowDimensions } from 'react-native';

export function LayoutCheck() {
  const { width } = useWindowDimensions();
  const wideLayout = width >= 720;

  return (
    <View style={{ flex: 1, flexDirection: wideLayout ? 'row' : 'column', padding: 20 }}>
      <Text>Profile</Text>
      <Text>Saved trips</Text>
    </View>
  );
}
```

The simulator's current width can change with the selected device or window state. Test around the breakpoint instead of checking only the widest and narrowest screens.

## Simulator vs. Physical Device

| Check | Simulator | Physical iPhone |
| --- | --- | --- |
| Basic screen layout | Very useful | Very useful |
| Keyboard appearance | Useful, but can differ | Required for final validation |
| Camera and sensors | Often simulated or limited | Real hardware behavior |
| Performance | Approximation | Real device performance |
| App icon and install flows | Useful for development | Important before release |
| Network conditions | Computer's network | Real Wi-Fi and cellular behavior |

Use both when possible. A simulator is fast and repeatable; a phone reveals device-specific behavior.

## If You Use Windows or Linux

You can still build much of an Expo app on Windows or Linux:

- Develop shared screens and app logic.
- Run on Android with an emulator or phone.
- Run web where the project supports it.
- Test on a physical iPhone using an appropriate client and network connection.
- Use a remote Mac or managed simulator workflow for simulator-specific checks if your team has access.

For iOS native builds, distribution, and store submission, platform requirements and account needs vary. Plan the iOS validation path early rather than waiting until release day.

## Common Problems

- **`--ios` does not open anything:** confirm Xcode and a simulator are installed, then start the simulator manually.
- **Simulator runtime is missing:** install a runtime compatible with the Xcode version.
- **Build targets the wrong device type:** confirm the profile is for a simulator, physical device, or store target as intended.
- **App opens in Expo Go but a custom module is unavailable:** build a development client containing the module.
- **Text overlaps the home indicator:** inspect safe-area handling and test on more than one simulator size.
- **Windows user expects the local iOS Simulator:** use a physical iPhone, an available remote simulator, or a Mac for local simulator work.

## Exercises — With Answers

### 1. What operating system is required for Apple's local iOS Simulator?

**Answer:** macOS, with Xcode and a compatible simulator runtime installed.

### 2. Can an iOS Simulator build be installed on a physical iPhone?

**Answer:** No. A simulator build targets the simulated environment; a device build targets physical hardware.

### 3. Which is a good use for a simulator?

**Answer:** Quickly checking screen layout, navigation, and repeatable interface behavior across device sizes.

### 4. What should Windows learners use to check iOS behavior?

**Answer:** A physical iPhone with a compatible development client, or an available remote simulator/build workflow; local Apple Simulator does not run on Windows.

### 5. Does a simulator fully test real camera behavior?

**Answer:** No. Use a physical device to validate real camera, sensor, performance, and other hardware behavior.

### 6. Why is a new native build needed after changing simulator build settings?

**Answer:** The installed app binary contains native configuration and targets a specific platform/device type. Updating JavaScript does not change those binary properties.

## Coding Challenge — Select an iOS Test Plan

Write a helper that chooses a recommended path based on operating system, whether a physical iPhone is available, and whether custom native code is needed.

### Solution

```ts
type TestEnvironment = {
  operatingSystem: 'macOS' | 'Windows' | 'Linux';
  hasIPhone: boolean;
  needsCustomNativeCode: boolean;
};

function iosTestPlan(environment: TestEnvironment): string {
  if (environment.operatingSystem === 'macOS') {
    return environment.needsCustomNativeCode
      ? 'Use Xcode and build an iOS development client for the simulator or device.'
      : 'Start with Expo Go in the iOS Simulator, then confirm on a phone.';
  }

  if (environment.hasIPhone) {
    return environment.needsCustomNativeCode
      ? 'Arrange a compatible iOS development build and test it on the iPhone.'
      : 'Test the compatible project on the iPhone with Expo Go.';
  }

  return 'Use an approved remote simulator or Mac-based test environment.';
}

console.log(iosTestPlan({
  operatingSystem: 'Windows',
  hasIPhone: true,
  needsCustomNativeCode: false,
}));
// Test the compatible project on the iPhone with Expo Go.
```

The helper suggests a path but does not confirm that a library is compatible or that a build profile is configured. Verify those details before relying on the test result.

## Chapter Checkpoint

You are ready to continue when you can open an app in an iOS Simulator on macOS, explain the simulator/device build difference, and plan a valid iOS test path from Windows or Linux.

## References

- [iOS Simulator setup](https://docs.expo.dev/get-started/set-up-your-environment/?platform=ios)
