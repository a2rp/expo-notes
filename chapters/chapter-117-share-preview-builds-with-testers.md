# Chapter 117 - Share Preview Builds with Testers

Preview builds give testers a realistic installable app before a public release. A good preview process controls access, uses safe data, gives testers clear instructions, and turns feedback into reproducible issues.

## 1. Build a preview artifact

Use the preview profile and the intended platform. Confirm it points to a staging service, uses a recognizable app name, and does not expose production signing or user data. Keep the source commit and build ID recorded.

```bash
npx eas-cli build --platform android --profile preview
```

Build iOS separately if the preview profile and credentials support it. Check current platform-specific distribution requirements.

## 2. Share with the right people

Use the build service's protected distribution mechanism or the platform's testing program. Restrict access to the intended testers. Remove access when a test ends and avoid posting private installation artifacts publicly.

## 3. Write useful test instructions

Include:

- app version/build number and supported OS;
- how to install and sign in with a test account;
- which tasks to try;
- known limitations;
- where and how to report a problem;
- reminders to avoid entering real personal information.

## 4. Collect actionable feedback

Ask for expected behavior, actual behavior, exact steps, device/OS, build number, and whether the issue repeats. Screenshots or logs can help, but remind testers to remove tokens, personal data, and private messages.

## 5. Test upgrades and scenarios

Test fresh installation and upgrading from a previous preview. Cover permission grant/denial, network errors, offline use, deep links, and notification taps when relevant. Test each supported platform rather than assuming Android results apply to iOS.

## 6. Handle feedback safely

Triage issues by severity and reproducibility. Confirm the report on the same build if possible. Do not ask testers to send passwords, real user data, or signing credentials. Thank them with a clear status and next test version.

## Exercises with answers

### Exercise 1

**Question:** What service endpoint should a preview build normally use?

**Answer:** A staging/test environment with safe data, unless the product has a specifically controlled preview arrangement.

### Exercise 2

**Question:** Name four useful details for a bug report.

**Answer:** Device/OS, build number, steps to reproduce, and expected versus actual result.

### Exercise 3

**Question:** Why test upgrades, not only fresh installs?

**Answer:** Existing users update from older app state; storage migrations and update behavior may fail even when a fresh install works.

### Exercise 4

**Question:** Should a tester send a password in a screenshot to reproduce login failure?

**Answer:** No. Use a dedicated test account and redact credentials from screenshots/logs.

## Coding challenge: create a tester report template

**Task:** Create a concise template that captures enough information while discouraging sensitive data.

**Solved template:**

```text
Build number / version:
Platform and OS version:
Device model (optional):
Steps to reproduce:
Expected result:
Actual result:
How often it happens:
Screenshot/log attached? (remove personal data and secrets first)
```

## Key takeaways

- Use preview builds with staging data and controlled distribution.
- Record build and source commit so feedback maps to a specific artifact.
- Give clear test tasks and gather reproducible reports.
- Protect tester data and test upgrades as well as fresh installs.

## References

- [EAS internal distribution](https://docs.expo.dev/build/internal-distribution/)
