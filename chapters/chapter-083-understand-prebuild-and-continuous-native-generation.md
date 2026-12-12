# Chapter 083 - Understand Prebuild and Continuous Native Generation

Expo projects can manage native Android and iOS projects in different ways. In a Continuous Native Generation workflow, app configuration and config plugins describe native setup, and prebuild generates the native project. Understanding what is generated helps prevent edits from disappearing or diverging between platforms.

## 1. Managed configuration and native projects

The app config describes identity, assets, permissions, and plugins. The native projects contain platform-specific code and resources. Prebuild turns configuration and plugins into native project files.

```bash
npx expo prebuild
```

Prebuild may create or update `android/` and `ios/` directories. Review your repository policy before committing generated folders; teams differ depending on whether they maintain native projects directly or regenerate them.

## 2. Understand clean prebuild

```bash
npx expo prebuild --clean
```

The clean option regenerates native directories. Any manual changes inside those generated folders can be lost. Use it only when you understand the project state and have preserved any required native customization in configuration/plugins or version control.

## 3. Use config plugins

Config plugins apply native modifications during prebuild. A plugin can add permissions, resources, or native code. Keep plugin options in app config so a new developer can reproduce the setup.

```json
{
  "expo": {
    "plugins": [
      ["some-native-plugin", { "featureEnabled": true }]
    ]
  }
}
```

This is illustrative: use the actual plugin name and options for the installed package. An arbitrary string will fail if no plugin exists.

## 4. When direct native code is needed

Some features require editing Kotlin, Java, Swift, or Objective-C. In a generated-native workflow, prefer a config plugin or custom native module so the change is reproducible. If you maintain native directories directly, follow the team's convention and document why the change exists.

## 5. Choose a workflow

Use configuration and prebuild when plugins cover your needs and you want generated native projects. Maintain native projects directly when your app needs ongoing platform-specific changes that are easier to control by hand. Both approaches require native builds for native changes; a JavaScript reload cannot add a missing native module.

## 6. A safe prebuild workflow

1. Commit or preserve current work.
2. Inspect app config and package versions.
3. Run prebuild in a clean branch or known working tree.
4. Review generated changes on both platforms.
5. Build and run the app.
6. Confirm the same configuration regenerates the required setup.

## Exercises with answers

### Exercise 1

**Question:** Can a manual edit in a generated native folder survive `prebuild --clean`?

**Answer:** It may be removed. Store repeatable changes in app config/plugins or intentionally maintain the native project.

### Exercise 2

**Question:** Does a JavaScript reload install a new native package?

**Answer:** No. Native code changes require a compatible development or release build.

### Exercise 3

**Question:** Why review changes produced by a config plugin?

**Answer:** Plugins modify native files; review confirms that the resulting settings match the app's intent and do not add unnecessary changes.

### Exercise 4

**Question:** What should a team decide about generated `android/` and `ios/` directories?

**Answer:** Whether to commit and maintain them or regenerate them from config. Use one consistent, documented workflow.

## Coding challenge: choose where a native setting belongs

**Task:** A package requires an iOS permission string and adds a native resource. Pick a maintainable approach for a project that regenerates native folders.

**Solved answer:**

1. Configure the permission string in app config if supported.
2. Use the package's compatible config plugin to add the resource.
3. Run prebuild and inspect the generated iOS changes.
4. Build and test the app, then verify that rerunning prebuild produces the same required configuration.

Do not rely on a one-time edit that is erased the next time native projects are generated.

## Key takeaways

- Prebuild generates native projects from app config and plugins.
- Clean regeneration can remove manual native edits.
- Keep native customization reproducible with plugins or an intentionally maintained project.
- Native changes require native builds and should be reviewed on both platforms.

## References

- [Continuous Native Generation](https://docs.expo.dev/workflow/continuous-native-generation/)
