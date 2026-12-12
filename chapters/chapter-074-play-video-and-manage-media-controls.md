# Chapter 074 - Play Video and Manage Media Controls

Video playback combines a video surface, playback state, audio behavior, and controls. A good screen makes play, pause, seeking, and errors understandable while avoiding unnecessary downloads or autoplay.

## 1. Install and render video

Install the video package compatible with the Expo project, then use its documented component and hooks. Expo SDK media APIs can change over time, so do not copy methods from a different package generation.

```bash
npx expo install expo-video
```

Conceptually, a video component receives a source and reports status changes:

```tsx
<VideoView
  player={player}
  style={{ width: '100%', aspectRatio: 16 / 9 }}
  nativeControls
/>
```

Create and release the player using the installed package's supported lifecycle hooks. Test playback on target devices and supported video formats.

## 2. Manage player state

Track or subscribe to the player's actual state: loading, ready, playing, paused, ended, or error. Avoid a button label that says “Pause” when the player is already stopped.

```tsx
type VideoStatus = 'loading' | 'ready' | 'playing' | 'paused' | 'ended' | 'error';
```

Show a poster or placeholder before the first frame. Provide a retry action for recoverable failures.

## 3. Add custom controls when needed

```tsx
async function toggleVideo() {
  if (status === 'playing') await player.pause();
  else if (status === 'ready' || status === 'paused') await player.play();
}
```

Native controls provide familiar platform behavior. Custom controls require accessibility labels, adequate touch targets, state synchronization, and a way to seek or mute when appropriate. Do not duplicate native controls without a clear reason.

## 4. Handle screen and app lifecycle

Pause video when the screen loses focus or the app becomes inactive unless the product explicitly supports background playback. Release the player when it is no longer needed. If a list contains several videos, avoid creating active players for every off-screen item.

## 5. Network and bandwidth

Remote video can consume significant data. Show loading state, respect user data preferences, and consider lower-resolution sources where the server supports adaptive streaming. For offline playback, download through an appropriate file workflow and clearly explain storage use.

## 6. Privacy, captions, and accessibility

- Do not autoplay with sound unexpectedly.
- Provide captions when content includes speech and the product can supply them.
- Ensure controls are accessible to screen readers and keyboard/switch users where supported.
- Explain if viewing activity is tracked or video content is downloaded.
- Use authorized media URLs and handle expired access.

## Exercises with answers

### Exercise 1

**Question:** What should happen when a video screen loses focus?

**Answer:** Usually pause playback and release resources when the screen is discarded, unless the product intentionally supports background playback.

### Exercise 2

**Question:** Why show an actual player status instead of only tracking button presses?

**Answer:** Playback can fail, finish, or be interrupted independently of a button. The UI must reflect the player's real state.

### Exercise 3

**Question:** Name one way to reduce unnecessary data use.

**Answer:** Avoid preloading off-screen videos or offer lower-resolution/adaptive sources when available.

### Exercise 4

**Question:** Why might native controls be a good default?

**Answer:** They provide familiar platform behavior and reduce custom accessibility and state-management work.

## Coding challenge: implement a play/pause label

**Task:** Given a player status, choose an appropriate action label and action.

**Solved answer:**

```tsx
type PlayerState = 'loading' | 'playing' | 'paused' | 'ended' | 'error';

function controlFor(state: PlayerState) {
  if (state === 'loading') return { label: 'Loading video', action: 'none' as const };
  if (state === 'playing') return { label: 'Pause video', action: 'pause' as const };
  if (state === 'error') return { label: 'Retry video', action: 'retry' as const };
  return { label: state === 'ended' ? 'Replay video' : 'Play video', action: 'play' as const };
}

// controlFor('playing') -> { label: 'Pause video', action: 'pause' }
```

The UI calls the matching player method and updates from the player's status event. Handle promises that reject and show an error state.

## Key takeaways

- Use the video package/API matching the project's Expo SDK.
- Reflect real player status and provide loading, error, and retry states.
- Pause and release resources according to screen lifecycle.
- Consider bandwidth, captions, accessibility, and unexpected autoplay.

## References

- [Expo Video](https://docs.expo.dev/versions/latest/sdk/video/)
