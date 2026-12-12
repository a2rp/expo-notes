# Chapter 077 - Register for and Send Push Notifications

Push notifications are delivered through a service from a server to a device. Unlike local reminders, they can reach a device when the app is not currently open. A complete flow needs permission, a device push token, a trusted server, user preferences, and delivery/error handling.

## 1. Understand the flow

1. The app explains notifications and asks the user for permission.
2. The app obtains a push token for the configured project/provider.
3. The app sends that token to its authenticated backend.
4. The backend stores the token for the user's device and sends a message through a push service.
5. The device receives the notification and the app handles display or interaction.

Never send push messages directly from the mobile app using a private server credential. The app bundle is public to its user.

## 2. Configure the project and ask permission

Push notifications require platform credentials and build configuration. Follow the current Expo push setup for the project's SDK and development/production build. Do not assume they work in every simulator or generic preview environment.

```tsx
const permission = await Notifications.requestPermissionsAsync();
if (!permission.granted) {
  setMessage('You can enable alerts later in settings.');
  return;
}
```

Ask at a meaningful moment, and provide an in-app preference so the user can turn categories on or off.

## 3. Obtain a push token

```tsx
const projectId = Constants.expoConfig?.extra?.eas?.projectId;
if (!projectId) throw new Error('Push project is not configured.');

const tokenResult = await Notifications.getExpoPushTokenAsync({ projectId });
const pushToken = tokenResult.data;
```

Use the project identifier configured for the app. Token APIs and setup can depend on the SDK and build. Handle token acquisition failures and do not block unrelated app features.

## 4. Register token with your backend

```tsx
await fetch(`${config.apiBaseUrl}/devices/push-token`, {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${sessionToken}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ token: pushToken, platform: Platform.OS }),
});
```

The backend should associate the token with the authenticated account, support updates when a token changes, and remove or deactivate it on logout. Do not trust a client-supplied account ID without verifying it against the authenticated session.

## 5. Send from a trusted server

The server decides who should receive a message, applies authorization and preferences, and contacts the push provider using protected credentials. It should inspect delivery receipts, handle invalid tokens, apply rate limits, and avoid putting sensitive data in notification text.

Example message shape (sent by a server-side process):

```json
{
  "to": "DEVICE_PUSH_TOKEN",
  "title": "Task reminder",
  "body": "You have an upcoming task.",
  "data": { "kind": "task", "taskId": "task-42" }
}
```

The token is a placeholder. Do not include account secrets or confidential message content unless lock-screen exposure has been considered.

## 6. Receive and respond to taps

Set notification handlers during app initialization if foreground display needs customization. Register a response listener and remove it when the owning component unmounts. On a tap, validate the data and load the current record before navigating.

```tsx
const subscription = Notifications.addNotificationResponseReceivedListener((response) => {
  const data = response.notification.request.content.data;
  if (data.kind === 'task' && typeof data.taskId === 'string') {
    openTaskIfAvailable(data.taskId);
  }
});
return () => subscription.remove();
```

Handle cold starts too: the app may have been closed when the notification was tapped. Do not assume a screen navigator is ready immediately.

## 7. Token lifecycle and privacy

- Refresh or re-register a token when the provider says it has changed.
- Remove the device registration when the user logs out or disables push.
- Store tokens only on the server under the correct account/device relation.
- Avoid sensitive content in push payloads; fetch protected details after authentication.
- Respect user preferences, platform settings, and notification categories.

## Exercises with answers

### Exercise 1

**Question:** Where should the private push-provider credential be stored?

**Answer:** In the trusted server environment, never in the mobile app bundle.

### Exercise 2

**Question:** Why does the app send its device token to an authenticated backend?

**Answer:** So the backend can associate the device with the signed-in account and safely manage delivery and logout.

### Exercise 3

**Question:** What should happen when a user logs out?

**Answer:** Clear local session state and ask the backend to remove or deactivate that device's association with the account.

### Exercise 4

**Question:** Why validate notification data before navigation?

**Answer:** Payloads may be malformed, stale, or refer to a deleted item. The app should load and authorize the current record.

## Coding challenge: validate a notification destination

**Task:** Accept only task notifications with a non-empty string task ID and return a safe route object; otherwise return `null`.

**Solved answer:**

```tsx
function taskDestination(data: Record<string, unknown>) {
  if (data.kind !== 'task' || typeof data.taskId !== 'string') return null;
  const taskId = data.taskId.trim();
  if (!taskId || taskId.length > 100) return null;
  return { pathname: '/tasks/[taskId]', params: { taskId } } as const;
}

taskDestination({ kind: 'task', taskId: 'task-42' });
// { pathname: '/tasks/[taskId]', params: { taskId: 'task-42' } }
taskDestination({ kind: 'admin', taskId: 'anything' });
// null
```

The destination is only a navigation hint. The screen must still load the task and the backend must enforce access.

## Key takeaways

- Push needs permission, project credentials, a device token, and a trusted server.
- Keep provider secrets on the server and associate tokens with authenticated devices.
- Handle token rotation, logout, foreground display, cold starts, and taps.
- Keep notification payloads small and non-sensitive; validate every destination.

## References

- [Expo push notifications](https://docs.expo.dev/push-notifications/overview/)
