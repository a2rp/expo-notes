# Chapter 024 - Manage Packages with Expo CLI

An app is built from your own code and packages written by other developers. Packages can provide navigation, icons, image handling, testing tools, and many other features. Expo CLI helps install packages and checks whether their versions fit your Expo project.

## 1. What is a package?

A package is reusable code distributed for a project to install. For example, an app might use a navigation package to move between screens. Packages are recorded in `package.json`, and the exact installed dependency information is recorded in a lockfile such as `package-lock.json`.

```text
package.json         # Declared dependencies and scripts
package-lock.json    # Exact dependency tree selected by npm
node_modules/        # Installed package files (generated locally)
```

Usually, `node_modules` is not committed to Git. The package manifest and lockfile are committed so another developer can reproduce the install.

## 2. Start from the project root

Run package commands from the folder containing the app's `package.json`:

```sh
cd my-expo-app
npm install
```

If you are already in the project folder, `npm install` reads the package manifest and lockfile, then installs the project's dependencies. Avoid running it from a parent folder by mistake, where it might operate on a different project.

## 3. Add a package

For Expo libraries that need native code, prefer:

```sh
npx expo install expo-camera
```

Expo CLI chooses a version compatible with the project's Expo SDK where compatibility information is available. It also adds the package to the project manifest. Use the exact package name from the feature's installation instructions, but don't copy a version number from an unrelated project without checking compatibility.

For a JavaScript-only tool or a package whose installation instructions call for npm, use:

```sh
npm install package-name
```

Example:

```sh
npm install date-fns
```

The package manager updates `package.json` and the lockfile. Commit both files when they change.

## 4. Add a development-only tool

Tools used only while developing, such as many formatters and test utilities, can be installed as development dependencies:

```sh
npm install --save-dev eslint
```

The dependency appears under `devDependencies`. A library imported by the app at runtime generally belongs in `dependencies`. Follow the package's intended usage: an app runtime dependency should not be hidden as a development-only tool.

## 5. Check package compatibility

After installing packages or changing SDK versions, ask Expo to inspect the project:

```sh
npx expo install --check
```

To let Expo correct compatible package versions when the project reports mismatches, use:

```sh
npx expo install --fix
```

Review the changes afterward. A version fix can update your manifest and lockfile, so inspect them and run the app or its tests. Don't run a fix blindly if you have a carefully pinned dependency or a project-specific reason for a different version.

## 6. Remove a package cleanly

When a package is no longer used, uninstall it with the package manager:

```sh
npm uninstall date-fns
```

This removes it from the manifest and updates the lockfile. Also remove imports and code that used the package. Manually deleting a folder inside `node_modules` is not a proper uninstall because the package manager still considers it installed.

## 7. Install exactly from the lockfile

For repeatable installs, especially on build servers, use the package manager's lockfile-enforcing command:

```sh
npm ci
```

`npm ci` removes the existing `node_modules` folder and installs the versions in `package-lock.json`. It expects the lockfile and `package.json` to agree. If they do not agree, resolve the mismatch locally, then commit the updated manifest and lockfile together.

## 8. Understand package scripts

Use scripts already defined by the project. Common examples include:

```sh
npm run start
npm run android
npm run web
```

To see the available scripts, inspect the `scripts` section in `package.json` or run:

```sh
npm run
```

Do not assume every project has the same script names. One starter may use `start`, `android`, and `web`; another may have extra scripts for linting or tests.

## 9. Understand native packages and development builds

Some packages are JavaScript-only. Others include native Android or iOS code. Installing a native package may require a development build that contains that native code. The standard Expo Go app has a fixed set of native libraries, so a package that isn't included there cannot be loaded into Expo Go just by restarting JavaScript.

After adding a native dependency, follow the package's setup requirements. You may need a config plugin, native project generation, and a new development build. Installing the package is only one part of setup.

## 10. Troubleshooting a package install

If a package fails to install or the app fails to start, use this sequence:

1. Confirm the terminal is in the app root.
2. Read the first meaningful error message, not just the last line.
3. Check the package name and whether it supports your platform and project workflow.
4. Run `npx expo install --check` for version mismatches.
5. If the package includes native code, confirm the current app build includes it.
6. Reinstall from the lockfile only when appropriate: `npm ci` deletes and recreates `node_modules`.
7. Start the project and test the feature on the target platform.

Avoid deleting the lockfile as a first troubleshooting step. That can select a different dependency tree and make the problem harder to reproduce.

## Worked example: add and verify a library

Suppose a project needs the Expo camera library:

```sh
npx expo install expo-camera
npx expo install --check
npm run start
```

After the install, review `package.json` and the lockfile. Then test the app. If you need to use a custom native module not included in the current runtime, create or rebuild a development build before testing it.

## Exercises with answers

### Exercise 1

Which command is the Expo-aware way to install an Expo native library?

**Answer:** `npx expo install package-name`, for example `npx expo install expo-camera`.

### Exercise 2

Which files should usually be committed after adding an npm package?

**Answer:** Commit the updated `package.json` and the package manager's lockfile, such as `package-lock.json`. Do not commit `node_modules`.

### Exercise 3

What does `npm ci` do, and what is one important condition for it to work?

**Answer:** It removes and recreates the installed dependencies using the lockfile. The lockfile and `package.json` must be in sync.

### Exercise 4

You installed a package with native code, but the app says the native module is missing. Why might restarting the JavaScript server be insufficient?

**Answer:** The installed app binary may not contain that native module. You may need a development build that includes the dependency.

### Exercise 5

Why is manually deleting `node_modules/some-package` not the right way to uninstall a package?

**Answer:** The manifest and lockfile still describe it as installed. Use `npm uninstall some-package` so the package manager updates the project records too.

## Coding challenge: add a package and create a repeatable install note

Your team is adding an Expo library named `expo-camera`. Write the commands to install it compatibly, check the project for package mismatches, start the app, and later reproduce the install from the committed npm lockfile.

### Solution

```sh
npx expo install expo-camera
npx expo install --check
npm run start
```

After verifying the app, commit the changed `package.json` and `package-lock.json`. A teammate can then run:

```sh
npm ci
npm run start
```

If camera support requires a custom development build in this project, build and install that updated app before testing the camera feature.

## Key takeaways

- Install Expo libraries with `npx expo install` when SDK compatibility matters.
- Keep the manifest and lockfile together under version control.
- Use `npm ci` for clean, lockfile-based installs.
- Native dependencies may require a development build.
- Review package changes and test on the platform where the feature will run.

## References

- [Expo CLI](https://docs.expo.dev/more/expo-cli/)
