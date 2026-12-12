# Chapter 078 - Use Haptics, Sensors, and Device Features

Phones include vibration motors, orientation sensors, battery information, and other hardware. Use these features to make interactions clearer, not noisier. Choose packages that match the current Expo SDK and handle devices where a capability is unavailable.

## 1. Haptic feedback

Haptics provide a short tactile response to meaningful actions such as a successful save or selection. Install the Expo haptics package compatible with the project:

```bash
npx expo install expo-haptics
```

```tsx
import * as Haptics from 'expo-haptics';

async function confirmSave() {
  await saveItem();
  await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
}
```

Do not use a vibration for every render or repeated state update. Respect system settings and provide visual or spoken feedback too; haptics should not be the only indication.

## 2. Sensors

Motion sensors can power a compass, pedometer, or tilt interaction. Before subscribing, check availability, set an appropriate update interval, and remove the subscription when the screen is no longer active.

```tsx
const subscription = Accelerometer.addListener(({ x, y, z }) => {
  setMotion({ x, y, z });
});
Accelerometer.setUpdateInterval(250);

return () => subscription.remove();
```

Sensor values can vary by device orientation and hardware. Normalize and test readings on the actual target devices. Do not assume every device has the same sensor.

## 3. Battery and device information

Device information can help tune workload or provide diagnostics, but avoid collecting identifiers or hardware details without a clear need. Ask whether the same feature can work without this information. Do not use device fingerprints as a substitute for authentication.

## 4. Feature detection

Check whether a capability is available rather than inferring it from a device name:

```tsx
const available = await Sensor.isAvailableAsync();
if (!available) {
  setMessage('Motion controls are not available on this device.');
  return;
}
```

The exact availability method depends on the sensor package. Provide a fallback control such as buttons or a slider.

## 5. Lifecycle and performance

- Subscribe only while the feature is visible and needed.
- Choose the slowest update interval that still feels responsive.
- Avoid triggering expensive re-renders for every high-frequency sample; throttle or aggregate values.
- Remove listeners on cleanup and pause background sensor use.
- Handle permission prompts when the feature requires them, such as activity or health data.

## Exercises with answers

### Exercise 1

**Question:** Should a success haptic be the only feedback for saving?

**Answer:** No. Provide visual or accessible text feedback as well, because the device may mute or lack haptics.

### Exercise 2

**Question:** Why remove a sensor subscription?

**Answer:** It avoids unnecessary battery use, background work, and callbacks into an unmounted screen.

### Exercise 3

**Question:** What fallback should a motion-controlled screen offer?

**Answer:** A manual control such as buttons or a slider when sensors are unavailable or the user prefers not to use motion.

### Exercise 4

**Question:** Is a device model identifier a secure way to identify a person?

**Answer:** No. Device identifiers are not authentication and can create privacy risks.

## Coding challenge: manage a sensor subscription

**Task:** Start updates only while a screen is mounted and the sensor is available; clean up the listener.

**Solved answer:**

```tsx
useEffect(() => {
  let subscription: { remove: () => void } | null = null;
  let active = true;

  async function start() {
    const available = await Accelerometer.isAvailableAsync();
    if (!active || !available) return;
    Accelerometer.setUpdateInterval(250);
    subscription = Accelerometer.addListener(({ x, y, z }) => {
      setSample({ x, y, z });
    });
  }

  start().catch(() => setMessage('Motion sensor is unavailable.'));
  return () => {
    active = false;
    subscription?.remove();
  };
}, []);
```

Import the sensor API selected for the project. For high-frequency sensors, consider limiting state updates to avoid rendering the whole screen for every sample.

## Key takeaways

- Use haptics sparingly and provide other accessible feedback.
- Detect hardware capability and offer fallbacks.
- Keep sensor subscriptions short-lived and remove them on cleanup.
- Tune update rate for responsiveness, battery, and rendering performance.
- Collect device information only when a clear feature requires it.

## References

- [Expo Haptics](https://docs.expo.dev/versions/latest/sdk/haptics/)
