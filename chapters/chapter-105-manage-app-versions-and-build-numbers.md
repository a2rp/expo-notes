# Chapter 105 - Manage App Versions and Build Numbers

App versions tell users which release they have. Build numbers help stores and teams distinguish successive artifacts. Android and iOS use platform-specific fields, and stores may require each uploaded build to have a higher build number than earlier submissions.

## 1. Understand the version fields

- **Version name**: human-readable release such as `1.4.0`.
- **Android version code**: integer used to order uploaded Android packages.
- **iOS build number**: string/integer-like value used to identify a build.

The exact platform constraints differ. Keep these values consistent with the store and build service rules.

## 2. Configure app version

```json
{
  "expo": {
    "version": "1.4.0",
    "android": { "versionCode": 14 },
    "ios": { "buildNumber": "14" }
  }
}
```

This example means a user-facing version `1.4.0` and platform build value `14`. Do not reuse an already submitted build number when the store requires a unique higher value.

## 3. Choose a versioning strategy

Semantic versioning commonly uses `major.minor.patch`: major for incompatible changes, minor for new compatible features, and patch for fixes. This is a communication convention; stores primarily enforce their platform build ordering requirements.

## 4. Automate build numbers carefully

Some workflows can increment build numbers automatically. Choose one source of truth: app config, build service, or release automation. Avoid having multiple scripts independently increment values, which can cause gaps or accidental reuse.

## 5. Record version with release artifacts

For each build, record source commit, profile, platform, version, build number, and environment. This makes crash reports and tester feedback easier to associate with the correct artifact.

## Exercises with answers

### Exercise 1

**Question:** What distinguishes `1.4.0` from build number `14`?

**Answer:** `1.4.0` is the user-facing version; `14` identifies a platform build for ordering/distribution.

### Exercise 2

**Question:** Why can a store reject an otherwise correct build?

**Answer:** Its build/version code may not be higher than a previously uploaded build or may violate platform constraints.

### Exercise 3

**Question:** What release information should be recorded with an artifact?

**Answer:** Commit, platform, profile, environment, version, and build number.

### Exercise 4

**Question:** Why use one build-number source of truth?

**Answer:** It avoids conflicting scripts, repeated values, and hard-to-track version jumps.

## Coding challenge: validate a semantic version

**Task:** Accept a simple `major.minor.patch` version with three non-negative integer parts.

**Solved answer:**

```tsx
function isSimpleVersion(value: string): boolean {
  return /^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$/.test(value);
}

isSimpleVersion('1.4.0'); // true
isSimpleVersion('1.4');   // false
isSimpleVersion('01.4.0'); // false by this chosen format
```

This checks a simple format only. A release process should also verify platform build number rules and that the submitted value is new enough.

## Key takeaways

- Keep user-facing version and platform build identifiers distinct.
- Increment platform build values according to store requirements.
- Use one source of truth and record build metadata with each artifact.
- Validate release versions before building and uploading.

## References

- [App version management](https://docs.expo.dev/build-reference/app-versions/)
