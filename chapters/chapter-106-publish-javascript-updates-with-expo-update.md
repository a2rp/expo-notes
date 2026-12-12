# Chapter 106 - Publish JavaScript Updates with Expo Update

Over-the-air updates can deliver compatible JavaScript and asset changes to installed apps without waiting for a new store binary. They cannot add native code or change native resources that were not included in the installed build. Publish updates carefully because users may receive them automatically according to the app's update policy.

## 1. What an update can contain

An update can include JavaScript bundles and compatible assets for a supported runtime. It is useful for small bug fixes or content/UI changes that do not require native dependency or configuration changes.

Examples that usually require a new native build instead:

- adding a native package;
- changing app permissions or identifiers;
- changing native code, icons, or splash resources;
- changing the runtime in an incompatible way.

## 2. Configure update support

The project needs update configuration, a project identity, and compatible runtime settings. Initialize/configure using the current supported CLI workflow and inspect the resulting app config. Keep update settings aligned with build profiles and release channels.

## 3. Publish an update

An update command typically targets a branch or channel and may include a message:

```bash
npx eas-cli update --branch production --message "Fix saved-list refresh"
```

Confirm the command syntax for the installed CLI and verify the target branch/channel before publishing. A wrong target can send code to the wrong users.

## 4. Understand runtime compatibility

The runtime version identifies which native binary can safely load an update. If an update expects a native module or native configuration absent from an installed binary, it can fail. Keep updates compatible with the binary's native capabilities.

## 5. Test before broad release

Publish to a preview channel/profile first, install the update on a matching binary, and verify startup and key flows. Use staged rollout when supported and monitor crash/error signals after broader publication.

## 6. Rollback and recovery

Know how to republish a previous compatible update or direct users to a new native build. An update rollback cannot repair every native crash. Keep a recoverable store build and a clear incident process.

## 7. Security and privacy

Treat JavaScript updates as production code. Review changes, keep secrets out of bundles, restrict publishing access, and record the source commit. Updates are delivered to a client; they cannot safely hold privileged server credentials.

## Exercises with answers

### Exercise 1

**Question:** Can an OTA update add a native camera package to an installed app?

**Answer:** No. The app needs a native build containing that package.

### Exercise 2

**Question:** Why verify the target channel before publishing?

**Answer:** Publishing to the wrong channel could deliver the update to the wrong group or production users unintentionally.

### Exercise 3

**Question:** What role does a runtime version play?

**Answer:** It separates updates according to the native capabilities of compatible installed binaries.

### Exercise 4

**Question:** Should an update containing a bug fix be published directly to all users without testing?

**Answer:** No. Test on a matching binary and use controlled rollout/monitoring where available.

## Coding challenge: classify a proposed change

**Task:** Decide whether each change can be delivered as a JavaScript update or usually needs a native build.

**Solved answer:**

```text
Change button copy:                    JS update
Fix a JavaScript list-rendering bug:   JS update, if runtime-compatible
Add a native location package:         native build
Change iOS camera permission text:     native build
Replace an image asset already loaded by JS: update may work, if compatible
```

Before publishing, confirm the installed binary's runtime compatibility, update target, and test result.

## Key takeaways

- Updates can ship compatible JavaScript/assets but not missing native code.
- Runtime compatibility and correct channel targeting are essential.
- Test on matching binaries and monitor after publishing.
- Restrict update publishing and keep a recovery path for both JS and native failures.

## References

- [EAS Update](https://docs.expo.dev/eas-update/introduction/)
