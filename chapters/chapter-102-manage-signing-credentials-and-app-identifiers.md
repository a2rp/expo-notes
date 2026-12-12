# Chapter 102 - Manage Signing Credentials and App Identifiers

Mobile platforms use signing credentials to identify who built and distributed an app. Android and iOS have different signing systems. Protect credentials carefully: losing them can complicate updates, while exposing them can allow unauthorized builds.

## 1. App identifiers

An Android application ID and iOS bundle identifier identify the installed app to the platform and stores. Keep them stable for updates and unique to the project. Preview variants that install side by side may need a deliberate alternate identifier.

## 2. Android signing overview

Android release builds are signed with a keystore and key. Keep a protected backup and limit access. Use the build service's credential management when appropriate. Do not commit a keystore or its passwords to the repository.

## 3. iOS signing overview

iOS distribution uses certificates, provisioning profiles, and app identifiers managed through Apple's developer ecosystem. These credentials must match the app identifier and distribution target. Use the supported credential manager and keep account access controlled.

## 4. Let the build service manage credentials

A hosted build workflow can create or store signing credentials. Read prompts carefully and confirm the correct owner and app. Understand whether a credential is newly created, reused, or uploaded before allowing a build to proceed.

## 5. Back up and rotate responsibly

Maintain secure backups according to the platform's recovery process. If a key is exposed, revoke or rotate it where possible and assess whether existing app updates are affected. Removing a credential from the latest commit does not erase it from old repository history.

## 6. Separate environments

Development, preview, and production builds may use different identifiers or credentials. Keep production signing restricted to authorized release workflows. Document who can create or publish a release.

## 7. Inspect credential status

Use CLI help and the current credentials commands to inspect status. Command names and prompts can change. Never paste raw private keys, certificate contents, or passwords into chat, issues, or logs.

## Exercises with answers

### Exercise 1

**Question:** Should the app's production bundle identifier change for every release?

**Answer:** No. It should remain stable so stores and devices recognize later builds as updates.

### Exercise 2

**Question:** Where should an Android keystore be committed?

**Answer:** Nowhere in the repository. Store it using a protected credential workflow and secure backup.

### Exercise 3

**Question:** What should you do if a signing secret is exposed in a commit?

**Answer:** Treat it as compromised, revoke/rotate as supported, review access and release impact, and remove it from current code. History cleanup alone is not sufficient.

### Exercise 4

**Question:** Why might a preview app use another application identifier?

**Answer:** So it can be installed alongside production without replacing it, if that is the intended testing setup.

## Coding challenge: plan credential access

**Task:** Define a safe release credential policy for a small team.

**Solved answer:**

```text
- Keep production signing material in the protected credential manager.
- Grant access only to maintainers who publish releases.
- Do not place keys or passwords in app config, CI logs, or repository files.
- Keep an encrypted recovery backup with restricted access.
- Revoke/rotate exposed credentials and record the incident and release impact.
- Use a separate preview identity only when side-by-side installs are required.
```

## Key takeaways

- Stable app identifiers connect updates to the same application.
- Android and iOS use different signing credentials; protect both.
- Use secure credential management and controlled access.
- Exposed signing credentials require rotation/revocation planning, not just deleting a file.

## References

- [EAS credentials](https://docs.expo.dev/app-signing/app-credentials/)
