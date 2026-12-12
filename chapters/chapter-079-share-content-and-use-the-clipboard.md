# Chapter 079 - Share Content and Use the Clipboard

Sharing lets a person send content to another app. The clipboard supports copy and paste. Both features move information outside the current screen, so share only what the user requested and avoid copying secrets unexpectedly.

## 1. Open the native share sheet

React Native provides a `Share` API for simple text sharing:

```tsx
import { Share } from 'react-native';

async function shareSummary(title: string, summary: string) {
  await Share.share({ message: `${title}\n${summary}` });
}
```

The person chooses the destination. A share action can be dismissed, and available targets differ by device. Do not assume that choosing “Share” means delivery completed.

## 2. Share files or links

Sharing a file often needs a native sharing package and a file URI in a format it supports. Ensure temporary files exist for the duration of the share action and contain only content the user intends to send. Avoid sharing private local paths as plain text.

For a web address, validate the destination and make the shared text clear. The receiving app may display the text differently; test common targets.

## 3. Copy text to clipboard

```bash
npx expo install expo-clipboard
```

```tsx
import * as Clipboard from 'expo-clipboard';

async function copyCode(code: string) {
  await Clipboard.setStringAsync(code);
  setMessage('Copied to clipboard.');
}
```

Clipboard APIs can be asynchronous and permissions/notifications differ by platform version. Do not copy confidential values without a clear user action. Clipboard contents may be read by other apps or surfaced by the operating system.

## 4. Read clipboard only when needed

```tsx
async function pasteText() {
  const value = await Clipboard.getStringAsync();
  setInput(value);
}
```

Reading the clipboard on launch or repeatedly can surprise the user. Prefer an explicit Paste button and validate the pasted value for the field's purpose.

## 5. Accessible feedback

After copying, show visible confirmation and accessible announcement. A short-lived message is better than silently changing an external system state. Keep the copy button label specific, such as “Copy invite code”.

## 6. Common mistakes

- Do not assume the share sheet was completed successfully.
- Do not place secret tokens, passwords, or private URLs on the clipboard.
- Do not read clipboard content without a clear interaction.
- Validate pasted text and treat it as untrusted input.
- Avoid copying formatted text that includes hidden or confusing content.

## Exercises with answers

### Exercise 1

**Question:** Does opening the share sheet prove that the message was delivered?

**Answer:** No. The user may dismiss it, and the target app may fail or not report delivery.

### Exercise 2

**Question:** When is it appropriate to read the clipboard?

**Answer:** In response to an explicit user action such as tapping a Paste button.

### Exercise 3

**Question:** Why is copying an access token risky?

**Answer:** Clipboard data may be visible to the operating system or other apps and can remain available after the action.

### Exercise 4

**Question:** What feedback should follow a copy action?

**Answer:** A clear visible and accessible confirmation such as “Invite code copied”.

## Coding challenge: copy a short invite code safely

**Task:** Reject an empty code, copy a valid one, and show an appropriate message without exposing sensitive data.

**Solved answer:**

```tsx
async function copyInviteCode(code: string) {
  const value = code.trim();
  if (!value) {
    setMessage('There is no invite code to copy.');
    return;
  }
  try {
    await Clipboard.setStringAsync(value);
    setMessage('Invite code copied.');
  } catch {
    setMessage('Could not copy the invite code.');
  }
}
```

Do not put private session credentials in `code`. The UI message confirms the copy attempt without printing the value.

## Key takeaways

- Native sharing is controlled by the user and may be dismissed.
- Use explicit copy/paste controls and give accessible confirmation.
- Treat pasted content as untrusted input.
- Keep secrets out of the clipboard and share only the intended content.

## References

- [Expo Clipboard](https://docs.expo.dev/versions/latest/sdk/clipboard/)
