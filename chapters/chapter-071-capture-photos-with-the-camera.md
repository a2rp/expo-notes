# Chapter 071 - Capture Photos with the Camera

Camera features need clear permission handling, a useful preview, capture controls, and a safe plan for the resulting file. A camera photo is usually a local URI plus metadata. Decide whether to preview, save, edit, or upload it.

## 1. Install the camera package

```bash
npx expo install expo-camera
```

```tsx
import { CameraView, useCameraPermissions } from 'expo-camera';
```

Package APIs and device requirements can vary by SDK. Confirm the installed version's setup and test on a real device; simulators may not have a physical camera.

## 2. Request permission in context

```tsx
const [permission, requestPermission] = useCameraPermissions();

if (!permission) return <Text>Checking camera access...</Text>;
if (!permission.granted) {
  return <Button title="Allow camera to take a photo" onPress={requestPermission} />;
}
```

Explain the camera's purpose before presenting the system prompt. If permission is denied, offer a library picker or manual path when it makes sense.

## 3. Show a camera preview

```tsx
const cameraRef = useRef<CameraView>(null);

<CameraView ref={cameraRef} style={{ flex: 1 }} facing="back" />
```

Place capture controls over or below the preview with enough space for safe areas. Avoid opening two camera views at once. Stop or unmount the camera when leaving the screen to release the hardware.

## 4. Capture a photo

```tsx
const [photoUri, setPhotoUri] = useState<string | null>(null);
const [capturing, setCapturing] = useState(false);

async function takePhoto() {
  if (!cameraRef.current || capturing) return;
  setCapturing(true);
  try {
    const photo = await cameraRef.current.takePictureAsync({ quality: 0.85 });
    if (photo?.uri) setPhotoUri(photo.uri);
  } catch {
    setMessage('Photo could not be captured. Try again.');
  } finally {
    setCapturing(false);
  }
}
```

Disable the shutter while a capture is in progress. The capture can fail if the camera is unavailable, the screen is changing, or the device has a problem.

## 5. Preview, retake, and save

After capture, show a preview and let the user retake or confirm. A temporary URI may not be permanent. If the app needs to retain the image, use the appropriate media-library or file-system API and request any required permission at the moment of saving.

```tsx
{photoUri ? (
  <View>
    <Image source={{ uri: photoUri }} style={{ width: 240, height: 320 }} />
    <Button title="Retake" onPress={() => setPhotoUri(null)} />
    <Button title="Use photo" onPress={() => confirmPhoto(photoUri)} />
  </View>
) : null}
```

The screen should explain if “Use photo” uploads the image, saves it locally, or only attaches it to a form.

## 6. Camera lifecycle and privacy

- Ask only when the user opens a camera feature.
- Do not capture secretly or record more than the user requested.
- Pause or release the camera when the screen blurs or app becomes inactive, as supported by the API.
- Avoid retaining temporary image files longer than needed.
- Protect uploaded photos with authentication and server-side validation.
- Do not log image URIs or sensitive image metadata in production.

## Exercises with answers

### Exercise 1

**Question:** Why disable the shutter while `takePictureAsync` is running?

**Answer:** It avoids overlapping captures and duplicate actions while the camera is processing the current request.

### Exercise 2

**Question:** Should the camera remain active after leaving the camera screen?

**Answer:** No. Release or unmount it when the screen is no longer in use so hardware and privacy are respected.

### Exercise 3

**Question:** Does a returned photo URI guarantee the photo is permanently saved?

**Answer:** No. It may be temporary. Copy or save it using the appropriate file or media-library workflow if it must persist.

### Exercise 4

**Question:** What can a user do if camera permission is denied?

**Answer:** Offer another route, such as selecting an image from the library or entering information manually, where applicable.

## Coding challenge: capture once and allow retake

**Task:** Use a camera ref, prevent duplicate capture, store the resulting URI, and allow the user to reset it for a retake.

**Solved answer:**

```tsx
const cameraRef = useRef<CameraView>(null);
const [uri, setUri] = useState<string | null>(null);
const [busy, setBusy] = useState(false);

async function capture() {
  if (busy || !cameraRef.current) return;
  setBusy(true);
  try {
    const result = await cameraRef.current.takePictureAsync();
    setUri(result?.uri ?? null);
  } finally {
    setBusy(false);
  }
}

function retake() {
  setUri(null);
}
```

In a complete screen, catch capture errors and display a friendly message. Render the preview when `uri` exists and the camera when it does not; gate the camera behind permission state.

## Key takeaways

- Request camera permission when the user starts a camera feature.
- Use a single camera view and release it when no longer active.
- Handle capture progress, errors, preview, and retake.
- A temporary photo URI is not automatically permanent storage.
- Clearly explain how captured media will be saved, uploaded, or used.

## References

- [Expo Camera](https://docs.expo.dev/versions/latest/sdk/camera/)
