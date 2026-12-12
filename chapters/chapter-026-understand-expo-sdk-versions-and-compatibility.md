# Chapter 026 - Understand Expo SDK Versions and Compatibility

An Expo project contains several related versions: the Expo SDK, React Native, React, and packages that connect to native device features. These versions work together as a tested set. Understanding that relationship helps you avoid confusing build errors and choose compatible libraries.

## 1. What is the Expo SDK?

The Expo SDK is a collection of tools and libraries for building mobile and web apps with Expo. It includes Expo modules for device capabilities and integrates with a compatible React Native version.

Think of an SDK version as a tested platform set. It is not just a number attached to the Expo command. The SDK determines which versions of core packages and native modules are expected to work together.

## 2. Where is the project's SDK version recorded?

In a typical Expo app, check the `expo` dependency in `package.json`:

```json
{
  "dependencies": {
    "expo": "~55.0.0",
    "react": "19.0.0",
    "react-native": "0.83.0"
  }
}
```

The numbers above only illustrate the relationship; they are not a recommendation for a new project. Use the versions generated for your project and the compatibility information for the SDK you are targeting.

An `sdkVersion` field in app configuration can be redundant in modern projects. If it exists, make sure it agrees with the installed `expo` package or follow the project's migration instructions before removing or changing it.

## 3. Why versions are coordinated

React Native's native runtime, React, Expo modules, and third-party libraries rely on APIs and build tooling that change over time. A library may require a specific React Native range or may need native code compiled against a compatible SDK.

Installing a random latest version can therefore create a mismatch. Expo-aware installation selects a compatible version when package metadata is available:

```sh
npx expo install expo-camera
```

For a third-party library, inspect its compatibility requirements and use the version that supports your project's Expo SDK and React Native version.

## 4. Semantic version ranges in beginner terms

Package versions often look like `4.2.1`: major, minor, and patch numbers.

- A **patch** release usually fixes bugs without changing the intended API.
- A **minor** release may add features while aiming to preserve compatibility.
- A **major** release may contain breaking changes.

The symbols in `package.json` affect which versions a package manager may select. For example, `^4.2.1` commonly permits compatible updates below version 5, while `~4.2.1` commonly permits patch updates below version 4.3. Exact behavior follows the package manager's version rules. A lockfile records the concrete versions installed for the project.

Even when a version range allows an update, an app should be tested after dependencies change.

## 5. Check compatibility before changing versions

Use the project tools to inspect dependency alignment:

```sh
npx expo install --check
npx expo-doctor
```

The first command checks packages against the current SDK's expected versions. The diagnostic command checks common project problems. Read the output and fix relevant items rather than suppressing every warning.

To align packages that Expo knows how to validate, you can use:

```sh
npx expo install --fix
```

Review the resulting manifest and lockfile changes. Then start the app, run tests, and test native features on target devices or simulators.

## 6. Upgrade one SDK step at a time

When upgrading, use the official upgrade process for the version you are moving to. A safe high-level workflow is:

1. Commit or back up the working project.
2. Read the upgrade notes for the target SDK and identify removed or changed APIs.
3. Update the Expo package to the target SDK as directed.
4. Align related package versions with `npx expo install --fix`.
5. Run `npx expo-doctor` and address findings.
6. Update or regenerate native projects according to the project's workflow.
7. Build and test Android, iOS, and web where applicable.
8. Commit the completed upgrade separately so it is easy to review or revert.

Avoid upgrading Expo, React Native, and a large set of unrelated libraries all at once without a clear reason. Smaller changes make failures easier to trace.

## 7. Expo Go compatibility and app compatibility

Expo Go is a prebuilt development app with a specific Expo SDK and set of native modules. A project may be correct while the installed Expo Go app is incompatible with that project's SDK. The project SDK and the Go app must be compatible.

If you see a version mismatch:

1. Check the `expo` dependency in `package.json`.
2. Check that the Expo Go app or simulator build supports the project SDK.
3. Run the dependency checks.
4. Consider upgrading the project or using a development build when that better fits the app.

A development build gives your project control over the native modules included in its own app binary.

## 8. Lockfiles make installs repeatable

`package.json` records dependency ranges; a lockfile records the selected dependency tree. Commit the lockfile that belongs to the package manager you use. Avoid mixing npm, Yarn, pnpm, and Bun lockfiles casually in one project.

For npm, a clean install from the lockfile is:

```sh
npm ci
```

If changing SDK packages changes `package-lock.json`, commit the updated lockfile with `package.json`. A teammate can then install the same tree instead of independently resolving a different set of package versions.

## 9. A practical compatibility checklist

Before adding or updating a package, ask:

- Does it support this Expo SDK and React Native version?
- Does it include native code?
- Is it supported in Expo Go, or does the app need a development build?
- Does it require a config plugin or platform permissions?
- Is the installed version compatible with the package's peer dependencies?
- Have I tested the feature after installation?

## Common mistakes

- Updating React Native manually without following the Expo SDK upgrade process.
- Assuming the highest package version is always the right version.
- Ignoring dependency check warnings without understanding them.
- Deleting a lockfile to make a warning disappear.
- Treating an Expo Go mismatch as proof that the app source itself is broken.
- Upgrading several major parts of the app in one unreviewable change.

## Exercises with answers

### Exercise 1

Where should you look first to identify the Expo SDK used by a project?

**Answer:** Look at the `expo` dependency in the project's `package.json`.

### Exercise 2

Why can installing the newest native library version cause problems?

**Answer:** It may require a different React Native or Expo SDK version, use incompatible native APIs, or require a build setup the project does not have.

### Exercise 3

What does `npx expo install --check` help you find?

**Answer:** It checks whether installed packages align with versions expected by the project's Expo SDK, for packages that can be validated.

### Exercise 4

Why should you commit the lockfile after an SDK upgrade?

**Answer:** It records the resolved dependency tree so other machines and build environments can reproduce the tested installation.

### Exercise 5

An app fails to open in Expo Go and reports an SDK mismatch. Name two things to check.

**Answer:** Check the project's `expo` package version and whether the installed Expo Go app supports that SDK. Also check package compatibility and consider using a development build if needed.

## Coding challenge: create an upgrade verification checklist

Write a small `package.json` scripts section with commands to start the app, check Expo package versions, and run Expo project diagnostics. Then write the command sequence a developer should use after updating dependencies.

### Solution

```json
{
  "scripts": {
    "start": "expo start",
    "check:packages": "expo install --check",
    "check:project": "npx expo-doctor"
  }
}
```

The exact executable availability can depend on the project tooling, so a direct command sequence is also clear:

```sh
npx expo install --check
npx expo-doctor
npm run start
```

After startup, test every affected route and native feature on the platforms the app supports. Review `package.json` and the lockfile, and commit the verified upgrade as its own change.

## Key takeaways

- An Expo SDK is a coordinated set of Expo, React Native, React, and native library versions.
- Install Expo modules with Expo-aware tools and verify third-party library requirements.
- Use compatibility checks and project diagnostics before and after upgrades.
- Keep lockfiles committed so installs stay reproducible.
- Upgrade deliberately, review changes, and test on the platforms you support.

## References

- [Expo SDK reference](https://docs.expo.dev/versions/latest/)
