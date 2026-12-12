# Chapter 064 - Cache Server Data and Synchronize Changes

A cache keeps a recent copy of data so a screen can load quickly or remain useful offline. A cache is not the source of truth: the server may change after the copy was saved. Good apps define when cached data is fresh, how it is refreshed, and what happens to edits made offline.

## 1. Separate remote, cached, and UI state

- **Remote data** is the server's current version.
- **Cached data** is a local copy used for quick display or offline access.
- **UI state** includes a search field, selected tab, or expanded panel.

Do not persist every UI detail or assume local cached data is always current. Include metadata such as when the last successful refresh occurred.

```tsx
type CacheRecord<T> = { savedAt: number; value: T };
```

## 2. Read cache first, refresh next

The stale-while-revalidate pattern displays a saved result immediately, then requests a newer copy.

```tsx
async function loadCatalogScreen() {
  const cached = await readCatalogCache();
  if (cached) setItems(cached.value); // Quick first paint.

  try {
    const fresh = await fetchCatalog();
    await writeCatalogCache({ savedAt: Date.now(), value: fresh });
    setItems(fresh);
    setError(null);
  } catch {
    if (!cached) setError('Catalog is unavailable.');
    else setOfflineNotice('Showing saved results. Refresh when connected.');
  }
}
```

This is a flow sketch: define the state setters and cache functions in the screen/data module. If the cached value is missing, malformed, or expired, treat it as absent.

## 3. Choose a cache lifetime

A time-to-live (TTL) describes how long data may be considered fresh. A short TTL suits changing inventory; a longer TTL may suit a rarely changing reference list. Freshness is a product decision, not a universal number.

```tsx
function isFresh(savedAt: number, ttlMs: number) {
  return Date.now() - savedAt < ttlMs;
}
```

Even a fresh cache can be wrong if the server changes unexpectedly. Important actions should be validated by the server.

## 4. Queue offline edits

If a user can edit while offline, store a pending operation locally, then sync it later. Represent operations with stable IDs and an explicit status.

```tsx
type PendingChange = {
  operationId: string;
  recordId: string;
  kind: 'rename';
  newName: string;
  createdAt: number;
  status: 'pending' | 'failed';
};
```

On reconnection, send pending changes in a safe order. Remove or mark each operation only after the server confirms success. Keep failed operations visible and provide a retry or conflict-resolution path.

## 5. Prevent duplicate writes

The client may lose a response after the server has already processed an operation. A retry can duplicate the action. For operations such as creating a payment or order, use a server-supported idempotency key. A stable operation ID lets the server recognize the same request repeated.

```tsx
await fetch(endpoint, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'Idempotency-Key': change.operationId },
  body: JSON.stringify(change),
});
```

This header only helps if the server implements it. Client-generated metadata does not make an operation idempotent by itself.

## 6. Resolve conflicts

Suppose a person changes a profile name offline while another device changes the same name. Possible policies include:

- server wins and the app displays the latest remote value;
- last update wins using comparable server timestamps;
- ask the user to choose between versions;
- merge non-overlapping fields.

Choose a policy based on the data. Avoid comparing device clocks as if they were perfectly synchronized. A server version number or updated timestamp is more reliable for conflict detection.

## 7. Organize a data repository

Keep API calls, cache persistence, and mapping logic in a small repository module. Components can call a method such as `getCatalog({ refresh: true })` without knowing storage keys or SQL details. This makes loading rules consistent and easier to test.

```tsx
async function getCatalog() {
  const cache = await catalogStore.read();
  if (cache && isFresh(cache.savedAt, 5 * 60_000)) return cache.value;
  const latest = await catalogApi.list();
  await catalogStore.write({ savedAt: Date.now(), value: latest });
  return latest;
}
```

Use an appropriate persistence layer for the amount and structure of data. A tiny response may fit a simple key-value record; larger searchable data usually calls for a database.

## Exercises with answers

### Exercise 1

**Question:** Is a cached server response guaranteed to be current?

**Answer:** No. It is a saved copy. Revalidate based on freshness rules and let the server confirm important operations.

### Exercise 2

**Question:** When should a queued change be removed?

**Answer:** After the server confirms it succeeded, or after the user explicitly discards it. A failed request should not silently erase the user's work.

### Exercise 3

**Question:** Does adding an idempotency header make POST retries safe without server support?

**Answer:** No. The server must recognize and enforce the key.

### Exercise 4

**Question:** What is stale-while-revalidate?

**Answer:** Show a cached result quickly, then fetch and display a fresh result when available.

## Coding challenge: test cache freshness

**Task:** Given `savedAt` and `ttlMs`, decide whether the cache is fresh. Missing/invalid timestamps must be treated as stale.

**Solved answer:**

```tsx
function isCacheFresh(savedAt: unknown, ttlMs: number, now = Date.now()): boolean {
  if (typeof savedAt !== 'number' || !Number.isFinite(savedAt)) return false;
  if (!Number.isFinite(ttlMs) || ttlMs < 0) return false;
  const age = now - savedAt;
  return age >= 0 && age <= ttlMs;
}

// Example: isCacheFresh(9_000, 2_000, 10_000) returns true.
// Example: isCacheFresh(5_000, 2_000, 10_000) returns false.
```

Rejecting a timestamp in the future avoids calling a clock-skewed cache “fresh” indefinitely. For important server data, TTL is only a display optimization, not authorization.

## Key takeaways

- Cache improves speed and offline usability, but it can become stale.
- Show cached data deliberately and refresh it according to a clear policy.
- Keep offline edits in a durable queue until they are confirmed or discarded.
- Use server-backed idempotency and conflict rules for reliable synchronization.
- Separate data access from screen components to keep behavior consistent.

## References

- [TanStack Query caching](https://tanstack.com/query/latest/docs/framework/react/guides/caching)
