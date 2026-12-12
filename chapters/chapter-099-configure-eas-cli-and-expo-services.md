# Chapter 099 - Configure EAS CLI and Expo Services

EAS CLI connects a local Expo project to hosted services for builds, updates, and submissions. Treat the CLI as a project tool: install compatible dependencies, verify account identity, and review configuration before running actions that create hosted resources.

## 1. Run the CLI

The CLI can be run through a package runner or installed in a developer environment. Use the method selected by the project so commands are reproducible.

```bash
npx eas-cli --version
npx eas-cli whoami
```

If the command is missing or the account is wrong, resolve that before starting builds. Avoid placing credentials in terminal command arguments that may be saved in shell history.

## 2. Initialize project services

From the app root, the CLI can initialize project configuration and add EAS project metadata:

```bash
npx eas-cli init
```

Review the files changed by initialization. Confirm the app's account owner, project identifier, and configuration before committing. A project may already be linked, so do not repeat initialization without checking current settings.

## 3. Understand common configuration files

- `app.json` or `app.config.js/ts`: app identity and Expo settings.
- `eas.json`: build profiles and build-related configuration.
- `.gitignore`: files and local credentials that should not be committed.
- package manifest and lockfile: dependencies and reproducible versions.

Keep configuration minimal and documented. The correct files depend on the project's workflow.

## 4. Use command help and project status

CLI commands and flags evolve. Use built-in help and the installed version's behavior rather than relying on old command snippets:

```bash
npx eas-cli --help
npx eas-cli build --help
```

Before running a build or submission, verify the selected platform, profile, owner, and project. These actions may consume time or hosted build resources.

## 5. Keep credentials safe

Do not commit tokens, signing keys, provisioning files, or private service credentials. Use the supported credentials manager or protected environment secrets. If a credential is exposed, revoke/rotate it rather than merely removing the visible line from the latest commit.

## 6. Diagnose CLI problems

1. Check CLI version and account identity.
2. Confirm the current directory is the app root.
3. Inspect app config and project ID.
4. Read the first concrete error and verify required platform tooling.
5. Confirm network access and service status before retrying repeatedly.

## Exercises with answers

### Exercise 1

**Question:** What should you verify before running a hosted build?

**Answer:** CLI identity, linked project, target platform, profile, and current configuration.

### Exercise 2

**Question:** Why inspect the diff after `eas init`?

**Answer:** It may modify project metadata or app config; review ensures it linked the intended hosted project without overwriting unrelated settings.

### Exercise 3

**Question:** Where should signing credentials go?

**Answer:** In the supported secure credential system, not in version-controlled source files.

### Exercise 4

**Question:** How can you check flags for an installed CLI version?

**Answer:** Use the command's built-in `--help` output and verify with the installed version.

## Coding challenge: safe build preflight

**Task:** Write a shell preflight checklist (commands plus manual checks) before a production build.

**Solved answer:**

```bash
npx eas-cli --version
npx eas-cli whoami
git status --short
```

Then manually confirm the resolved app owner/project ID, production API configuration, selected platform/profile, and credential setup. Do not continue if the CLI identity or repository state is unexpected.

## Key takeaways

- Use a consistent CLI workflow and verify which account is active.
- Inspect project config and diffs before hosted operations.
- Use command help because options can change between versions.
- Keep credentials in supported protected systems and rotate exposed values.

## References

- [EAS CLI](https://docs.expo.dev/eas/cli/)
