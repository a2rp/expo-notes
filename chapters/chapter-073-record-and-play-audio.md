# Chapter 073 - Record and Play Audio

Audio features include voice notes, short recordings, and playback controls. Recording needs microphone permission and a visible recording state. Playback needs controls, lifecycle handling, and a plan for the local audio file.

## 1. Choose the audio API

Expo SDKs have evolved audio APIs. Use the audio package and API documented for the project's installed SDK rather than mixing old and new methods. An example install command for the Expo audio package is:

```bash
npx expo install expo-audio
```

Follow the installed package's permission, recorder, and player setup. Test on physical devices, since simulators may not provide reliable microphone behavior.

## 2. Request microphone permission in context

Explain that the user is about to record, then request microphone access. If access is denied, do not start recording; offer a way to continue without audio.

```tsx
const permission = await requestRecordingPermission();
if (!permission.granted) {
  setMessage('Microphone access is needed to record a voice note.');
  return;
}
```

The exact hook/function name depends on the audio API version. Keep permission checks in the feature flow and handle a blocked state separately.

## 3. Model recording states

```tsx
type RecordingState = 'idle' | 'requesting' | 'recording' | 'saving' | 'error';
```

Show a visible recording indicator and elapsed time. Provide a clear Stop button. Avoid recording in the background unless the product, platform setup, and user consent explicitly support it.

## 4. Start and stop recording

The general sequence is: configure audio mode, prepare a recorder, start it, stop it, then obtain the resulting file URI.

```tsx
async function beginVoiceNote() {
  try {
    await configureAudioForRecording();
    const recorder = await createAndPrepareRecorder();
    await recorder.record();
    setRecording(recorder);
    setState('recording');
  } catch {
    setState('error');
    setMessage('Recording could not start.');
  }
}

async function finishVoiceNote() {
  if (!recording) return;
  setState('saving');
  try {
    await recording.stop();
    setAudioUri(recording.uri ?? null);
  } finally {
    setRecording(null);
    setState('idle');
  }
}
```

These helper names show the workflow; use the actual recorder methods for the project's installed Expo audio API. Always stop an active recording when the user leaves the screen or cancels.

## 5. Play audio with controls

Playback commonly includes play, pause, seek, and completion. Release the player when it is no longer needed. Keep UI state synchronized with the player's actual status rather than assuming a button press succeeded.

```tsx
async function togglePlayback() {
  if (!audioUri) return;
  if (playing) await player.pause();
  else await player.play();
}
```

Handle missing files and playback errors. Do not play loud audio unexpectedly; provide user controls and respect the device's audio focus behavior.

## 6. Save, share, or upload recordings

A recording URI may be temporary. Copy it to app-managed storage for long-term local use, or upload it when the user confirms. Explain whether audio is stored locally or sent to a server. Use file-size and duration limits, and delete temporary data according to a clear retention policy.

## 7. Audio session and interruptions

Incoming calls, alarms, route changes, and other apps can interrupt audio. Pause or stop appropriately and update the UI. When playback and recording modes differ, configure the audio session for the current task and restore a suitable mode afterward.

## Exercises with answers

### Exercise 1

**Question:** Which permission does voice recording need?

**Answer:** Microphone access. Request it when the user begins the recording feature and explain why.

### Exercise 2

**Question:** Why show a recording indicator and Stop control?

**Answer:** They make recording visible and give the user control over when it ends.

### Exercise 3

**Question:** Is a recording URI always permanent?

**Answer:** No. Copy it into app-managed storage if the app must retain it beyond the temporary session.

### Exercise 4

**Question:** What should happen when a screen closes during recording?

**Answer:** Stop or explicitly continue only if the product supports background recording with proper setup and user consent; never leave it running accidentally.

## Coding challenge: safe recording state transitions

**Task:** Implement a small pure function that makes Start available only while idle and Stop available only while recording.

**Solved answer:**

```tsx
type State = 'idle' | 'requesting' | 'recording' | 'saving' | 'error';
type Action = 'start' | 'permission-granted' | 'stop' | 'saved' | 'failed' | 'retry';

function nextState(state: State, action: Action): State {
  if (action === 'failed') return 'error';
  if (state === 'idle' && action === 'start') return 'requesting';
  if (state === 'requesting' && action === 'permission-granted') return 'recording';
  if (state === 'recording' && action === 'stop') return 'saving';
  if (state === 'saving' && action === 'saved') return 'idle';
  if (state === 'error' && action === 'retry') return 'idle';
  return state;
}
```

For example, `nextState('recording', 'stop')` returns `'saving'`. UI buttons should dispatch only valid actions, and actual recorder errors should transition to `'error'`.

## Key takeaways

- Ask microphone permission when recording is requested.
- Make recording state visible, controllable, and correctly stopped.
- Use the API version compatible with the installed Expo SDK.
- Handle interruptions and release playback/recording resources.
- Explain where audio is saved and ask before uploading or sharing it.

## References

- [Expo Audio](https://docs.expo.dev/versions/latest/sdk/audio/)
