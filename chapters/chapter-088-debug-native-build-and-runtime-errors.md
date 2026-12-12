# Chapter 088 - Debug Native Build and Runtime Errors

Native builds can fail because of dependency versions, configuration, toolchains, or platform code. A disciplined debugging process narrows the cause instead of changing many settings at once.

## 1. Classify the failure

Ask where the failure happens:

- **Configuration:** app config cannot be resolved or a plugin fails.
- **Dependency install:** incompatible packages or lockfile mismatch.
- **Native build:** Gradle, Xcode, compiler, or signing error.
- **Startup:** app crashes before the first screen.
- **Runtime feature:** a screen works, but a camera, storage, or network action fails.

The layer tells you which logs and project files to inspect first.

## 2. Read the first meaningful error

Build logs often contain many follow-up failures. Start with the first specific compiler/configuration error, then inspect surrounding lines. Record the command, platform, SDK, package versions, and steps to reproduce. Avoid sharing logs that contain tokens or private file paths publicly.

## 3. Check package compatibility

Use the package versions intended for the project's Expo SDK. Compare the lockfile with the installed dependencies and avoid mixing package managers. If a native dependency was added, rebuild the development client before testing it.

## 4. Reproduce with a clean build carefully

If the failure suggests stale generated native output, preserve work, then regenerate or clean only after understanding the project's workflow. A destructive clean can remove local changes. Inspect `git status` before and after, and do not delete native directories blindly.

## 5. Debug native runtime behavior

- Confirm the app binary contains the package.
- Check platform permission state and configuration.
- Test the feature on physical hardware if it needs a sensor/camera.
- Verify file URIs and network endpoints are reachable.
- Add safe diagnostics that describe state without logging secrets.
- Reproduce on a supported OS version and note the exact steps.

## 6. Use platform tools

Android and iOS have separate native build and device logs. Capture the relevant section around the crash or exception. Redact authentication headers, tokens, personal information, and private URLs before sharing any logs.

## 7. Fix and verify one cause at a time

1. Create a minimal reproduction.
2. Change one likely cause.
3. Rebuild or restart the affected layer.
4. Verify both the original failure and nearby behavior.
5. Document the resolved cause and keep the change small.

## Exercises with answers

### Exercise 1

**Question:** A new native module is undefined after fast refresh. What is the likely missing step?

**Answer:** Rebuild and install a development client that includes the module.

### Exercise 2

**Question:** Why inspect the first build error instead of only the final failure line?

**Answer:** Later errors may be consequences of the original cause.

### Exercise 3

**Question:** What should be redacted from logs before sharing?

**Answer:** Tokens, passwords, authorization headers, personal data, and private endpoint details.

### Exercise 4

**Question:** Why avoid changing multiple build settings at once?

**Answer:** It makes it difficult to identify which change fixed or worsened the issue.

## Coding challenge: create a useful bug report

**Task:** A camera screen crashes only on Android after permission is denied. Prepare a minimal debugging checklist.

**Solved answer:**

```text
1. Record Android device/OS, Expo SDK, camera package version, and build type.
2. Reproduce from a fresh launch: open scanner, deny permission, observe crash.
3. Save the first relevant native exception and redact private details.
4. Confirm the denied-permission branch renders a fallback instead of mounting CameraView.
5. Rebuild after any native configuration change and retest grant, deny, and retry paths.
```

This report isolates a permission-state reproduction and captures enough context to investigate without exposing secrets.

## Key takeaways

- Classify the failure layer before changing configuration.
- Start with the first useful error and verify compatible package versions.
- Rebuild when native code changes and inspect status before destructive cleanup.
- Redact logs and fix one cause at a time with a reproducible test.

## References

- [Expo debugging](https://docs.expo.dev/debugging/overview/)
