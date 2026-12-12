# Chapter 121 - Troubleshoot Metro Bundling and Cache Problems

Metro bundles JavaScript and assets for React Native. A bundling failure may come from a code error, dependency resolution, configuration, asset path, or stale cache. Start with the actual error before clearing caches or reinstalling everything.

## 1. Classify the error

- **Syntax/transform error:** inspect the file and line reported.
- **Module not found:** check package installation, import spelling, and project root.
- **Duplicate module/version:** inspect the dependency tree and lockfile.
- **Asset not found:** verify the path, file name case, and supported asset type.
- **Stale output:** consider a cache issue only after the source/configuration is verified.

## 2. Restart the development server

Stop the current process and restart from the project root:

```bash
npx expo start
```

If a change affects bundler configuration or the environment, restart Metro so it loads the new configuration. A UI refresh may not reload every config value.

## 3. Clear Metro cache only when appropriate

Expo CLI supports a cache-clearing option:

```bash
npx expo start --clear
```

Use it when symptoms point to stale transforms or cached module resolution. Cache clearing can make the next startup slower and will not fix an actual syntax error, missing package, or incorrect configuration.

## 4. Verify imports and file names

Check exact case in imports, especially when code works on a case-insensitive local filesystem but fails in CI or another environment. Confirm the file exists and the package is installed in the project root.

```tsx
import { formatDate } from './utils/formatDate';
```

If the real file is `formatdate.ts`, correct the naming or import so they match exactly.

## 5. Inspect dependency and config issues

Check the lockfile, duplicate React Native packages, Metro config customizations, Babel settings, and Expo SDK compatibility. Make one change at a time and restart the bundler to confirm the result.

## 6. Use a minimal reproduction

Temporarily isolate the failing import or component in a small screen. If the minimal version bundles, add parts back until the failure returns. Keep a backup/commit before changing generated or custom config files.

## 7. Avoid broad cleanup as a first fix

Deleting `node_modules`, lockfiles, or native directories can create new version changes or remove work. First capture the error, verify git status, and try the smallest relevant action. If reinstalling is needed, preserve the lockfile and use the same package manager.

## Exercises with answers

### Exercise 1

**Question:** Does `--clear` fix a misspelled import path?

**Answer:** No. Correct the import/file name; cache clearing does not create a missing module.

### Exercise 2

**Question:** When is `npx expo start --clear` reasonable?

**Answer:** When the issue likely comes from stale Metro transforms or module resolution after source/config changes.

### Exercise 3

**Question:** Why can import case cause a CI-only failure?

**Answer:** Filesystems may treat letter case differently; CI can be case-sensitive even if the local system is not.

### Exercise 4

**Question:** Why keep the package lockfile during reinstall troubleshooting?

**Answer:** It preserves the resolved dependency versions and avoids introducing unrelated upgrades.

## Coding challenge: build a debugging decision tree

**Task:** A bundler reports “Unable to resolve module `../components/Card`”. Write a short order of checks.

**Solved answer:**

```text
1. Confirm the file exists at the expected relative path.
2. Compare exact capitalization in filename and import.
3. Check extension/index-file resolution and git-tracked status.
4. Verify the import is relative to the importing file, not the project root.
5. Fix the path; restart Metro and use --clear only if stale resolution remains.
```

## Key takeaways

- Classify the bundling error and inspect the first specific message.
- Verify imports, package installation, and exact filename case.
- Restart Metro after config changes; clear cache only for likely cache symptoms.
- Preserve lockfiles and project work while debugging.

## References

- [Metro bundler](https://docs.expo.dev/guides/customizing-metro/)
