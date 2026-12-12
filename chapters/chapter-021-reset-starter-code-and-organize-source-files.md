# Chapter 021 — Reset Starter Code and Organize Source Files

Starter templates include example screens and configuration so you can run an app quickly. Once you understand the template, you may want to remove sample content and begin your own project. Do this carefully: route files, scripts, and configuration can be connected to one another.

## Learning Goals

- Inspect starter files before removing them.
- Use a template reset script when the project provides one.
- Keep routes, components, assets, and shared logic organized.
- Make a recoverable checkpoint before structural changes.
- Verify the app after removing or moving files.

## Inspect the Starter Before Resetting

Start by reading:

- `package.json` for scripts such as `reset-project`.
- The app configuration for name, identity, and platform settings.
- The route layout and initial route.
- The current `git status` and existing commits.
- The starter's README or project comments, if present.

Do not assume the template has a particular file layout. A Router template may have a route group, tab layout, sample screen, or shared component that other files rely on.

## Save a Checkpoint

Before removing starter code:

```sh
git status
git add .
git commit -m "Save Expo starter before cleanup"
```

Review what will be committed first. Do not stage secrets, local credentials, or generated build folders. If the project already has a clean commit, this checkpoint gives you a known recovery point.

## Use a Provided Reset Script

Some starter templates provide a reset command in `package.json`, often named `reset-project`:

```sh
npm run reset-project
```

Read the script definition before running it. It may move starter files into an example folder or replace a route directory. The behavior is template-specific and can change. Do not run a command just because a different template used the same script name.

If the script asks whether to preserve example files, choose the option that fits your goal. Keeping the examples can help learning; removing them creates a cleaner app. A Git checkpoint makes either choice reversible.

## Organize Your Own Source Gradually

A useful small project might grow into:

```text
app/
  _layout.tsx
  index.tsx
components/
  TripCard.tsx
assets/
  images/
lib/
  formatDate.ts
```

The route composes the screen, the card displays one trip, an asset folder holds bundled images, and `lib` contains a pure helper. Add a folder only when there is a clear responsibility or more than one related file.

### Keep the First Screen Small

```tsx
// app/index.tsx
import { View } from 'react-native';
import { TripCard } from '../components/TripCard';

export default function HomeRoute() {
  return (
    <View>
      <TripCard destination="Jaipur" days={3} />
    </View>
  );
}
```

```tsx
// components/TripCard.tsx
import { Text, View } from 'react-native';

export function TripCard({ destination, days }: { destination: string; days: number }) {
  return (
    <View style={{ padding: 16 }}>
      <Text>{destination}</Text>
      <Text>{days} days</Text>
    </View>
  );
}
```

This separation is helpful because the card can be tested or reused. For a one-screen experiment with no repeated UI, a single route file can be clearer.

## Move Files Safely

When you move or rename a route:

1. Check whether the file name controls its route path.
2. Update imports that point to the old location.
3. Update any navigation links that use the route path.
4. Start the app and open the route.
5. Search for old import paths or names.
6. Review `git diff` before committing.

When reorganizing a component, preserve its exported name or update every import that uses it.

## Example: Replace a Sample Tab

Suppose a starter tab shows sample counters. A safe cleanup is:

1. Keep the root layout and tab layout while you learn how they work.
2. Replace the sample route's content with your own screen.
3. Remove sample-only routes only after checking they are not linked from the tab layout.
4. Run the app and test each remaining tab.

Deleting an entire route folder can remove destinations that the root layout still expects. Edit gradually and run the project after each group of related changes.

## Common Mistakes

- Running a reset script without reading its package definition.
- Deleting the root layout because it looks like sample code.
- Removing a route that is still listed in a tabs or stack layout.
- Moving a route and forgetting that its file path can define its URL.
- Creating many folders before the project has code to put in them.
- Making a large cleanup without a Git checkpoint.

## Exercises — With Answers

### 1. What should you inspect before running `reset-project`?

**Answer:** The `package.json` script definition, the starter's route structure, current Git status, and the script's intended effect.

### 2. Why save a Git checkpoint before removing files?

**Answer:** It provides a known state that can be restored or compared if an important route or configuration file is removed.

### 3. Should every route's `Text` be moved to a separate component file?

**Answer:** No. Extract a component when it has a clear responsibility, is reused, or makes a complex screen easier to read.

### 4. What can happen when you delete a route listed in a tabs layout?

**Answer:** The tab may point to a missing destination or the navigation structure may show an error.

### 5. Why is a file rename more than a cosmetic change in a file-based router?

**Answer:** The file path may determine the screen's route, so renaming it can change the app's navigation path.

### 6. Which command helps review file changes before a commit?

**Answer:** `git diff` (and `git status` to see changed files).

## Coding Challenge — Plan a Clean Three-Screen App

Create a route plan for Home, Saved, and Profile, plus a reusable trip card and a date-format helper. Show a short implementation of the Home route using the card.

### Solution

```text
app/
  _layout.tsx
  (tabs)/
    _layout.tsx
    index.tsx
    saved.tsx
    profile.tsx
components/
  TripCard.tsx
lib/
  formatDate.ts
```

```tsx
// app/(tabs)/index.tsx
import { View } from 'react-native';
import { TripCard } from '../../components/TripCard';

export default function HomeRoute() {
  return (
    <View style={{ padding: 16 }}>
      <TripCard destination="Jaipur" days={3} />
    </View>
  );
}
```

```tsx
// components/TripCard.tsx
import { Text, View } from 'react-native';

export function TripCard({ destination, days }: { destination: string; days: number }) {
  return <View><Text>{destination}</Text><Text>{days} days</Text></View>;
}
```

The relative import moves up two directories from `app/(tabs)` to the project root, then into `components`. If your template uses `src/app`, adjust the path or configure a consistent alias.

## Chapter Checkpoint

You are ready to continue when you can inspect a starter, make a checkpoint, remove sample content without breaking navigation, and choose a simple folder layout for your own code.

## References

- [Expo tutorial: project files](https://docs.expo.dev/tutorial/create-your-first-app/)
