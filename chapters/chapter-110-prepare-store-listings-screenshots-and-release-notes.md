# Chapter 110 - Prepare Store Listings, Screenshots, and Release Notes

The store listing is often a person's first impression of an app. It should explain the app accurately, show real product screens, and make privacy and support information easy to understand. Store requirements and image dimensions can change, so check the current console requirements before preparing final assets.

## 1. Write a clear app description

Describe what the app does, who it helps, and its main features. Avoid unsupported claims, keyword stuffing, or promises the product does not fulfill. Keep short and full descriptions consistent with the actual app.

Example:

```text
Plan weekly meals, save recipes, and create a shopping list you can use offline.
```

This is specific, user-focused, and does not claim features beyond those stated.

## 2. Capture authentic screenshots

Use screenshots from the actual release build. Show useful screens and realistic data without personal information. Keep text readable and avoid overlays that hide the interface. If adding captions or frames, ensure they do not imply unavailable functionality.

## 3. Prepare app icon and feature graphics

Use crisp assets with simple composition. Check small-size legibility and follow each store's required dimensions, transparency, and safe areas. Verify assets after upload because stores may crop or display them differently.

## 4. Privacy and content declarations

Answer privacy/data collection questions based on actual app and SDK behavior, including analytics, crash reporting, authentication, location, and advertising. Keep the privacy policy and in-app explanations aligned. If data practices change, update the listing and disclosures.

## 5. Release notes

Write concise notes describing visible changes and fixes. Do not include internal secrets, private user data, or speculative claims.

```text
Version 1.4.0
- Save tasks for offline access.
- Improve screen-reader labels in the task editor.
- Fix an issue with reminder time selection.
```

## 6. Localization and accessibility

Translate listing text and screenshots thoughtfully for each supported locale. Do not machine-translate product names or instructions without review. Keep marketing screenshots readable and representative. Store listing accessibility complements—not replaces—the accessibility of the app itself.

## 7. Final listing review

- Confirm app name and identifiers.
- Check screenshots for real user information and debug banners.
- Verify age/content ratings and privacy declarations.
- Check support contact and policy details.
- Match release notes to the submitted build.
- Review each locale and device-size requirement.

## Exercises with answers

### Exercise 1

**Question:** Should a screenshot show a feature planned for a future release?

**Answer:** No. Listing assets should represent functionality available in the submitted app.

### Exercise 2

**Question:** What data should be removed from screenshots?

**Answer:** Personal information, account identifiers, access tokens, private messages, and any real user data.

### Exercise 3

**Question:** What must privacy declarations include?

**Answer:** Actual data collection and sharing by the app and its integrated services, described accurately.

### Exercise 4

**Question:** What should release notes focus on?

**Answer:** User-visible changes, fixes, and improvements included in that version.

## Coding challenge: write a truthful listing summary

**Task:** A notes app supports creating notes, searching them offline, and attaching one photo. Write a one-sentence description and three release notes for a version that adds search and fixes photo retry.

**Solved answer:**

```text
Description: Create notes, find saved content offline, and attach a photo when it helps.

Release notes:
- Search saved notes while offline.
- Retry a photo attachment after a temporary upload failure.
- Improve the empty-state instructions for new users.
```

The description states current functionality. Release notes mention changes actually present in the version; remove any bullet that was not shipped.

## Key takeaways

- Store content should be accurate, specific, and representative of the released app.
- Use genuine screenshots with private information removed.
- Complete privacy and content declarations based on actual SDK behavior.
- Match release notes and localized assets to the submitted version.

## References

- [Apple App Store submission](https://developer.apple.com/app-store/submissions/)
