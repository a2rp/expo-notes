# Chapter 069 - Request Permissions at the Right Time

Mobile operating systems protect camera, microphone, location, photos, notifications, and other device capabilities. An app should request only what it needs, explain why it needs it, and continue gracefully when a person says no.

## 1. Permission states

A permission is not simply allowed or denied forever. Depending on platform and capability, it may be undetermined, granted, denied, or restricted. A denied request may be requestable again or may require the person to change device settings.

```tsx
type PermissionView = 'checking' | 'granted' | 'denied' | 'blocked';
```

Use the permission library for the specific feature and platform. API names and availability vary by Expo package and SDK version; install the compatible package for the project.

## 2. Ask when the feature is used

Do not display permission prompts immediately at first launch without context. A user who taps “Scan a receipt” understands why the camera is needed better than someone who has not seen the feature.

```tsx
async function openScanner() {
  const current = await Camera.getCameraPermissionsAsync();
  const permission = current.granted
    ? current
    : await Camera.requestCameraPermissionsAsync();

  if (!permission.granted) {
    setMessage('Camera access is needed to scan a receipt. You can still enter it manually.');
    return;
  }
  setScannerVisible(true);
}
```

Import and configure the camera package for the Expo SDK in use. The example illustrates the flow, not every configuration step.

## 3. Provide a useful alternative

When a permission is denied, avoid trapping the person. Offer a manual entry flow, a sample screen, or another meaningful path where possible. If the capability is essential to the requested task, explain the limitation and let the user cancel.

## 4. Handle a blocked permission

Some platforms do not show the system prompt after repeated denials. In that case, explain that the permission can be changed in app settings and offer a button to open settings only when supported by the chosen package.

```tsx
if (permission.canAskAgain === false) {
  return (
    <PermissionNotice
      message="Allow camera access in system settings to scan a receipt."
      onOpenSettings={openAppSettings}
      onUseManualEntry={openManualEntry}
    />
  );
}
```

Do not continually open settings automatically. The user should choose to go there.

## 5. Request the minimum access

Ask for the narrowest permission that supports the feature. If the operating system supports selecting one photo instead of granting the whole library, prefer that approach. Do not request contacts, location, microphone, or camera access just because the app might use it someday.

## 6. Permission rationale and privacy

Explain the feature benefit before requesting sensitive access. Request text should be brief, accurate, and specific. Do not claim data is never shared unless that is actually true. A permission grant allows access to a capability; it does not automatically authorize every possible collection or use of data.

## 7. Re-check permission when returning

The user may change access in system settings while the app is in the background. Re-check the permission when the screen becomes active before using the protected feature. Avoid assuming a previous `granted` result will remain true forever.

## Exercises with answers

### Exercise 1

**Question:** When is a camera prompt most understandable?

**Answer:** Immediately after the user chooses a camera feature, with a short explanation of why scanning needs access.

### Exercise 2

**Question:** What should a receipt scanner do if camera access is denied?

**Answer:** Explain the limitation and offer manual receipt entry if the product supports it.

### Exercise 3

**Question:** Should an app repeatedly show the prompt after `canAskAgain` is false?

**Answer:** No. Provide an optional settings action and an alternative or exit.

### Exercise 4

**Question:** Does granting location permission allow the app to collect location without limit?

**Answer:** No. The app should use only what the feature needs and clearly explain its collection and usage.

## Coding challenge: model a permission decision

**Task:** Return a user-facing next step for granted, requestable, and blocked permission states.

**Solved answer:**

```tsx
type PermissionInfo = { granted: boolean; canAskAgain: boolean };
type PermissionAction = 'continue' | 'request' | 'offer-settings';

function nextPermissionAction(permission: PermissionInfo): PermissionAction {
  if (permission.granted) return 'continue';
  if (permission.canAskAgain) return 'request';
  return 'offer-settings';
}

// granted=true              -> continue
// granted=false, askAgain=true  -> request after explaining why
// granted=false, askAgain=false -> show optional settings guidance
```

The helper decides the next step but does not perform the platform request. The screen should still provide a safe alternative when permission is declined.

## Key takeaways

- Explain a permission in context and request it only when the feature needs it.
- Handle granted, denied, and blocked states deliberately.
- Offer alternatives and request the minimum access necessary.
- Re-check permission when resuming a protected feature.
- Permission is not a replacement for clear privacy practices.

## References

- [Expo permissions](https://docs.expo.dev/guides/permissions/)
