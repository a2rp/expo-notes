# Chapter 125 - Build a Photo Journal with Camera and Storage

This project combines camera/image picking, photo processing, local file storage, a journal database, and privacy-friendly UI. A journal entry includes a caption, date, and local image path. Photos can contain sensitive information, so keep storage and sharing behavior clear.

## 1. Plan the feature

First version:

- capture a photo or select one from the library;
- preview, retake, or remove it;
- enter a caption and save;
- show saved entries newest first;
- open an entry and delete it;
- handle denied permissions and unavailable storage.

Decide whether photos stay only on the device or are uploaded. This project starts with local storage.

## 2. Model an entry

```tsx
type JournalEntry = {
  id: string;
  caption: string;
  photoPath: string;
  createdAt: number;
};
```

The database stores metadata and a path. The image file itself belongs in app-managed file storage, not as a huge base64 string in the database.

## 3. Capture or pick a photo

Use the camera chapter's permission flow for capture and the image-picker chapter for library selection. Treat picker cancellation as normal. Validate file type and size, and show the selected image before saving.

```tsx
const picked = await ImagePicker.launchImageLibraryAsync({
  mediaTypes: ['images'],
  allowsEditing: true,
  aspect: [4, 3],
  quality: 0.85,
});
if (!picked.canceled) setPreviewUri(picked.assets[0].uri);
```

## 4. Process and copy into app storage

Resize images to a sensible maximum dimension and compress them for storage. Copy the processed file into a durable app-managed directory using the current Expo file-system API for the project's SDK. Store the resulting path with the entry.

```text
temporary picker/camera URI
        ↓ resize/compress
app-managed journal photos directory
        ↓ save path + caption + timestamp
SQLite journal_entries row
```

The exact file-system API can vary by SDK version. Verify the copy, error handling, and cleanup behavior before relying on it.

## 5. Save metadata with SQLite

```sql
CREATE TABLE IF NOT EXISTS journal_entries (
  id TEXT PRIMARY KEY NOT NULL,
  caption TEXT NOT NULL DEFAULT '',
  photo_path TEXT NOT NULL,
  created_at INTEGER NOT NULL
);
```

Use parameterized queries for insert/delete, and order with `created_at DESC`. Save the file first, then insert metadata; if the database insert fails, delete the newly created file to avoid an orphan.

## 6. Delete entries safely

When deleting, remove the database record and image file using a deliberate order and error strategy. If file deletion fails, retain a cleanup marker or retry later. Never delete a shared file that another entry references.

## 7. Design permission and privacy states

- Explain the camera before asking permission.
- Offer library selection if camera access is denied.
- Display a fallback if both paths are unavailable.
- Do not upload photos without an explicit action and explanation.
- Avoid photo paths and captions in analytics/logs.
- Provide delete controls and describe whether deletion is permanent.

## 8. Test the project

Test capture, picker cancellation, permission denial, large images, storage full, app restart, database failure, file cleanup, and deletion. Test on real devices with low memory and different camera orientation behavior.

## Exercises with answers

### Exercise 1

**Question:** Why store a photo path rather than base64 in a SQLite row?

**Answer:** Large base64 strings increase database size and memory use. Store the file separately and keep a path/identifier in the row.

### Exercise 2

**Question:** What should happen when the user cancels image selection?

**Answer:** Keep the current preview/form state and do not show a failure.

### Exercise 3

**Question:** What if file copy succeeds but the database insert fails?

**Answer:** Delete the newly copied file or record it for cleanup so it does not become an orphan.

### Exercise 4

**Question:** What alternative should be offered after camera permission denial?

**Answer:** Use the image library picker or a no-photo entry option when the product supports it.

## Coding challenge: validate a journal draft

**Task:** Require a photo URI and normalize an optional caption to 200 characters.

**Solved answer:**

```tsx
type JournalDraft = { caption: string; photoUri: string | null };

function validateDraft(draft: JournalDraft) {
  const uri = draft.photoUri?.trim();
  if (!uri) return { ok: false as const, message: 'Choose a photo first.' };
  return {
    ok: true as const,
    value: { caption: draft.caption.trim().slice(0, 200), photoUri: uri },
  };
}
```

After validation, process/copy the photo, insert metadata with parameterized SQL, and handle cleanup if any later step fails. This validation does not replace filesystem or database error handling.

## Key takeaways

- Keep image files in app-managed storage and metadata in a database.
- Preview media and handle cancellation, denied permissions, and oversized files.
- Coordinate file and database writes so failures do not leave orphaned data.
- Protect local photos, avoid accidental uploads, and test real device behavior.

## References

- [Expo Camera](https://docs.expo.dev/versions/latest/sdk/camera/)
