# Chapter 084 - Customize Native Projects with Config Plugins

Config plugins let an Expo project apply repeatable native changes during prebuild. They help keep native configuration consistent across developers and build machines. A plugin can be built into a package or written for a project-specific requirement.

## 1. Add a plugin to app config

```json
{
  "expo": {
    "plugins": ["expo-camera"]
  }
}
```

The package may also require options:

```json
{
  "expo": {
    "plugins": [
      ["expo-camera", { "cameraPermission": "Use the camera to scan receipts." }]
    ]
  }
}
```

Use only options supported by the installed plugin version. A plugin name or option copied from another SDK may not exist.

## 2. How plugin changes are applied

During prebuild, plugins can modify native project configuration, permissions, resources, and build files. They should be deterministic: applying the plugin repeatedly should not duplicate entries or produce arbitrary changes. Review generated diffs after running prebuild.

## 3. Order and options

Some plugins depend on changes from others. Keep configuration simple and understand dependencies. When a plugin has options, use a clear object or tuple form and keep environment-specific values controlled.

```js
export default {
  expo: {
    plugins: [
      ['some-plugin', { enabled: true, message: 'Feature access explanation' }],
    ],
  },
};
```

This is a shape example, not a real plugin package. Replace it with the actual supported plugin.

## 4. Create a small local plugin

A project plugin can be a JavaScript module that receives a config and uses Expo config-plugin helpers to modify native files. It should make the smallest necessary changes and be safe to run repeatedly.

```js
const { withInfoPlist } = require('@expo/config-plugins');

module.exports = function withReceiptCamera(config) {
  return withInfoPlist(config, (config) => {
    config.modResults.NSCameraUsageDescription ??=
      'Camera access lets you scan a receipt.';
    return config;
  });
};
```

The snippet requires the config plugin package and must be tested with the project SDK. Avoid overwriting a value already set by the app unless that is intentional. Platform-specific modifications should use the correct mod for that platform.

## 5. Test plugin behavior

1. Run prebuild in a clean working tree or branch.
2. Inspect the changed native files.
3. Run prebuild again and confirm it does not duplicate changes.
4. Build and test on the target platform.
5. Test a fresh clone or clean generation so local leftovers do not hide missing configuration.

## 6. Common mistakes

- Adding a plugin without installing its package.
- Using options unsupported by the installed version.
- Editing generated native files without a repeatable plugin.
- Overwriting another plugin's configuration unintentionally.
- Failing to test both clean generation and a real native build.

## Exercises with answers

### Exercise 1

**Question:** What problem does a config plugin solve?

**Answer:** It applies native project changes reproducibly from app configuration during prebuild.

### Exercise 2

**Question:** Why should a plugin be idempotent?

**Answer:** Re-running prebuild should not duplicate permissions, resources, or build entries.

### Exercise 3

**Question:** What should you inspect after adding a plugin?

**Answer:** The generated native diff, followed by a clean regeneration and a build on the affected platform.

### Exercise 4

**Question:** Should a local plugin overwrite an app's permission description every time?

**Answer:** Only if that is explicit intent. Prefer setting a default when absent so the app's deliberate value is preserved.

## Coding challenge: preserve an app-provided permission message

**Task:** Write a plugin mod that adds a default camera message only when none is configured.

**Solved answer:**

```js
const { withInfoPlist } = require('@expo/config-plugins');

function withCameraMessage(config) {
  return withInfoPlist(config, (mod) => {
    if (!mod.modResults.NSCameraUsageDescription) {
      mod.modResults.NSCameraUsageDescription = 'Camera access supports photo capture.';
    }
    return mod;
  });
}

module.exports = withCameraMessage;
```

Test the plugin both when the key is missing and when the app already provides a custom message. Also verify that the generated app displays the intended system prompt.

## Key takeaways

- Config plugins encode native changes as repeatable project configuration.
- Use only plugin options supported by installed versions.
- Preserve intentional app configuration and make modifications idempotent.
- Inspect generated changes, regenerate cleanly, and build/test native output.

## References

- [Config plugins](https://docs.expo.dev/config-plugins/introduction/)
