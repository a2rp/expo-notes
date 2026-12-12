# Chapter 091 - Use Maestro to Automate User Flows

Maestro is a declarative mobile UI automation tool. Tests describe what a person sees and does, such as tapping a button and entering text. It can make important app journeys repeatable on supported simulators and devices.

## 1. Install and prepare

Install the CLI using the supported method for your operating system, build the app for the target platform, and confirm the device is available. Keep the app build and test tool versions documented in the project so the flow can be reproduced.

## 2. Write a simple flow

A flow file uses YAML-like commands. A conceptual test might look like:

```yaml
appId: com.example.tasks
---
- launchApp
- assertVisible: "Task Board"
- tapOn: "New task"
- tapOn: "Task title"
- inputText: "Pack lunch"
- tapOn: "Save task"
- assertVisible: "Pack lunch"
```

Use the actual installed tool syntax and app identifier for the project. Controls should expose clear accessible text so automation can find them reliably.

## 3. Set up app state

Tests should start from a known state. Use a test account and clear or seed data before a flow. For example, create a predictable task list so the test can assert exact results. Never use production credentials or sensitive user records in automation.

## 4. Handle permissions and system prompts

An OS permission dialog may appear before a screen is ready. Configure an expected permission state or add explicit commands for the dialog. Test allowed and denied paths separately. Do not rely on a previous manual permission choice made on a developer's device.

## 5. Use stable selectors

Prefer visible labels and accessibility identifiers. Coordinates are fragile because they depend on device size, safe areas, and layout. Avoid asserting implementation details that are invisible to a user.

## 6. Debug failed flows

When a step fails:

1. Inspect the screenshot and logs at the failed step.
2. Confirm app startup and test account state.
3. Check whether the expected accessible label exists.
4. Add waits based on UI conditions instead of arbitrary long sleeps.
5. Re-run only after reproducing the same starting conditions.

Capture artifacts carefully and redact tokens or private data.

## 7. Keep a focused suite

Automate critical journeys such as onboarding, creating a core record, and handling sign-in errors. Keep component logic in faster unit tests. Run device E2E tests on a schedule or before releases according to the app's risk.

## Exercises with answers

### Exercise 1

**Question:** Why use a test account for a flow?

**Answer:** It keeps data isolated and prevents the test from modifying a real account.

### Exercise 2

**Question:** Which is more reliable: tap an accessibility label or tap fixed coordinates?

**Answer:** The label, because it represents the control and is less dependent on screen layout.

### Exercise 3

**Question:** Why should permission state be configured explicitly?

**Answer:** A developer device may remember a previous decision, causing the test to skip or mis-handle a prompt.

### Exercise 4

**Question:** What is a useful artifact after a failed automation step?

**Answer:** A screenshot and relevant logs, with secrets and personal data removed.

## Coding challenge: automate a sign-in error flow

**Task:** Describe a test for an invalid login that verifies an error and keeps the user on the sign-in screen.

**Solved flow:**

```yaml
appId: com.example.tasks
---
- launchApp
- assertVisible: "Sign in"
- tapOn: "Email"
- inputText: "invalid@example.test"
- tapOn: "Password"
- inputText: "wrong-password"
- tapOn: "Continue"
- assertVisible: "Email or password is incorrect"
- assertVisible: "Sign in"
```

Use an isolated test backend that deterministically rejects these credentials. Avoid placing real passwords in committed flow files; use safe test data or configured secrets for test environments.

## Key takeaways

- Maestro describes mobile interactions as readable flows.
- Keep app state and test data deterministic.
- Use labels, explicit permission states, and condition-based synchronization.
- Inspect screenshots/logs on failure and protect test credentials.

## References

- [Maestro documentation](https://maestro.mobile.dev/)
