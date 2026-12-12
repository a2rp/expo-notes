# Chapter 122 - Troubleshoot Android, iOS, and Web Differences

Shared React Native code can behave differently across Android, iOS, and browsers. Differences come from native APIs, permissions, fonts, keyboard behavior, navigation conventions, and rendering support. Reproduce the issue on each target rather than assuming one platform's result applies to all.

## 1. Record a precise reproduction

Capture platform, OS/browser version, device/screen size, app build, steps, expected result, actual result, and relevant redacted logs. Note whether the failure occurs only in development or also in a release build.

## 2. Check platform support

Confirm the package supports the failing platform and that required native configuration is present. A capability may work on iOS but need a separate Android permission/config, or it may not be implemented on web.

```tsx
if (Platform.OS === 'web') {
  return <WebFallback />;
}
return <NativeFeature />;
```

Use an explicit fallback instead of silently rendering a broken control.

## 3. Compare layout and safe areas

Screen cutouts, status bars, system navigation, font metrics, and keyboard resizing vary. Use safe-area-aware layouts, flexible sizing, and test small and large screens. Avoid relying on fixed pixel positions that only match one device.

## 4. Check permissions and lifecycle

Permission prompts, background behavior, notifications, camera, and location differ by platform. Test granted, denied, and restricted states. Confirm the screen handles app background/foreground and hardware back behavior appropriately.

## 5. Test web-specific behavior

Web uses browser history, URL routes, keyboard/mouse, and browser security rules. Test direct route entry, refresh, focus, responsive layout, HTTPS requirements, and unsupported native APIs. A native-only package may need a web implementation or a clear unsupported state.

## 6. Use platform-specific files when useful

Keep shared business logic common, but isolate substantial platform differences into `.ios`, `.android`, or `.web` files with a consistent interface. This is easier to maintain than deeply nested conditionals throughout one component.

## 7. Compare development and release builds

Development mode can mask bundling, configuration, and optimization issues. Reproduce important failures in a release-like build. Ensure the binary includes the expected native packages and the correct API environment.

## Exercises with answers

### Exercise 1

**Question:** What should a web build do when a native camera package is unsupported?

**Answer:** Provide a web camera implementation if supported, or show a clear fallback such as selecting an image file.

### Exercise 2

**Question:** Why record device and OS in a bug report?

**Answer:** Platform behavior and supported APIs can vary by device/OS version, narrowing the reproduction.

### Exercise 3

**Question:** What can break a layout that uses hard-coded top padding?

**Answer:** Status bars, notches, safe areas, and different screen dimensions.

### Exercise 4

**Question:** Should a component test only on Android if the app ships on iOS and web?

**Answer:** No. Each supported platform needs targeted verification for its APIs and interactions.

## Coding challenge: show a platform fallback

**Task:** A feature is native-only. Render the native screen on iOS/Android and a friendly web message on browser.

**Solved answer:**

```tsx
function DeviceScannerRoute() {
  if (Platform.OS === 'web') {
    return <Text>Scanning is available in the mobile app. You can upload an image here instead.</Text>;
  }
  return <NativeScanner />;
}
```

Ensure the web fallback offers a meaningful alternative, and test the native scanner on both platforms with permission granted and denied.

## Key takeaways

- Reproduce and document platform-specific behavior precisely.
- Verify package support, permissions, lifecycle, and native configuration.
- Use responsive/safe-area-aware layouts and test keyboard/back behavior.
- Isolate large platform differences and provide clear web/unsupported fallbacks.

## References

- [Platform-specific code](https://reactnative.dev/docs/platform-specific-code)
