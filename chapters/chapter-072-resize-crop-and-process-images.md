# Chapter 072 - Resize, Crop, and Process Images

Original photos can be much larger than an app needs. Resizing and cropping can make previews consistent, reduce upload size, and focus attention on the subject. Processing usually creates a new file, so decide how to manage both the original and processed versions.

## 1. Decide the output requirements

Before choosing a processing method, determine:

- required width and height;
- aspect ratio, such as square avatar or wide banner;
- output format and quality;
- maximum file size;
- whether the original must be preserved;
- whether processing happens on the device or server.

For example, a profile avatar can use a square crop, while a receipt image should preserve enough detail to read text.

## 2. Resize with an image manipulation package

Expo ImageManipulator can transform a local image and produce a new file. Install the package compatible with the current Expo project:

```bash
npx expo install expo-image-manipulator
```

```tsx
import * as ImageManipulator from 'expo-image-manipulator';

async function makeThumbnail(uri: string) {
  const result = await ImageManipulator.manipulateAsync(
    uri,
    [{ resize: { width: 640 } }],
    { compress: 0.75, format: ImageManipulator.SaveFormat.JPEG },
  );
  return result;
}
```

The resulting object includes an output URI and image dimensions. The resize operation preserves the aspect ratio when only one dimension is supplied. Choose compression based on the image's purpose; excessive compression makes artifacts visible.

## 3. Crop to a square

Cropping uses an origin and a rectangle expressed in pixels relative to the source dimensions. Guard against non-square inputs and invalid bounds:

```tsx
async function cropCenterSquare(uri: string, width: number, height: number) {
  const side = Math.min(width, height);
  const originX = Math.floor((width - side) / 2);
  const originY = Math.floor((height - side) / 2);
  return ImageManipulator.manipulateAsync(
    uri,
    [{ crop: { originX, originY, width: side, height: side } }, { resize: { width: 512, height: 512 } }],
    { compress: 0.82, format: ImageManipulator.SaveFormat.JPEG },
  );
}
```

This center crop is simple but may cut off a subject near an edge. An interactive crop UI gives the user control for profile photos and other important images.

## 4. Handle errors and clean up

Image operations can fail because a URI is inaccessible, the file is corrupted, or memory is limited. Catch errors and keep the original selection so the person can retry. Temporary processing files should be cleaned according to the app's retention policy and file-system API.

```tsx
try {
  const processed = await makeThumbnail(selectedUri);
  setPreviewUri(processed.uri);
} catch {
  setMessage('The image could not be processed. Try another image.');
}
```

Avoid loading multiple full-resolution images simultaneously on memory-limited devices. Process one at a time and release references when finished.

## 5. Choose formats and compression

JPEG is useful for photographs but does not preserve transparency. PNG supports transparency and sharp graphics but may create larger files. The best format depends on what the backend and destination support. A compression value often ranges from 0 to 1 in a given library; verify the API's exact meaning.

## 6. Keep privacy and quality in mind

- Keep the original only if the product needs it.
- Avoid exposing local paths in logs or crash reports.
- Remove metadata that should not be uploaded when the processing tool offers that control.
- Explain how photos are used and allow the user to retake or remove them.
- Do not rely on client-side resize as the server's only size or content validation.

## Exercises with answers

### Exercise 1

**Question:** Why resize a 4000-pixel photo for a 300-pixel avatar preview?

**Answer:** A smaller output uses less memory, storage, and upload bandwidth while meeting the display requirement.

### Exercise 2

**Question:** What is one risk of a center crop?

**Answer:** It may cut off a subject that is not centered. Provide an interactive crop when composition matters.

### Exercise 3

**Question:** Which format can preserve transparency, JPEG or PNG?

**Answer:** PNG. JPEG does not preserve transparent pixels.

### Exercise 4

**Question:** Should a processing failure delete the original selection?

**Answer:** No. Keep it available so the user can retry or choose another processing option.

## Coding challenge: create a bounded thumbnail

**Task:** Resize an image to at most 320 pixels wide, save as compressed JPEG, and return its new URI.

**Solved answer:**

```tsx
async function createThumbnail(uri: string): Promise<string> {
  const output = await ImageManipulator.manipulateAsync(
    uri,
    [{ resize: { width: 320 } }],
    { compress: 0.7, format: ImageManipulator.SaveFormat.JPEG },
  );
  if (!output.uri) throw new Error('Thumbnail was not created.');
  return output.uri;
}
```

The caller should catch errors, keep the original URI, and decide when to delete the temporary output. If the original is already narrower than 320 pixels, the processing library's behavior should be verified for the chosen version.

## Key takeaways

- Define target dimensions, crop, format, and quality before processing.
- Processing creates a new file; manage its lifetime separately from the original.
- Keep memory use reasonable and provide a retry path on failure.
- Client-side image manipulation improves experience but does not replace server validation.

## References

- [Expo ImageManipulator](https://docs.expo.dev/versions/latest/sdk/imagemanipulator/)
