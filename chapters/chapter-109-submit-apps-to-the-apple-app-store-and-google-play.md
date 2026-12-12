# Chapter 109 - Submit Apps to the Apple App Store and Google Play

Submitting uploads a signed app binary to a store's developer console. Uploading is not the same as publishing: the store may still process the build, require metadata, and review the release. Expo's hosted build and submission services can upload binaries; the stores control testing tracks and public availability.

## 1. Prepare store accounts and app records

Create the app record in the store console and confirm the bundle/application identifier matches the signed build. App Store distribution requires the appropriate Apple developer account. Google Play submission requires the appropriate developer account and configured upload credentials.

## 2. Build the correct signed binary

Create a production build for the intended platform, profile, identifier, version, and build number. Install/test a release candidate before submitting. A wrong environment or identifier can result in a rejected build or the wrong app record.

## 3. Submit with the CLI

Expo's submission command can upload an existing build:

```bash
npx eas-cli submit --platform android --latest
npx eas-cli submit --platform ios --latest
```

You can also select a build or provide a local artifact with the supported options for the CLI version. Verify the command's help and submission profile before use. Credential setup is platform-specific and should be handled through a protected workflow.

## 4. Android release path

The Android app bundle is uploaded to the Google Play Console. Choose the intended track, such as internal testing, and review the release before rollout. For a first submission, finish store account/app setup and verify the build appears in the correct app. Submission does not automatically mean public availability.

## 5. iOS release path

The iOS archive is uploaded to App Store Connect and processed. A processed build can be used for TestFlight or attached to an App Store version. TestFlight availability is not the same as public App Store release; complete the listing, compliance questions, build selection, and review workflow.

## 6. Store metadata and review

Binary submission generally does not fill every store listing field or screenshot. Prepare accurate descriptions, age/content declarations, screenshots, privacy disclosures, and release notes in the relevant console. Resolve validation warnings before requesting review.

## 7. New builds and submission troubleshooting

Each new upload may require a higher platform build number. If a submission fails, inspect the store or service error, confirm signing and identifier, and verify the artifact type. Do not repeatedly submit the same rejected artifact without addressing the reported issue.

## Exercises with answers

### Exercise 1

**Question:** Does uploading a binary automatically publish it to every user?

**Answer:** No. The store uses tracks, version setup, and review/rollout steps before release.

### Exercise 2

**Question:** What must match between the binary and store app record?

**Answer:** The platform application identifier/bundle identifier and intended app identity.

### Exercise 3

**Question:** Is a TestFlight build already released on the public App Store?

**Answer:** No. TestFlight is for beta testing; public release has a separate store review and release step.

### Exercise 4

**Question:** Why can a store reject a later build even when the code is valid?

**Answer:** The platform build number may have been reused or store requirements/metadata may not be satisfied.

## Coding challenge: design a submission checklist

**Task:** Prepare a checklist for submitting a production Android bundle and iOS archive.

**Solved checklist:**

```text
[ ] Correct store app records and stable identifiers
[ ] Production endpoints and release configuration verified
[ ] New platform build numbers assigned
[ ] Signed production artifacts installed and smoke-tested
[ ] Signing credentials protected and correct
[ ] Android track/iOS version and testing audience selected
[ ] Store screenshots, disclosures, metadata, and release notes complete
[ ] Upload status and review outcome monitored; rollout plan documented
```

Keep the source commit and artifact IDs associated with the submission so a store issue can be traced back to the exact release.

## Key takeaways

- Submission uploads a signed binary; store release is a separate workflow.
- Verify app identifiers, environment, signing, and build numbers first.
- Android tracks and iOS TestFlight/App Store each have distinct release steps.
- Prepare metadata and monitor processing and review results.

## References

- [EAS Submit](https://docs.expo.dev/submit/introduction/)
