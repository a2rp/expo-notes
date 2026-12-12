# Chapter 027 - Create Reusable Components and Organize Screens

As an app grows, placing every button, screen, and helper in one file makes it hard to understand. React Native lets you build small components and combine them into screens. A clear folder structure makes those pieces easier to find and reuse.

## 1. What is a component?

A component is a reusable function that returns part of the interface. It can be as small as a label or as large as a screen.

```tsx
import { Text } from "react-native";

export function WelcomeMessage() {
  return <Text>Welcome back!</Text>;
}
```

Use it inside another component:

```tsx
import { View } from "react-native";
import { WelcomeMessage } from "../components/WelcomeMessage";

export default function HomeScreen() {
  return (
    <View>
      <WelcomeMessage />
    </View>
  );
}
```

Component names begin with a capital letter. A lowercase name is treated like a built-in HTML-style tag and will not work as a custom React component.

## 2. Split by responsibility

Each component should have a clear job. For example, a profile screen can use a reusable avatar and a separate profile summary:

```text
ProfileScreen
├── Avatar
├── ProfileSummary
└── FollowButton
```

The screen decides which components belong together. A component handles its own focused piece of UI. Splitting everything into tiny one-line components can add noise, so extract a component when it has a useful name, repeated use, or independent behavior.

## 3. Pass changing data through props

Props are inputs to a component. They let one component display different data without duplicating its markup.

```tsx
import { Text, View } from "react-native";

type GreetingProps = {
  name: string;
};

export function Greeting({ name }: GreetingProps) {
  return (
    <View>
      <Text>Hello, {name}!</Text>
    </View>
  );
}
```

Render it with different values:

```tsx
<Greeting name="Mina" />
<Greeting name="Ravi" />
```

The first renders “Hello, Mina!” and the second renders “Hello, Ravi!”. Props are read-only inputs: a child should not change the parent's prop value.

## 4. Pass event handlers as props

The parent often owns the action, while the child displays a button that calls it. A function prop connects the two:

```tsx
import { Pressable, Text } from "react-native";

type SaveButtonProps = {
  onSave: () => void;
};

export function SaveButton({ onSave }: SaveButtonProps) {
  return (
    <Pressable onPress={onSave} accessibilityRole="button">
      <Text>Save</Text>
    </Pressable>
  );
}
```

Parent:

```tsx
<SaveButton onSave={() => console.log("Saved") } />
```

The parent decides what “save” means. The button component can then be reused in several places.

## 5. Choose a simple folder structure

A small project might use:

```text
app/
  index.tsx
  settings.tsx
components/
  Greeting.tsx
  SaveButton.tsx
features/
  profile/
    ProfileScreen.tsx
    ProfileSummary.tsx
hooks/
  useExample.ts
```

Projects using file-based navigation may treat files inside the route folder as routes. Keep reusable UI outside route folders unless your router's conventions say otherwise. A feature folder can group a screen with components and logic used only by that feature.

There is no need to create every possible folder at the beginning. Add structure as the project needs it, and use names that explain what a file contains.

## 6. Keep screens easy to scan

A screen should show the main page structure. Move a chunk into a component when it has its own meaning or is repeated:

```tsx
export default function HomeScreen() {
  return (
    <View>
      <ScreenHeader title="My Garden" />
      <PlantList plants={plants} />
      <AddPlantButton onPress={addPlant} />
    </View>
  );
}
```

This is easier to scan than a screen containing many nested conditionals and repeated UI blocks. Keep state close to the component that uses it, and move it upward only when multiple children need to share it.

## 7. Avoid common component mistakes

- **Defining a component inside another component:** it is recreated on each render and can reset child state. Define reusable components at module scope.
- **Changing a prop:** props belong to the parent; pass a callback if a child needs to request a change.
- **Using unclear names:** `Item2` tells less than `PlantCard`.
- **Duplicating repeated markup:** extract a component when it improves consistency and clarity.
- **Over-fragmenting:** a component for a single static `<Text>` used once may not improve the code.
- **Forgetting list keys:** repeated components rendered in a list need stable keys.

## Worked example: a reusable task row

```tsx
import { Pressable, StyleSheet, Text, View } from "react-native";

type TaskRowProps = {
  title: string;
  completed: boolean;
  onToggle: () => void;
};

export function TaskRow({ title, completed, onToggle }: TaskRowProps) {
  return (
    <Pressable onPress={onToggle} accessibilityRole="checkbox" accessibilityState={{ checked: completed }}>
      <View style={styles.row}>
        <Text>{completed ? "✓" : "○"}</Text>
        <Text>{title}</Text>
      </View>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  row: { flexDirection: "row", gap: 12, padding: 12 },
});
```

The component receives the task title and status, and reports presses through `onToggle`. It does not store task data itself.

## Exercises with answers

### Exercise 1

Why does a custom React component name begin with a capital letter?

**Answer:** React uses capitalization to distinguish a custom component such as `<Greeting />` from a built-in lowercase tag.

### Exercise 2

Which is usually better: copy a card's markup five times, or create one `ProductCard` component and pass each product as props?

**Answer:** Create a reusable `ProductCard` when the cards share a structure. Props provide the values, while one component keeps the UI consistent.

### Exercise 3

Should a child component directly edit a `title` prop?

**Answer:** No. Props are read-only inputs. The parent can pass a callback if the child needs to request a change.

### Exercise 4

Where might you keep reusable components when the project uses a route folder for navigation?

**Answer:** Often in a `components/` folder outside the route folder, so reusable components are not accidentally interpreted as routes.

## Coding challenge: build a reusable book card

Create a `BookCard` component that receives a book title, author, and `onPress` callback. It should display the title and author and make the card tappable. Include a typed props definition and a short parent usage example.

### Solution

```tsx
import { Pressable, StyleSheet, Text, View } from "react-native";

type BookCardProps = {
  title: string;
  author: string;
  onPress: () => void;
};

export function BookCard({ title, author, onPress }: BookCardProps) {
  return (
    <Pressable onPress={onPress} accessibilityRole="button">
      <View style={styles.card}>
        <Text style={styles.title}>{title}</Text>
        <Text>by {author}</Text>
      </View>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  card: { padding: 16, borderRadius: 12, backgroundColor: "#eeeeee", gap: 6 },
  title: { fontSize: 18, fontWeight: "600" },
});
```

Example parent:

```tsx
<BookCard
  title="The Little Prince"
  author="Antoine de Saint-Exupéry"
  onPress={() => console.log("Open book details")}
/>
```

The parent can render several cards with different props. In a real app, the callback might navigate to a detail screen rather than print a message.

## Key takeaways

- Components package a focused piece of interface and behavior.
- Props pass data and callbacks from parent to child.
- Keep route screens, reusable components, and feature-specific code organized clearly.
- Extract repeated or meaningful UI, but avoid unnecessary tiny components.
- Keep data ownership in the parent or appropriate state layer.

## References

- [React Native components and APIs](https://reactnative.dev/docs/components-and-apis)
