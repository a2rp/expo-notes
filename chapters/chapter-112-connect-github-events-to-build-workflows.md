# Chapter 112 - Connect GitHub Events to Build Workflows

Git events can start automation when code is pushed or a pull request changes. Connecting a repository to Expo Workflows helps teams build and test the same way after each selected event. Configure triggers narrowly so everyday commits do not accidentally publish production releases.

## 1. Connect the repository

Link the intended GitHub repository to the Expo project using the project's service integration. Confirm the repository owner, project ID, and access permissions. A workflow cannot react to a repository that is not connected or authorized.

## 2. Add a branch trigger

An Expo workflow can listen for a push to a branch:

```yaml
name: Preview build

on:
  push:
    branches: ['develop']

jobs:
  preview_android:
    type: build
    params:
      platform: android
      profile: preview
```

The profile must exist and be safe for preview distribution. Validate the exact schema and supported trigger forms for the current workflow system.

## 3. Pull request checks

Use pull request triggers to run checks or create preview builds before merging. Keep test data and credentials isolated. A pull request from an untrusted fork should not receive production secrets.

## 4. Protect production triggers

Use a protected release branch or tag, limit write access, and require review for workflow file changes. Separate “build” from “submit/publish” jobs so a code push cannot silently release to every user without intended controls.

## 5. Avoid duplicate and noisy runs

Configure triggers for meaningful branches and file changes when supported. Use concurrency controls to cancel obsolete preview builds if a newer commit supersedes them. Preserve production release runs that should complete.

## 6. Trace a run to its source

Each run should clearly show the triggering commit, branch, workflow, profile, and artifact. Include that information in release records so testers and maintainers can identify the code in a build.

## 7. Troubleshoot integration

- Confirm GitHub app access includes the intended repository.
- Verify branch name/case and event trigger syntax.
- Check workflow file location and YAML indentation.
- Confirm required profile and credentials exist.
- Inspect the first failed job log and the triggering commit.

## Exercises with answers

### Exercise 1

**Question:** What is a safe event for preview builds?

**Answer:** A push to a dedicated development branch or a pull request, using staging values and test data.

### Exercise 2

**Question:** Why should pull requests from forks not receive production secrets?

**Answer:** Fork code is not necessarily trusted; it could expose or misuse secrets during workflow execution.

### Exercise 3

**Question:** Why separate build and submit jobs?

**Answer:** It allows tests, review, or approval to gate store submission instead of publishing automatically on any push.

### Exercise 4

**Question:** What source information should be associated with an artifact?

**Answer:** Commit, branch, workflow, profile, platform, and artifact/build identifier.

## Coding challenge: design CI triggers

**Task:** Define triggers for preview builds on pull requests and production builds only on a protected `release` branch.

**Solved design:**

```text
Pull request opened/updated -> run lint/tests and create a staging preview build
Push to protected release  -> run tests, then production builds
Manual protected action    -> submit approved production artifacts
```

Keep production signing/submission secrets unavailable to untrusted pull request jobs. Encode the actual supported event and branch syntax in the workflow YAML and test it with a non-production run first.

## Key takeaways

- Connect the correct repository and grant minimum integration access.
- Use branch/PR triggers intentionally with preview environments.
- Keep production secrets out of untrusted workflows and gate submission.
- Trace artifacts to the source commit and inspect trigger configuration when runs fail.

## References

- [EAS GitHub integration](https://docs.expo.dev/build/building-on-ci/)
