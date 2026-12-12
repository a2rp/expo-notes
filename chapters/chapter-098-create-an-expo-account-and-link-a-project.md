# Chapter 098 - Create an Expo Account and Link a Project

Expo services can provide remote builds, updates, and project collaboration. A project account and project identifier connect a local app configuration to its hosted project record. Keep account credentials private and make sure the linked project is the intended one.

## 1. Create and protect an account

Use an account controlled by the project owner or organization. Enable strong account protection, use a password manager, and avoid sharing personal login credentials. Team members should receive only the access they need.

## 2. Install and sign in to the CLI

Use the supported CLI installation method for the project's workflow. Sign in interactively so credentials are handled by the CLI, not copied into scripts or committed files.

```bash
npx eas-cli login
npx eas-cli whoami
```

The exact preferred invocation can change with CLI tooling. Verify that the displayed account is the expected owner before linking or building.

## 3. Link the local app to a hosted project

From the app project directory, initialize/link the EAS project with the CLI:

```bash
npx eas-cli init
```

The command may create or update app configuration with a project identifier. Review the diff before committing. Do not replace an existing `projectId` casually; it may point to a different project's builds and updates.

## 4. Understand the project identifier

The project ID identifies a specific hosted app project. It is not a password, but it is important configuration. Keep it stable across builds for the same app and separate development/production projects only when that is an intentional architecture choice.

Example config shape:

```json
{
  "expo": {
    "extra": {
      "eas": { "projectId": "00000000-0000-0000-0000-000000000000" }
    }
  }
}
```

The ID above is a placeholder, not a working project identifier.

## 5. Verify the link

Inspect the resolved app config and CLI project details. Confirm owner, project name, and ID match the repository. Make a small test build only after confirming the right account/project is selected.

## 6. Team access and secrets

Invite collaborators through project access controls instead of sharing account passwords. Store build credentials and private values in a protected secret system. Do not commit authentication tokens, service keys, or local credential files.

## Exercises with answers

### Exercise 1

**Question:** Is a project ID the same as a secret build credential?

**Answer:** No. It identifies a hosted project; secret credentials must still be protected.

### Exercise 2

**Question:** Why run `whoami` before linking?

**Answer:** To verify the CLI is authenticated to the intended account and avoid creating or linking the project under the wrong owner.

### Exercise 3

**Question:** Should a developer overwrite a project ID because a new one appeared in another setup guide?

**Answer:** No. First verify which hosted project the app is meant to use; the ID connects builds and updates to that project.

### Exercise 4

**Question:** What should a team do instead of sharing one account password?

**Answer:** Grant each collaborator appropriate project access through account/team controls.

## Coding challenge: verify project linkage

**Task:** Create a short checklist to verify that a repository points at the correct EAS project before starting a build.

**Solved checklist:**

```text
1. Run the CLI identity command and confirm the expected account.
2. Inspect resolved app config for owner and projectId.
3. Compare projectId with the intended hosted project record.
4. Review git diff to ensure init did not overwrite unrelated config.
5. Only then start a build or configure update channels.
```

## Key takeaways

- Use a protected account and verify the active CLI identity.
- Link the local app to the intended hosted project and review config changes.
- Keep project IDs stable and distinguish them from secret credentials.
- Grant individual collaborators access instead of sharing account passwords.

## References

- [Expo accounts](https://docs.expo.dev/accounts/overview/)
