# Chapter 059 - Persist Simple Data with AsyncStorage

React state disappears when an app process restarts. Persistent storage keeps suitable values on the device between launches. AsyncStorage is an asynchronous key-value store: a key identifies a string value. Use it for small, non-sensitive preferences and simple cached data, not passwords or large databases.

## 1. Install and import

Install the community package using the package manager that matches your Expo project, then restart the development server if required by the installation output.

```bash
npx expo install @react-native-async-storage/async-storage
```

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';
```

The methods return promises because device storage takes time. Call them with `await` inside an `async` function and handle failures.

## 2. Save and read a string

```tsx
const THEME_KEY = 'settings:theme';

async function saveTheme(theme: 'light' | 'dark') {
  await AsyncStorage.setItem(THEME_KEY, theme);
}

async function loadTheme(): Promise<'light' | 'dark' | null> {
  const saved = await AsyncStorage.getItem(THEME_KEY);
  return saved === 'light' || saved === 'dark' ? saved : null;
}
```

`getItem` returns `null` when a key has no stored value. Provide a sensible default in the interface:

```tsx
const theme = (await loadTheme()) ?? 'light';
```

Avoid assuming persisted data is valid forever. An older app version may have saved a different value, or data may be malformed.

## 3. Store objects as JSON

AsyncStorage stores strings. Convert objects with `JSON.stringify` and parse them when reading.

```tsx
type Preferences = { theme: 'light' | 'dark'; tipsEnabled: boolean };
const PREFERENCES_KEY = 'settings:preferences';

async function savePreferences(value: Preferences) {
  await AsyncStorage.setItem(PREFERENCES_KEY, JSON.stringify(value));
}

async function loadPreferences(): Promise<Preferences> {
  const raw = await AsyncStorage.getItem(PREFERENCES_KEY);
  if (raw === null) return { theme: 'light', tipsEnabled: true };

  try {
    const value: unknown = JSON.parse(raw);
    if (typeof value === 'object' && value !== null &&
        'theme' in value && (value.theme === 'light' || value.theme === 'dark') &&
        'tipsEnabled' in value && typeof value.tipsEnabled === 'boolean') {
      return { theme: value.theme, tipsEnabled: value.tipsEnabled };
    }
  } catch {
    // Invalid JSON is treated like missing preferences.
  }
  return { theme: 'light', tipsEnabled: true };
}
```

Parsing JSON proves only that the text is syntactically valid. Validate the shape and types before trusting it.

## 4. Load data in a component

Show a loading state while the asynchronous read is in progress. Ignore a late result after unmount so it cannot update an obsolete screen.

```tsx
function ThemeScreen() {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  const [ready, setReady] = useState(false);

  useEffect(() => {
    let active = true;
    loadTheme()
      .then((saved) => { if (active && saved) setTheme(saved); })
      .catch(() => { /* Keep the default when storage cannot be read. */ })
      .finally(() => { if (active) setReady(true); });
    return () => { active = false; };
  }, []);

  async function chooseTheme(next: 'light' | 'dark') {
    setTheme(next); // Update the UI immediately.
    try {
      await saveTheme(next);
    } catch {
      // In a real screen, show a message that the preference was not saved.
    }
  }

  if (!ready) return <Text>Loading preferences...</Text>;
  return <Button title={`Theme: ${theme}`} onPress={() => chooseTheme(theme === 'light' ? 'dark' : 'light')} />;
}
```

This example uses React hooks and React Native components; add their imports in a real file. Decide what the user should see if saving fails: immediate UI changes can be reverted or kept with a clear message.

## 5. Update, remove, and clear

Writing the same key replaces its previous value. Remove one setting with `removeItem`; `clear` removes every key owned by the storage container, so use it carefully.

```tsx
await AsyncStorage.setItem('onboarding:complete', 'true');
await AsyncStorage.removeItem('onboarding:complete');
// Usually avoid this in a multi-feature app:
// await AsyncStorage.clear();
```

Use namespaced keys such as `settings:theme` and `cart:draft`. A logout should remove only the relevant user data, not unrelated preferences.

## 6. Save a small list

```tsx
type RecentItem = { id: string; title: string };
const RECENTS_KEY = 'search:recent-items';

async function readRecents(): Promise<RecentItem[]> {
  const raw = await AsyncStorage.getItem(RECENTS_KEY);
  if (!raw) return [];
  try {
    const value: unknown = JSON.parse(raw);
    if (Array.isArray(value)) {
      return value.filter((item): item is RecentItem =>
        typeof item?.id === 'string' && typeof item?.title === 'string');
    }
  } catch { /* Use an empty list for invalid stored data. */ }
  return [];
}

async function addRecent(item: RecentItem) {
  const oldItems = await readRecents();
  const next = [item, ...oldItems.filter((old) => old.id !== item.id)].slice(0, 10);
  await AsyncStorage.setItem(RECENTS_KEY, JSON.stringify(next));
}
```

Keep lists small. For searchable records, relationships, large datasets, or frequent queries, choose a database instead.

## 7. Common mistakes and safety

- Forgetting `await` can make code continue before the write finishes.
- Parsing without `try/catch` can crash a screen when stored JSON is damaged.
- Storing a password or access token in ordinary preferences is unsafe. Use secure storage for secrets.
- Saving large media as base64 is inefficient. Store files using file-system APIs and persist only a small identifier or path where appropriate.
- Do not write on every keystroke without a reason; debounce or save at a clear point such as pressing Save.
- Storage is local to the device and is not automatically synchronized with a server.

## Exercises with answers

### Exercise 1

**Question:** What does `getItem('nickname')` return if the key is missing?

**Answer:** It resolves to `null`; show a default nickname rather than treating it as an error.

### Exercise 2

**Question:** Why stringify an object before storing it?

**Answer:** AsyncStorage values are strings, so `JSON.stringify(profile)` converts an object to storable text. Read it back with `JSON.parse` and validate its fields.

### Exercise 3

**Question:** Which is appropriate for AsyncStorage: a display preference or a private password?

**Answer:** A display preference. A private password must not be stored as ordinary key-value text; use a secure storage mechanism and follow the authentication design.

### Exercise 4

**Question:** Remove one draft without deleting saved theme preferences.

**Answer:** `await AsyncStorage.removeItem('draft:article');` Do not call `clear()` because it erases all keys.

## Coding challenge: remember a checklist

**Task:** Save a checklist of `{ id, label, checked }` records, load it after restart, and fall back to an empty list if stored JSON is invalid.

**Solved answer:**

```tsx
type CheckItem = { id: string; label: string; checked: boolean };
const CHECKLIST_KEY = 'checklist:v1';

async function saveChecklist(items: CheckItem[]) {
  await AsyncStorage.setItem(CHECKLIST_KEY, JSON.stringify(items));
}

async function loadChecklist(): Promise<CheckItem[]> {
  const raw = await AsyncStorage.getItem(CHECKLIST_KEY);
  if (raw === null) return [];
  try {
    const value: unknown = JSON.parse(raw);
    if (!Array.isArray(value)) return [];
    return value.filter((item): item is CheckItem =>
      typeof item?.id === 'string' && typeof item?.label === 'string' &&
      typeof item?.checked === 'boolean');
  } catch {
    return [];
  }
}
```

The loader handles missing, malformed, and wrong-shaped data. The caller should still catch storage read/write failures and show an appropriate message.

## Key takeaways

- AsyncStorage is asynchronous, string-based, local key-value storage.
- JSON lets you persist small objects and arrays; parsing and shape validation are both important.
- Use clear defaults, loading states, and error handling.
- Keep ordinary preferences here; use secure storage for secrets and a database for structured collections.

## References

- [AsyncStorage](https://react-native-async-storage.github.io/async-storage/docs/usage/)
