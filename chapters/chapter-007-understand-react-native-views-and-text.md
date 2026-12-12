# Chapter 007 — Understand React Native Views and Text

`View` and `Text` are the basic building blocks of most React Native screens. A `View` groups elements and participates in layout. A `Text` displays words and can contain other text. `Pressable` makes an area respond to a user's touch.

## Learning Goals

- Choose between `View`, `Text`, and `Pressable`.
- Nest components to express a screen hierarchy.
- Display dynamic strings and numbers safely.
- Style text and build readable content groups.
- Add accessible labels to interactive areas.

## `View`: A Layout Container

A `View` can hold other views and controls. It is commonly used for a page, card, row, or group.

```tsx
import { Text, View } from 'react-native';

export function ProfileSummary() {
  return (
    <View>
      <Text>Asha Ranjan</Text>
      <Text>Learning mobile development</Text>
    </View>
  );
}
```

Think of nested views as boxes inside boxes. Each level can group related pieces, receive layout styles, or have a background. Do not add extra containers without a reason; a clear, shallow tree is easier to maintain.

## `Text`: Display Words and Values

On native platforms, visible text belongs inside a `Text` component. JavaScript values go inside curly braces:

```tsx
const unread = 4;

export function InboxMessage() {
  return <Text>You have {unread} unread messages.</Text>;
}
```

For values that need formatting, calculate the text before rendering:

```tsx
const price = 7.5;
const formattedPrice = `$${price.toFixed(2)}`;

<Text>Price: {formattedPrice}</Text>
```

`toFixed(2)` returns a string with two decimal places, so the screen shows `$7.50`.

### Nested Text

Nested `Text` elements let part of a sentence have a different style or be interactive:

```tsx
<Text>
  By continuing, you accept the <Text style={{ fontWeight: '700' }}>app rules</Text>.
</Text>
```

The phrase `app rules` remains part of the sentence but can have its own style. If it must respond to a tap, use a nested `Text` with an `onPress` handler and give the action an accessible meaning.

## Build a Screen from Small Groups

```tsx
import { StyleSheet, Text, View } from 'react-native';

export function WeatherSummary() {
  return (
    <View style={styles.screen}>
      <View style={styles.card}>
        <Text style={styles.city}>Pune</Text>
        <Text style={styles.temperature}>28°</Text>
        <Text style={styles.detail}>Partly cloudy · High 30° · Low 21°</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, justifyContent: 'center', padding: 20 },
  card: { padding: 20, borderRadius: 16, backgroundColor: '#e0f2fe' },
  city: { fontSize: 20, fontWeight: '600' },
  temperature: { fontSize: 56, fontWeight: '300' },
  detail: { color: '#334155' },
});
```

The outer `View` represents the screen's content area. The inner `View` groups one weather summary. The text hierarchy helps the most important value stand out.

## `Pressable`: Make an Area Interactive

`Pressable` responds to presses and can also show pressed feedback. Use it for custom buttons, cards, and rows that perform an action.

```tsx
import { Pressable, Text } from 'react-native';

export function FavoriteControl() {
  return (
    <Pressable
      accessibilityRole="button"
      accessibilityLabel="Add this place to favorites"
      onPress={() => console.log('Favorite pressed')}
      style={({ pressed }) => ({
        padding: 14,
        opacity: pressed ? 0.65 : 1,
      })}
    >
      <Text>♡ Save place</Text>
    </Pressable>
  );
}
```

`style` can receive a function. It receives the `pressed` state so the component can look different while a finger is touching it. For a small standard action, React Native's `Button` can be simpler. For a custom visual design, use `Pressable` and provide an accessible role and label.

### Example: A Clickable List Row

```tsx
import { Pressable, Text } from 'react-native';

type PlaceRowProps = { name: string; onOpen: () => void };

function PlaceRow({ name, onOpen }: PlaceRowProps) {
  return (
    <Pressable
      onPress={onOpen}
      accessibilityRole="button"
      accessibilityLabel={`Open ${name}`}
      style={({ pressed }) => ({ padding: 16, backgroundColor: pressed ? '#e2e8f0' : 'white' })}
    >
      <Text>{name}</Text>
    </Pressable>
  );
}
```

The parent supplies `onOpen`. The row does not need to know whether the action navigates, opens a modal, or loads more details.

## Show Different Content for Different Values

```tsx
function DownloadStatus({ ready }: { ready: boolean }) {
  return (
    <View>
      <Text>{ready ? 'Download complete' : 'Download in progress'}</Text>
      {!ready && <Text>Please keep the app open.</Text>}
    </View>
  );
}
```

The ternary operator chooses one of two values. The `&&` expression displays the second element only when `ready` is false. Avoid overly complex expressions inside JSX; calculate a value above the return statement if the logic is hard to read.

## Readability and Accessibility Basics

- Give text enough contrast against its background.
- Use clear labels, not unexplained abbreviations.
- Do not communicate success or failure only by color; include words or a suitable icon label.
- Give custom pressable controls `accessibilityRole` and `accessibilityLabel`.
- Keep important text readable when a user increases system font size.
- Make the entire intended action area pressable, not only a tiny icon.

## Common Mistakes

- **Using `View` to display plain words:** wrap words in `Text`.
- **Using HTML tags in native JSX:** use React Native components.
- **Making a view clickable without a label:** add an accessible role and name.
- **Putting a number directly in a layout without formatting:** decide how many decimal places or which unit the user should see.
- **Making every nested element a separate component:** group only when it improves reuse or clarity.
- **Using a tiny icon as the only press target:** make the interactive area comfortable to tap.

## Exercises — With Answers

### 1. Which component should group a title and subtitle?

**Answer:** A `View` can group them, with each visible string inside a `Text`.

### 2. What will `{(12.5).toFixed(2)}` display?

**Answer:** `12.50` as a string.

### 3. Which component is useful for a custom tappable card?

**Answer:** `Pressable`, with an `onPress` handler and an accessible role and label.

### 4. Why is this invalid in a native screen: `<View>Saved</View>`?

**Answer:** Plain text must be inside `Text`: `<View><Text>Saved</Text></View>`.

### 5. What can a `Pressable` style function inspect?

**Answer:** It receives press state, including whether the user is currently pressing the area, which can be used for feedback styling.

### 6. Give an accessible label for a heart icon that adds a saved item.

**Answer:** `Add this item to saved places` is clearer than `heart` or `icon`.

## Coding Challenge — A Notification Card

Build a notification card with a title, body, unread indicator, and a press action. The action should be announced as a button and the unread state must be readable without relying only on color.

### Solution

```tsx
import { Pressable, StyleSheet, Text, View } from 'react-native';

type NotificationCardProps = {
  title: string;
  message: string;
  unread: boolean;
  onOpen: () => void;
};

export function NotificationCard({
  title,
  message,
  unread,
  onOpen,
}: NotificationCardProps) {
  return (
    <Pressable
      accessibilityRole="button"
      accessibilityLabel={`${unread ? 'Unread notification' : 'Notification'}: ${title}`}
      onPress={onOpen}
      style={({ pressed }) => [styles.card, pressed && styles.pressed]}
    >
      <View style={styles.row}>
        <Text style={styles.title}>{title}</Text>
        {unread && <Text style={styles.badge}>Unread</Text>}
      </View>
      <Text>{message}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  card: { padding: 16, margin: 12, borderRadius: 12, backgroundColor: '#fff' },
  row: { flexDirection: 'row', justifyContent: 'space-between', marginBottom: 8 },
  title: { fontSize: 18, fontWeight: '700' },
  badge: { color: '#7c2d12', fontWeight: '700' },
  pressed: { opacity: 0.7 },
});
```

Example use:

```tsx
<NotificationCard
  title="Trip reminder"
  message="Your train leaves tomorrow at 9:00."
  unread
  onOpen={() => console.log('Open reminder')}
/>
```

The word `Unread` makes the state understandable without color. Replace the log statement with navigation or a detail action in a real screen.

## Chapter Checkpoint

You are ready to continue when you can build a screen by nesting `View` containers, display strings inside `Text`, and make a custom action with an accessible `Pressable`.

## References

- [React Native core components](https://reactnative.dev/docs/components-and-apis)
