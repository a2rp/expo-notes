# Chapter 009 — Install Node.js and Choose a Package Manager

Expo's command-line tools run with Node.js. A package manager downloads and records JavaScript libraries for your project. Before creating an app, install a supported Node.js Long-Term Support (LTS) release and learn the few package commands you will use regularly.

## Learning Goals

- Explain what Node.js does in an Expo workflow.
- Verify Node.js and a package manager in a terminal.
- Read the important parts of `package.json`.
- Choose one package manager and keep its lockfile consistent.
- Distinguish ordinary package installation from Expo-compatible installation.

## What Node.js Does

JavaScript can run in a browser or on a server. Node.js runs JavaScript programs on your computer. Expo's project tools, bundler, and command-line commands use Node.js while you develop and build.

Node.js also includes the `corepack` utility in many releases; package managers such as npm, Yarn, or pnpm manage project dependencies. You normally do not need to install every package manager. Choose the one used by your project and follow its lockfile.

## Install and Verify

Install an LTS version of Node.js using the installer or package manager appropriate for your operating system. Close and reopen the terminal after installation so it can find the updated executable.

```sh
node --version
npm --version
```

Both commands should print version numbers. To check where the programs are located:

```sh
# Windows PowerShell
Get-Command node
Get-Command npm

# macOS or Linux
which node
which npm
```

If the terminal says the command is not recognized, restart the terminal first. If it still fails, confirm that Node.js installed correctly and that its executable directory is on `PATH`.

## A Package Manager's Role

Packages are reusable libraries and tools. A package manager downloads packages, records dependency versions, and stores the project's dependency tree.

| File | Purpose |
| --- | --- |
| `package.json` | Project name, commands, and dependency version ranges |
| `package-lock.json` | Exact dependency resolution produced by npm |
| `yarn.lock` | Exact dependency resolution produced by Yarn |
| `pnpm-lock.yaml` | Exact dependency resolution produced by pnpm |
| `node_modules/` | Installed package files, normally regenerated rather than committed |

Commit the lockfile for the package manager the project uses. Do not keep multiple lockfiles unless the team intentionally supports multiple package managers; conflicting lockfiles can install different dependency trees.

## Read `package.json`

```json
{
  "name": "trail-notes",
  "version": "1.0.0",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "web": "expo start --web"
  },
  "dependencies": {
    "expo": "~55.0.0",
    "react": "19.0.0",
    "react-native": "0.82.0"
  }
}
```

The version values above are illustrative, not a recommendation for a new project. Use the versions generated for your Expo SDK and update them together through the project's supported upgrade process. `scripts` are shortcuts; for example, `npm run start` runs the `start` script.

## Basic npm Commands

```sh
npm install                 # install dependencies from package.json/lockfile
npm install package-name    # add a regular package
npm uninstall package-name # remove a package
npm run start              # run a named script
npm run                    # list available project scripts
```

`npx` can run a package command without a separate global installation:

```sh
npx expo start
npx create-expo-app@latest sample-app
```

When a project's command already exists in its dependencies, use the project script or `npx` from the project folder so the local version is selected.

## Expo-Aware Package Installation

Expo libraries and native modules can require a particular version for the project's SDK. Use the Expo installer for a compatible package:

```sh
npx expo install expo-image-picker
```

The installer selects a compatible version when package metadata supports it. For a plain JavaScript utility that has no native dependency, a regular package-manager install may be enough:

```sh
npm install date-fns
```

After adding a native dependency, check whether the project requires a development build. A JavaScript-only package normally does not require rebuilding the native shell.

## Use One Package Manager Consistently

If the project contains `package-lock.json`, use npm. If it contains `yarn.lock`, use Yarn. If it contains `pnpm-lock.yaml`, use pnpm. Do not delete a lockfile just to silence a warning; first understand why it exists.

For a clean npm reinstall, remove generated dependencies and reinstall from the lockfile:

```sh
npm ci
```

`npm ci` expects `package-lock.json`, removes the existing `node_modules`, and installs the exact locked dependency tree. It is useful for clean build environments. Do not use it as a replacement for `npm install` when you intentionally need to update the lockfile.

## Example: Add a Small Utility

```sh
npm install date-fns
```

Then use it in TypeScript:

```ts
import { format } from 'date-fns';

const label = format(new Date(2026, 0, 5), 'MMM d, yyyy');
console.log(label); // Jan 5, 2026
```

The JavaScript utility formats a date. It does not add native code, so it normally works with the same app binary. The exact output depends on the format string and the date supplied.

## Common Mistakes

- **Installing an old unsupported Node.js version:** use a currently supported LTS release and check project requirements.
- **Running commands in the wrong folder:** enter the project folder that contains `package.json`.
- **Mixing npm and pnpm in one repository:** pick one and commit its lockfile.
- **Installing a native package without considering the app binary:** check Expo compatibility and the development-build requirement.
- **Deleting a lockfile to fix a dependency error:** inspect the error and use the matching package manager.
- **Committing `node_modules`:** commit manifests and lockfiles; let the package manager recreate installed files.

## Exercises — With Answers

### 1. Why does an Expo developer need Node.js?

**Answer:** Expo's development commands and JavaScript tooling run through Node.js on the computer.

### 2. Which file records npm's exact resolved dependency tree?

**Answer:** `package-lock.json`.

### 3. Which command is suitable for installing a compatible Expo native library?

**Answer:** `npx expo install package-name`, replacing `package-name` with the library.

### 4. What should you do if the project has `pnpm-lock.yaml`?

**Answer:** Use pnpm for package operations and keep that lockfile consistent, unless the project has an explicit migration plan.

### 5. What is the difference between `npm install` and `npm ci`?

**Answer:** `npm install` can update the lockfile when dependency declarations change. `npm ci` installs the exact lockfile tree and requires the lockfile to match `package.json`.

### 6. Should `node_modules` normally be committed?

**Answer:** No. It is generated from package manifests and the lockfile and can be recreated.

## Coding Challenge — Check Project Runtime Requirements

Write a small helper that identifies whether a detected Node major version is below a minimum major version. Use it to display a helpful message for a learner. This is a practice function; it does not replace checking the actual Expo SDK requirements.

### Solution

```ts
function meetsMinimumNodeMajor(
  installedMajor: number,
  minimumMajor: number,
): boolean {
  return installedMajor >= minimumMajor;
}

function nodeAdvice(installedMajor: number, minimumMajor: number): string {
  if (meetsMinimumNodeMajor(installedMajor, minimumMajor)) {
    return 'Node.js major version is high enough for this check.';
  }
  return `Install Node.js ${minimumMajor} or newer for this project.`;
}

console.log(meetsMinimumNodeMajor(22, 20)); // true
console.log(meetsMinimumNodeMajor(18, 20)); // false
console.log(nodeAdvice(18, 20));
// Install Node.js 20 or newer for this project.
```

The example compares only major numbers. Real version compatibility can also depend on a minimum patch level or an allowed version range, so always follow the app's stated requirements.

## Chapter Checkpoint

You are ready to continue when you can verify Node.js, identify the project's package manager from its lockfile, and choose `expo install` for SDK-sensitive native packages.

## References

- [Node.js downloads](https://nodejs.org/en/download)
