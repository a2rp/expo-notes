# Chapter 127 - Plan Your Next Expo App and Keep Learning

You have covered Expo app structure, navigation, UI, state, storage, networking, device APIs, native builds, testing, security, and release workflows. The next step is to use these ideas in a small, complete app and improve it through feedback rather than adding tools without a need.

## 1. Start with a clear problem

Before creating screens, write:

- who will use the app;
- the problem it solves;
- the three most important user tasks;
- what data it needs;
- what must work offline;
- what can wait for a later version.

Example: “A household member can create a shopping list, mark items complete, and use the list without a connection.” This statement guides scope and data design.

## 2. Draw the user flow

```text
Open app -> Home -> Create item -> Save -> List -> Mark complete
                   \\-> Settings -> Theme
```

List the screens and transitions before building. Include empty, loading, error, permission-denied, and success states—not only the ideal path.

## 3. Choose architecture only as needed

Start with a simple project structure. Add a shared state provider when multiple distant screens need the same state. Add SQLite when local data becomes structured/searchable. Add a backend when users need accounts or cross-device sync. Add native modules only when existing compatible packages cannot meet a real requirement.

Avoid adding architecture for hypothetical future needs.

## 4. Build in small milestones

1. Create navigation and static screen layout.
2. Add local input and validation.
3. Add persistence and migration behavior.
4. Add network or device features if required.
5. Add accessibility and error states.
6. Test core flows and produce a preview build.
7. Review privacy and release configuration.

Each milestone should leave the app in a runnable state.

## 5. Make a quality checklist

- Does the first screen explain what to do?
- Are actions reachable with screen readers and large text?
- Are loading, empty, offline, and failure states useful?
- Are permissions requested in context with alternatives?
- Are secrets and personal data protected?
- Does the app work on each target platform and screen size?
- Can a tester reproduce an issue from the report?

## 6. Learn by changing a working example

For each new feature, first build the smallest example, then modify one behavior at a time. Write down what changed and test the result. Read error messages carefully and use platform-specific docs/release notes when behavior depends on a current SDK version.

## 7. Plan a next project

Good next projects can combine a few topics:

- habit tracker: lists, notifications, local persistence;
- recipe organizer: search, images, offline database;
- travel journal: camera, location, maps, privacy;
- event finder: APIs, pagination, navigation, bookmarks;
- inventory app: forms, barcode scanning, SQLite, export.

Choose one whose scope fits a few milestones. Do not try to build every feature at once.

## Exercises with answers

### Exercise 1

**Question:** What should you decide before choosing a database or global state library?

**Answer:** The user problem, data size/structure, persistence needs, offline behavior, and which screens need the data.

### Exercise 2

**Question:** Why build milestones that keep the app runnable?

**Answer:** It makes problems easier to isolate and gives regular working checkpoints for testing and feedback.

### Exercise 3

**Question:** Should every app begin with custom native modules and cloud synchronization?

**Answer:** No. Add those only when a real feature requires them and a simpler option is insufficient.

### Exercise 4

**Question:** What states should a screen consider besides success?

**Answer:** At least loading, empty, error/offline, permission denied where relevant, and retry/success feedback.

## Coding challenge: write a one-page app plan

**Task:** Plan a simple habit tracker with three habits and a daily completion record.

**Solved plan:**

```text
Users: one person tracking personal habits
Core tasks: create habit, mark today's completion, view streak/history
Screens: Today list, Habit detail/history, Add/Edit form, Settings
Data: habit ID/name/active flag; completion by habit ID and local date
Storage: SQLite for structured local records
Offline: all core actions work locally
Permissions: none for first version; optional reminder permission later
Tests: date-boundary calculation, completion toggling, persistence after restart
Release: preview build, accessibility review, privacy check, store assets
```

Implement “create habit” and “mark complete” first. Add streak rules only after defining how time zones and missed days should behave.

## Final key takeaways

- Start from a user problem and a small scope.
- Map screens, data, offline behavior, and failure states before coding.
- Choose the simplest architecture that supports current requirements.
- Build incrementally, test across platforms, and review privacy/accessibility before release.
- Keep learning by making small changes, measuring the result, and improving a working app.

## References

- [Expo learning resources](https://docs.expo.dev/learn/)
