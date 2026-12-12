# Chapter 090 - Write End-to-End Tests for Mobile Apps

An end-to-end (E2E) test launches the app and performs a real user flow through its interface. It checks that screens, navigation, and services work together. E2E tests are slower than unit tests, so focus them on critical journeys.

## 1. Choose high-value user flows

Good first flows include:

- launch the app and reach the home screen;
- sign in with a test account;
- create and reopen a record;
- submit a form and see validation;
- complete a purchase flow in a safe test environment.

Do not duplicate every unit test as an E2E test. Keep the E2E suite small enough to run regularly.

## 2. Prepare a predictable test environment

Use a dedicated test backend and non-sensitive test accounts. Reset or seed data before a run so prior tests do not change the expected outcome. Avoid production accounts, real payments, or personal data.

## 3. Select an automation tool

Choose a tool that supports the project's platforms and development workflow. Configure its build, simulator/device, and test commands according to the installed version. Keep setup reproducible for the team.

## 4. Write actions and assertions

An E2E test should act like a person: find a control by its visible label, tap it, enter text, and assert the result.

```text
Launch app
Tap “New task”
Enter “Pack lunch”
Tap “Save task”
Verify “Pack lunch” appears in the list
```

Prefer stable accessibility labels and test IDs over fragile screen coordinates or deep UI hierarchy selectors.

## 5. Keep tests stable

- Wait for a real condition, such as a visible title, rather than sleeping a fixed duration.
- Isolate each test's data and clean it up afterward.
- Avoid depending on live external services that can change or fail.
- Use deterministic clocks/data for time-sensitive screens.
- Capture a screenshot or logs on failure when helpful, while redacting private information.
- Retry only known transient infrastructure failures; do not hide flaky app behavior with unlimited retries.

## 6. Handle permissions and system dialogs

Permission prompts and OS dialogs can interrupt automation. Configure a known state before the test or explicitly accept/deny the prompt in the flow. Test both granted and denied paths when access is important.

## 7. What E2E tests do not replace

E2E tests do not prove every device, OS version, screen size, or accessibility setup works. Add targeted unit tests and a platform/device matrix for high-risk features such as camera, notifications, and location.

## Exercises with answers

### Exercise 1

**Question:** Why use a test account rather than a real production account?

**Answer:** It prevents accidental changes to personal data and keeps tests isolated and repeatable.

### Exercise 2

**Question:** Why prefer an accessibility label over a screen coordinate?

**Answer:** Labels reflect the control's meaning and survive many layout changes; coordinates break when layout or device dimensions change.

### Exercise 3

**Question:** What makes an E2E test flaky?

**Answer:** Timing assumptions, shared mutable data, live external dependencies, or brittle selectors can cause intermittent failures.

### Exercise 4

**Question:** Should all business rules be tested only through E2E?

**Answer:** No. Test logic quickly with unit tests and reserve E2E for critical integrated user journeys.

## Coding challenge: design a task creation E2E test

**Task:** Write a framework-neutral test plan for creating and completing a task.

**Solved answer:**

```text
Given a clean test account and task list
When the user opens the task form, enters “Read chapter”, and saves
Then “Read chapter” appears as incomplete
When the user marks it complete
Then the task shows its completed state
When the app restarts and the list is reopened
Then the task remains completed
```

Use stable labels such as “New task”, “Task title”, “Save task”, and “Mark complete”. Reset the test account before execution and assert visible results after each transition.

## Key takeaways

- E2E tests verify critical flows across the running app.
- Use isolated data, stable selectors, and condition-based waits.
- Test OS permission branches deliberately and keep sensitive data out of logs.
- Combine E2E with unit/component tests and device coverage.

## References

- [Maestro mobile UI testing](https://maestro.mobile.dev/getting-started)
