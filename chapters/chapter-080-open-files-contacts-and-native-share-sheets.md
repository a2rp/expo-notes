# Chapter 080 - Open Files, Contacts, and Native Share Sheets

Mobile apps often work with files and contacts through operating-system interfaces. Use system pickers so the person selects what to share with the app. Ask for broad access only when the feature truly needs it.

## 1. Pick a document

Install the document picker version compatible with the project:

```bash
npx expo install expo-document-picker
```

```tsx
import * as DocumentPicker from 'expo-document-picker';

async function chooseDocument() {
  const result = await DocumentPicker.getDocumentAsync({
    type: ['application/pdf', 'text/plain'],
    multiple: false,
    copyToCacheDirectory: true,
  });
  if (result.canceled) return null;
  return result.assets[0];
}
```

The returned asset may include a URI, file name, MIME type, and size. Treat cancellation as expected. A cached copy is useful when another API needs a readable local file, but temporary cache files should not be mistaken for permanent storage.

## 2. Validate selected documents

```tsx
function validateDocument(file: { name: string; size?: number; mimeType?: string }) {
  if (file.size !== undefined && file.size > 12 * 1024 * 1024) return 'Choose a file under 12 MB.';
  if (file.mimeType && !['application/pdf', 'text/plain'].includes(file.mimeType)) {
    return 'This file type is not supported.';
  }
  return null;
}
```

Client-side checks provide fast feedback. The server must still inspect the content, enforce size and type limits, and store uploads safely.

## 3. Access contacts deliberately

If a feature needs one contact, prefer a system contact picker that returns the selected record over reading the entire address book. If broad contacts access is necessary, explain the feature before requesting permission and handle denial.

```tsx
const permission = await Contacts.requestPermissionsAsync();
if (!permission.granted) {
  setMessage('Allow contact access to choose a person, or enter details manually.');
  return;
}
```

Use the compatible contacts package and API for the project. Store only the contact fields the feature needs; avoid copying entire address books to a server.

## 4. Share selected content

Use a native share sheet for user-controlled sharing. The person selects the receiving app and can cancel. For files, use a supported file-sharing API and ensure the file remains available while the share action runs.

```tsx
await Share.share({
  title: 'Project summary',
  message: `Project: ${project.name}\nStatus: ${project.status}`,
});
```

Do not include private project details by default. Offer a preview or let the user select which fields to share.

## 5. Handle URIs and file lifetimes

A picker URI may refer to a provider-managed file rather than a permanent local path. Copy it to app-managed storage if later processing or background upload requires durable access. Delete the copy when it is no longer needed, unless the person chose to keep it.

## 6. Accessibility and privacy

- Label actions clearly: “Choose a PDF” or “Select a contact”.
- Keep a manual alternative if the feature can work without broad access.
- Do not place private details in the share text without confirmation.
- Avoid logging filenames, contact details, or file URIs.
- Show selected file name and size, and provide a remove/replace action.

## Exercises with answers

### Exercise 1

**Question:** What should the app do when a document picker is canceled?

**Answer:** Return to the previous state without showing a failure or replacing the existing file.

### Exercise 2

**Question:** For choosing one contact, why can a system picker be better than full address-book access?

**Answer:** The person grants access only to the chosen record, reducing unnecessary data access.

### Exercise 3

**Question:** Does a document's extension prove its real format?

**Answer:** No. File names and MIME metadata can be inaccurate. The server should inspect uploaded content.

### Exercise 4

**Question:** Is a selected file URI always valid after app restart?

**Answer:** Not necessarily. Copy it to app-managed storage if durable access is needed and clean it up according to retention rules.

## Coding challenge: select and summarize a document

**Task:** Pick a single PDF, ignore cancellation, reject files over 12 MB, and return its display name and URI.

**Solved answer:**

```tsx
async function pickPdf() {
  const result = await DocumentPicker.getDocumentAsync({
    type: 'application/pdf',
    multiple: false,
    copyToCacheDirectory: true,
  });
  if (result.canceled || !result.assets[0]) return null;
  const file = result.assets[0];
  if (file.size !== undefined && file.size > 12 * 1024 * 1024) {
    throw new Error('PDF must be 12 MB or smaller.');
  }
  return { name: file.name, uri: file.uri };
}
```

Catch the thrown validation error in the screen and show a clear message. Keep the old selection if the new selection is rejected.

## Key takeaways

- Prefer system pickers and user-selected access over broad file or contact permissions.
- Treat cancellation as a normal result and validate file metadata carefully.
- Picker URIs may be temporary; manage copied files and cleanup deliberately.
- Let users review what they share and avoid exposing private details unexpectedly.

## References

- [Expo Sharing](https://docs.expo.dev/versions/latest/sdk/sharing/)
