# Chapter 012 — Explore the Expo Project Folder Structure

A project folder is easier to work in when each file has a clear role. Expo templates differ, so treat this chapter as a set of common patterns rather than a rule that every project must look identical. First understand the structure created by your template; reorganize only when it improves clarity.

## Learning Goals

- Recognize the main files in an Expo project.
- Understand the difference between route files and reusable components.
- Choose sensible locations for assets, data helpers, and shared logic.
- Use imports and relative paths safely.
- Keep generated dependencies and secrets out of source control.

## A Common Router Project

```text
hello-expo/
├── app/                      # route files and layouts
│   ├── _layout.tsx           # navigation configuration
│   └── index.tsx             # home route
├── assets/                   # images, fonts, and bundled media
├── components/               # reusable visual components
├── hooks/                    # reusable hooks
├── lib/                      # API clients and shared logic
├── constants/                # app-wide values and theme tokens
├── app.json                  # app configuration
├── package.json              # scripts and dependency declarations
├── package-lock.json         # exact npm dependency versions
└── tsconfig.json             # TypeScript settings
```

Your generated template may use `src/app`, `src/components`, or another structure. The important idea is to keep route definitions, reusable UI, assets, and project configuration easy to find.

## Route Files and Components Have Different Jobs

A route file represents a URL or navigation destination. It may compose smaller components:

```tsx
// app/index.tsx
import { Text, View } from 'react-native';
import { WelcomeCard } from '../components/WelcomeCard';

export default function HomeRoute() {
  return (
    <View>
      <Text>Home</Text>
      <WelcomeCard name="Asha" />
    </View>
  );
}
```

A reusable component can live outside the route folder:

```tsx
// components/WelcomeCard.tsx
import { Text, View } from 'react-native';

export function WelcomeCard({ name }: { name: string }) {
  return (
    <View>
      <Text>Welcome, {name}!</Text>
    </View>
  );
}
```

The route decides where the user is. The component describes a reusable part of the interface. Keep route files short by extracting a component when it has a clear responsibility or is reused.

## Place Assets in a Predictable Location

Store images and fonts with the source project, often in `assets/images` and `assets/fonts`. Import local assets so the bundler can include them:

```tsx
import { Image } from 'react-native';

export function AppMark() {
  return (
    <Image
      source={require('../assets/images/app-mark.png')}
      style={{ width: 80, height: 80 }}
      accessibilityLabel="App mark"
    />
  );
}
```

For a static asset, Metro needs to see a literal `require` path. A variable such as `require(imagePath)` cannot be resolved reliably at bundle time. For a remote image, use an object with a URL and explicit dimensions:

```tsx
<Image source={{ uri: photoUrl }} style={{ width: 160, height: 120 }} />
```

Remote images need network access and may need loading and error placeholders.

## Organize Shared Code by Responsibility

Example folders might include:

- `components/`: buttons, cards, headers, and repeated interface pieces.
- `hooks/`: reusable stateful behavior such as a custom online-status hook.
- `lib/`: API clients, formatting functions, and storage wrappers.
- `constants/`: immutable labels, colors, and configuration values.
- `types/`: shared TypeScript type definitions when they are used across files.

These folders are optional. A small project can start with only routes and assets. Add structure when multiple files need the same helper or a folder's purpose is clear.

## Imports and Path Choices

A relative import describes a path from the current file:

```ts
import { formatPrice } from '../lib/formatPrice';
```

Count parent folders carefully: `./` means the current folder and `../` means one folder up. Some projects configure path aliases such as `@/components/WelcomeCard`; use an alias only if TypeScript and the bundler are both configured for it.

When moving a file, update imports and route names deliberately. A file move can change a route or break a relative path.

## Configuration and Generated Files

- `app.json` or `app.config.ts` describes app identity and settings.
- `package.json` lists project dependencies and commands.
- The lockfile preserves exact dependency resolution.
- `node_modules/` contains downloaded packages and is recreated by the package manager.
- Native folders may be generated or directly maintained depending on the project's native workflow.
- `.env` files may contain local settings; never place secrets in a client app bundle.

Check the project's `.gitignore`. It should exclude generated folders, local caches, and secret environment files as appropriate. Do not assume every template uses the same ignore rules.

## Example: Split a Screen into Three Files

```text
app/
└── index.tsx
components/
└── TripCard.tsx
lib/
└── formatDate.ts
```

```ts
// lib/formatDate.ts
export function formatTripLength(days: number): string {
  return `${days} ${days === 1 ? 'day' : 'days'}`;
}
```

```tsx
// components/TripCard.tsx
import { Text, View } from 'react-native';
import { formatTripLength } from '../lib/formatDate';

export function TripCard({ destination, days }: { destination: string; days: number }) {
  return (
    <View>
      <Text>{destination}</Text>
      <Text>{formatTripLength(days)}</Text>
    </View>
  );
}
```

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

The date helper is independent of React Native, the card owns its visual structure, and the route assembles the screen.

## Common Mistakes

- **Moving routes without checking navigation behavior:** route paths come from file structure in a file-based router.
- **Putting every component in one huge screen file:** separate responsibilities when the screen becomes hard to scan.
- **Making dozens of empty folders at the start:** create folders when code needs them.
- **Using dynamic paths for static images:** use literal asset paths.
- **Committing `node_modules`:** keep dependencies reproducible with manifests and a lockfile.
- **Saving a private API key in `app.json` or JavaScript:** client-side values can be extracted from an app bundle.

## Exercises — With Answers

### 1. Where should a reusable card component usually live?

**Answer:** In a component folder, such as `components/TripCard.tsx`, outside the route file when that improves reuse or clarity.

### 2. What does a file in `app/` commonly represent in a file-based router project?

**Answer:** A route or navigation layout, based on its path and filename.

### 3. Why does `require(imagePath)` fail for a bundled local image?

**Answer:** The bundler needs to see a literal asset path while building the bundle; a runtime variable cannot be resolved the same way.

### 4. Which should be committed: `package-lock.json` or `node_modules/`?

**Answer:** Commit the lockfile for npm; do not normally commit the generated `node_modules/` folder.

### 5. Where could a pure price-formatting function live?

**Answer:** In a shared utility folder such as `lib/`, because it does not need to be inside a screen component.

### 6. Is it safe to add a private service key to a JavaScript file in a mobile app?

**Answer:** No. Values embedded in a client app can be extracted. Keep private keys on a trusted server and give the app only appropriately scoped public configuration.

## Coding Challenge — Organize a Saved Places Screen

Create a tiny file plan and implement the route, reusable row, and helper. The screen should show a place name and a formatted distance.

### Solution

```text
app/index.tsx
components/PlaceRow.tsx
lib/formatDistance.ts
```

```ts
// lib/formatDistance.ts
export function formatDistance(kilometers: number): string {
  return kilometers < 1
    ? `${Math.round(kilometers * 1000)} m away`
    : `${kilometers.toFixed(1)} km away`;
}
```

```tsx
// components/PlaceRow.tsx
import { Text, View } from 'react-native';
import { formatDistance } from '../lib/formatDistance';

export function PlaceRow({ name, distanceKm }: { name: string; distanceKm: number }) {
  return (
    <View style={{ padding: 14, gap: 4 }}>
      <Text style={{ fontSize: 18, fontWeight: '700' }}>{name}</Text>
      <Text>{formatDistance(distanceKm)}</Text>
    </View>
  );
}
```

```tsx
// app/index.tsx
import { View } from 'react-native';
import { PlaceRow } from '../components/PlaceRow';

export default function SavedPlacesRoute() {
  return (
    <View>
      <PlaceRow name="City Museum" distanceKm={0.45} />
      <PlaceRow name="Botanical Garden" distanceKm={3.2} />
    </View>
  );
}
```

The first row displays `450 m away`; the second displays `3.2 km away`. The helper can be tested separately from the UI.

## Chapter Checkpoint

You are ready to continue when you can locate the route, find its configuration, and decide where a reusable component, static asset, and pure helper belong.

## References

- [Expo project structure](https://docs.expo.dev/get-started/create-a-project/#whats-included-in-the-project)
