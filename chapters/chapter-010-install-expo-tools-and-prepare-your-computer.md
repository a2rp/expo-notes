# Chapter 010 — Install Expo Tools and Prepare Your Computer

An Expo project needs a few tools on the computer and a way to see the app while it is running. The smallest setup uses Node.js, a terminal, a code editor, and a phone with Expo Go. An emulator or simulator is optional when you have a suitable device.

## Learning Goals

- Choose a practical development setup for your operating system.
- Understand what Expo CLI does and how to run it.
- Decide between a physical device and a simulator or emulator.
- Check that each tool works before creating a project.
- Avoid installing extra global tools without a reason.

## The Basic Toolkit

| Tool | Why you need it |
| --- | --- |
| Node.js LTS | Runs Expo's command-line development tools |
| npm, Yarn, or pnpm | Installs JavaScript dependencies; choose one for the project |
| Terminal | Runs project commands and shows build output |
| Code editor | Opens and edits project files |
| Expo Go app or development build | Runs the app on a phone |
| Git | Saves checkpoints and lets you compare or restore project changes |

You can start with only a phone. Simulators and emulators help when you need repeatable screen sizes or platform testing, but their installation takes more disk space and setup time.

## Use Expo CLI Without a Global Install

Run Expo CLI through `npx` from your project folder:

```sh
npx expo start
npx expo install expo-image-picker
npx expo-doctor
```

The first command starts development. The second installs a package at a version compatible with the project's Expo SDK. The third checks common project health issues when the tool is available in the current setup. Commands and checks can evolve; read the command's own error or help output if its behavior differs.

There is usually no need to install `expo-cli` globally. A global old version can conflict with the version expected by the current project.

## Choose a Way to Run the App

### Physical Android phone

Install Expo Go, connect the phone and computer to a reachable network, start the project, and scan the QR code. If the network blocks local connections, a tunnel mode may help, though it can be slower.

### Physical iPhone

Install Expo Go and open the project using the QR code. Some platform-specific development or distribution tasks require an Apple developer setup; ordinary interface practice can begin without a Mac.

### Android emulator

Install Android Studio and an Android Virtual Device (AVD), start the emulator, then run `npx expo start` and select the Android option. An emulator can be slower on a computer without hardware virtualization support.

### iOS simulator

The iOS simulator is provided with Xcode and runs on macOS. You can still develop shared JavaScript on Windows or Linux and test with an iPhone, but local iOS builds and the simulator require Apple tooling on a Mac or a managed cloud build.

### Web browser

Start with `npx expo start --web` when the project has web support. Browser testing is useful for web behavior, but it does not replace Android and iOS testing.

## Editor and Terminal Setup

Open a terminal in a short, writable project location. Avoid system-protected folders and deeply nested paths. An editor with TypeScript and JavaScript support will provide syntax highlighting, autocomplete, and error navigation.

Helpful editor setup:

- Open the project root, the folder containing `package.json`.
- Use the integrated terminal or a separate terminal opened in the same folder.
- Save files with UTF-8 encoding.
- Enable format-on-save only after choosing a consistent formatter configuration.
- Do not open only a nested screen folder when you need project-wide settings.

## Verify the Toolkit

```sh
node --version
npm --version
git --version
```

Each should print a version. Then test that `npx` can invoke a package command from your project folder:

```sh
npx expo --version
```

If it asks to download a package, read the prompt and make sure you are running the command you intended. Once you create a project, its local dependencies and scripts provide the project-specific tool versions.

## Example Setup Paths

### Phone-first learner

1. Install Node.js LTS and verify `node --version`.
2. Install Expo Go on an Android or iOS phone.
3. Install a code editor.
4. Create a project and scan the development QR code.

### Android emulator learner

1. Install Node.js LTS, Git, and a code editor.
2. Install Android Studio and create one emulator device.
3. Start the emulator and wait for its home screen.
4. Start the Expo project and open it in Android.

### Web-first preview

1. Install Node.js and a code editor.
2. Create an Expo project with web support.
3. Run `npx expo start --web`.
4. Test again on a phone before relying on native-only features.

## Common Setup Problems

- **`node` is not found:** restart the terminal; if needed, reinstall Node.js and check `PATH`.
- **QR code opens but app cannot connect:** check same Wi-Fi, firewall rules, VPN, and tunnel option.
- **Emulator does not appear:** start the virtual device first and ensure Android Studio setup finished.
- **iOS simulator option is missing on Windows:** this is expected; local iOS Simulator requires macOS and Xcode.
- **Global Expo command behaves unexpectedly:** use `npx expo` in the project folder.
- **Permission error while installing packages:** avoid running the terminal as administrator by default; use a normal user-owned project folder and repair Node/npm permissions if necessary.

## Exercises — With Answers

### 1. What is the smallest practical setup for a phone-first beginner?

**Answer:** Node.js LTS, a terminal, a code editor, and a physical phone with Expo Go.

### 2. Why use `npx expo` instead of a global legacy Expo CLI?

**Answer:** It can use the current project-compatible CLI and avoids an old global version interfering with the project.

### 3. Can a Windows computer run Apple's iOS Simulator locally?

**Answer:** No. The iOS Simulator requires macOS and Xcode. A Windows developer can still use an iPhone for some testing or use a managed build service for iOS binaries.

### 4. Does testing an app in a browser prove its camera works on Android?

**Answer:** No. Browser testing does not execute Android native camera code. Test native features on the intended devices.

### 5. What should you check if `node` is not recognized after installation?

**Answer:** Reopen the terminal, check that Node.js installed, and verify its executable directory is on the system `PATH`.

### 6. Why should you avoid a protected system folder for your project?

**Answer:** The operating system may block writes or require elevated permissions, which can cause package installation and build problems.

## Coding Challenge — A Setup Readiness Check

Create a typed function that reports which tools a learner still needs. A computer is ready for phone-first practice when Node.js, a terminal, an editor, and a device app are available. Git is recommended and should appear as a separate reminder.

### Solution

```ts
type Setup = {
  node: boolean;
  terminal: boolean;
  editor: boolean;
  deviceApp: boolean;
  git: boolean;
};

function setupAdvice(setup: Setup): string[] {
  const missing: string[] = [];

  if (!setup.node) missing.push('Install Node.js LTS.');
  if (!setup.terminal) missing.push('Open a terminal you can use.');
  if (!setup.editor) missing.push('Choose a code editor.');
  if (!setup.deviceApp) missing.push('Install Expo Go or prepare a development build.');
  if (!setup.git) missing.push('Install Git so you can save project checkpoints.');

  return missing.length === 0 ? ['Your basic setup is ready.'] : missing;
}

console.log(setupAdvice({
  node: true,
  terminal: true,
  editor: true,
  deviceApp: false,
  git: true,
}));
// ['Install Expo Go or prepare a development build.']
```

The function returns one message per missing item. Try a fully ready setup and a setup missing both Node.js and Git.

## Chapter Checkpoint

You are ready to continue when the terminal can report Node and package-manager versions, you know how you will run the app, and you can explain the platform limits of your chosen device or simulator.

## References

- [Expo environment setup](https://docs.expo.dev/get-started/set-up-your-environment/)
