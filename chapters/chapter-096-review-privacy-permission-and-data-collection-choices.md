# Chapter 096 - Review Privacy, Permission, and Data Collection Choices

Privacy is a product and engineering responsibility. Decide what data is necessary, explain why it is used, protect it, and provide control over retention where appropriate. A permission grant does not automatically justify every collection or use.

## 1. Map the data flow

For each field or device capability, record:

| Data | Source | Purpose | Stored where | Retention | Shared with |
| --- | --- | --- | --- | --- | --- |
| Email | User form | Account sign-in | Server | While account active | Auth service |
| Approximate location | Device | Nearby results | Request only | Not retained by default | Map service if required |
| Theme | User setting | Display preference | Device | Until changed | Nobody |

This inventory helps identify unnecessary collection and hidden third-party sharing.

## 2. Minimize collection

Ask whether each value is required for a feature. If not, do not collect it. Prefer approximate location over precise coordinates when sufficient, and one-time access over background monitoring when a foreground reading works.

## 3. Explain permissions clearly

Request device permissions at the moment the feature needs them. Use accurate wording that says what the app will do. Offer a useful alternative when permission is denied. Do not repeatedly pressure users to grant access.

## 4. Protect stored and transmitted data

Use secure storage for small secrets, databases for structured local data, and HTTPS for network requests. Restrict server access by user and role. Keep logs free of tokens, passwords, precise location, and unnecessary personal details.

## 5. Plan retention and deletion

Define when local and server data is deleted: logout, account closure, expiration, or user request. Temporary files, cached responses, analytics, and backups can each have different lifetimes. Ensure the delete behavior actually reaches relevant storage layers.

## 6. Check third-party data flow

Packages may send diagnostics or data to external services. Review what is collected, configure it intentionally, and include required disclosures in the product. Do not assume a library's default behavior matches the app's privacy promises.

## 7. Review before release

- List personal and sensitive data collected.
- Confirm every permission supports an active feature.
- Test denied-permission and deletion flows.
- Inspect logs, analytics, crash reports, and push payloads.
- Confirm environment configuration and access controls.
- Make privacy descriptions match real app behavior.

## Exercises with answers

### Exercise 1

**Question:** Should an app collect precise location for a feature that only filters by city?

**Answer:** Usually no. A city-level or user-selected location is more appropriate if it satisfies the feature.

### Exercise 2

**Question:** Does permission to read contacts mean the app can upload the entire address book?

**Answer:** No. Collect and transmit only what is necessary and clearly explained.

### Exercise 3

**Question:** What should a privacy review include besides database fields?

**Answer:** Device permissions, caches, files, analytics, logs, crash reports, push payloads, and third-party services.

### Exercise 4

**Question:** Why test account deletion end to end?

**Answer:** To confirm that relevant server records, local files, cached values, and associated data are actually removed or handled according to policy.

## Coding challenge: build a data-minimization review

**Task:** Review a feature that asks for continuous location to show nearby cafes while the screen is open. Propose a less invasive design.

**Solved answer:**

```text
1. Ask for foreground location only when the user taps “Use my location”.
2. Request balanced accuracy and use one reading to center the map.
3. Offer city/manual search when permission is denied.
4. Avoid background updates because the screen is the only location feature.
5. Send only the coordinates needed for the nearby query, avoid logging them,
   and do not retain them unless the user explicitly saves a place.
```

This reduces access, precision, transmission, and retention while preserving the core task.

## Key takeaways

- Map data flows, purposes, storage, retention, and recipients.
- Collect the minimum data and request the least access that works.
- Protect data in transit, at rest, and in logs.
- Review third-party packages and test deletion and denied-permission paths.
- Keep privacy claims consistent with actual app behavior.

## References

- [Expo permissions guide](https://docs.expo.dev/guides/permissions/)
