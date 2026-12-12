# Chapter 063 - Handle Loading, Errors, Retries, and Offline States

Networks are slow, unavailable, or unpredictable. A polished app explains what is happening instead of showing a blank screen. Plan for loading, success, empty results, errors, retry, and offline use.

## 1. Model the screen states

For a simple screen, separate state values can work:

```tsx
const [items, setItems] = useState<Item[]>([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState<string | null>(null);
```

Render a clear state in order: loading, error with retry, empty result, then data. Do not show “empty” while the first request has not completed.

```tsx
if (loading) return <ActivityIndicator accessibilityLabel="Loading items" />;
if (error) return <ErrorPanel message={error} onRetry={loadItems} />;
if (items.length === 0) return <Text>No items yet.</Text>;
return <ItemList items={items} />;
```

For more complex flows, a discriminated union prevents impossible combinations such as `loading === true` and `error !== null`:

```tsx
type LoadState<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T[] }
  | { status: 'error'; message: string };
```

## 2. Write a reusable request function

```tsx
async function loadCatalog(signal?: AbortSignal): Promise<Item[]> {
  const response = await fetch('https://api.example.test/catalog', { signal });
  if (!response.ok) throw new Error(`Request failed (${response.status})`);
  const data: unknown = await response.json();
  if (!Array.isArray(data)) throw new Error('Unexpected catalog response.');
  return data as Item[]; // Validate the fields at runtime in production code.
}
```

Translate technical errors into friendly messages at the screen boundary. A timeout or server failure should not display a raw stack trace.

## 3. Retry carefully

Retries help with temporary failures, but repeated immediate requests can overload a service and drain a battery. Use a small limit and exponential backoff: each pause is longer than the previous one.

```tsx
const wait = (milliseconds: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, milliseconds));

async function withRetry<T>(operation: () => Promise<T>, attempts = 3): Promise<T> {
  let lastError: unknown;
  for (let attempt = 0; attempt < attempts; attempt += 1) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
      if (attempt < attempts - 1) await wait(400 * 2 ** attempt);
    }
  }
  throw lastError;
}
```

This gives waits of 400 ms and 800 ms for three total attempts. Do not blindly retry every error: a validation failure or an unauthorized response usually needs a different action. For writes, retries can duplicate an operation unless the server supports idempotency keys or another safe design.

## 4. Cancel a stale request

If a screen unmounts or a new search replaces an old one, cancel the request when possible. This prevents stale results from winning a race.

```tsx
useEffect(() => {
  const controller = new AbortController();
  setLoading(true);
  fetchItems(controller.signal)
    .then(setItems)
    .catch((error) => {
      if (error.name !== 'AbortError') setError('Could not load items.');
    })
    .finally(() => {
      if (!controller.signal.aborted) setLoading(false);
    });
  return () => controller.abort();
}, [searchTerm]);
```

An `AbortController` is especially useful for search input that changes quickly. Debounce searches so each keystroke does not trigger a request.

## 5. Offline behavior

An offline-aware screen can:

1. show the last successfully cached data;
2. display a small “offline” notice;
3. disable actions that require a connection or queue them safely;
4. refresh when connectivity returns or the user retries.

Connectivity status is only a hint: a device can appear online but still fail to reach a particular service. Always handle the actual request result. Store cached response data in a suitable local database or cache layer; do not treat a stale cache as fresh server truth.

## 6. Refresh and pull-to-refresh

Use a refresh state separate from initial loading so existing content stays visible during a refresh.

```tsx
const [refreshing, setRefreshing] = useState(false);

async function refresh() {
  setRefreshing(true);
  try {
    setItems(await fetchItems());
    setError(null);
  } catch {
    setError('Refresh failed. Your previous results are still shown.');
  } finally {
    setRefreshing(false);
  }
}
```

Keep the previous content on a refresh failure where possible. This is more helpful than replacing usable data with a full-screen error.

## Exercises with answers

### Exercise 1

**Question:** Why distinguish an empty result from loading?

**Answer:** Before the request completes, an empty array does not prove that the server has no items. Show loading until the result is known.

### Exercise 2

**Question:** What does exponential backoff do?

**Answer:** It increases the delay between retries, reducing rapid repeated traffic during temporary failures.

### Exercise 3

**Question:** Should a payment POST be retried automatically after a timeout?

**Answer:** Not blindly. The server may have processed it even though the response was lost. Use an idempotency mechanism or ask the service for operation status.

### Exercise 4

**Question:** Is an “online” connectivity flag proof that an API request will succeed?

**Answer:** No. It is a hint; the actual request can still fail because the server or route is unavailable.

## Coding challenge: load with bounded retry

**Task:** Make at most three GET attempts, wait 300 ms then 600 ms between attempts, and return a clear error after the final failure.

**Solved answer:**

```tsx
const pause = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms));

async function fetchWithTwoRetries<T>(request: () => Promise<T>): Promise<T> {
  for (let attempt = 0; attempt < 3; attempt += 1) {
    try {
      return await request();
    } catch (error) {
      if (attempt === 2) throw new Error('Could not load data after three attempts.');
      await pause(300 * 2 ** attempt);
    }
  }
  throw new Error('Unreachable retry state.');
}
```

The function accepts a request callback so the caller can pass a GET request. In production, inspect the error and avoid retrying failures that cannot succeed without user action.

## Key takeaways

- Represent loading, success, empty, and error states deliberately.
- Retry only a limited number of times with increasing delays.
- Be careful retrying writes that may have completed on the server.
- Cancel obsolete requests and preserve useful cached content offline.
- Treat connectivity status as a hint and handle every request outcome.

## References

- [TanStack Query guide](https://tanstack.com/query/latest/docs/framework/react/overview)
