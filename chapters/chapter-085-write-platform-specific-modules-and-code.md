# Chapter 085 - Write Platform-Specific Modules and Code

Most React Native UI code can be shared, but some behavior differs between Android, iOS, and web. Keep platform differences small, explicit, and tested. Prefer a shared interface with platform-specific implementations over spreading platform checks across the whole app.

## 1. Check the platform at runtime

```tsx
import { Platform } from 'react-native';

const statusBarStyle = Platform.OS === 'ios' ? 'dark' : 'light';
```

`Platform.OS` can branch for small behavior differences. Keep the default path clear and consider every supported platform, including web if the app targets it.

## 2. Use platform-specific file extensions

React Native can resolve platform-specific files such as:

```text
ShareButton.ios.tsx
ShareButton.android.tsx
ShareButton.tsx
```

The platform implementations should expose the same props and behavior. The generic file can act as a fallback. Avoid large duplicated components if only one small detail differs.

## 3. Create a shared interface

```tsx
export type NativeShareProps = {
  title: string;
  message: string;
  onComplete?: () => void;
};

export function NativeShareButton(props: NativeShareProps) {
  // Shared button UI can call the platform implementation.
  return <Button title="Share" onPress={() => shareText(props)} />;
}
```

The platform-specific module can implement `shareText` using the appropriate native behavior while keeping the public interface stable.

## 4. Use `Platform.select` for small values

```tsx
const cardShadow = Platform.select({
  ios: { shadowOpacity: 0.12, shadowRadius: 8 },
  android: { elevation: 3 },
  default: {},
});
```

This is useful for small style or configuration choices. Avoid nesting many `Platform.select` calls that make the component hard to understand.

## 5. Know when native code is required

If a feature needs a native API that JavaScript does not expose, use a maintained compatible package or create a native module. A platform branch cannot call an API that is not installed in the native binary. Add the package/config plugin, rebuild, and test on actual platforms.

## 6. Test platform behavior

- Test both platform implementations, not just the current development machine.
- Verify screen reader labels, back behavior, status bars, keyboard, and safe areas.
- Test the fallback or unsupported-platform state.
- Avoid assuming a simulator behaves like a physical device for hardware APIs.

## Exercises with answers

### Exercise 1

**Question:** What is better for two completely different native share APIs: repeated inline branches or platform-specific modules with one interface?

**Answer:** A shared interface with platform-specific implementations keeps components simpler and the contract consistent.

### Exercise 2

**Question:** Can `Platform.OS === 'ios'` make an uninstalled native module available?

**Answer:** No. The module must be installed and included in a compatible native build.

### Exercise 3

**Question:** When is `Platform.select` useful?

**Answer:** For a small platform-specific value, such as a style difference.

### Exercise 4

**Question:** Why include a default/fallback implementation?

**Answer:** It handles web, tests, and platforms that do not have a specialized file, making unsupported behavior explicit.

## Coding challenge: format a platform label

**Task:** Return a user-friendly platform label without assuming only iOS or Android exist.

**Solved answer:**

```tsx
function platformLabel(os: string): string {
  switch (os) {
    case 'ios': return 'Apple device';
    case 'android': return 'Android device';
    case 'web': return 'Web browser';
    default: return 'Supported device';
  }
}

platformLabel(Platform.OS);
```

The fallback prevents crashes or confusing blank values when a new platform or test environment is added. Keep platform-specific code behind a small API boundary.

## Key takeaways

- Share the public interface and isolate genuine platform differences.
- Use runtime checks for small branches and platform files for distinct implementations.
- Platform checks do not replace installing native modules and rebuilding.
- Test all supported platforms and provide an explicit fallback.

## References

- [Platform-specific code](https://reactnative.dev/docs/platform-specific-code)
