# Chapter 015 — Run Your App with Expo Go

Expo Go is a ready-to-install app for trying Expo projects during development. It contains a set of native capabilities that compatible projects can use. It is useful for learning and quick iteration, but it is not a replacement for testing your own release build.

## Learning Goals

- Open a project in Expo Go on a phone.
- Understand what the QR code connects to.
- Test a saved code change and inspect an error.
- Recognize when a project needs a development build instead.
- Avoid treating Expo Go as the app users will eventually install.

## Before You Open the Project

You need:

- An Expo project with dependencies installed.
- The development server running from the project root.
- Expo Go installed on a compatible phone.
- A network route that lets the phone reach the computer, unless you use a tunnel.

Start the server:

```sh
npx expo start
```

Check the terminal for the project QR code and connection mode. Use the phone's camera or the Expo Go app to open the project, depending on the phone platform and app version. The QR code points the development client to the running bundle; it does not upload a store-ready application.

## Test a Change

Open the project's home route and change a visible label:

```tsx
<Text>Welcome to my practice app.</Text>
```

Change it to:

```tsx
<Text>My first edit is running on my phone.</Text>
```

Save the file and observe the phone. The app should refresh. Change a style too:

```tsx
<Text style={{ fontSize: 24, fontWeight: '700' }}>
  My first edit is running on my phone.
</Text>
```

Then add a stateful control:

```tsx
import { Button, Text, View } from 'react-native';
import { useState } from 'react';

export function TapPractice() {
  const [taps, setTaps] = useState(0);
  return (
    <View style={{ gap: 10 }}>
      <Text>Tap count: {taps}</Text>
      <Button title="Tap me" onPress={() => setTaps((value) => value + 1)} />
    </View>
  );
}
```

This checks both the rendering loop and a touch event. Watch the terminal if the app fails to refresh; the first bundler error usually identifies the file to inspect.

## Know What Expo Go Can Run

Expo Go is a prebuilt native client. It can run project code and supported native modules that are already included in that client. It cannot automatically contain every custom native module your app may need.

If a package requires native code that Expo Go does not include, use a development build that is compiled with your project configuration. The usual signs include an error about a missing native module or a package's installation instructions stating that a custom native build is required.

Changing JavaScript, styles, text, or simple app logic normally does not require a new development build. Changing a native dependency, permission, or platform configuration often does.

## Use Expo Go as a Learning Tool, Not a Release Substitute

Test these things in Expo Go:

- A screen's basic layout and component behavior.
- Navigation and route transitions.
- A supported picker or other included native feature.
- State changes and network loading states.

Also test later in a development or release build when you need to verify:

- Your own app icon, name, native permissions, and bundle identity.
- A native library not present in Expo Go.
- Store-specific configuration or app signing.
- Startup behavior and performance of the actual app binary.

The user-facing app should be tested in the form users will install before release.

## Troubleshooting a Connection

### Phone and computer are on different networks

Connect them to a network that permits local device-to-device traffic, or use tunnel mode when available.

### VPN or firewall prevents access

Check the specific VPN or firewall rule. A network tunnel can help. Do not disable security protections broadly.

### Phone opens an old project

Confirm that the QR code is from the current terminal session. Close the old project in Expo Go and scan the current code again.

### Bundle error appears

Read the file name and line number in the terminal. Fix syntax or import errors, save, and let the client reload.

### A library feature is missing

Check the library's native support and whether it is included in Expo Go. If not, create a development build rather than repeatedly clearing the cache.

## Common Mistakes

- Scanning a QR code from another project's terminal.
- Assuming Expo Go is a production app install.
- Installing a native package and expecting Expo Go to contain it automatically.
- Testing only on Wi-Fi but not checking the app's behavior in offline states.
- Leaving the app connected to an older development server.
- Clearing the cache before checking for a syntax error or missing module.

## Exercises — With Answers

### 1. What does the QR code usually point to?

**Answer:** The active development project served by the computer, so the compatible client can load its JavaScript bundle.

### 2. Does opening a project in Expo Go publish it to an app store?

**Answer:** No. It is a development workflow for testing source code in a compatible client.

### 3. A UI text change appears after saving. Does that usually need a new native build?

**Answer:** No. It is a JavaScript change and normally refreshes in the current client.

### 4. A library reports that its native module is unavailable. What should you consider?

**Answer:** Verify compatibility and, if it requires native code not included in Expo Go, create a development build containing that module.

### 5. The phone opens an old project. What is a good first check?

**Answer:** Make sure you scanned the QR code from the current terminal session and close the old project before scanning again.

### 6. Why test the release build separately?

**Answer:** Expo Go does not contain the app's final native configuration, identity, signing, and full set of compiled native modules.

## Coding Challenge — Show Connection and Retry Guidance

Create a small status component with three states: connecting, connected, and offline. Each state must have clear text and a suitable action label for the offline case.

### Solution

```tsx
import { Button, Text, View } from 'react-native';

type ConnectionState = 'connecting' | 'connected' | 'offline';

export function ConnectionNotice({ state, onRetry }: {
  state: ConnectionState;
  onRetry: () => void;
}) {
  if (state === 'connecting') {
    return <Text>Connecting to the development server…</Text>;
  }

  if (state === 'connected') {
    return <Text>Your practice app is connected.</Text>;
  }

  return (
    <View style={{ gap: 8 }}>
      <Text>Connection lost. Check your network and try again.</Text>
      <Button title="Try again" onPress={onRetry} />
    </View>
  );
}
```

Example use:

```tsx
<ConnectionNotice state="offline" onRetry={() => console.log('Retry connection')} />
```

In a real app, connect `onRetry` to the networking or data-refresh behavior rather than leaving it as a log statement.

## Chapter Checkpoint

You are ready to continue when you can connect Expo Go to the active project, verify an edit on the phone, and identify when a custom development build is required.

## References

- [Expo Go](https://docs.expo.dev/get-started/expo-go/)
