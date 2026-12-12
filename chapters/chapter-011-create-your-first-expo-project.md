# Chapter 011 — Create Your First Expo Project

Your first project is a small, runnable app folder. The project generator creates the package configuration and starter files; the development server turns your source into an app that a phone, emulator, or browser can run.

## Learning Goals

- Create a project with the current Expo starter generator.
- Understand where the project is created.
- Install its dependencies and start it.
- Make a small screen change and verify the result.
- Know what to do when the first run fails.

## Choose a Project Location

Pick a folder you own and can write to, such as `D:\projects` on Windows or `~/projects` on macOS or Linux. Avoid putting the project inside a system folder, a synced folder with restrictive rules, or another Expo project unless you intentionally want a monorepo.

Open a terminal in the parent folder. Create the project:

```sh
npx create-expo-app@latest hello-expo
```

The generator may ask setup questions. For a beginner, the default template is usually a good place to start because it provides routing and TypeScript conventions. Wait for dependency installation to finish. Then enter the newly created folder:

```sh
cd hello-expo
```

The folder name and app display name are related but are not the same setting. The folder is the project directory; app identity and display labels are configured separately later.

## Inspect Before Editing

List the files:

```sh
# Windows PowerShell
Get-ChildItem

# macOS or Linux
ls
```

Look for `package.json`, an app configuration file such as `app.json`, and the screen or route folder. The exact starter layout can change over time and different templates can organize files differently. Read the files that were created instead of assuming every project uses the same path.

`package.json` contains scripts and dependencies. The app configuration contains app-level identity and behavior. The route or screen file contains visible UI. Keep the first exploration small: locate the home route and change one sentence.

## Start the App

From inside the project folder, run:

```sh
npx expo start
```

For a web preview when the web dependencies are installed:

```sh
npx expo start --web
```

Use Expo Go on a phone or an installed Android emulator for device testing. Keep the terminal open while developing. Stop the process with `Ctrl+C`.

If you see a QR code, the development server is running. Open the project using the device workflow that you prepared in the previous chapter. A QR code is not itself an app install; it connects a compatible development client to the running project.

## Replace the Starter Screen with a Small Home Screen

In a Router starter, the home screen is often a file under an `app` directory. Find the existing home route, keep the starter's route conventions, and use a simple component like this as a guide:

```tsx
import { StyleSheet, Text, View } from 'react-native';

export default function HomeScreen() {
  return (
    <View style={styles.screen}>
      <Text style={styles.title}>My first Expo app</Text>
      <Text>Today I am learning to build a screen.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: 'center',
    padding: 24,
    backgroundColor: '#f8fafc',
  },
  title: {
    fontSize: 25,
    fontWeight: '700',
    marginBottom: 10,
  },
});
```

Save the file and check the app. If the starter imports a navigation helper or expects a specific component export, keep that integration while changing the displayed content.

### Add a Small Interaction

```tsx
import { Button, Text, View } from 'react-native';
import { useState } from 'react';

export function StepCounter() {
  const [steps, setSteps] = useState(0);

  return (
    <View style={{ gap: 12 }}>
      <Text>Steps planned: {steps}</Text>
      <Button title="Add a step" onPress={() => setSteps((value) => value + 1)} />
    </View>
  );
}
```

Tap the button. The number should increase. This confirms the app can render and update state, not only display static text.

## Use Project Scripts

Read the `scripts` section in `package.json`. If it includes a `start` script, both commands usually start the development server:

```sh
npx expo start
npm run start
```

Use the script names actually present in your project. A template might also provide `npm run android`, `npm run ios`, or `npm run web`; those commands may require an emulator, simulator, or web dependencies.

## Save a Clean Starting Point

Initialize version control if the generator did not do so, then save the starter as a checkpoint:

```sh
git status
git add .
git commit -m "Create first Expo app"
```

Before committing, inspect `git status` and confirm secrets or generated files are not accidentally staged. A commit gives you a known point to return to if an experiment breaks the app.

## Common First-Run Problems

- **Command starts in the wrong folder:** run `cd hello-expo` and confirm `package.json` is present.
- **Dependencies fail to install:** check the network, Node.js version, and package-manager lockfile; retry only after reading the error.
- **Phone cannot connect:** check Wi-Fi reachability, VPN, firewall, and the server's connection mode.
- **A route does not appear:** confirm the file is in the route folder and follows the template's naming convention.
- **The screen goes blank after an edit:** read the first red error in the terminal, then inspect the file and line it names.
- **The app still shows the old version:** save the correct file, wait for reload, and restart the development server only if necessary.

## Exercises — With Answers

### 1. Where should you run `npx expo start`?

**Answer:** From the Expo project folder that contains `package.json`.

### 2. What does `cd hello-expo` do?

**Answer:** It changes the terminal's current directory into the new project folder.

### 3. Is scanning a QR code the same as installing a production app?

**Answer:** No. It connects a compatible development client to a running development project.

### 4. Which file tells you the available `npm run` commands?

**Answer:** `package.json`, in its `scripts` section.

### 5. What is a useful first code change?

**Answer:** Change one visible sentence in the home screen, save it, and confirm the running app updates.

### 6. Why make a Git checkpoint before a larger experiment?

**Answer:** It creates a known working version that can be compared or restored if the experiment introduces a problem.

## Coding Challenge — A Tiny Trip Planner Home

Build a home screen that displays a trip destination and a button that increments the number of planned activities. Show a different sentence when there are no activities.

### Solution

```tsx
import { Button, StyleSheet, Text, View } from 'react-native';
import { useState } from 'react';

export default function TripPlannerHome() {
  const [activityCount, setActivityCount] = useState(0);

  return (
    <View style={styles.screen}>
      <Text style={styles.title}>Weekend in Jaipur</Text>
      {activityCount === 0 ? (
        <Text>No activities yet. Add your first idea.</Text>
      ) : (
        <Text>{activityCount} activities planned.</Text>
      )}
      <Button
        title="Add activity"
        onPress={() => setActivityCount((count) => count + 1)}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, justifyContent: 'center', padding: 24, gap: 16 },
  title: { fontSize: 26, fontWeight: '700' },
});
```

After trying the solution, add a Reset button that sets the count back to zero. Check that the empty-state message returns after reset.

## Chapter Checkpoint

You are ready to continue when you can locate the project's home screen, start the server from the correct folder, make a visible edit, and explain the difference between a development session and a production app install.

## References

- [Create an Expo app](https://docs.expo.dev/get-started/create-a-project/)
