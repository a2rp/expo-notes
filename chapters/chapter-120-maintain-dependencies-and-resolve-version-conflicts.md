# Chapter 120 - Maintain Dependencies and Resolve Version Conflicts

Dependencies provide features such as navigation, image picking, and storage. They also affect compatibility, build size, security, and maintenance. Keep the dependency set intentional and understand conflicts instead of forcing a random version until the build passes.

## 1. Use one package manager

Choose npm, Yarn, pnpm, or another project-approved manager and keep its lockfile committed. Avoid installing with multiple managers because they can create inconsistent dependency trees.

```bash
npm install
npm ls --depth=0
```

Use the commands for the selected package manager. `npm ls` can reveal missing or invalid packages in an npm project.

## 2. Install Expo-compatible packages

For Expo SDK packages, use the SDK-aware installer:

```bash
npx expo install expo-camera
npx expo install --check
```

Use the supported command options for the current Expo CLI. For third-party libraries, inspect peer dependency requirements and compatibility with the project's React Native/Expo versions.

## 3. Read dependency errors

An error may indicate incompatible peer ranges, duplicate native modules, or an unsupported platform. Identify which packages impose the conflicting requirements. Do not immediately use `--force` or `--legacy-peer-deps`; those options can hide a broken combination.

## 4. Resolve systematically

1. Record the current dependency and lockfile state.
2. Identify the exact conflicting package names and versions.
3. Check the supported versions for the project's Expo SDK.
4. Upgrade/downgrade the smallest related package set.
5. Reinstall using one package manager.
6. Run project health checks and build/test the app.

## 5. Understand native dependency changes

Adding or changing a native package can require a new development build. JavaScript code may compile while the installed binary still lacks the native module. Rebuild after native dependency changes and test on each platform.

## 6. Keep dependencies secure and maintainable

- Remove unused packages after confirming nothing imports them.
- Prefer maintained, compatible packages with clear platform support.
- Review transitive dependency changes during upgrades.
- Keep lockfiles updated and review automated dependency update diffs.
- Avoid committing temporary local patches without documentation and a removal plan.

## Exercises with answers

### Exercise 1

**Question:** Why commit a lockfile?

**Answer:** It records resolved package versions so installs/builds are more reproducible across machines and CI.

### Exercise 2

**Question:** What should you inspect before using `--force` to install a dependency?

**Answer:** The conflicting peer ranges, Expo SDK compatibility, duplicate native modules, and whether a supported version combination exists.

### Exercise 3

**Question:** Why might a native package work in TypeScript but fail at runtime?

**Answer:** The installed app binary may not include the native module, so a development/release rebuild is needed.

### Exercise 4

**Question:** What is a safe first step when a dependency error appears?

**Answer:** Read the specific package/version conflict and record the current lockfile before changing versions.

## Coding challenge: analyze a peer conflict

**Task:** A navigation library requires React Native `>=X <Y`, while the app's Expo SDK provides a version outside that range. List the safe next steps.

**Solved answer:**

```text
1. Do not force installation immediately.
2. Confirm the Expo SDK's supported React Native version.
3. Find a navigation-library release compatible with that version.
4. If none exists, choose another maintained compatible library or plan an SDK upgrade.
5. Install with the chosen package manager, run Expo checks, rebuild native clients,
   and test navigation on both platforms.
```

The placeholders `X` and `Y` must be replaced with the actual ranges from the error and package metadata.

## Key takeaways

- Use one package manager and commit its lockfile.
- Align Expo SDK libraries with the project's SDK version.
- Investigate peer conflicts before forcing an install.
- Native dependency changes require a rebuilt client and platform testing.
- Remove unused packages and review dependency updates intentionally.

## References

- [Expo dependency validation](https://docs.expo.dev/more/expo-cli/#config)
