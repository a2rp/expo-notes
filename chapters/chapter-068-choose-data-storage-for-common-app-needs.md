# Chapter 068 - Choose Data Storage for Common App Needs

An app can use several kinds of storage. Choosing the simplest suitable option avoids unnecessary complexity and protects sensitive data. Start by asking: how much data is there, how is it queried, is it secret, and must it survive restart or sync between devices?

## 1. Match the storage to the data

| Need | Suitable starting point | Example |
| --- | --- | --- |
| Temporary screen state | React state | Open accordion, current input |
| Small non-secret preference | Key-value storage | Theme, onboarding dismissed |
| Small secret | Secure storage | Refresh token |
| Structured local collection | SQLite | Notes, downloaded tasks |
| Large media file | File system | Downloaded audio or image |
| Data shared across devices | Server database/API | Account profile, synced project |

These are starting points, not rigid laws. A production design may combine local cache with remote source-of-truth data.

## 2. Ask useful design questions

1. Must the data survive a screen change, app restart, or device replacement?
2. Is it sensitive, such as a token or private note?
3. Is the data a single value, a list of records, or a large file?
4. Do you need to search, sort, relate, or update individual records?
5. Must edits work offline or sync across devices?
6. How will schema changes and old stored data be handled?

For example, a color choice is a small non-secret preference; a searchable library of thousands of saved items is a better database candidate.

## 3. Use state for temporary UI values

```tsx
const [isExpanded, setExpanded] = useState(false);
const [searchText, setSearchText] = useState('');
```

If the app restarts and losing the value is harmless, React state may be enough. Persisting every temporary value creates extra work and may surprise users who expect a fresh screen.

## 4. Use key-value storage for small preferences

```tsx
await AsyncStorage.setItem('settings:font-scale', 'large');
const storedScale = await AsyncStorage.getItem('settings:font-scale');
```

Store strings or encode a small object as JSON. Validate the data and provide defaults. Do not put passwords or large collections here.

## 5. Use secure storage for secrets

```tsx
await SecureStore.setItemAsync('auth:refresh-token', token);
```

Secure storage is for small sensitive values. It is not a substitute for server permissions or a database. Handle missing values and device-specific failures.

## 6. Use SQLite for related records

```sql
SELECT id, title FROM notes WHERE archived = 0 ORDER BY updated_at DESC;
```

If the app needs filtering, sorting, relationships, indexes, or partial updates, a relational database can be a better fit than repeatedly loading and rewriting one large JSON value.

## 7. Use the file system for files

Images, audio, PDFs, and other large files belong in file-oriented storage. Save metadata such as a local path, MIME type, and size separately in a database. Define cleanup behavior so temporary files do not accumulate.

## 8. Combine local and remote storage

A typical offline-aware app may keep a local database for quick reading and use a server API for synchronization. Identify which side wins conflicts, how pending writes are retried, and how stale data is labeled. Never treat a client-side role or cached permission as authorization; the server must enforce access.

## Exercises with answers

### Exercise 1

**Question:** Where should a selected tab index that can reset when the app closes go?

**Answer:** React state. Persistence is unnecessary unless the product wants to restore the selected tab.

### Exercise 2

**Question:** Where should a refresh token go?

**Answer:** Secure storage, with careful expiration, revocation, and error handling.

### Exercise 3

**Question:** Where should a searchable offline notebook with thousands of records go?

**Answer:** A local database such as SQLite, with the file contents handled separately if they are large.

### Exercise 4

**Question:** Where should user profile data that must sync to a second device go?

**Answer:** A server-backed API/database is needed. A local cache may improve speed, but does not create cross-device synchronization by itself.

## Coding challenge: choose storage and explain

**Task:** Pick a store for: theme, access token, 20,000 searchable recipes, and a large offline video.

**Solved answer:**

```text
Theme                 -> key-value preferences
Access token          -> secure storage, subject to the auth design
20,000 searchable rows -> SQLite or another suitable database
Large offline video   -> file-system storage; keep metadata in the database
```

If recipes must synchronize across devices, add a server API as the shared source of truth and define local caching/sync rules. “Use a database” alone does not imply backup or cloud sync.

## Key takeaways

- Choose storage by lifetime, sensitivity, size, structure, and sync needs.
- Keep temporary UI state in React state.
- Use key-value storage for small non-secret preferences and secure storage for secrets.
- Use databases for structured searchable collections and file storage for large media.
- Local persistence is not a substitute for server synchronization or authorization.

## References

- [Expo data storage](https://docs.expo.dev/develop/user-interface/store-data/)
