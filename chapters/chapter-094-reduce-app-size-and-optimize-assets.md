# Chapter 094 - Reduce App Size and Optimize Assets

Smaller apps download faster and use less device storage. App size includes native code, JavaScript, images, fonts, and bundled resources. Optimize the assets people actually need while preserving visual quality and offline requirements.

## 1. Measure the built artifact

Inspect the release build rather than guessing from the source tree. Compare platform artifacts and understand compressed download size versus installed size. Track size changes over time so a large dependency or asset addition is visible.

## 2. Optimize images

- Resize images to the largest display size the app actually needs.
- Use modern formats when supported by the platform and pipeline.
- Remove unused variants and duplicate assets.
- Use thumbnails in lists and full-resolution files only on detail screens.
- Avoid bundling user-uploaded content or huge media catalogs.

## 3. Audit dependencies

Remove packages and native modules the app no longer uses. A native dependency can add code/resources to the binary. Prefer a small focused package over a large library for one trivial utility, but do not rewrite complex functionality without a reason.

## 4. Manage fonts and icons

Bundle only required font weights and glyphs if the tooling supports subsets. Prefer a consistent icon set and avoid including multiple full font families unnecessarily. Verify fallback fonts do not cause layout changes.

## 5. Split optional content

Load large content from a server or on demand when offline availability is not required. For content that must work offline, consider downloading a compressed package after the user chooses it and provide storage controls.

## 6. Build configuration

Use production build settings and inspect source maps/artifacts according to the team's release process. Keep debugging-only tools out of production. Verify that minification and asset processing work correctly; size reduction must not break runtime behavior.

## 7. Test before shipping

- Install the release artifact on a clean device.
- Verify images, fonts, and media load correctly.
- Test offline content if the product promises it.
- Compare download and installed size across platforms.
- Keep visual quality acceptable at real display sizes.

## Exercises with answers

### Exercise 1

**Question:** Why use a thumbnail in a long image list?

**Answer:** It reduces memory, transfer, and rendering cost; the full image can load on the detail screen.

### Exercise 2

**Question:** Should an app remove every large asset to reduce size?

**Answer:** No. Retain assets required for core or promised offline behavior; optimize or load optional content later.

### Exercise 3

**Question:** Why audit native dependencies?

**Answer:** Unused packages can increase build size and maintenance surface, especially when they include native code/resources.

### Exercise 4

**Question:** What two size measurements are useful?

**Answer:** Compressed download size and installed size; they represent different user/device costs.

## Coding challenge: choose image variants

**Task:** A list card is 80 dp wide and a detail screen is 360 dp wide. Pick sensible image targets at a 3x pixel density.

**Solved answer:**

```text
List thumbnail: 80 dp × 3 = about 240 px wide
Detail image:   360 dp × 3 = about 1080 px wide
```

Provide these appropriately sized variants (or use an image service that returns them). Do not download a 4000-pixel original for every 80 dp list card. Keep an original only if the app needs its full resolution.

## Key takeaways

- Measure release artifacts and track size changes.
- Optimize image dimensions, formats, fonts, and unused dependencies.
- Load optional large content on demand while honoring offline promises.
- Verify the installed production build and retain acceptable quality.

## References

- [EAS Build app size](https://docs.expo.dev/build-reference/apk-size/)
