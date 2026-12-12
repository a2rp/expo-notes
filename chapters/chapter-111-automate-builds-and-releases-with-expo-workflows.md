# Chapter 111 - Automate Builds and Releases with Expo Workflows

Expo Workflows can automate repeated tasks such as building apps, publishing compatible updates, submitting binaries, running UI tests, and deploying web output. Workflow files describe triggers and jobs in YAML, allowing a team to repeat a release process consistently.

## 1. Workflow structure

Workflow files live under `.eas/workflows/` and commonly contain a name, optional triggers, and jobs.

```yaml
name: Build preview

on:
  push:
    branches: ['develop']

jobs:
  android_preview:
    type: build
    params:
      platform: android
      profile: preview
```

This example runs after a push to `develop`. The referenced `preview` profile must exist in `eas.json`, and credentials must be configured. Review the current workflow syntax supported by your CLI/service version.

## 2. Create and run a workflow

The CLI can generate starter workflows and run them:

```bash
eas workflow:create --template build
eas workflow:run .eas/workflows/build.yml
```

Generated files should still be reviewed. Confirm platforms, profiles, project identity, and triggers before sharing or enabling automation.

## 3. Chain build, test, and submit jobs

A release pipeline may build Android and iOS, run E2E checks, then submit approved artifacts. Use job dependencies so submission cannot start before required checks pass. Avoid automatically submitting every development build to production.

## 4. Choose safe triggers

Useful triggers include pushes to a release branch, pull request actions, scheduled tasks, and manual runs. Production deployment should usually have a deliberate branch/tag or approval condition. Restrict who can modify workflow files because they can trigger builds and releases.

## 5. Provide credentials securely

Build and store submission jobs need signing credentials and service accounts. Configure them through protected service credentials or environment secrets. Never print them to logs or store them in workflow YAML. Limit access to publishing jobs.

## 6. Monitor and debug runs

Inspect each job's status and logs. A workflow may fail at checkout, dependency install, build, test, or submission. Diagnose the failing job rather than rerunning the whole pipeline blindly. Keep artifacts and source commits traceable.

## 7. Rollout and recovery

Separate preview from production workflows. Use staged releases when appropriate, monitor app health, and document how to stop or roll back. OTA update workflows must respect native runtime compatibility and the intended update channel.

## Exercises with answers

### Exercise 1

**Question:** Where are Expo workflow YAML files stored?

**Answer:** In the project's `.eas/workflows/` directory.

### Exercise 2

**Question:** What must exist for a job using `profile: preview`?

**Answer:** A matching preview build profile and required platform signing/configuration.

### Exercise 3

**Question:** Should every push to a feature branch submit a production binary?

**Answer:** No. Production submission should have deliberate triggers and safeguards.

### Exercise 4

**Question:** Where should a store service-account key be placed?

**Answer:** In protected credentials/secrets, never in the workflow YAML or logs.

## Coding challenge: require tests before deploy

**Task:** Design a workflow where tests run first and production build follows only after they pass.

**Solved answer (conceptual YAML):**

```yaml
name: Verify and build
on:
  push:
    branches: ['release']
jobs:
  tests:
    type: custom
    steps:
      - run: npm ci
      - run: npm test -- --runInBand
  production_android:
    type: build
    needs: [tests]
    params:
      platform: android
      profile: production
```

Workflow job syntax can differ by job type and service version; validate against the installed workflow schema. Add an equivalent iOS job and a separate protected submit job only when approval and credentials are in place.

## Key takeaways

- Workflows describe repeatable jobs and triggers in YAML under `.eas/workflows/`.
- Use explicit profiles and dependencies so tests gate releases.
- Protect workflow changes and credentials because jobs can publish artifacts.
- Review logs, trace builds to commits, and separate preview from production.

## References

- [EAS Workflows](https://docs.expo.dev/eas/workflows/get-started/)
