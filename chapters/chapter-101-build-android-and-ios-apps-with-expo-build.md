# Chapter 101 - Build Android and iOS Apps with Expo Build

A native build turns the project into an installable application package. A development build is for iteration; a production build is signed and prepared for distribution. Building successfully does not prove the app is store-ready, so install and test the output.

## 1. Prepare the project

Before building, verify the CLI account, linked project, app identifiers, dependency versions, profile, and working tree. Run project checks and make sure environment variables point at the intended backend.

## 2. Start a platform build

Use the build CLI with an explicit platform and profile:

```bash
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile preview
```

The service may ask questions about credentials and project configuration. Read each prompt and confirm the intended account/project before proceeding. Platform availability and signing requirements differ.

## 3. Understand build artifacts

Android builds may produce an installable package or a store bundle depending on profile and target. iOS builds produce a signed app archive suitable for installation/distribution through the supported process. The artifact type determines how it can be installed or uploaded.

## 4. Monitor the build

Build logs show dependency installation, native configuration, compilation, and packaging. Start with the first actual error. Common causes include missing config, incompatible native dependencies, signing setup, or resource limits. Avoid repeatedly rebuilding without addressing the failure.

## 5. Install and test

Install the artifact on a test device or simulator where supported. Verify startup, permissions, navigation, network endpoints, storage, notifications, and critical flows. Test a release-like build because behavior can differ from a development session.

## 6. Keep credentials and artifacts safe

Use the supported credentials manager or protected environment. Avoid committing signing keys or provisioning profiles. Share test artifacts only with intended testers and remove access when no longer needed.

## 7. Build reproducibly

Keep lockfiles committed, pin appropriate dependency ranges, record the source commit for a build, and use named profiles. If the same commit builds differently, compare environment variables, CLI/SDK versions, and native toolchain logs.

## Exercises with answers

### Exercise 1

**Question:** Why specify both platform and profile?

**Answer:** It makes the intended target and build settings explicit, reducing accidental production or wrong-platform builds.

### Exercise 2

**Question:** Does a successful compile prove the app works on device?

**Answer:** No. Install the artifact and test the app's core behavior on the target platform.

### Exercise 3

**Question:** Where should signing keys be stored?

**Answer:** In the supported protected credential system, not in source control.

### Exercise 4

**Question:** What should you inspect first after a build fails?

**Answer:** The first specific error and its surrounding logs, then verify configuration and dependency compatibility.

## Coding challenge: build-and-verify plan

**Task:** Write the steps to produce an Android preview build and verify it before sharing.

**Solved answer:**

```text
1. Verify CLI account and linked project.
2. Confirm preview profile uses staging values and internal distribution.
3. Check clean/known git state and run lint, type checks, and tests.
4. Run: npx eas-cli build --platform android --profile preview
5. Inspect build logs and download the produced artifact.
6. Install on a test device, exercise key flows, and record the tested commit.
7. Share only with intended testers; never attach signing secrets.
```

## Key takeaways

- Build explicitly for platform and profile after verifying project configuration.
- Read logs and fix the first underlying build error.
- Install and test the actual artifact before distribution.
- Use secure credential handling and reproducible dependencies.

## References

- [EAS Build](https://docs.expo.dev/build/introduction/)
