# Chapter 081 - Manage App Icons, Splash Screens, and System UI

The icon, launch screen, status bar, and navigation bar help an app feel complete. These assets and settings are part of the native app configuration, so changes may require a new build rather than a JavaScript reload.

## 1. Prepare an app icon

Create a high-resolution square icon that remains recognizable at small sizes. Avoid text that becomes unreadable, transparent edges that render unpredictably, and important artwork near the crop boundary. Configure it in the app configuration file:

```json
{
  "expo": {
    "icon": "./assets/app-icon.png"
  }
}
```

Use appropriate platform-specific icon assets if the app design calls for them. Validate the actual generated icon in a build on each platform.

## 2. Configure a splash screen

A splash screen appears while the native app starts. Use an image or logo that scales well and a background color that matches the first screen.

```json
{
  "expo": {
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#f5f5f5"
    }
  }
}
```

Modern Expo projects may use a dedicated splash-screen config plugin and platform settings. Follow the configuration format supported by the project's SDK and rebuild after native configuration changes.

## 3. Keep splash visible until ready

If the first screen needs to load local data, the native splash can be held briefly while the app prepares. Always hide it on both success and failure; otherwise the user can be stuck on a blank launch screen.

```tsx
useEffect(() => {
  async function prepare() {
    try { await loadRequiredStartupData(); }
    catch { setStartupNotice('Some data could not be loaded.'); }
    finally { await SplashScreen.hideAsync(); }
  }
  prepare();
}, []);
```

Avoid long startup work. Show the main app as soon as essential setup is done and load optional content afterward.

## 4. Configure status and navigation bars

Set status bar style and navigation bar appearance to keep text readable against the screen. Test light and dark themes, edge-to-edge layouts, and devices with display cutouts. Avoid hard-coded padding that ignores safe areas.

```tsx
<StatusBar style="dark" />
```

The correct style depends on the configured screen background and color scheme. Keep contrast sufficient and update the style when theme changes.

## 5. Rebuild and verify native changes

App icon and splash changes affect native resources. Restarting Metro may not update an already installed binary. Create a new development/production build when required, install it, and verify launch behavior on device.

## Exercises with answers

### Exercise 1

**Question:** Why can an icon change require a new native build?

**Answer:** The icon is packaged as a native resource in the installed app, not loaded as ordinary screen JavaScript.

### Exercise 2

**Question:** What should happen if startup data loading fails while the splash is visible?

**Answer:** Record or show a useful fallback state and hide the splash in a `finally` path.

### Exercise 3

**Question:** Why test an icon at small sizes?

**Answer:** Fine details and text may disappear on a home screen or notification badge.

### Exercise 4

**Question:** How do you prevent status bar text from becoming unreadable?

**Answer:** Match the status bar style to the screen background and verify adequate contrast in supported themes.

## Coding challenge: hide the splash after preparation

**Task:** Run an asynchronous setup step, tolerate failure, and always hide the splash.

**Solved answer:**

```tsx
async function initializeApp() {
  try {
    await loadLocalPreferences();
  } catch {
    setStartupWarning('Preferences could not be loaded. Default settings are active.');
  } finally {
    await SplashScreen.hideAsync();
  }
}
```

Call this during startup after preventing automatic splash hiding with the package's supported API. Keep setup short and ensure the UI has sensible defaults when preferences are unavailable.

## Key takeaways

- Icons and splash screens are native resources with platform-specific constraints.
- Keep launch visuals simple and readable at every size.
- Always hide the splash even when startup work fails.
- Rebuild native binaries when configuration changes require it and verify on device.

## References

- [Expo SplashScreen](https://docs.expo.dev/versions/latest/sdk/splash-screen/)
