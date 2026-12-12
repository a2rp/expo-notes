# Chapter 022 — Use TypeScript in an Expo App

TypeScript adds type checking to JavaScript. It helps describe component props, route parameters, API data, and app state. TypeScript does not change how JavaScript runs on a phone; its checks run during development and build so many mistakes can be found earlier.

## Learning Goals

- Know when to use `.ts` and `.tsx` files.
- Type component props and event callbacks.
- Model loading, success, and error states.
- Narrow values before using them.
- Avoid hiding type errors with `any` or unnecessary assertions.

## `.ts` and `.tsx`

Use `.ts` for TypeScript without JSX, such as utility functions and data types. Use `.tsx` for a component file that contains JSX.

```text
lib/formatPrice.ts       # function, no JSX
components/PriceTag.tsx  # React Native elements in JSX
```

Expo templates commonly include TypeScript configuration. Inspect the generated `tsconfig.json` and follow its path aliases and compiler settings rather than replacing them without a reason.

## Type Props

```tsx
import { Text, View } from 'react-native';

type LessonCardProps = {
  title: string;
  durationMinutes: number;
  completed?: boolean;
};

export function LessonCard({
  title,
  durationMinutes,
  completed = false,
}: LessonCardProps) {
  return (
    <View>
      <Text>{title}</Text>
      <Text>{durationMinutes} minutes</Text>
      <Text>{completed ? 'Completed' : 'Not completed'}</Text>
    </View>
  );
}
```

TypeScript reports a mistake if the caller passes text for `durationMinutes`. Optional props should have a clear fallback if the component needs a value.

## Type Event Handlers

Usually, infer the type of an inline React Native event from the component prop:

```tsx
<TextInput
  value={email}
  onChangeText={(nextValue) => setEmail(nextValue)}
  keyboardType="email-address"
/>
```

If a handler is declared separately, write its input and output types:

```ts
const handleEmailChange = (nextValue: string): void => {
  setEmail(nextValue.trim());
};
```

For a callback prop, describe what it does rather than using a broad type:

```ts
type SaveButtonProps = {
  onSave: (itemId: string) => void;
};
```

## Model Screen States

A discriminated union prevents contradictory combinations such as “loading and loaded and failed” at the same time:

```ts
type LoadState<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

type Profile = { id: string; name: string };
const profileState: LoadState<Profile> = {
  status: 'success',
  data: { id: 'p1', name: 'Asha' },
};
```

Render the states with narrowing:

```tsx
function ProfileResult({ state }: { state: LoadState<Profile> }) {
  if (state.status === 'loading') return <Text>Loading profile…</Text>;
  if (state.status === 'error') return <Text>{state.message}</Text>;
  return <Text>Hello, {state.data.name}</Text>;
}
```

Inside the final branch, TypeScript knows `state` is a success state and `data` exists.

## Type API Data Carefully

Define the expected data shape:

```ts
type Place = {
  id: string;
  name: string;
  distanceKm: number;
};

async function fetchPlaces(): Promise<Place[]> {
  const response = await fetch('https://example.invalid/places');
  if (!response.ok) throw new Error('Places request failed');
  return (await response.json()) as Place[];
}
```

The example endpoint is a placeholder, and the type assertion does not validate the real server response. Data from a network is untrusted at runtime. For production, validate its shape before using it, especially if the API can change or return malformed data.

Do not use `any` just to silence a useful error. Prefer `unknown` when the shape is not yet known, then check it:

```ts
function readMessage(value: unknown): string {
  if (
    typeof value === 'object' && value !== null &&
    'message' in value && typeof value.message === 'string'
  ) {
    return value.message;
  }
  return 'An unexpected error occurred.';
}
```

## Type State and Defaults

```tsx
const [selectedPlaceId, setSelectedPlaceId] = useState<string | null>(null);
```

The value can be a string or `null`. Check before using it:

```tsx
{selectedPlaceId === null ? (
  <Text>Select a place.</Text>
) : (
  <Text>Selected place: {selectedPlaceId}</Text>
)}
```

State initial values often let TypeScript infer a type. Add an explicit type when the initial value alone is ambiguous, such as an empty array:

```tsx
const [places, setPlaces] = useState<Place[]>([]);
```

## Check Types in Your Workflow

Use the editor's diagnostics and the project scripts. A template may include a type-check command; check `package.json` before assuming its name.

```sh
npx tsc --noEmit
```

This command can check a TypeScript project when its configuration is set up for it. It does not replace launching the app: some runtime, native, and UI problems are not type errors.

## Common Mistakes

- Naming a JSX file `.ts` instead of `.tsx`.
- Using `any` for every API response.
- Assuming a type assertion validates downloaded JSON.
- Declaring a value non-null with `!` instead of checking it.
- Defining a prop with the wrong callback signature.
- Replacing the template's `tsconfig.json` and losing its project settings.

## Exercises — With Answers

### 1. Which extension should a component containing JSX use?

**Answer:** `.tsx`.

### 2. How do you type a state value that can be a string or empty?

**Answer:** `useState<string | null>(null)` is one clear choice; use `undefined` instead only if that matches the app's meaning.

### 3. Does `response.json() as Place[]` check every record at runtime?

**Answer:** No. It tells TypeScript to treat the value as that type, but it does not inspect the actual data.

### 4. Why is a union useful for loading states?

**Answer:** It allows only valid state shapes and lets TypeScript narrow fields based on the status.

### 5. What is a safer alternative to `any` for an unknown value?

**Answer:** Use `unknown`, then validate or narrow it before reading its properties.

### 6. What does `useState<Place[]>([])` tell TypeScript?

**Answer:** The state is an array of `Place`, even though its initial array is empty.

## Coding Challenge — Typed Search Results

Create a screen-state type and a component that shows loading, error, empty, or list content. The solution must not read `places` in a loading or error state.

### Solution

```tsx
import { Text, View } from 'react-native';

type Place = { id: string; name: string };
type SearchState =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'success'; places: Place[] };

export function SearchResults({ state }: { state: SearchState }) {
  if (state.status === 'loading') {
    return <Text>Searching…</Text>;
  }

  if (state.status === 'error') {
    return <Text>{state.message}</Text>;
  }

  if (state.places.length === 0) {
    return <Text>No places matched your search.</Text>;
  }

  return (
    <View>
      {state.places.map((place) => (
        <Text key={place.id}>{place.name}</Text>
      ))}
    </View>
  );
}
```

Example test data:

```tsx
<SearchResults state={{
  status: 'success',
  places: [{ id: 'p1', name: 'City Museum' }],
}} />
```

The status check narrows the union. Only the success state contains `places`; the error state contains a message instead.

## Chapter Checkpoint

You are ready to continue when you can type props, model screen states as a union, validate unknown values, and explain why TypeScript annotations do not validate a server response at runtime.

## References

- [Expo TypeScript guide](https://docs.expo.dev/guides/typescript/)
