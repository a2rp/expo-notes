# Chapter 061 - Use SQLite for Structured On-Device Data

Key-value storage is convenient for a theme or a small preference. An app with many related records needs a database. SQLite stores structured data in tables on the device and can query, filter, sort, and update records efficiently.

## 1. Install and open a database

```bash
npx expo install expo-sqlite
```

```tsx
import * as SQLite from 'expo-sqlite';

const dbPromise = SQLite.openDatabaseAsync('journal.db');
```

Opening a database is asynchronous. Reuse the connection rather than opening a new one for every button press. The database file is local to the app installation and does not automatically sync to a server.

## 2. Create a table

Create the table during app startup or in a database initialization module. `IF NOT EXISTS` makes this setup safe to run more than once.

```tsx
async function initializeDatabase() {
  const db = await dbPromise;
  await db.execAsync(`
    PRAGMA journal_mode = WAL;
    CREATE TABLE IF NOT EXISTS notes (
      id INTEGER PRIMARY KEY NOT NULL,
      title TEXT NOT NULL,
      body TEXT NOT NULL DEFAULT '',
      updated_at INTEGER NOT NULL
    );
  `);
}
```

Columns define the shape of each row. `NOT NULL` prevents absent values, and the primary key uniquely identifies a record. Choose column types intentionally.

## 3. Insert with parameters

Use parameterized statements for values supplied by a person or another source. Do not build SQL by concatenating input into the query string.

```tsx
async function addNote(title: string, body: string) {
  const db = await dbPromise;
  const result = await db.runAsync(
    'INSERT INTO notes (title, body, updated_at) VALUES (?, ?, ?)',
    title.trim(),
    body,
    Date.now(),
  );
  return result.lastInsertRowId;
}
```

Parameters keep data separate from SQL syntax, helping prevent malformed queries and SQL injection. Validate user input as well; parameterization does not replace validation.

## 4. Read rows

```tsx
type Note = { id: number; title: string; body: string; updated_at: number };

async function listNotes(): Promise<Note[]> {
  const db = await dbPromise;
  return db.getAllAsync<Note>(
    'SELECT id, title, body, updated_at FROM notes ORDER BY updated_at DESC'
  );
}

async function findNote(id: number): Promise<Note | null> {
  const db = await dbPromise;
  return db.getFirstAsync<Note>(
    'SELECT id, title, body, updated_at FROM notes WHERE id = ?', id
  );
}
```

Order results explicitly when order matters. A database does not promise a useful order without `ORDER BY`.

## 5. Update and delete

```tsx
async function updateNote(id: number, title: string, body: string) {
  const db = await dbPromise;
  return db.runAsync(
    'UPDATE notes SET title = ?, body = ?, updated_at = ? WHERE id = ?',
    title.trim(), body, Date.now(), id,
  );
}

async function deleteNote(id: number) {
  const db = await dbPromise;
  return db.runAsync('DELETE FROM notes WHERE id = ?', id);
}
```

Check the affected-row count if the interface needs to know whether a record actually existed. A delete action should usually ask for confirmation if it cannot be undone.

## 6. Search and indexes

```tsx
async function searchNotes(query: string): Promise<Note[]> {
  const db = await dbPromise;
  return db.getAllAsync<Note>(
    'SELECT id, title, body, updated_at FROM notes WHERE title LIKE ? ORDER BY title',
    `%${query}%`,
  );
}
```

For frequently filtered columns in a larger table, an index can help:

```sql
CREATE INDEX IF NOT EXISTS notes_updated_at_idx ON notes(updated_at);
```

Indexes speed up some lookups but consume space and add work to writes. Add them for real query patterns rather than every column.

## 7. Transactions and schema changes

Use a transaction when several writes must succeed or fail together. If creating a parent record and its child records, a partial write can leave inconsistent data.

```tsx
const db = await dbPromise;
await db.withTransactionAsync(async () => {
  await db.runAsync('INSERT INTO notes (title, body, updated_at) VALUES (?, ?, ?)', 'Plan', '', Date.now());
  await db.runAsync('INSERT INTO note_tags (note_id, tag) VALUES (?, ?)', 1, 'personal');
});
```

The example assumes a `note_tags` table and a valid note ID have already been designed. For schema changes, track a database version and apply each migration once. Do not casually delete and recreate a database that contains user data.

## 8. Show database results in a screen

Load rows with a loading state, handle errors, and refresh the UI after successful writes. Keep SQL access in a small data module rather than scattering query strings throughout every component.

```tsx
const [notes, setNotes] = useState<Note[]>([]);
const [loading, setLoading] = useState(true);

async function refreshNotes() {
  try { setNotes(await listNotes()); }
  catch { /* Show a readable error state in the screen. */ }
  finally { setLoading(false); }
}
```

Call `refreshNotes` after database initialization and when the screen becomes active if edits may happen elsewhere.

## Exercises with answers

### Exercise 1

**Question:** Which storage is a better fit for hundreds of searchable shopping items: a single JSON preference or SQLite?

**Answer:** SQLite. It can query records and update one row without repeatedly rewriting one large JSON value.

### Exercise 2

**Question:** Why use `WHERE id = ?` with a bound parameter?

**Answer:** It keeps input separate from SQL syntax and avoids unsafe string concatenation.

### Exercise 3

**Question:** How do you guarantee notes are shown newest first?

**Answer:** Add `ORDER BY updated_at DESC` to the query.

### Exercise 4

**Question:** What should happen if a database upgrade adds a required column?

**Answer:** Apply a versioned migration that updates existing databases and supplies a valid value/default. Avoid dropping user data as a shortcut.

## Coding challenge: save and list tasks

**Task:** Create a task table, insert a task, and return unfinished tasks first, then alphabetically.

**Solved answer:**

```tsx
const taskDb = SQLite.openDatabaseAsync('tasks.db');

async function prepareTasks() {
  const db = await taskDb;
  await db.execAsync(`CREATE TABLE IF NOT EXISTS tasks (
    id INTEGER PRIMARY KEY NOT NULL,
    label TEXT NOT NULL,
    done INTEGER NOT NULL DEFAULT 0
  );`);
}

async function insertTask(label: string) {
  const db = await taskDb;
  const clean = label.trim();
  if (!clean) throw new Error('Task label is required.');
  await db.runAsync('INSERT INTO tasks (label, done) VALUES (?, 0)', clean);
}

async function getTasks() {
  const db = await taskDb;
  return db.getAllAsync<{ id: number; label: string; done: number }>(
    'SELECT id, label, done FROM tasks ORDER BY done ASC, label COLLATE NOCASE ASC'
  );
}
```

SQLite stores this boolean-like field as an integer (`0` or `1`). Convert it to a TypeScript boolean at the data boundary if the UI prefers that type.

## Key takeaways

- SQLite is appropriate for structured local collections and queries.
- Use parameterized statements for all values and validate user input.
- Define ordering explicitly and add indexes only for useful query patterns.
- Use transactions for related writes and versioned migrations for schema changes.
- Handle loading and errors, and refresh the interface after writes.

## References

- [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/)
