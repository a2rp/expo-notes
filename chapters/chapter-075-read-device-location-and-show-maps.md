# Chapter 075 - Read Device Location and Show Maps

Location can help with nearby places, navigation, or tagging a photo. It is sensitive personal data, so request it only when a feature needs it, explain the benefit, and collect the least precise information that works.

## 1. Install location and map packages

```bash
npx expo install expo-location react-native-maps
```

Use package versions compatible with the project's Expo SDK and verify supported platform configuration. Map providers, API keys, and setup can differ by platform and build type.

## 2. Request foreground location

```tsx
import * as Location from 'expo-location';

async function getCurrentPosition() {
  const permission = await Location.requestForegroundPermissionsAsync();
  if (!permission.granted) {
    throw new Error('Location permission was not granted.');
  }
  return Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.Balanced });
}
```

Request the permission after the user chooses a location feature. Use balanced accuracy for nearby discovery when precise GPS is unnecessary. Background location requires a separate product justification and platform setup; do not request it for a foreground map.

## 3. Handle loading, denial, and errors

```tsx
const [position, setPosition] = useState<Location.LocationObject | null>(null);
const [loading, setLoading] = useState(false);
const [message, setMessage] = useState<string | null>(null);

async function locateMe() {
  setLoading(true);
  setMessage(null);
  try {
    setPosition(await getCurrentPosition());
  } catch {
    setMessage('Location is unavailable. You can still browse the map.');
  } finally {
    setLoading(false);
  }
}
```

Location may be unavailable indoors, disabled in system settings, or slow to determine. Let the person continue with a manual search or a default map region when possible.

## 4. Display a map and marker

```tsx
import MapView, { Marker } from 'react-native-maps';

const initialRegion = {
  latitude: 37.7749,
  longitude: -122.4194,
  latitudeDelta: 0.08,
  longitudeDelta: 0.08,
};

<MapView style={{ flex: 1 }} initialRegion={position ? {
  latitude: position.coords.latitude,
  longitude: position.coords.longitude,
  latitudeDelta: 0.03,
  longitudeDelta: 0.03,
} : initialRegion}>
  {position && <Marker coordinate={{
    latitude: position.coords.latitude,
    longitude: position.coords.longitude,
  }} title="Your approximate location" />}
</MapView>
```

Use a meaningful default region for the product instead of the sample coordinates. `initialRegion` sets the starting viewport; if coordinates arrive later and the map should move, call the map's supported camera/region method through a ref.

## 5. Understand coordinates and accuracy

Latitude and longitude are decimal degrees. A location result can include an accuracy estimate in meters. Do not imply a marker is exact when the reported accuracy is coarse. Use the accuracy level necessary for the feature and avoid frequent polling when a one-time reading is enough.

## 6. Privacy and lifecycle

- Explain why location is needed and whether it is sent to a server.
- Prefer foreground, approximate, or one-time location when sufficient.
- Avoid storing precise location indefinitely without a clear reason.
- Stop watching location when the screen no longer needs updates.
- Provide a way to use the feature without location where possible.
- Do not expose location data in analytics or logs unnecessarily.

## Exercises with answers

### Exercise 1

**Question:** Which permission is suitable for centering a map while the screen is open?

**Answer:** Foreground location permission. Background permission is not needed for this one-time visible feature.

### Exercise 2

**Question:** Why might balanced accuracy be better than highest accuracy for nearby browsing?

**Answer:** It can reduce battery and time cost when approximate location is enough.

### Exercise 3

**Question:** What does an accuracy value of 500 meters mean for a marker?

**Answer:** The location has substantial uncertainty; the app should not present it as an exact point.

### Exercise 4

**Question:** What should the app do if permission is denied?

**Answer:** Explain the limitation and preserve a manual map/search route when the feature can still be useful.

## Coding challenge: center a map from a position

**Task:** Convert a location object into a map region with a 0.02 degree viewport span.

**Solved answer:**

```tsx
function regionFromPosition(position: Location.LocationObject) {
  return {
    latitude: position.coords.latitude,
    longitude: position.coords.longitude,
    latitudeDelta: 0.02,
    longitudeDelta: 0.02,
  };
}

// Use as mapRef.current?.animateToRegion(regionFromPosition(position), 400)
// when the user explicitly taps a “Center on me” control.
```

The user-triggered action avoids moving the map unexpectedly while someone is exploring another area. Check permission and handle errors before producing a position.

## Key takeaways

- Request foreground location only when needed and explain its use.
- Select accuracy based on the feature, not by defaulting to maximum precision.
- Handle denied, unavailable, and approximate locations gracefully.
- Stop location updates when they are no longer needed and protect location data.

## References

- [Expo Location](https://docs.expo.dev/versions/latest/sdk/location/)
