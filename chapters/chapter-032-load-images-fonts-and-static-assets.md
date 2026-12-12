# Chapter 032 - Load Images, Fonts, and Static Assets

Apps often need images, icons, and custom fonts. A static asset is a file bundled with the app; a remote asset is downloaded from a server. Understanding the difference helps you display the right size, handle missing files, and avoid slow or broken screens.

## 1. Organize assets

Keep assets in a predictable folder:

```text
assets/
  images/
    garden.png
    empty-state.png
  fonts/
    App-Regular.ttf
    App-Bold.ttf
```

The names are examples. Use the actual files in your project and choose clear, lowercase names. Avoid spaces and inconsistent spellings so the asset path is easy to maintain.

## 2. Display a bundled image

For a local image, use a static `require` so the bundler can find the file:

```tsx
import { Image } from "react-native";

export function GardenImage() {
  return (
    <Image
      source={require("../assets/images/garden.png")}
      style={{ width: 240, height: 160 }}
      resizeMode="cover"
      accessibilityLabel="A small garden with green plants"
    />
  );
}
```

The path is relative to the source file. The file must exist at that exact path, including capitalization. Static asset paths should be written as literals; dynamic string concatenation inside `require` generally prevents the bundler from identifying the file.

## 3. Display an image from a URL

Remote images use a URI and must have dimensions. In this example, assume `photoUri` is a string supplied by your component props or app data:

```tsx
<Image
  source={{ uri: photoUri }}
  style={{ width: 240, height: 160 }}
  resizeMode="cover"
  accessibilityLabel="A plant in a ceramic pot"
/>
```

Remote image requests need a network connection and can fail, so production screens should show a placeholder or error state when the image is unavailable. Use images you have permission to display.

## 4. Choose an image resize mode

Common `resizeMode` values include:

- `cover`: fill the box while keeping the image's aspect ratio; edges may be cropped.
- `contain`: show the whole image while keeping its aspect ratio; empty space may remain.
- `stretch`: fill the box, which can distort the image.
- `center`: show the image centered without scaling in some situations.

Use `cover` for a photo card, `contain` for a product illustration that must remain fully visible, and avoid `stretch` for photographs unless distortion is intended.

## 5. Use image dimensions deliberately

An image view needs a size. Fixed dimensions can work for a small icon or thumbnail, but a responsive photo can use the screen width and preserve its aspect ratio:

```tsx
const imageWidth = Math.min(width - 32, 600);
const imageHeight = imageWidth * (3 / 4);

<Image
  source={photo}
  style={{ width: imageWidth, height: imageHeight, borderRadius: 12 }}
  resizeMode="cover"
/>
```

The ratio `3 / 4` makes the height three quarters of the width. Use a ratio suited to the image and design.

## 6. Give images appropriate accessibility text

If the image communicates information, use a concise accessibility label. If it is decorative and repeated text already explains it, use an empty label or hide it from screen readers as supported by the component and platform. Avoid labels such as “image of” when they add no meaning; describe what matters.

For example, a profile photo may use “Mina's profile photo”, while a decorative divider should not be announced as meaningful content.

## 7. Load custom fonts

Custom font files are bundled assets. Install the Expo font package if the project does not already have it:

```sh
npx expo install expo-font
```

Load fonts before rendering text that uses them. Example using `useFonts`:

```tsx
import { useFonts } from "expo-font";
import { Text, View } from "react-native";

export function AppContent() {
  const [loaded, error] = useFonts({
    AppRegular: require("../assets/fonts/App-Regular.ttf"),
    AppBold: require("../assets/fonts/App-Bold.ttf"),
  });

  if (!loaded && !error) return null;
  if (error) return <Text>Could not load the app font.</Text>;

  return (
    <View>
      <Text style={{ fontFamily: "AppRegular", fontSize: 18 }}>Regular text</Text>
      <Text style={{ fontFamily: "AppBold", fontSize: 18 }}>Bold text</Text>
    </View>
  );
}
```

Use the actual font files in the folder. The names such as `AppRegular` are aliases used in styles; they do not have to match the file name. A root layout often loads fonts once for the whole app. Avoid showing a blank screen forever if loading fails; provide a fallback or error path.

## 8. Avoid downloading assets unnecessarily

Use bundled assets for images and fonts that must be available immediately or work offline. Use remote assets when content changes on the server or varies by user. For remote content, consider caching, loading placeholders, and retry behavior. Do not bundle giant images when a smaller optimized version is enough.

## 9. Common asset problems

- **Cannot find file:** check the relative path, capitalization, extension, and actual file location.
- **Image is invisible:** set width and height, confirm the parent has space, and inspect the network request if remote.
- **Photo is cropped unexpectedly:** try `contain` instead of `cover`, or change the image box ratio.
- **Font looks unchanged:** confirm the font loaded, the alias matches the `fontFamily`, and the correct text style uses it.
- **Works on one machine only:** make sure the actual asset file is tracked by Git and not ignored.
- **Remote image fails:** show a placeholder and make sure the URL is reachable from the device.

## Exercises with answers

### Exercise 1

What must you set for an image view to display at a predictable size?

**Answer:** Give it dimensions, usually a width and height or a layout that determines them.

### Exercise 2

Which resize mode shows the whole image without cropping but may leave empty space?

**Answer:** `contain`.

### Exercise 3

Why does `require("../assets/" + imageName)` often fail for a local image?

**Answer:** The bundler needs to discover static asset files during build, and a dynamically constructed path is not reliably discoverable. Use explicit static `require` calls or another supported asset mapping.

### Exercise 4

What should a screen do if a remote image request fails?

**Answer:** Show a useful placeholder or error state, and optionally let the user retry when appropriate.

## Coding challenge: build a resilient profile image

Create a `ProfileImage` component that receives a remote URI and accessibility label. Show a 96-by-96 image with rounded edges. If no URI is available, show a neutral placeholder. Include the solution.

### Solution

```tsx
import { Image, StyleSheet, Text, View } from "react-native";

type ProfileImageProps = { uri?: string; label: string };

export function ProfileImage({ uri, label }: ProfileImageProps) {
  if (!uri) {
    return (
      <View style={styles.placeholder} accessibilityLabel="No profile photo">
        <Text style={styles.initial}>{label.charAt(0).toUpperCase()}</Text>
      </View>
    );
  }

  return (
    <Image
      source={{ uri }}
      style={styles.image}
      resizeMode="cover"
      accessibilityLabel={label}
    />
  );
}

const styles = StyleSheet.create({
  image: { width: 96, height: 96, borderRadius: 48, backgroundColor: "#e2e8f0" },
  placeholder: { width: 96, height: 96, borderRadius: 48, backgroundColor: "#e2e8f0", alignItems: "center", justifyContent: "center" },
  initial: { fontSize: 30, fontWeight: "700", color: "#334155" },
});
```

This handles a missing URI. A production component can also track the image's loading and error events to replace a broken remote image with the same placeholder.

## Key takeaways

- Keep static assets in a clear folder and use literal paths for bundled files.
- Remote images need dimensions and can fail to load.
- Pick a resize mode that matches the content.
- Load custom fonts before using their family names and handle load errors.
- Add useful accessibility labels and choose bundled or remote assets intentionally.

## References

- [Expo Image](https://docs.expo.dev/versions/latest/sdk/image/)
