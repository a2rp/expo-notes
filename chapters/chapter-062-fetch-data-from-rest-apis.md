# Chapter 062 - Fetch Data from REST APIs

Many apps show information held on a server. A client sends an HTTP request; the server returns a response, often containing JSON. In React Native, the built-in `fetch` function can make these requests.

## 1. Understand a request and response

A request usually has a URL, method, headers, and sometimes a body. A response has a status code, headers, and a body. `fetch` resolves when a response arrives, including error statuses such as 404. Therefore check `response.ok` yourself.

## 2. Make a GET request

```tsx
type Post = { id: number; title: string; body: string };

async function getPosts(): Promise<Post[]> {
  const response = await fetch('https://api.example.test/posts');
  if (!response.ok) {
    throw new Error(`Request failed with status ${response.status}`);
  }
  const data: unknown = await response.json();
  if (!Array.isArray(data)) throw new Error('Unexpected response format');
  return data as Post[];
}
```

The address here is an illustrative placeholder for code shape. Replace it with the service endpoint configured for your app. Validate API data instead of assuming every response matches a TypeScript type: TypeScript types disappear at runtime.

## 3. Load data in a screen

```tsx
function PostsScreen() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let active = true;
    getPosts()
      .then((value) => { if (active) setPosts(value); })
      .catch(() => { if (active) setError('Could not load posts. Try again.'); })
      .finally(() => { if (active) setLoading(false); });
    return () => { active = false; };
  }, []);

  if (loading) return <ActivityIndicator />;
  if (error) return <Text>{error}</Text>;
  return <FlatList data={posts} keyExtractor={(post) => String(post.id)}
    renderItem={({ item }) => <Text>{item.title}</Text>} />;
}
```

Import React hooks and React Native components in a real screen. The cleanup flag prevents an old request from updating a screen after it has been removed. For cancellable requests, pass an `AbortSignal` and abort it during cleanup.

## 4. Send JSON with POST

```tsx
type NewPost = { title: string; body: string };

async function createPost(input: NewPost) {
  const response = await fetch('https://api.example.test/posts', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
    body: JSON.stringify(input),
  });
  if (!response.ok) throw new Error(`Create failed (${response.status})`);
  return response.json();
}
```

The server may return no JSON body for some successful statuses. Check the API contract before calling `response.json()` unconditionally. A `204 No Content` response has no JSON document to parse.

## 5. Add authentication safely

For an authenticated request, attach a token in the header, not in the URL:

```tsx
async function getPrivateProfile(token: string) {
  const response = await fetch('https://api.example.test/profile', {
    headers: { Authorization: `Bearer ${token}`, Accept: 'application/json' },
  });
  if (response.status === 401) throw new Error('Sign-in is required.');
  if (!response.ok) throw new Error('Could not load profile.');
  return response.json();
}
```

Keep tokens out of logs, analytics, screenshots, and navigation parameters. Never embed a private server credential in the mobile app bundle: client applications can be inspected. A public client identifier is not the same as a secret.

## 6. Handle network and response errors

`fetch` can reject for network failures. It does not reject just because the server returned a 500 status. Handle both cases:

```tsx
try {
  const response = await fetch(endpoint);
  if (!response.ok) {
    if (response.status === 404) throw new Error('The item was not found.');
    if (response.status >= 500) throw new Error('The service is unavailable.');
    throw new Error(`Request failed (${response.status}).`);
  }
  const result = await response.json();
} catch (error) {
  // Distinguish a useful user message from internal diagnostics.
}
```

Check connectivity when helpful, but remember that a connectivity indicator can become stale. The request result is the final evidence. Do not expose raw stack traces or server internals to users.

## 7. Put API work behind a small service function

```tsx
const API_BASE = 'https://api.example.test'; // Replace for each environment.

async function apiGet<T>(path: string): Promise<T> {
  const response = await fetch(`${API_BASE}${path}`, { headers: { Accept: 'application/json' } });
  if (!response.ok) throw new Error(`GET failed (${response.status})`);
  return response.json() as Promise<T>;
}

const posts = await apiGet<Post[]>('/posts');
```

This helper is concise, but the generic type is only a compile-time promise. For untrusted API data, validate at runtime (for example, with explicit checks) before returning a typed value. Keep endpoint construction in one place and avoid duplicating error rules across screens.

## Exercises with answers

### Exercise 1

**Question:** Does a 404 response usually make `fetch` reject?

**Answer:** No. `fetch` resolves with a `Response`; check `response.ok` or `response.status` and handle the error.

### Exercise 2

**Question:** Which header describes a JSON request body?

**Answer:** `Content-Type: application/json`.

### Exercise 3

**Question:** Why not put a bearer token in the query string?

**Answer:** URLs can be captured in logs, histories, and diagnostics. Send it in the `Authorization` header and keep it out of logs.

### Exercise 4

**Question:** What should the screen show while the response is pending?

**Answer:** A loading indicator or clear loading message, followed by data or a useful error state.

## Coding challenge: fetch and filter a catalog

**Task:** Fetch a list of products, reject non-success responses, validate the minimal shape, and return only available products.

**Solved answer:**

```tsx
type Product = { id: string; name: string; available: boolean };

async function getAvailableProducts(): Promise<Product[]> {
  const response = await fetch('https://api.example.test/products');
  if (!response.ok) throw new Error(`Products request failed (${response.status})`);
  const data: unknown = await response.json();
  if (!Array.isArray(data)) throw new Error('Products response must be a list.');

  const valid = data.filter((item): item is Product =>
    typeof item?.id === 'string' && typeof item?.name === 'string' &&
    typeof item?.available === 'boolean');
  return valid.filter((product) => product.available);
}
```

The sample address is illustrative and should be replaced by the actual service endpoint. Invalid entries are discarded; a stricter app may instead reject the entire response and report a data-contract error.

## Key takeaways

- `fetch` supports HTTP methods, headers, JSON bodies, and response parsing.
- Check status explicitly; HTTP error statuses do not automatically reject the promise.
- Show loading, success, empty, and failure states in the interface.
- Validate runtime data and never expose private credentials in URLs or app code.

## References

- [Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
