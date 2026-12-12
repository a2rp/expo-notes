# Chapter 124 - Build a Notes App from Planning to Release

This guided project combines Expo Router, React state, forms, local persistence, lists, accessibility, tests, and release planning. Build a small app that creates, searches, edits, and deletes notes. The first version stores notes locally; server synchronization can be added later.

## 1. Define the first version

Keep the scope small:

- display saved notes;
- add a note with title and body;
- edit and delete a note;
- search by title/body;
- persist notes across app restarts;
- show empty, loading, validation, and error states.

Do not add accounts or cloud synchronization until the local flow works.

## 2. Create the project structure

```text
app/
  _layout.tsx
  index.tsx
  note/
    [id].tsx
src/
  data/notesRepository.ts
  types/note.ts
  components/NoteCard.tsx
```

Expo Router maps files in `app/` to routes. Keep storage and validation logic outside screen components so it can be reused and tested.

## 3. Define the note model

```tsx
export type Note = {
  id: string;
  title: string;
  body: string;
  createdAt: number;
  updatedAt: number;
};
```

Use stable IDs rather than array indexes. Keep timestamps numeric for sorting and convert them to readable text at the UI boundary.

## 4. Create a small repository

For a very small beginner prototype, AsyncStorage can store a JSON array. A larger searchable collection should use SQLite. The following example demonstrates the repository boundary:

```tsx
const NOTES_KEY = 'notes:v1';

export async function listNotes(): Promise<Note[]> {
  const raw = await AsyncStorage.getItem(NOTES_KEY);
  if (!raw) return [];
  const value: unknown = JSON.parse(raw);
  if (!Array.isArray(value)) return [];
  return value as Note[]; // Add runtime field validation before production use.
}

export async function saveNotes(notes: Note[]) {
  await AsyncStorage.setItem(NOTES_KEY, JSON.stringify(notes));
}
```

Wrap parsing in `try/catch` and validate fields in a production implementation. Version the storage key or migrate data if the model changes.

## 5. Add create and edit behavior

```tsx
function makeNote(title: string, body: string, now = Date.now()): Note {
  const cleanTitle = title.trim();
  if (!cleanTitle) throw new Error('A title is required.');
  return {
    id: createUniqueId(),
    title: cleanTitle,
    body: body.trim(),
    createdAt: now,
    updatedAt: now,
  };
}
```

Generate IDs with a reliable unique ID utility or platform-safe method; do not rely on `Date.now()` alone for rapid repeated creation. On edit, preserve `createdAt` and update `updatedAt`.

## 6. Build the list screen

```tsx
const visibleNotes = notes
  .filter((note) => `${note.title} ${note.body}`.toLowerCase().includes(query.trim().toLowerCase()))
  .sort((a, b) => b.updatedAt - a.updatedAt);
```

Render with a `FlatList` and `keyExtractor={(note) => note.id}`. Show a helpful empty state when there are no notes, and a different message when a search has no matches.

## 7. Add safe delete and save states

Confirm destructive deletion when recovery is unavailable. Disable Save while persisting, show errors near the form, and keep text when a write fails. Consider a trash/recently-deleted area if the product needs undo.

## 8. Test behavior

Unit tests should cover title validation, search filtering, sorting, and serialization. Component tests should cover empty state, editing, and save errors. An E2E flow can create a note, restart the app, and confirm persistence.

```tsx
expect(searchNotes(notes, 'shopping')).toEqual([expectedNote]);
expect(() => makeNote('   ', 'body')).toThrow('A title is required.');
```

## 9. Improve the project

- Add labels, accessibility roles, keyboard-friendly form behavior, and large-text support.
- Add a storage migration when the schema changes.
- Add export/backup if users need to move notes.
- Add sync only after designing authentication, conflict handling, and deletion behavior.
- Add photo attachments using the image and file chapters, with clear size/storage limits.

## Exercises with answers

### Exercise 1

**Question:** Why use an ID instead of a list index as a note key?

**Answer:** Notes can be inserted, sorted, and deleted; a stable ID keeps each record associated with the correct UI row.

### Exercise 2

**Question:** What should happen if saving fails?

**Answer:** Keep the form values, show a clear error, and allow retry rather than claiming the note was saved.

### Exercise 3

**Question:** Which is a better fit for thousands of searchable notes: one JSON array or SQLite?

**Answer:** SQLite, because it supports queries and partial updates more efficiently.

### Exercise 4

**Question:** What extra design is needed before adding cloud sync?

**Answer:** Authentication, server authorization, conflict resolution, retry/queue behavior, and deletion propagation.

## Coding challenge: implement note search and sorting

**Task:** Return notes matching a case-insensitive query and order newest-updated first without mutating the original array.

**Solved answer:**

```tsx
function searchNotes(notes: Note[], query: string): Note[] {
  const term = query.trim().toLocaleLowerCase();
  return notes
    .filter((note) => !term || `${note.title} ${note.body}`.toLocaleLowerCase().includes(term))
    .slice()
    .sort((a, b) => b.updatedAt - a.updatedAt);
}
```

The `.slice()` creates a copy before sorting, preserving the caller's array. Add tests for empty query, case differences, no matches, and equal timestamps.

## Key takeaways

- Plan a small usable feature set and separate screens, models, and data access.
- Use stable IDs, validation, persistence, and distinct empty/error states.
- Test pure logic, UI behavior, and at least one complete persisted flow.
- Treat sync, attachments, and backup as additional product/security design work.

## References

- [Expo tutorial](https://docs.expo.dev/tutorial/create-your-first-app/)
