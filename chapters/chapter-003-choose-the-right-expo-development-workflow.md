# Chapter 003 — Choose the Right Expo Development Workflow

An Expo project can be developed with Expo Go, a development build, or a project that contains native Android and iOS folders. These are different workflows for running the same kind of app. Choose the lightest workflow that supports the feature you are building.

## Learning Goals

- Compare Expo Go, development builds, and native project folders.
- Know why a native library may need a new app binary.
- Understand Continuous Native Generation (CNG) at a high level.
- Choose a workflow for common project situations.

## Three Ways to Run an Expo App

| Workflow | What it is | Good for | Limitation |
| --- | --- | --- | --- |
| Expo Go | A prebuilt host app that can open compatible projects | Learning, quick prototypes, and supported Expo libraries | It cannot contain every native library or custom native change |
| Development build | Your own debug app binary with your project's native configuration | Apps with custom native libraries, app identifiers, or native settings | It must be built and installed; native changes require rebuilding |
| Native project folders | Android and/or iOS source folders are present and can be edited directly | Special native code or teams that need direct native project control | More native maintenance and platform tooling are involved |

The JavaScript code can remain similar across the three. The difference is the native app shell that hosts it and the amount of native configuration you control.

## Start with Expo Go

Use Expo Go when learning or when the libraries in your app work inside it.

```sh
npx expo start
```

Open the project on a device using the displayed QR code, or select an installed emulator from the terminal. After editing a screen and saving it, the connected app usually reloads automatically.

Example screen:

```tsx
import { StyleSheet, Text, View } from 'react-native';

export default function HomeScreen() {
  return (
    <View style={styles.screen}>
      <Text style={styles.title}>Expo Go practice</Text>
      <Text>Change this sentence and save the file.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, justifyContent: 'center', padding: 24 },
  title: { fontSize: 22, fontWeight: '700', marginBottom: 10 },
});
```

## When to Use a Development Build

A development build is a custom debug version of your app. It includes the native modules and settings configured for your project. Use one when:

- A required library is not included in Expo Go.
- You need to test custom app icons, permissions, URL schemes, or native configuration.
- You are building a feature that depends on native code.
- You want a realistic preview of the app binary that will later be released.

Adding or changing JavaScript generally does not require rebuilding the native app. Adding a native library, changing native configuration, or changing a native permission does. After a native change, create and install a fresh development build before testing that change.

The build command is commonly started with the Expo Application Services command-line tool:

```sh
npx eas-cli build --profile development --platform android
```

The exact setup also requires project configuration and an account. Later chapters walk through those steps. Do not expect this command to succeed before linking and configuring a project.

## Understand CNG and Native Folders

Continuous Native Generation means native project folders can be generated from app configuration and package configuration. Many projects keep configuration and JavaScript in source control, then generate native folders when building. The `prebuild` command can generate or update those folders:

```sh
npx expo prebuild
```

Do not run it casually in an existing project. Review the generated changes, keep a Git commit first, and understand whether the project already manages native folders. If you need direct native edits, those folders become part of your maintenance work. If you do not need direct edits, avoid committing generated folders by habit; follow the project's chosen workflow consistently.

## Choose a Workflow with Examples

### Example 1: Learning `View`, `Text`, and navigation

Start with Expo Go. These features do not need custom native code.

### Example 2: Adding a library that requires custom native code

Check whether the library supports your Expo SDK and platforms. If it requires native configuration unavailable in Expo Go, install it with the Expo-compatible package workflow and make a development build.

### Example 3: Changing the splash screen or app identifier

Update app configuration. Build a development app again so the installed native binary contains the new settings.

### Example 4: Editing a Kotlin or Swift implementation

You need native project folders and the relevant platform toolchain. This workflow gives control, but it also means understanding native build errors and platform-specific behavior.

## Keep the Workflow Predictable

Before changing native configuration:

1. Check `git status` and commit or safely save your current work.
2. Make one native change.
3. Regenerate or rebuild only as needed.
4. Install the new development app.
5. Test the feature on the intended platform.
6. Keep notes about required native setup for other developers.

Never assume a successful web run proves an Android or iOS native feature works. A web browser does not compile or execute native code.

## Exercises — With Answers

### 1. Which workflow is simplest for a first text-and-button screen?

**Answer:** Expo Go, as long as the project uses libraries supported by Expo Go.

### 2. A native library is missing from Expo Go. What should you consider?

**Answer:** Create a development build that includes the library and the project's native configuration.

### 3. You change only the text of a button. Does that normally require a new native build?

**Answer:** No. It is a JavaScript/UI change. The running development app can usually refresh with the updated code.

### 4. You add a library with native code. Why might the app need rebuilding?

**Answer:** The installed native binary must contain that library's native implementation. Updating JavaScript alone cannot add compiled native code to an already-installed binary.

### 5. What does CNG generate?

**Answer:** It generates or updates native project folders from the Expo app configuration and native package configuration.

### 6. Should every learner start by editing native Android and iOS files?

**Answer:** No. Start with Expo Go or a development build as needed. Direct native editing is useful only when a feature requires it.

## Coding Challenge — Pick a Workflow for Three Features

Write a small helper that recommends a workflow for a feature description. Keep the rules simple: a feature that needs custom native code uses a development build; a request to edit native source uses native folders; otherwise start with Expo Go.

### Solution

```ts
type Workflow = 'Expo Go' | 'Development build' | 'Native project folders';

function chooseWorkflow(options: {
  needsCustomNativeCode: boolean;
  editNativeSource: boolean;
}): Workflow {
  if (options.editNativeSource) {
    return 'Native project folders';
  }

  if (options.needsCustomNativeCode) {
    return 'Development build';
  }

  return 'Expo Go';
}

console.log(chooseWorkflow({
  needsCustomNativeCode: false,
  editNativeSource: false,
})); // Expo Go

console.log(chooseWorkflow({
  needsCustomNativeCode: true,
  editNativeSource: false,
})); // Development build

console.log(chooseWorkflow({
  needsCustomNativeCode: true,
  editNativeSource: true,
})); // Native project folders
```

The most specific option is checked first. Try adding a test for a feature that uses no native code and another test for a custom Swift or Kotlin change.

## Chapter Checkpoint

You are ready to continue when you can choose Expo Go for compatible learning work, a development build for custom native dependencies, and native folders when direct native code is genuinely required.

## References

- [Expo development workflows](https://docs.expo.dev/workflow/overview/)
