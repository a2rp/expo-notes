# Chapter 005 — Understand React Components, Props, and State

React Native screens are built from components. A component is a function that receives inputs, called props, and returns a description of the interface. When information changes over time—such as a counter, selected tab, or typed search term—store it in state so React can render the screen again with the new value.

## Learning Goals

- Create function components and compose them into a screen.
- Pass values through typed props.
- Use state for values that change while the app runs.
- Render arrays with stable keys and show different UI for different data.
- Avoid common state and component mistakes.

## A Component Is a Reusable UI Function

```tsx
import { Text } from 'react-native';

function SectionTitle() {
  return <Text>Recent trips</Text>;
}
```

Component names begin with a capital letter. A component returns JSX. A component can use another component:

```tsx
import { Text, View } from 'react-native';

function SectionTitle() {
  return <Text style={{ fontSize: 20, fontWeight: '700' }}>Recent trips</Text>;
}

export default function TripsScreen() {
  return (
    <View>
      <SectionTitle />
      <Text>Your saved places appear here.</Text>
    </View>
  );
}
```

Small components help when a piece of UI has a clear purpose or appears in multiple places. Do not split every single `Text` into a separate file; keep related code easy to follow.

## Props: Give a Component Its Inputs

Props are values supplied by a parent. Treat props as read-only: create a new value in the parent instead of changing a prop inside the child.

```tsx
import { Text, View } from 'react-native';

type TripCardProps = {
  destination: string;
  days: number;
  isSaved?: boolean;
};

function TripCard({ destination, days, isSaved = false }: TripCardProps) {
  return (
    <View>
      <Text>{destination}</Text>
      <Text>{days} days</Text>
      <Text>{isSaved ? 'Saved' : 'Not saved yet'}</Text>
    </View>
  );
}

export default function TripsScreen() {
  return (
    <View>
      <TripCard destination="Jaipur" days={3} isSaved />
      <TripCard destination="Kochi" days={5} />
    </View>
  );
}
```

`isSaved` is optional, and its default value is `false`. The parent can show a `TripCard` for different destinations without duplicating its layout.

### Props Can Include Event Handlers

```tsx
import { Button } from 'react-native';

type SaveButtonProps = {
  onSave: () => void;
};

function SaveButton({ onSave }: SaveButtonProps) {
  return <Button title="Save trip" onPress={onSave} />;
}
```

The child receives a callback but does not need to know where the save logic lives. This keeps presentation and behavior easier to reuse.

## State: Remember a Changing Value

Use `useState` when a value changes because of user actions or asynchronous results. Calling its setter asks React to render the component with the new value.

```tsx
import { Button, Text, View } from 'react-native';
import { useState } from 'react';

export default function CounterScreen() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Trips planned: {count}</Text>
      <Button title="Add one" onPress={() => setCount(count + 1)} />
    </View>
  );
}
```

The pair `[count, setCount]` contains the current state and its update function. Do not write `count = count + 1`; changing a local variable does not tell React to refresh the screen.

For updates based on the previous value, use a function:

```tsx
setCount((previousCount) => previousCount + 1);
```

This is reliable when several updates happen close together because React gives the updater the latest previous value.

## State for Objects and Lists

Do not mutate a state object in place. Create a replacement:

```tsx
const [profile, setProfile] = useState({ name: 'Asha', city: 'Pune' });

function changeCity() {
  setProfile((current) => ({ ...current, city: 'Indore' }));
}
```

For arrays, return a new array with `map`, `filter`, or spread:

```tsx
const [places, setPlaces] = useState(['Jaipur', 'Kochi']);

function addPlace() {
  setPlaces((current) => [...current, 'Pune']);
}

function removeKochi() {
  setPlaces((current) => current.filter((place) => place !== 'Kochi'));
}
```

## Render a List of Components

```tsx
import { Text, View } from 'react-native';

type Place = { id: string; name: string };

function PlaceList({ places }: { places: Place[] }) {
  return (
    <View>
      {places.map((place) => (
        <Text key={place.id}>{place.name}</Text>
      ))}
    </View>
  );
}
```

The `key` helps React match each rendered item with the same item after a change. Use a stable identifier such as `place.id`; avoid using the list index when items can be inserted, removed, or reordered.

## Conditional UI

```tsx
function ResultMessage({ saved }: { saved: boolean }) {
  return <Text>{saved ? 'Your trip is saved.' : 'Save this trip to keep it.'}</Text>;
}
```

For a list that can be empty, tell the user what happened:

```tsx
{places.length === 0 ? (
  <Text>No places yet. Add your first place.</Text>
) : (
  <PlaceList places={places} />
)}
```

## Common Mistakes

- **Changing props:** props belong to the parent; ask the parent to update them with a callback.
- **Updating a plain variable instead of state:** React does not know it should rerender.
- **Mutating state with `push`:** create a new array, for example `[...items, newItem]`.
- **Using a changing array index as a key:** use stable IDs for items that can move.
- **Declaring a component inside another component unnecessarily:** it may be recreated during rendering and can make state behavior harder to understand.
- **Storing a value that can be calculated:** derive it from existing state rather than keeping two values that can disagree.

## Exercises — With Answers

### 1. What are props?

**Answer:** Props are read-only inputs a parent passes to a child component.

### 2. What is the purpose of `useState`?

**Answer:** It stores a value between renders and provides a setter that asks React to render again when the value changes.

### 3. Why is `setCount((value) => value + 1)` useful?

**Answer:** It calculates the next value from the latest previous value, which is safer when updates are queued or happen close together.

### 4. How do you add an item to an array stored in state?

**Answer:** Make a new array: `setItems((current) => [...current, newItem])`.

### 5. Why does a mapped list need a `key`?

**Answer:** The key lets React identify each item across renders so it can update, move, or remove the correct UI efficiently.

### 6. What should a screen show when a search returns no items?

**Answer:** A clear empty state, such as `No matching places. Try another search.`

## Coding Challenge — A Reusable Reading List

Build a component that displays books, allows one book to be added, and shows an empty message if no books are present. Use typed props for the book row and stable IDs.

### Solution

```tsx
import { Button, Text, View } from 'react-native';
import { useState } from 'react';

type Book = { id: number; title: string };

function BookRow({ book }: { book: Book }) {
  return <Text>• {book.title}</Text>;
}

export default function ReadingListScreen() {
  const [books, setBooks] = useState<Book[]>([
    { id: 1, title: 'A Small Beginning' },
  ]);

  function addBook() {
    const nextId = books.length + 1;
    setBooks((current) => [
      ...current,
      { id: nextId, title: `Practice Book ${nextId}` },
    ]);
  }

  return (
    <View style={{ padding: 20, gap: 12 }}>
      <Text style={{ fontSize: 22, fontWeight: '700' }}>Reading list</Text>
      {books.length === 0 ? (
        <Text>No books yet. Add your first one.</Text>
      ) : (
        books.map((book) => <BookRow key={book.id} book={book} />)
      )}
      <Button title="Add practice book" onPress={addBook} />
    </View>
  );
}
```

The parent owns the book state; `BookRow` only displays one book. For a production app, generate IDs with a reliable ID utility instead of `books.length + 1`, because deleting rows can cause duplicate IDs.

## Chapter Checkpoint

You are ready to continue when you can build a component, pass it typed props, store changing data with state, make immutable updates, and render a list with stable keys.

## References

- [React: passing props and state](https://react.dev/learn)
