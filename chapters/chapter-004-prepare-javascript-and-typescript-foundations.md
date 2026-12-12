# Chapter 004 — Prepare JavaScript and TypeScript Foundations

Expo screens are written in JavaScript or TypeScript. You do not need to master every language feature before building a screen, but a few ideas appear constantly: values, variables, functions, arrays, objects, conditions, and asynchronous work.

## Learning Goals

- Store values with `const` and `let`.
- Work with strings, numbers, booleans, arrays, and objects.
- Write functions and use return values.
- Read basic TypeScript annotations and union types.
- Understand why network requests use `async` and `await`.

## Values and Variables

Use `const` when the variable should not be reassigned. Use `let` when its value must change. Avoid `var` in new code because its older scoping rules can be confusing.

```ts
const appName = 'Trail Notes';
const maxTrips = 12;
const isOnline = true;
let completedTrips = 0;

completedTrips = completedTrips + 1;
console.log(appName, completedTrips, isOnline);
```

`const` prevents reassignment of the variable; it does not freeze an object or array stored in that variable. TypeScript can also infer types from the initial value.

```ts
const title = 'Home'; // inferred as string
let score = 0;        // inferred as number
score = 10;           // valid
// score = 'ten';     // TypeScript error
```

## Common Data Types

| Type | Example | Typical use |
| --- | --- | --- |
| `string` | `'Hello'` | Labels, names, IDs |
| `number` | `42`, `3.5` | Counts, measurements |
| `boolean` | `true` | On/off or yes/no state |
| array | `['red', 'blue']` | Ordered collections |
| object | `{ id: 1, name: 'Asha' }` | A record with named fields |
| `null` | `null` | An intentionally empty value |
| `undefined` | `undefined` | A value not supplied or not found |

Do not treat the number `0`, empty string `''`, `false`, `null`, and `undefined` as the same thing. They mean different things and can produce different behavior in conditions.

## Functions

A function groups steps under a name. It can accept inputs (parameters) and return an output.

```ts
function addTax(price: number, taxRate: number): number {
  return price + price * taxRate;
}

const total = addTax(100, 0.1);
console.log(total); // 110
```

An arrow function is another common form:

```ts
const double = (value: number): number => value * 2;

double(4); // 8
```

If a function performs work but does not return a value, its return type can be `void`:

```ts
function printReminder(message: string): void {
  console.log(`Reminder: ${message}`);
}
```

## Arrays and Objects

An array stores an ordered list. `map` creates a transformed list, `filter` keeps matching items, and `find` returns the first matching item or `undefined`.

```ts
const prices = [4, 8, 12];
const discounted = prices.map((price) => price * 0.9);
const affordable = prices.filter((price) => price <= 8);
const firstLargePrice = prices.find((price) => price > 10);

console.log(discounted);      // [3.6, 7.2, 10.8]
console.log(affordable);      // [4, 8]
console.log(firstLargePrice); // 12
```

Objects group values by field name:

```ts
type Book = {
  id: string;
  title: string;
  isRead: boolean;
};

const book: Book = {
  id: 'b-01',
  title: 'Small Steps',
  isRead: false,
};

console.log(book.title); // Small Steps
```

Update an object by making a new object with the spread syntax:

```ts
const updatedBook = { ...book, isRead: true };
```

This pattern is useful in React because replacing state with a new array or object helps React notice that data changed.

## Conditions and Safe Defaults

```ts
const unreadCount = 3;

if (unreadCount > 0) {
  console.log(`You have ${unreadCount} unread books.`);
} else {
  console.log('You are all caught up.');
}
```

Use `??` to provide a default only when a value is `null` or `undefined`:

```ts
const suppliedName: string | undefined = undefined;
const displayName = suppliedName ?? 'Guest';
console.log(displayName); // Guest
```

The `||` operator also treats `''`, `0`, and `false` as missing. That can be useful, but it is not always what you want:

```ts
const quantity = 0;
const safeQuantity = quantity ?? 1; // 0, because zero is valid
```

## TypeScript: Describe the Shape of Data

TypeScript catches many mistakes before the app runs. Use types for props, API records, and values with more than one possible form.

```ts
type ScreenStatus = 'loading' | 'ready' | 'error';

function statusMessage(status: ScreenStatus): string {
  if (status === 'loading') return 'Loading your profile…';
  if (status === 'error') return 'Could not load your profile.';
  return 'Profile ready.';
}
```

The allowed values are limited to three strings. Passing `'complete'` would be a type error until you add it to `ScreenStatus`.

Optional fields use `?`:

```ts
type Profile = {
  id: string;
  name: string;
  avatarUrl?: string;
};

const profile: Profile = { id: 'p1', name: 'Asha' };
```

Before using an optional value, supply a fallback or check that it exists:

```ts
const label = profile.avatarUrl ? 'Photo added' : 'No photo yet';
```

## Asynchronous Work

Network requests and some device operations take time. `await` pauses the current async function until a promise settles; it does not freeze the entire app.

```ts
type Message = { id: number; text: string };

async function loadMessages(): Promise<Message[]> {
  const response = await fetch('https://example.invalid/messages');
  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }
  return (await response.json()) as Message[];
}
```

This is a shape example, not a real service address. A real app needs a valid API endpoint. Always handle failures in the caller:

```ts
try {
  const messages = await loadMessages();
  console.log(messages.length);
} catch (error) {
  console.log('Could not load messages', error);
}
```

## Exercises — With Answers

### 1. Which keyword should usually declare a value that will not be reassigned?

**Answer:** `const`.

### 2. What does `map` do to an array?

**Answer:** It calls a function for each item and returns a new array containing the function's results.

### 3. What is the result of `0 ?? 5`?

**Answer:** `0`, because nullish coalescing uses the fallback only for `null` or `undefined`.

### 4. Write a function that returns the first character of a word.

**Answer:**

```ts
function firstCharacter(word: string): string {
  return word[0] ?? '';
}
```

### 5. Why should an API request be inside error handling?

**Answer:** Requests can fail because of network problems, server errors, invalid data, or timeouts. Error handling lets the app show a useful failure state rather than crash or remain stuck.

### 6. What does `avatarUrl?: string` mean?

**Answer:** The property is optional. A `Profile` object may contain a string `avatarUrl`, or it may omit that property.

## Coding Challenge — Shopping Basket Total

Create a typed list of basket items. Calculate the subtotal, apply a discount only when the subtotal is at least 50, and return the final amount rounded to two decimal places.

### Solution

```ts
type BasketItem = {
  name: string;
  price: number;
  quantity: number;
};

function calculateTotal(items: BasketItem[]): number {
  const subtotal = items.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0,
  );
  const discount = subtotal >= 50 ? subtotal * 0.1 : 0;
  return Number((subtotal - discount).toFixed(2));
}

const basket: BasketItem[] = [
  { name: 'Notebook', price: 12.5, quantity: 2 },
  { name: 'Pen set', price: 8, quantity: 4 },
];

console.log(calculateTotal(basket)); // 51.3
console.log(calculateTotal([]));     // 0
```

The subtotal is `57`, so the 10% discount is `5.70` and the final amount is `51.3`. The empty basket produces zero.

Try changing the rule to give a fixed discount, then add a test for a basket just below the discount threshold.

## Chapter Checkpoint

You are ready to continue when you can read a typed function, create an object type, transform an array, use a safe default, and explain why asynchronous requests need loading and error handling.

## References

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
