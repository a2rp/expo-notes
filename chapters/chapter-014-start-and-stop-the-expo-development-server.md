# Chapter 014 — Start and Stop the Expo Development Server

The Expo development server coordinates your development session. It serves the JavaScript bundle, watches for file changes, and shows options for opening the project on a device or browser. Metro is the JavaScript bundler that prepares your source and assets for the app.

## Learning Goals

- Start the server from the correct project folder.
- Understand what the terminal and QR code are showing.
- Choose the Android, iOS, web, or tunnel launch option.
- Clear Metro's cache when a stale bundle is the likely cause.
- Stop or restart the development server safely.

## Start from the Project Root

Open a terminal in the directory that contains `package.json`, then run:

```sh
npx expo start
```

The terminal displays connection information and developer actions. Keep that terminal open while the app is running. If you have a `start` script in `package.json`, `npm run start` can run the same command.

Confirm your current directory before starting:

```sh
# PowerShell
Get-Location
Get-ChildItem package.json

# macOS or Linux
pwd
ls package.json
```

If `package.json` is not in the current directory, change to the project root first.

## Open a Target

Common launch commands include:

```sh
npx expo start --android
npx expo start --ios
npx expo start --web
```

The Android command needs a running or launchable Android emulator. The iOS simulator command requires macOS and Xcode. The web command requires web support and its dependencies. On a physical phone, scan the displayed QR code with the compatible development client.

Starting the server and opening a target are related but separate steps. The server can run even when no phone is connected.

## Understand the Connection Modes

- **LAN:** The phone connects to the computer over a local network. Both devices must be able to reach one another.
- **Tunnel:** Traffic goes through a tunnel service to work around some local network restrictions. It is often slower.
- **Localhost:** The computer itself accesses the server, usually through an emulator or browser configured to reach it.

You can often request tunnel mode with:

```sh
npx expo start --tunnel
```

Use LAN first when it works. If a VPN, firewall, guest Wi-Fi isolation, or router rule blocks the connection, try the supported tunnel workflow. Do not disable a firewall broadly just to connect; investigate the specific network rule instead.

## Reload During Development

After editing and saving source files, the development client often refreshes automatically. If it does not:

1. Confirm that the edited file is saved.
2. Check the terminal for a syntax or bundling error.
3. Confirm the phone is connected to this project's server.
4. Trigger a reload from the development client if available.
5. Restart the server only after checking the simpler causes.

Fast Refresh tries to preserve component state for many edits. A full reload restarts the JavaScript app and may reset state. A native configuration change needs a new native build, not merely a JavaScript refresh.

## Clear the Bundler Cache

If the project displays a stale bundle or Metro cache is plausibly involved, stop the server and restart with a clean cache:

```sh
npx expo start --clear
```

This clears Metro's transform cache. It is not a general fix for all errors and may make the next startup slower. Read the error first; a missing import or invalid component will remain broken after clearing the cache.

## Stop and Restart

Press `Ctrl+C` in the terminal that is running the server to stop it. Start it again with `npx expo start`. If another process is already using the port, check whether an old server is running before ending a process. Do not kill unrelated Node processes blindly.

Example: a safe restart cycle:

```text
1. Read the latest terminal error.
2. Stop the Expo process with Ctrl+C.
3. Fix the named file or dependency problem.
4. Start again with npx expo start.
5. Reopen the app and confirm the fix.
```

## Example Troubleshooting Cases

### QR code works on the computer but not the phone

Check that the phone and computer are on a reachable network, that the VPN is not routing one device elsewhere, and that the local firewall allows the development server. Try tunnel mode if the local network blocks device-to-device access.

### The terminal shows a syntax error

Read the file path and line number. Check nearby parentheses, braces, imports, and JSX closing tags. Fix the source before restarting.

### A package import cannot be found

Check the spelling and capitalization, whether the package is installed, and whether you are in the correct project. For an Expo-compatible library, install a compatible version with the Expo package command.

### A change to app permissions is not visible

Permission configuration is part of the native app. Update the configuration and create/install a new development build when required; refreshing JavaScript cannot rewrite an already installed binary.

## Common Mistakes

- Running the command from the parent folder instead of the project root.
- Closing the terminal while expecting the development server to continue.
- Treating a QR code as proof that the app installed successfully.
- Clearing caches for a normal code error rather than fixing the source.
- Using web success to assume a native build works.
- Restarting repeatedly without reading the first useful error message.

## Exercises — With Answers

### 1. What does the Expo development server do?

**Answer:** It serves the project bundle, watches source files, and coordinates the development session with a target device or browser.

### 2. From which folder should you run `npx expo start`?

**Answer:** The Expo project root, which contains `package.json`.

### 3. When might tunnel mode help?

**Answer:** When the local network, VPN, or router prevents the phone from reaching the computer directly.

### 4. How do you stop the server?

**Answer:** Press `Ctrl+C` in the terminal running that server.

### 5. Does `--clear` repair a missing import?

**Answer:** No. It clears Metro's transform cache; the import must still be corrected or installed.

### 6. Why won't a JavaScript reload apply a native permission change to an installed app?

**Answer:** The permission is part of native app configuration and binary metadata. A compatible rebuilt app must be installed.

## Coding Challenge — Choose a Launch Command

Write a small helper that returns the command a learner should start with for a chosen target. The helper is a learning exercise; it does not check whether a simulator or web dependency is installed.

### Solution

```ts
type Target = 'phone' | 'android-emulator' | 'ios-simulator' | 'web';

function startCommand(target: Target): string {
  switch (target) {
    case 'android-emulator':
      return 'npx expo start --android';
    case 'ios-simulator':
      return 'npx expo start --ios';
    case 'web':
      return 'npx expo start --web';
    case 'phone':
      return 'npx expo start, then scan the QR code';
  }
}

console.log(startCommand('phone'));
// npx expo start, then scan the QR code
console.log(startCommand('web'));
// npx expo start --web
```

The `switch` handles every value in the `Target` union. Try adding a new target only after deciding whether the command works on your operating system.

## Chapter Checkpoint

You are ready to continue when you can start from the project root, connect a target, read a bundler error, clear the cache for a plausible cache problem, and stop the server deliberately.

## References

- [Start the development server](https://docs.expo.dev/get-started/start-developing/)
