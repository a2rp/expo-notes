# Chapter 082 - Configure App Identity, Permissions, and Native Settings

An Expo app's native identity includes its display name, bundle identifier, package name, supported platforms, and permission messages. Configure these deliberately before publishing because identity values can affect installation, updates, and store records.

## 1. Set the app name and identifiers

```json
{
  "expo": {
    "name": "Field Notes",
    "slug": "field-notes",
    "ios": { "bundleIdentifier": "com.example.fieldnotes" },
    "android": { "package": "com.example.fieldnotes" }
  }
}
```

Replace the example identifiers with a unique value owned by the project. Once an app is distributed, changing its identifier can create a different app rather than an update to the existing installation.

## 2. Declare only required permissions

Native permissions are influenced by the APIs and packages the app uses. Review the final permissions in the generated build, remove unnecessary ones where supported, and explain sensitive access in platform-specific descriptions.

```json
{
  "expo": {
    "ios": {
      "infoPlist": {
        "NSCameraUsageDescription": "Camera access lets you scan a receipt."
      }
    }
  }
}
```

The wording should describe the actual feature. Do not request access “just in case.” Some permissions require a config plugin or package-specific setup.

## 3. Configure platform behavior

Set supported orientations, appearance, URL schemes, or other native values in app configuration when required. Make each setting purposeful and consistent with the product. Validate platform-specific values in real development builds.

## 4. Use config plugins for native changes

When a package needs native project changes, a config plugin applies them during prebuild. Prefer a maintained plugin over manually editing generated native files if the project uses Continuous Native Generation. Review plugin configuration and resulting native changes carefully.

## 5. Understand identity and updates

An application identifier, signing identity, and update channel have release consequences. Keep values stable across builds intended as updates. Use separate identifiers only for genuinely separate apps such as staging and production, and avoid mixing their users or backend data.

## 6. Verify the final configuration

- Inspect the resolved app config before building.
- Check Android and iOS identifiers independently.
- Verify permission dialogs show accurate explanations.
- Review the generated manifest/permission list.
- Build and install on each target platform after native changes.

## Exercises with answers

### Exercise 1

**Question:** Why should a production bundle identifier remain stable?

**Answer:** Stores and installed devices use it to identify the app. Changing it can make a release appear as a separate application.

### Exercise 2

**Question:** Should the app request microphone permission if it only displays audio files?

**Answer:** No. Playback does not require recording access; request microphone only for recording features.

### Exercise 3

**Question:** Where should a camera permission explanation describe its benefit?

**Answer:** In the platform permission description, using clear language that matches the real camera feature.

### Exercise 4

**Question:** Why verify permissions in the generated build?

**Answer:** Packages and native configuration can add permissions beyond what a screen directly requests.

## Coding challenge: review a configuration

**Task:** Given an app configuration, identify two risks and propose a safer revision.

```json
{
  "expo": {
    "name": "My App",
    "ios": { "bundleIdentifier": "com.test.app" },
    "android": { "package": "com.test.app" },
    "plugins": ["camera", "contacts", "location"]
  }
}
```

**Solved answer:**

1. `com.test.app` is generic and may not be an identifier controlled by the project; replace it with the project's unique stable identifier.
2. Camera, contacts, and location capabilities may be unnecessary. Keep only packages/features the app uses and review each native permission.
3. Add accurate platform permission explanations for the retained sensitive capabilities, and verify final resolved configuration.

## Key takeaways

- Treat app identifiers as long-lived release identity.
- Request and declare only permissions needed by real features.
- Use plugins and app configuration for repeatable native setup.
- Inspect resolved configuration and verify changes in actual platform builds.

## References

- [Expo app configuration](https://docs.expo.dev/workflow/configuration/)
