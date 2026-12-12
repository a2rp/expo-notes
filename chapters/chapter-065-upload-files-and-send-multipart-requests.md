# Chapter 065 - Upload Files and Send Multipart Requests

Apps often let a user choose a photo, attach a document, or send audio to a server. A file upload has two parts: obtain a local file reference, then send the file using the format expected by the server. Protect user privacy and handle cancellation, size, and network failures.

## 1. A URI is a reference to a file

Media pickers usually return a URI and metadata such as MIME type, file name, and size. A URI identifies where the app can access the file; it is not the file's contents. Treat it as temporary unless the platform API says it is persistable.

```tsx
type PickedAsset = { uri: string; name: string; mimeType?: string; size?: number };
```

Keep the URI out of public logs. Ask permission only when needed and let the user cancel without treating cancellation as an error.

## 2. Create multipart form data

`FormData` can contain ordinary text fields and a file-like object. The server must agree on the field name, accepted file types, and limits.

```tsx
async function uploadAvatar(asset: PickedAsset, token: string) {
  const form = new FormData();
  form.append('avatar', {
    uri: asset.uri,
    name: asset.name,
    type: asset.mimeType ?? 'image/jpeg',
  } as unknown as Blob);
  form.append('purpose', 'profile-avatar');

  const response = await fetch('https://api.example.test/profile/avatar', {
    method: 'POST',
    headers: { Authorization: `Bearer ${token}` },
    body: form,
  });
  if (!response.ok) throw new Error(`Upload failed (${response.status})`);
  return response.json();
}
```

Do not manually set the multipart `Content-Type` boundary. The runtime creates the boundary when it serializes the form. The file object shape can vary by runtime; verify it on the target platforms and with the server contract.

## 3. Validate before upload

Client checks improve the experience but do not replace server validation. Check file size and known MIME types before sending:

```tsx
function validateImage(asset: PickedAsset): string | null {
  const allowed = new Set(['image/jpeg', 'image/png', 'image/webp']);
  if (asset.size !== undefined && asset.size > 5 * 1024 * 1024) {
    return 'Choose an image smaller than 5 MB.';
  }
  if (asset.mimeType && !allowed.has(asset.mimeType)) {
    return 'Choose a supported image format.';
  }
  return null;
}
```

MIME metadata can be absent or misleading. The server must inspect the actual file, enforce limits, and store it safely.

## 4. Show upload progress in the UI

The basic `fetch` flow does not provide a portable upload-progress callback across all React Native setups. If progress is required, choose a supported networking approach and test its behavior on the project’s platforms. Meanwhile, show an indeterminate state and prevent accidental duplicate submissions.

```tsx
const [uploading, setUploading] = useState(false);

async function submitAvatar(asset: PickedAsset) {
  if (uploading) return;
  setUploading(true);
  try {
    await uploadAvatar(asset, accessToken);
    setMessage('Photo uploaded.');
  } catch {
    setMessage('Upload failed. Check your connection and try again.');
  } finally {
    setUploading(false);
  }
}
```

Disable the upload control while sending, but keep a clear cancel or retry option if the product needs one. A client timeout does not prove the server did not receive the file.

## 5. Handle large files and privacy

- Set a reasonable maximum size before upload and enforce it on the server too.
- Compress or resize images when the product does not need the original resolution.
- Avoid loading huge files entirely into JavaScript memory.
- Use authenticated upload endpoints and short-lived upload grants where appropriate.
- Do not include credentials in filenames or query parameters.
- Request access only to the media the user selected, where the platform allows limited selection.

## 6. Upload multiple files

Append each file under the field name required by the server. Do not assume that repeated names, ordering, or response shape are universal; confirm the API contract.

```tsx
const form = new FormData();
for (const asset of selectedAssets) {
  form.append('attachments', {
    uri: asset.uri,
    name: asset.name,
    type: asset.mimeType ?? 'application/octet-stream',
  } as unknown as Blob);
}
```

Limit count and combined size. If one file fails, show which items succeeded and which need retrying when the server provides that detail.

## Exercises with answers

### Exercise 1

**Question:** Why avoid manually setting the multipart content type boundary?

**Answer:** The networking runtime generates the boundary used to separate fields. A manually set header may omit or mismatch that boundary and make the request unreadable by the server.

### Exercise 2

**Question:** Is a client-side file size check enough to secure an upload endpoint?

**Answer:** No. Clients can be modified. The server must enforce size, type, authorization, and safe storage.

### Exercise 3

**Question:** What should happen when the user cancels the picker?

**Answer:** Keep the current screen usable and do not show an upload failure; cancellation is an expected outcome.

### Exercise 4

**Question:** Does a timed-out upload mean the server received nothing?

**Answer:** No. The server may have received and processed it even if the response was lost. Check status or use a safe retry design.

## Coding challenge: validate then upload a document

**Task:** Reject files larger than 8 MB and otherwise POST one file in multipart data. Never set the multipart boundary manually.

**Solved answer:**

```tsx
async function uploadDocument(asset: PickedAsset, token: string) {
  if (asset.size !== undefined && asset.size > 8 * 1024 * 1024) {
    throw new Error('File must be 8 MB or smaller.');
  }
  const form = new FormData();
  form.append('document', {
    uri: asset.uri,
    name: asset.name,
    type: asset.mimeType ?? 'application/octet-stream',
  } as unknown as Blob);

  const response = await fetch('https://api.example.test/documents', {
    method: 'POST',
    headers: { Authorization: `Bearer ${token}` },
    body: form,
  });
  if (!response.ok) throw new Error(`Document upload failed (${response.status})`);
  return response.json();
}
```

The placeholder endpoint and native file-object adaptation must match the actual app runtime and backend. The server must independently enforce upload limits and inspect file contents.

## Key takeaways

- A picked asset URI references a file; it is not the file body itself.
- Multipart field names and accepted formats come from the server contract.
- Let the runtime set the multipart boundary and handle cancellation normally.
- Validate on both client and server, and account for large files and uncertain retries.

## References

- [Expo FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/)
