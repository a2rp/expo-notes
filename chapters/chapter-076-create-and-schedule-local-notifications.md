# Chapter 076 - Create and Schedule Local Notifications

A local notification is scheduled by the app on the device. It can remind someone about a task or event without sending a message from a server at that moment. Notifications interrupt people, so request permission with context and make reminders easy to manage.

## 1. Install notifications

```bash
npx expo install expo-notifications
```

Configure the package and test on real devices and builds. Notification behavior, permissions, presentation, and scheduling rules differ between platforms and OS versions.

## 2. Request permission intentionally

Ask after the user enables reminders or schedules the first one, not automatically on the first app launch.

```tsx
import * as Notifications from 'expo-notifications';

async function enableReminders() {
  const current = await Notifications.getPermissionsAsync();
  const result = current.granted
    ? current
    : await Notifications.requestPermissionsAsync();
  return result.granted;
}
```

If access is denied, keep the reminder visible in the app and explain how the user can enable notifications later if the platform allows it.

## 3. Schedule a one-time reminder

```tsx
async function scheduleReminder(title: string, body: string, date: Date) {
  if (date.getTime() <= Date.now()) throw new Error('Choose a future time.');
  return Notifications.scheduleNotificationAsync({
    content: { title, body, data: { kind: 'task-reminder' } },
    trigger: { type: Notifications.SchedulableTriggerInputTypes.DATE, date },
  });
}
```

Store the returned notification identifier with the related task so it can be canceled or replaced later. Validate dates and handle scheduling errors.

## 4. Create a channel where required

On Android, notifications use channels that control sound, importance, and other behavior. Create a channel before scheduling notifications when the platform requires it:

```tsx
if (Platform.OS === 'android') {
  await Notifications.setNotificationChannelAsync('reminders', {
    name: 'Reminders',
    importance: Notifications.AndroidImportance.DEFAULT,
  });
}
```

Use a clear channel name. A person may control or disable a channel in system settings, so app code cannot guarantee that every notification will be shown.

## 5. Cancel and replace notifications

```tsx
await Notifications.cancelScheduledNotificationAsync(notificationId);
```

When an event time changes, cancel the old reminder and schedule a new one. When a task is completed or deleted, remove its reminder. Avoid leaving orphan notifications that no longer match app data.

## 6. Handle taps and app navigation

Notification data should contain a small identifier, such as a task ID, rather than the whole private record. When the user taps, validate the identifier, load current data, and navigate only to a valid screen. The target item may have been deleted since scheduling.

## 7. Respect user control

- Keep notification text private enough for lock-screen display.
- Provide in-app reminder toggles and clear scheduled reminders when relevant.
- Avoid frequent or repetitive alerts.
- Handle denied permissions without blocking core functionality.
- Test time zone changes, daylight-saving transitions, and device restarts according to the product needs.

## Exercises with answers

### Exercise 1

**Question:** When is a good time to ask notification permission?

**Answer:** When the user enables a reminder feature or schedules the first reminder, after explaining the benefit.

### Exercise 2

**Question:** Why save the scheduled notification identifier?

**Answer:** It lets the app cancel or replace the specific reminder when a task changes or is completed.

### Exercise 3

**Question:** What should happen to a reminder when its task is deleted?

**Answer:** Cancel the corresponding scheduled notification so it does not become an orphan alert.

### Exercise 4

**Question:** Should a notification contain an entire private account record?

**Answer:** No. Include minimal data such as an opaque ID, then load and validate the current record after a tap.

## Coding challenge: replace a reminder

**Task:** Cancel an old scheduled notification if one exists, then schedule a new reminder at a future date.

**Solved answer:**

```tsx
async function replaceReminder(
  oldId: string | null,
  title: string,
  date: Date,
): Promise<string> {
  if (date.getTime() <= Date.now()) throw new Error('Reminder time must be in the future.');
  if (oldId) await Notifications.cancelScheduledNotificationAsync(oldId);
  return Notifications.scheduleNotificationAsync({
    content: { title, body: 'Your reminder is ready.', data: { kind: 'reminder' } },
    trigger: { type: Notifications.SchedulableTriggerInputTypes.DATE, date },
  });
}
```

In a production flow, consider what should happen if scheduling fails after the old reminder was canceled. Keep the task saved and communicate that its reminder needs attention.

## Key takeaways

- Local notifications are scheduled on the device and require platform-aware setup.
- Ask permission in context, and create the needed Android channel.
- Save notification IDs so reminders can be canceled or replaced.
- Keep payloads small and private; validate navigation targets after a tap.
- Respect user settings and avoid orphan or excessive notifications.

## References

- [Expo Notifications](https://docs.expo.dev/versions/latest/sdk/notifications/)
