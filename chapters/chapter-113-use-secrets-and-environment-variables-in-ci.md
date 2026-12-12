# Chapter 113 - Use Secrets and Environment Variables in CI

Continuous integration (CI) runs builds and tests outside a developer's computer. It needs configuration such as environment names, API addresses, and sometimes credentials. Treat every CI job and log as a place where secrets could be exposed unless access is carefully controlled.

## 1. Distinguish public configuration from secrets

An API base address or feature toggle can be public configuration. A signing password, private service key, or store credential is a secret. Mobile client variables with a public prefix are included in the app bundle and must not contain privileged values.

## 2. Store secrets in a protected system

Use the build service's environment secrets or the CI platform's protected secret store. Restrict which environments, branches, and workflows can read them. Do not write secret values into YAML, `.env` files committed to Git, command-line arguments, or generated artifacts.

## 3. Use environment-specific values

Development, preview, and production environments should use distinct endpoints and credentials. Grant production values only to protected release jobs. Give pull-request tests non-sensitive credentials or mocked services.

## 4. Avoid leaking secrets in logs

Do not print environment variables for debugging. Avoid shell tracing that echoes commands with secrets. Redact authorization headers and request bodies. If a secret appears in a log, revoke/rotate it and restrict access to the log.

## 5. Keep client/server boundaries clear

A server-side secret can be used by a trusted build or backend process, but a value inserted into the mobile bundle is no longer secret. Move privileged operations behind an authenticated backend instead of embedding keys in JavaScript.

## 6. Validate required configuration safely

Check whether required values exist without printing their contents:

```bash
if [ -z "$API_BASE_URL" ]; then
  echo "API_BASE_URL is required"
  exit 1
fi
```

This reports a missing value without revealing it. Ensure logs do not echo the surrounding shell environment.

## 7. Rotate and audit

Review who can read or change CI secrets. Rotate credentials periodically and immediately after exposure or staff access changes. Deleting a secret from the current settings does not remove past log output or Git history.

## Exercises with answers

### Exercise 1

**Question:** Is an `EXPO_PUBLIC_` variable suitable for a private API signing key?

**Answer:** No. It is bundled into the app and can be inspected.

### Exercise 2

**Question:** Which CI jobs should receive production secrets?

**Answer:** Only the minimum protected release jobs that require them.

### Exercise 3

**Question:** What should happen if a token is printed in CI logs?

**Answer:** Treat it as exposed, revoke/rotate it, restrict the log, and check for misuse.

### Exercise 4

**Question:** Should a pull request from an unknown fork get store-signing credentials?

**Answer:** No. Run it with no production secrets or a safe isolated test environment.

## Coding challenge: protect a release secret

**Task:** Draft a safe CI plan for a production submission requiring a store credential.

**Solved answer:**

```text
1. Store the credential in the platform's protected secret manager.
2. Restrict the release environment to a protected branch and approved maintainers.
3. Run pull-request tests without that credential.
4. Inject it only into the submission job; never echo it or write it into artifacts.
5. Rotate it after exposure and record access/release history.
```

## Key takeaways

- Separate public build configuration from private credentials.
- Use protected, environment-scoped CI secret stores and minimum access.
- Do not echo secrets or bundle privileged values into client code.
- Rotate exposed credentials; deleting current settings does not erase history.

## References

- [EAS environment variables](https://docs.expo.dev/eas/environment-variables/)
