# Chapter 001 — Start Your Expo Learning Journey

Expo helps you build mobile and web apps with JavaScript or TypeScript and React Native. You write most of your app once, then run it on Android, iOS, and the web. This course begins with the basic ideas, then builds toward device features, testing, and releasing an app.

## What You Will Learn

- What you need before starting an Expo app.
- The normal edit, run, and check cycle.
- How to read a small screen component.
- How to practise safely and fix common beginner mistakes.

## A Simple Picture of the Work

An app is a set of screens and behaviors. A screen displays information; a behavior reacts to an action such as tapping a button. Expo starts the development tools and connects your source code to a phone, simulator, emulator, or web browser.

The everyday cycle is:

1. Change a small piece of code.
2. Save the file.
3. Let the running app refresh.
4. Try the screen and check the result.
5. Read any error, fix one cause, and try again.

For example, changing `Welcome` to `Hello, Sam!` is a code change. The visible text is the result. If the screen still shows the old text, check that you saved the right file and that the app is connected to the current project.

## Your First Project

Install a current Node.js LTS release, then open a terminal in the folder where you keep projects. Create and run a starter app:

```sh
npx create-expo-app@latest hello-expo
cd hello-expo
npx expo start
```

The first command creates a project named `hello-expo`. The second enters its folder. The third starts the development server and shows connection options. Use Expo Go on a compatible phone, or an installed Android emulator. An iOS simulator requires macOS; an iPhone can also be used for device testing.

When the app is running, keep the terminal open. Stop the server with `Ctrl+C`. If you change a file and nothing refreshes, first save it and check that your phone and computer can reach each other on the network.

## Read a Small Screen

Create a screen that displays a title and a helpful sentence:

```tsx
import { StyleSheet, Text, View } from 'react-native';

export default function HomeScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>My first Expo screen</Text>
      <Text>I am learning one small idea at a time.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    padding: 24,
  },
  title: {
    fontSize: 24,
    fontWeight: '700',
    marginBottom: 12,
  },
});
```

`View` is a layout container, similar to a box. `Text` displays words. A component is a JavaScript function that returns the UI description. The `styles` object keeps presentation rules together. `flex: 1` asks the container to use the available space; `justifyContent` and `alignItems` place its children.

### Example: Put a Value in Text

Values inside braces are JavaScript expressions:

```tsx
const learnerName = 'Asha';

export default function HomeScreen() {
  return <Text>Welcome, {learnerName}!</Text>;
}
```

The screen displays `Welcome, Asha!`. A string uses quotes in JavaScript, but the text between the JSX tags is ordinary text.

### Example: Make a Reusable Greeting

```tsx
function Greeting({ name }: { name: string }) {
  return <Text>Hello, {name}.</Text>;
}

export default function HomeScreen() {
  return (
    <View>
      <Greeting name="Mina" />
      <Greeting name="Dev" />
    </View>
  );
}
```

`Greeting` is reusable. The `name` prop supplies different data each time. Component names start with a capital letter so React can distinguish them from built-in tags.

### Example: Add a Tap Action

```tsx
import { Alert, Button, View } from 'react-native';

export default function HomeScreen() {
  return (
    <View>
      <Button
        title="Show message"
        onPress={() => Alert.alert('You tapped the button')}
      />
    </View>
  );
}
```

`onPress` receives a function. The function runs after a tap. Writing `onPress={Alert.alert('Hi')}` would call the function immediately while rendering; wrap the call in `() => ...` so it runs later.

## Learn in Small Steps

Keep a tiny practice app while studying. Change one thing at a time, run it, and observe. If a new library needs native code, it may require a development build instead of Expo Go. Later chapters explain the difference and the setup.

Useful habits:

- Read the full error message, including the file name and line number.
- Keep a working copy in Git before trying a large change.
- Use meaningful names such as `profileTitle` instead of `x`.
- Test on more than one screen size when layout matters.
- Do not put passwords, private tokens, or signing secrets in app source code.
- Check which Expo SDK and package versions the project uses before installing native libraries.

## Common Beginner Mistakes

| Mistake | Why it causes trouble | Better approach |
| --- | --- | --- |
| Using HTML tags such as `<div>` in a native screen | React Native uses its own components | Use `View`, `Text`, `Image`, and `Pressable` |
| Putting plain text directly inside `View` | Text must be inside a `Text` component | Wrap words in `<Text>...</Text>` |
| Forgetting to save a file | The running app may not reload the latest edit | Save, then check the app again |
| Installing a random version of a native package | It may not match the project's SDK | Use Expo's package installation command in a later setup step |
| Changing many files before running the app | It becomes harder to find the cause of an error | Make small changes and check each one |

## Exercises — With Answers

### 1. What does a component do?

**Answer:** A component is a reusable function that describes part of the user interface. It can receive props and return React Native elements such as `View` and `Text`.

### 2. Which component should contain visible words?

**Answer:** `Text`. For example, write `<Text>Good morning</Text>` rather than putting the words directly inside `View`.

### 3. What does `onPress={() => saveItem()}` mean?

**Answer:** It gives the button a function to run later when the user presses it. The arrow function prevents `saveItem()` from running during render.

### 4. Put these steps in order: run, edit, observe, save.

**Answer:** Edit, save, run or refresh, then observe. In practice, the server often stays running while you edit and save repeatedly.

### 5. Why should a learner change one thing at a time?

**Answer:** It makes cause and effect clearer. If an error appears after one small edit, that edit is the first place to inspect.

## Coding Challenge — A Learner Welcome Card

Create a screen with a learner's name, the next topic, and a short encouraging message. Keep the content in a reusable component and style it like a card.

### Solution

```tsx
import { StyleSheet, Text, View } from 'react-native';

type WelcomeCardProps = {
  name: string;
  nextTopic: string;
};

function WelcomeCard({ name, nextTopic }: WelcomeCardProps) {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Welcome, {name}!</Text>
      <Text>Next topic: {nextTopic}</Text>
      <Text style={styles.note}>Small steps make strong skills.</Text>
    </View>
  );
}

export default function HomeScreen() {
  return (
    <View style={styles.screen}>
      <WelcomeCard name="Asha" nextTopic="Views and Text" />
    </View>
  );
}

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: 'center',
    padding: 20,
    backgroundColor: '#eef2ff',
  },
  card: {
    padding: 20,
    borderRadius: 16,
    backgroundColor: '#ffffff',
    gap: 10,
  },
  title: {
    fontSize: 24,
    fontWeight: '700',
  },
  note: {
    color: '#4b5563',
    marginTop: 8,
  },
});
```

The solution uses a prop type, a reusable card, three text rows, and a parent screen. Try changing the name, next topic, card color, and spacing. Then check the result on your phone or emulator.

## Chapter Checkpoint

You are ready to continue when you can explain what a component is, use `View` and `Text`, pass a prop, attach an `onPress` handler, and run a project while checking the visible result.

## References

- [Expo documentation](https://docs.expo.dev/)
