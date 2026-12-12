# Chapter 118 - Monitor Production Errors and App Health

After release, monitoring helps the team learn whether the app starts, responds, and completes important tasks on real devices. Collect only diagnostics needed to improve reliability, and protect user information in logs and reports.

## 1. Decide what to monitor

Useful signals include:

- crash-free sessions and startup failures;
- fatal and non-fatal exceptions;
- slow or failed API requests;
- failed sign-in, upload, or payment flows;
- update/build version and platform;
- performance measures such as startup duration.

Define success measures for the app's core flows. Avoid collecting data simply because a monitoring package makes it easy.

## 2. Add crash/error reporting thoughtfully

Use a compatible error-monitoring service or platform tool. Initialize it according to the project's Expo setup and verify that release builds are associated with the correct environment and source maps. Do not send tokens, passwords, private message text, or precise location as diagnostic context.

## 3. Capture useful context

Attach non-sensitive context such as app version, platform, screen name, operation category, and an opaque request ID. Sanitize URLs and payloads before sending them. A useful report helps reproduce the failure without exposing user data.

## 4. Separate environments

Development errors should not pollute production health dashboards. Tag events with environment and release/build version. Use test accounts and verify that test builds report to a non-production project where appropriate.

## 5. Monitor API failures

Record status categories and latency without logging authorization headers or full sensitive bodies. Correlate client-side failures with server request IDs. Distinguish offline/network errors from server errors and client validation errors.

## 6. Respond to incidents

1. Confirm affected versions, platforms, and user impact.
2. Reproduce with a safe test account/device.
3. Pause rollout or roll back a compatible update if appropriate.
4. Fix, test, and release the correction.
5. Communicate status and document what prevented detection.

Do not assume an OTA rollback can fix a native binary crash.

## 7. Privacy and retention

Set retention, access, and sampling intentionally. Redact or hash identifiers where possible. Review which SDKs transmit diagnostics and ensure product disclosures match actual behavior.

## Exercises with answers

### Exercise 1

**Question:** What should be omitted from an error report?

**Answer:** Secrets and unnecessary personal data such as tokens, passwords, private message bodies, and precise location.

### Exercise 2

**Question:** Why tag an event with app version and environment?

**Answer:** It helps identify whether a failure affects a specific release or only a development/staging environment.

### Exercise 3

**Question:** What can help connect a client error to a server log safely?

**Answer:** A non-sensitive request/correlation ID.

### Exercise 4

**Question:** Can an OTA update rollback fix a missing native library crash?

**Answer:** No. A new native binary may be required.

## Coding challenge: sanitize diagnostic context

**Task:** Remove `token`, `password`, and `email` fields from an event object before reporting it.

**Solved answer:**

```tsx
function safeDiagnostic(input: Record<string, unknown>) {
  const { token, password, email, ...safe } = input;
  return safe;
}

safeDiagnostic({ screen: 'Upload', token: 'secret', fileCount: 2 });
// { screen: 'Upload', fileCount: 2 }
```

For a production sanitizer, also inspect nested objects, arrays, URLs, and exception messages. Test that secrets cannot leak through alternate field names.

## Key takeaways

- Monitor core reliability and performance with version/environment context.
- Sanitize diagnostics and collect only what helps resolve issues.
- Separate test and production reporting and protect access/retention.
- Match the recovery action to the failure; native problems may need a new build.

## References

- [Sentry for Expo](https://docs.sentry.io/platforms/react-native/)
