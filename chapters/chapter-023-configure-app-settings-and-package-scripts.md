# Chapter 023 - Configure App Settings and Package Scripts

An Expo project has two files that beginners often confuse: **app configuration** describes the app, while **package scripts** provide short names for terminal commands. This chapter explains what each one does and how to change settings safely.

## 1. What app configuration is for

The app configuration tells Expo information such as the app's display name, project slug, version, screen orientation, and appearance. It is usually kept in `app.json` at the root of the project.

```text
my-first-app/
├── app.json
├── package.json
└── app/
```

A small static configuration can look like this:

```json
{
  "expo": {
    "name": "Garden Journal",
    "slug": "garden-journal",
    "version": "1.0.0",
    "orientation": "portrait",
    "userInterfaceStyle": "automatic"
  }
}
```

The `name` is the human-readable app name. The `slug` is a short project identifier, usually written in lowercase with hyphens. `version` is the app's public version label. `orientation` describes the preferred screen orientation. `userInterfaceStyle: "automatic"` allows the app to follow the device's light or dark appearance when supported by the app's styles.

Changing a value in this file does not magically change every screen. For example, `userInterfaceStyle` cannot make hard-coded black text readable on a dark background. Your interface still needs appropriate colors.

## 2. App configuration is not application data

Use configuration for settings that describe the application or affect how it is built. Keep changing user data, such as a person's journal entries, in application state or storage.

| Put this in app configuration | Put this in app code or storage |
| --- | --- |
| Display name and app version | The user's profile name |
| Preferred orientation | A selected photo or note |
| Platform-specific build settings | A shopping cart's current contents |
| A plugin's supported options | A user's theme choice, if it changes per user |

Do not add arbitrary keys expecting Expo or the native platforms to understand them. A setting must be supported by Expo or by a config plugin that handles it.

## 3. Read configuration carefully

JSON requires double quotes around keys and text values. It does not allow comments or trailing commas.

Valid JSON:

```json
{
  "expo": {
    "name": "Recipe Box",
    "slug": "recipe-box"
  }
}
```

Invalid JSON examples:

```json
{
  expo: { "name": "Recipe Box", } // unquoted key, trailing comma, and comment
}
```

When editing `app.json`, preserve the existing fields that the project needs. Do not replace the entire file with a tiny example unless you know all previous configuration is unnecessary.

## 4. Static and dynamic configuration

`app.json` is static: its values are written directly in JSON. Some projects use `app.config.js` or `app.config.ts` when configuration needs to be computed. A dynamic config is executable code, so it should stay simple and should not print secrets or depend on unavailable files.

Example JavaScript config:

```js
export default ({ config }) => ({
  ...config,
  name: "Garden Journal",
  slug: "garden-journal",
});
```

The spread (`...config`) keeps the config Expo already supplied, and the later fields override the matching values. A project should use the configuration format it was set up for; do not create a second config file just to copy an example.

## 5. Package scripts are command shortcuts

`package.json` stores project metadata, dependencies, and scripts. A script maps a short name to a command. For example:

```json
{
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web"
  }
}
```

You can then run:

```sh
npm run start
npm run android
npm run web
```

When a script name matches a common npm shortcut, npm permits a shorter form. For example, `npm start` is a shorthand for `npm run start`. `npm run android` still includes `run` because `android` is a custom script name.

Package scripts do not configure the installed app. They only make terminal commands easier to remember and repeat.

## 6. Inspect the resolved configuration

Before debugging a setting, inspect the configuration Expo resolves from the project files:

```sh
npx expo config
```

This can reveal misspelled fields or unexpected values. Keep your config readable, and check the terminal output before changing more settings.

## 7. Understand when a change needs a new native build

Some settings affect only JavaScript or app metadata; others affect native projects, permissions, icons, or build behavior. A change that affects native code may require generating or rebuilding the native app before it appears on a device. Restart the development server after configuration changes, and create a fresh development or release build when the change requires native code to be updated.

If a setting does not appear, check these things in order:

1. Is the field spelled correctly and placed under the `expo` object?
2. Does the field support the platform and workflow used by this project?
3. Does a config plugin need to process the setting?
4. Does this change require a new native build?
5. Did the app actually load the updated build or bundle?

## 8. Worked example: add a script safely

Suppose `package.json` already has dependencies and scripts. Add the new entry inside its existing `scripts` object instead of replacing the whole file:

```json
{
  "scripts": {
    "start": "expo start",
    "check-config": "expo config"
  }
}
```

Run it with:

```sh
npm run check-config
```

If the project already has a `check-config` script, choose a different name or update the existing script intentionally.

## 9. Common beginner mistakes

- Putting a script such as `"start": "expo start"` in `app.json`. Scripts belong in `package.json`.
- Putting app display settings inside the `scripts` object. App settings belong in Expo configuration.
- Adding a comma after the last item in JSON.
- Replacing a generated `package.json` and accidentally deleting dependencies.
- Assuming every native setting takes effect without rebuilding the native app.
- Committing a private API key in app configuration. Values bundled into a client app should be treated as visible to app users.

## Exercises with answers

### Exercise 1

Which file should contain the app's display name: `app.json` or `package.json`?

**Answer:** Put the Expo display name in app configuration, commonly `app.json`, under the `expo` object.

### Exercise 2

Where should you put a script named `"web": "expo start --web"`?

**Answer:** Put it in the `"scripts"` object in `package.json`.

### Exercise 3

Does changing a JavaScript script shortcut update the app's native permissions?

**Answer:** No. A script only defines a terminal command. Native permissions are configured through supported app configuration and, when needed, a config plugin and a new native build.

### Exercise 4

Find the JSON error:

```json
{
  "expo": {
    "name": "Pocket Notes",
    "slug": "pocket-notes",
  }
}
```

**Answer:** The comma after `"pocket-notes"` is trailing and invalid in JSON. Remove it.

Corrected version:

```json
{
  "expo": {
    "name": "Pocket Notes",
    "slug": "pocket-notes"
  }
}
```

### Exercise 5

How do you run a custom script called `check-config` with npm?

**Answer:** Run `npm run check-config` from the project root.

## Coding challenge: configure a simple reading app

Create an Expo configuration for an app named **Daily Reader**, with the slug `daily-reader`, version `1.0.0`, portrait orientation, and automatic interface style. Add npm scripts for starting the app and opening its web version. Then show the commands that run both scripts.

### Solution

`app.json`:

```json
{
  "expo": {
    "name": "Daily Reader",
    "slug": "daily-reader",
    "version": "1.0.0",
    "orientation": "portrait",
    "userInterfaceStyle": "automatic"
  }
}
```

Add these entries to the existing `scripts` object in `package.json`:

```json
{
  "scripts": {
    "start": "expo start",
    "web": "expo start --web"
  }
}
```

Run the app with `npm run start`, or run its web version with `npm run web`. In a real project, preserve any other existing scripts and dependencies in `package.json`.

## Key takeaways

- Expo app configuration describes the app and supported build settings.
- `package.json` scripts are shortcuts for terminal commands.
- Keep each kind of setting in its proper file and preserve existing project configuration.
- Check JSON syntax, inspect the resolved config, and rebuild when a change affects native code.
- Never treat client-side configuration as a safe place for private secrets.

## References

- [Expo app configuration](https://docs.expo.dev/workflow/configuration/)
