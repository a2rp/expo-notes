# Chapter 070 - Pick Images from the Device Library

An image picker lets a person select media without requiring the app to browse the entire library itself. The picker returns an asset reference, often including a URI, dimensions, file name, MIME type, and file size. Use only the information and access your feature needs.

## 1. Install and import

```bash
npx expo install expo-image-picker
```

```tsx
import * as ImagePicker from 'expo-image-picker';
```

The package can use the platform's media selection interface. Check the package configuration and current project setup for the target platform before release.

## 2. Launch a single-image selection

```tsx
async function chooseAvatar() {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ['images'],
    allowsEditing: true,
    aspect: [1, 1],
    quality: 0.85,
  });

  if (result.canceled) return;
  const asset = result.assets[0];
  setAvatarUri(asset.uri);
}
```

Handle cancellation separately from errors. It is a normal choice. If no asset is returned, leave the existing avatar unchanged.

## 3. Display the selected image

```tsx
{avatarUri ? (
  <Image source={{ uri: avatarUri }} style={{ width: 120, height: 120, borderRadius: 60 }} />
) : (
  <View accessible accessibilityLabel="No profile photo selected" />
)}
```

Use an appropriate image component and size. Give meaningful images an accessible description when relevant; decorative images can be hidden from screen readers.

## 4. Ask permission only when needed

The system picker may provide access to selected content without broad library access, depending on platform and configuration. If the flow requires a permission, explain why before requesting it and handle denial gracefully. Do not request full-library access by default when a picker can return the user's chosen asset.

## 5. Inspect asset metadata

```tsx
const asset = result.assets[0];
console.log({ width: asset.width, height: asset.height, type: asset.mimeType });
```

Avoid logging local URIs or sensitive filenames in production. Check file size and dimensions before upload. A missing MIME type is possible, so choose safe fallback behavior and let the server validate the actual file.

## 6. Keep or upload the URI

For an immediate preview, the URI may be enough. For longer-term use, copy the file into app-managed storage if the picker URI is temporary or access rules require it. Persist only a stable app-controlled path or server asset ID as appropriate. Do not assume a temporary URI will remain valid after app restart.

## 7. Validate and handle errors

```tsx
async function pickImage() {
  try {
    const result = await ImagePicker.launchImageLibraryAsync({ mediaTypes: ['images'] });
    if (result.canceled || !result.assets[0]) return;
    const asset = result.assets[0];
    if (asset.fileSize && asset.fileSize > 10 * 1024 * 1024) {
      setMessage('Choose an image smaller than 10 MB.');
      return;
    }
    setAvatarUri(asset.uri);
  } catch {
    setMessage('The image could not be selected. Try again.');
  }
}
```

Client checks improve feedback but do not replace server validation. If the application allows camera capture too, treat it as a separate user flow and request camera access only when the user chooses it.

## Exercises with answers

### Exercise 1

**Question:** Is picker cancellation a failure?

**Answer:** No. Return without changing the current selection or showing an error.

### Exercise 2

**Question:** What property can be used to preview the image?

**Answer:** The asset's `uri`, used as the image source. Consider whether the URI remains accessible long enough for the app's needs.

### Exercise 3

**Question:** Why check image size before upload?

**Answer:** It gives immediate feedback and avoids needless network and memory use. The server must still enforce its own limit.

### Exercise 4

**Question:** Should the app ask for camera permission just to choose an existing library image?

**Answer:** No. Camera access is unrelated to selecting an existing image; request it only if the person starts camera capture.

## Coding challenge: choose one square avatar

**Task:** Open the library picker for one image, allow square cropping, ignore cancellation, and save the chosen URI.

**Solved answer:**

```tsx
async function selectSquareAvatar() {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ['images'],
    allowsMultipleSelection: false,
    allowsEditing: true,
    aspect: [1, 1],
    quality: 0.9,
  });

  if (result.canceled || result.assets.length === 0) return;
  const chosen = result.assets[0];
  setAvatarUri(chosen.uri);
}
```

The screen should provide a fallback avatar and handle picker exceptions. If the selected image must be uploaded, validate size, use an authenticated upload flow, and show upload status separately from selection status.

## Key takeaways

- Use the system image picker to let users select specific media.
- Treat cancellation as normal and validate the returned asset carefully.
- A local URI may be temporary; copy it if long-term access is required.
- Request only the permissions needed by the chosen feature.
- Validate uploads on both client and server.

## References

- [Expo ImagePicker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)
