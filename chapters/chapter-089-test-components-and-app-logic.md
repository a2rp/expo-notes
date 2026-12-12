# Chapter 089 - Test Components and App Logic

Tests give fast feedback when a function or screen changes. A useful test checks behavior a person relies on, rather than duplicating the component's internal implementation. Expo apps can use Jest with React Native Testing Library for unit and component tests.

## 1. Test a pure function

Pure functions are simple to test because the same input produces the same output without a device or network.

```tsx
export function formatCount(count: number): string {
  if (!Number.isFinite(count) || count < 0) return '0 items';
  return `${count} ${count === 1 ? 'item' : 'items'}`;
}
```

```tsx
describe('formatCount', () => {
  it('uses singular for one', () => expect(formatCount(1)).toBe('1 item'));
  it('uses plural for many', () => expect(formatCount(3)).toBe('3 items'));
  it('handles negative values', () => expect(formatCount(-2)).toBe('0 items'));
});
```

## 2. Test component behavior

React Native Testing Library encourages tests based on visible UI and user actions.

```tsx
render(<Counter />);
expect(screen.getByText('Count: 0')).toBeTruthy();
fireEvent.press(screen.getByRole('button', { name: 'Increase' }));
expect(screen.getByText('Count: 1')).toBeTruthy();
```

Use accessible roles and labels in components; they help both tests and real users. Avoid asserting private state variables or exact component tree structure unless that is the behavior contract.

## 3. Test asynchronous states

Mock the API boundary, not the fetch implementation everywhere. Test loading, success, empty, and failure states. Wait for asynchronous UI updates before asserting.

```tsx
it('shows results after loading', async () => {
  mockListItems.mockResolvedValue([{ id: 'a', title: 'Read' }]);
  render(<ItemsScreen />);
  expect(screen.getByText('Loading items')).toBeTruthy();
  expect(await screen.findByText('Read')).toBeTruthy();
});
```

Keep mocks aligned with real response shapes. A mock that returns impossible data can make tests misleading.

## 4. Test error and retry behavior

```tsx
it('offers retry after a request fails', async () => {
  mockListItems.mockRejectedValueOnce(new Error('offline'));
  render(<ItemsScreen />);
  expect(await screen.findByText('Could not load items.')).toBeTruthy();
  expect(screen.getByRole('button', { name: 'Retry' })).toBeTruthy();
});
```

Test that user-facing messages are useful and that a retry actually calls the data function again.

## 5. Keep tests reliable

- Reset mocks between tests so one case does not affect another.
- Avoid fixed long sleeps; wait for an observable condition.
- Do not depend on network access or real device permissions in unit tests.
- Mock native modules only at the boundary that needs them.
- Cover important edge cases such as empty input, duplicate taps, and failed storage.
- Keep each test focused on one outcome.

## 6. What unit tests cannot prove

Unit and component tests do not prove a camera works on a physical device or a native build is correctly signed. Combine them with integration/end-to-end tests and device checks for important platform features.

## Exercises with answers

### Exercise 1

**Question:** What makes a pure function easy to test?

**Answer:** It has no hidden side effects, and its output depends only on its input.

### Exercise 2

**Question:** Should a component test inspect a private `count` state variable?

**Answer:** Usually no. Assert the visible count and the outcome of a user action.

### Exercise 3

**Question:** Why mock the API in a component test?

**Answer:** It makes the test deterministic and independent of network availability or changing server data.

### Exercise 4

**Question:** Can a passing component test prove a camera works on a real device?

**Answer:** No. Device and native behavior needs integration or manual testing on appropriate hardware/builds.

## Coding challenge: test a toggle

**Task:** Write a component that toggles “Off” to “On” and a test for the visible behavior.

**Solved component:**

```tsx
function ToggleExample() {
  const [on, setOn] = useState(false);
  return <Pressable accessibilityRole="button" accessibilityLabel="Toggle"
    onPress={() => setOn((value) => !value)}>
    <Text>{on ? 'On' : 'Off'}</Text>
  </Pressable>;
}
```

**Solved test:**

```tsx
it('toggles the visible value', () => {
  render(<ToggleExample />);
  expect(screen.getByText('Off')).toBeTruthy();
  fireEvent.press(screen.getByRole('button', { name: 'Toggle' }));
  expect(screen.getByText('On')).toBeTruthy();
});
```

The test describes what a user sees and does, so the implementation can later change without rewriting the behavior expectation.

## Key takeaways

- Test pure business logic and visible user outcomes.
- Cover loading, success, empty, and failure behavior for async screens.
- Mock external boundaries and wait for state changes instead of sleeping blindly.
- Combine automated tests with real-device checks for native capabilities.

## References

- [Expo unit testing](https://docs.expo.dev/develop/unit-testing/)
